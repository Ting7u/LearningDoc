# 第24章 系统调用与 Linux 系统编程

> 阅读前提：会 C 语言，了解进程、线程、互斥锁的基本概念。
> 示例默认环境：x86-64 Linux、glibc、gcc。

## 24.0 本章地图

```
应用程序
   │  调用库函数（printf / fopen / pthread_mutex_lock）
   ▼
C 库 (glibc)            ← ltrace 观察这一层
   │  系统调用（write / openat / futex）
   ▼══════════ 用户态 / 内核态边界 ══════════  ← strace 观察这条线
Linux 内核（进程、内存、文件系统、网络、驱动）
```

### 与 C 并发章节的衔接

| 你在 C 并发里见过的 | 本章往下挖的内容 |
|---|---|
| `pthread_create` | 底层是 `clone` 系列系统调用（24.6） |
| `pthread_mutex_lock` | 无竞争时只做原子操作，有竞争时用 `futex`（24.7） |
| 条件变量、信号量 | 同样基于 `futex` |
| 线程间共享变量 | 进程间要用共享内存（24.5.4） |
| 数据竞争 | 进程间共享内存同样会发生，需要同步 |

---

## 24.1 系统调用机制

### 24.1.1 为什么需要系统调用

CPU 分特权级。用户程序运行在低特权级（x86 的 ring 3），不能直接访问硬件或内核内存。需要内核代劳时，通过**系统调用**这个受控入口进入内核（ring 0）。

### 24.1.2 x86-64 上的过程

1. 系统调用号放入 `rax`
2. 参数依次放入 `rdi, rsi, rdx, r10, r8, r9`（最多 6 个）
3. 执行 `syscall` 指令，CPU 切到内核态（`rcx`、`r11` 会被覆盖）
4. 内核按调用号分发到处理函数
5. 返回值放在 `rax`；`-4095 ~ -1` 表示错误
6. glibc 把错误转换为：返回 `-1`，并设置 `errno`

注意：系统调用号**与架构相关**。例如 `write` 在 x86-64 上是 1，在 AArch64 上是 64。

### 24.1.3 示例：三种方式调用 write

```c
// hello_sys.c
#define _GNU_SOURCE
#include <stdio.h>
#include <unistd.h>
#include <sys/syscall.h>

static long raw_write(int fd, const void *buf, unsigned long n)
{
#if defined(__x86_64__)
    long ret;
    __asm__ volatile("syscall"
                     : "=a"(ret)
                     : "a"(1L), "D"((long)fd), "S"(buf), "d"(n)
                     : "rcx", "r11", "memory");
    return ret;              // 出错时是负的错误码，不设置 errno
#else
    return syscall(SYS_write, fd, buf, n);
#endif
}

int main(void)
{
    write(STDOUT_FILENO, "1. glibc 封装\n", sizeof("1. glibc 封装\n") - 1);
    syscall(SYS_write, STDOUT_FILENO, "2. syscall()\n", 13);
    raw_write(STDOUT_FILENO, "3. 内联汇编\n", sizeof("3. 内联汇编\n") - 1);
    return 0;
}
```

```bash
gcc -Wall hello_sys.c -o hello_sys
strace -e trace=write ./hello_sys     # 三行输出对应三次 write
```

### 24.1.4 错误处理与重试

```c
// write_all.c —— 处理“部分写”和“被信号打断”
#include <errno.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

ssize_t write_all(int fd, const void *buf, size_t n)
{
    const char *p = buf;
    size_t left = n;
    while (left > 0) {
        ssize_t w = write(fd, p, left);
        if (w < 0) {
            if (errno == EINTR)      // 被信号打断，重试
                continue;
            return -1;
        }
        p += w;                      // 部分写：继续写剩下的
        left -= (size_t)w;
    }
    return (ssize_t)n;
}

int main(void)
{
    if (write_all(STDOUT_FILENO, "ok\n", 3) < 0)
        fprintf(stderr, "write: %s\n", strerror(errno));
    return 0;
}
```

原则：**每个系统调用都检查返回值**。`errno` 只在调用失败后才有意义。

### 24.1.5 vDSO

有些调用（如 `clock_gettime`、`gettimeofday`、`getcpu`）非常频繁。内核把一小段代码（vDSO）映射进每个进程，让它们通常无需进入内核就能完成。所以你在 `strace` 里常常看不到它们。

```bash
cat /proc/self/maps | grep -E 'vdso|vvar'
```

---

## 24.2 strace 与 ltrace

### 24.2.1 strace：看系统调用

```bash
strace ls                          # 全部系统调用
strace -e trace=openat,read cat /etc/hostname
strace -e trace=%file ls           # 所有涉及文件名的调用
strace -e trace=%network curl -s https://example.com -o /dev/null
strace -f ./server                 # 跟踪子进程和线程
strace -c ls                       # 统计次数和耗时
strace -tt -T sleep 1              # 时间戳 + 每次调用耗时
strace -y cat /etc/hostname        # fd 旁显示对应文件
strace -s 200 -o trace.log ls      # 字符串显示更长，写入文件
strace -p <PID>                    # 附加到运行中的进程
```

读一行输出：

```
openat(AT_FDCWD, "/no/such", O_RDONLY) = -1 ENOENT (No such file or directory)
└ 调用名  └ 参数                          └ 返回值 └ errno
```

排错套路：

- 程序报“找不到配置”：`strace -f -e trace=openat ./app 2>&1 | grep ENOENT`
- 程序卡住：`strace -p PID`，看停在 `read`、`futex`、`connect` 还是 `poll`

附加进程失败时，可能是权限限制，查看 `/proc/sys/kernel/yama/ptrace_scope`。`strace` 会明显拖慢目标进程，生产环境慎用。

### 24.2.2 ltrace：看库函数调用

```c
// lt.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void)
{
    char *p = malloc(32);
    if (!p) return 1;
    strcpy(p, "hello");
    printf("%s %zu\n", p, strlen(p));
    free(p);
    return 0;
}
```

```bash
gcc -O0 -fno-builtin -no-pie -Wl,-z,lazy lt.c -o lt
ltrace ./lt
```

说明：现代发行版常默认开启立即绑定（`BIND_NOW`），且编译器会内联部分函数，`ltrace` 可能什么都看不到。上面的编译选项用于规避这些问题，实际效果与 ltrace 版本有关。

---

## 24.3 进程控制

### 24.3.1 核心调用

| 调用 | 作用 |
|---|---|
| `fork` | 复制当前进程（写时复制）。父进程得到子 PID，子进程得到 0 |
| `execve` 系列 | 用新程序替换当前进程映像，PID 不变 |
| `waitpid` | 等待并回收子进程 |
| `_exit` | 立即退出，不刷新 stdio 缓冲区 |

### 24.3.2 示例：最小的“执行命令”

```c
// run.c ：./run ls -l
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main(int argc, char *argv[])
{
    if (argc < 2) {
        fprintf(stderr, "用法: %s 命令 [参数...]\n", argv[0]);
        return 2;
    }
    pid_t pid = fork();
    if (pid < 0) { perror("fork"); return 1; }

    if (pid == 0) {                    // 子进程
        execvp(argv[1], &argv[1]);
        perror("execvp");              // 能走到这里说明 exec 失败
        _exit(127);
    }

    int status;
    if (waitpid(pid, &status, 0) < 0) { perror("waitpid"); return 1; }

    if (WIFEXITED(status))
        printf("退出码 %d\n", WEXITSTATUS(status));
    else if (WIFSIGNALED(status))
        printf("被信号 %d 终止\n", WTERMSIG(status));
    return 0;
}
```

### 24.3.3 僵尸进程与孤儿进程

- **僵尸**：子进程已退出，父进程还没 `wait`。`ps` 里状态为 `Z`。
- **孤儿**：父进程先退出，子进程被 init 或某个 subreaper 收养。

```c
// zombie.c
#include <unistd.h>
int main(void)
{
    if (fork() == 0) _exit(0);
    sleep(30);          // 期间执行: ps -o pid,ppid,stat,cmd
    return 0;
}
```

### 24.3.4 fork 与缓冲区的陷阱

`printf` 的内容可能还留在用户态缓冲区，`fork` 会把缓冲区一起复制，导致重复输出（常见于输出重定向到文件时）。解决：`fork` 前 `fflush(NULL)`。

补充：`posix_spawn` 是“创建进程 + 执行程序”的一步式接口；多线程程序中 `fork` 后、`exec` 前，子进程只应调用异步信号安全函数。

---

## 24.4 信号

### 24.4.1 基本概念

信号是异步通知。常见信号：

| 信号 | 触发场景 | 默认动作 |
|---|---|---|
| `SIGINT` | Ctrl+C | 终止 |
| `SIGTERM` | `kill PID` | 终止 |
| `SIGKILL` | `kill -9` | 终止，**不可捕获** |
| `SIGSTOP` | 暂停 | 暂停，**不可捕获** |
| `SIGSEGV` | 非法内存访问 | 终止并 core |
| `SIGCHLD` | 子进程状态变化 | 忽略 |
| `SIGPIPE` | 写入无读端的管道/套接字 | 终止 |

### 24.4.2 示例：优雅退出

```c
// graceful.c
#define _POSIX_C_SOURCE 200809L
#include <signal.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

static volatile sig_atomic_t stop = 0;

static void on_signal(int sig)
{
    (void)sig;
    stop = 1;                      // 处理函数里只做最少的事
}

int main(void)
{
    struct sigaction sa;
    memset(&sa, 0, sizeof sa);
    sa.sa_handler = on_signal;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = 0;               // 不设 SA_RESTART，让 sleep/read 被打断
    sigaction(SIGINT, &sa, NULL);
    sigaction(SIGTERM, &sa, NULL);

    while (!stop) {
        puts("工作中... (Ctrl+C 退出)");
        sleep(1);
    }
    puts("清理资源，退出");
    return 0;
}
```

要点：

- 用 `sigaction`，不要用语义随实现而异的 `signal`
- 处理函数中只能调用**异步信号安全**函数（`write` 可以，`printf`、`malloc` 不可以），见 `man 7 signal-safety`
- 上面的“检查标志再阻塞”模式存在小竞态窗口；事件循环中更稳妥的做法是 `signalfd`

### 24.4.3 示例：signalfd 把信号变成可读事件

```c
// sigfd.c
#include <signal.h>
#include <stdio.h>
#include <unistd.h>
#include <sys/signalfd.h>

int main(void)
{
    sigset_t set;
    sigemptyset(&set);
    sigaddset(&set, SIGINT);
    sigaddset(&set, SIGTERM);
    sigprocmask(SIG_BLOCK, &set, NULL);      // 必须先阻塞

    int fd = signalfd(-1, &set, SFD_CLOEXEC);
    if (fd < 0) { perror("signalfd"); return 1; }

    struct signalfd_siginfo si;
    if (read(fd, &si, sizeof si) == sizeof si)
        printf("收到信号 %u，来自 PID %u\n", si.ssi_signo, si.ssi_pid);
    close(fd);
    return 0;
}
```

多线程程序：在创建线程**之前**用 `pthread_sigmask` 阻塞信号，再由一个专门线程 `sigwait`。

---

## 24.5 进程间通信（IPC）

| 方式 | 数据形态 | 适用关系 | 特点 |
|---|---|---|---|
| 管道 | 字节流 | 亲缘进程 | 最简单，单向 |
| FIFO | 字节流 | 任意进程 | 有文件路径 |
| 消息队列 | 消息 | 任意进程 | 保留边界，有优先级 |
| 共享内存 | 内存 | 任意进程 | 最快，需自己同步 |
| 信号量 | 计数器 | 任意进程 | 用于同步 |

### 24.5.1 管道：实现 `ls | wc -l`

```c
// pipe_ls_wc.c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void)
{
    int fd[2];                        // fd[0] 读端, fd[1] 写端
    if (pipe(fd) < 0) { perror("pipe"); return 1; }

    pid_t a = fork();
    if (a < 0) { perror("fork"); return 1; }
    if (a == 0) {
        dup2(fd[1], STDOUT_FILENO);
        close(fd[0]); close(fd[1]);
        execlp("ls", "ls", (char *)NULL);
        _exit(127);
    }
    pid_t b = fork();
    if (b < 0) { perror("fork"); return 1; }
    if (b == 0) {
        dup2(fd[0], STDIN_FILENO);
        close(fd[0]); close(fd[1]);
        execlp("wc", "wc", "-l", (char *)NULL);
        _exit(127);
    }
    close(fd[0]); close(fd[1]);       // 父进程必须关闭，否则 wc 等不到 EOF
    waitpid(a, NULL, 0);
    waitpid(b, NULL, 0);
    return 0;
}
```

关键规则：

- 所有写端关闭后，读端才会读到 EOF
- 没有读端时写入会收到 `SIGPIPE`；忽略该信号则 `write` 返回 `EPIPE`
- 不超过 `PIPE_BUF`（Linux 上 4096 字节）的写入是原子的
- 缓冲区满时写端阻塞

### 24.5.2 FIFO（命名管道）

命令行体验：

```bash
mkfifo /tmp/myfifo
cat /tmp/myfifo                 # 终端 1：阻塞等待
echo "hi" > /tmp/myfifo         # 终端 2
rm /tmp/myfifo
```

C 中用 `mkfifo()` 创建，然后像普通文件一样 `open/read/write`。默认情况下，只读打开会阻塞到有写者，反之亦然。

### 24.5.3 POSIX 消息队列

```c
// mq_demo.c
#include <fcntl.h>
#include <mqueue.h>
#include <stdio.h>
#include <string.h>

int main(void)
{
    struct mq_attr attr = { .mq_maxmsg = 10, .mq_msgsize = 128 };
    mqd_t q = mq_open("/demo_q", O_CREAT | O_RDWR, 0600, &attr);
    if (q == (mqd_t)-1) { perror("mq_open"); return 1; }

    mq_send(q, "low", strlen("low") + 1, 1);
    mq_send(q, "HIGH", strlen("HIGH") + 1, 9);

    char buf[128];                    // 必须 >= mq_msgsize
    unsigned prio;
    for (int i = 0; i < 2; i++) {
        if (mq_receive(q, buf, sizeof buf, &prio) < 0) { perror("recv"); break; }
        printf("prio=%u msg=%s\n", prio, buf);   // 先收到 HIGH
    }
    mq_close(q);
    mq_unlink("/demo_q");
    return 0;
}
```

```bash
gcc -Wall mq_demo.c -o mq_demo -lrt     # 新版 glibc 可不加 -lrt
```

### 24.5.4 共享内存 + 信号量

两个进程对同一个计数器各加 10 万次，用进程间信号量保护：

```c
// shm_sem.c
#include <fcntl.h>
#include <semaphore.h>
#include <stdio.h>
#include <sys/mman.h>
#include <sys/wait.h>
#include <unistd.h>

struct shared {
    sem_t lock;
    long counter;
};

int main(void)
{
    int fd = shm_open("/demo_shm", O_CREAT | O_RDWR, 0600);
    if (fd < 0) { perror("shm_open"); return 1; }
    if (ftruncate(fd, sizeof(struct shared)) < 0) { perror("ftruncate"); return 1; }

    struct shared *s = mmap(NULL, sizeof *s, PROT_READ | PROT_WRITE,
                            MAP_SHARED, fd, 0);
    if (s == MAP_FAILED) { perror("mmap"); return 1; }
    close(fd);

    sem_init(&s->lock, 1, 1);         // 第二个参数 1 = 进程间共享
    s->counter = 0;

    pid_t pid = fork();
    if (pid < 0) { perror("fork"); return 1; }

    for (int i = 0; i < 100000; i++) {
        sem_wait(&s->lock);
        s->counter++;
        sem_post(&s->lock);
    }
    if (pid == 0) _exit(0);

    wait(NULL);
    printf("counter = %ld\n", s->counter);     // 200000
    sem_destroy(&s->lock);
    munmap(s, sizeof *s);
    shm_unlink("/demo_shm");
    return 0;
}
```

```bash
gcc -Wall shm_sem.c -o shm_sem -pthread -lrt
```

实验：删掉 `sem_wait/sem_post` 多运行几次，观察结果小于 200000。

无亲缘关系的进程可用**命名信号量** `sem_open("/name", ...)`。

### 24.5.5 System V IPC（旧接口）

老系统中常见 `msgget / shmget / semget`。排查工具：

```bash
ipcs -a            # 查看
ipcrm -m <shmid>   # 删除共享内存段
ls /dev/shm        # POSIX 共享内存和命名信号量
```

新代码通常优先考虑 POSIX 接口。

---

## 24.6 线程

Linux 内核里，线程和进程都是“任务”。区别在于**共享哪些资源**：`pthread_create` 通过 `clone` / `clone3` 创建任务，并指定共享地址空间（`CLONE_VM`）、文件描述符表（`CLONE_FILES`）、信号处理（`CLONE_SIGHAND`）、线程组（`CLONE_THREAD`）等。

```c
// tid.c
#define _GNU_SOURCE
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>
#include <sys/syscall.h>

static void *worker(void *arg)
{
    (void)arg;
    printf("worker: pid=%d tid=%ld\n", getpid(), (long)syscall(SYS_gettid));
    sleep(20);        // 期间: ls /proc/<pid>/task 或 ps -T -p <pid>
    return NULL;
}

int main(void)
{
    pthread_t t;
    printf("main:   pid=%d tid=%ld\n", getpid(), (long)syscall(SYS_gettid));
    fflush(stdout);
    pthread_create(&t, NULL, worker, NULL);
    pthread_join(t, NULL);
    return 0;
}
```

```bash
gcc -Wall tid.c -o tid -pthread
strace -f -e trace=clone,clone3 ./tid
```

现象：两者 PID 相同，TID 不同；主线程 TID 等于 PID。

---

## 24.7 futex

### 24.7.1 思想

futex = fast userspace mutex。锁是用户态的一个 32 位整数：

- **无竞争**：原子操作即可加解锁，不进内核
- **有竞争**：调用 `futex(FUTEX_WAIT)` 睡眠；解锁者用 `FUTEX_WAKE` 唤醒

`FUTEX_WAIT(addr, val)` 的含义是：“**只有当 `*addr` 仍等于 `val` 时**才睡眠”。内核原子地完成检查和入睡，避免丢失唤醒。

### 24.7.2 示例：手写一个互斥锁

三种状态：0 未锁；1 已锁、无人等待；2 已锁、可能有人等待。（思路来自 Ulrich Drepper 的《Futexes Are Tricky》。）

```c
// futex_mutex.c —— 仅用于学习，实际项目用 pthread_mutex
#define _GNU_SOURCE
#include <linux/futex.h>
#include <pthread.h>
#include <stdatomic.h>
#include <stdio.h>
#include <sys/syscall.h>
#include <unistd.h>

static atomic_int lock_word = 0;
static long counter = 0;

static void futex_wait(atomic_int *addr, int val)
{
    syscall(SYS_futex, addr, FUTEX_WAIT_PRIVATE, val, NULL, NULL, 0);
}
static void futex_wake(atomic_int *addr, int n)
{
    syscall(SYS_futex, addr, FUTEX_WAKE_PRIVATE, n, NULL, NULL, 0);
}

static void my_lock(void)
{
    int c = 0;
    if (atomic_compare_exchange_strong(&lock_word, &c, 1))
        return;                              // 快路径
    if (c != 2)
        c = atomic_exchange(&lock_word, 2);
    while (c != 0) {
        futex_wait(&lock_word, 2);           // 醒来后要重新检查
        c = atomic_exchange(&lock_word, 2);
    }
}

static void my_unlock(void)
{
    if (atomic_exchange(&lock_word, 0) == 2) // 有等待者才进内核
        futex_wake(&lock_word, 1);
}

static void *worker(void *arg)
{
    (void)arg;
    for (int i = 0; i < 1000000; i++) {
        my_lock();
        counter++;
        my_unlock();
    }
    return NULL;
}

int main(void)
{
    pthread_t a, b;
    pthread_create(&a, NULL, worker, NULL);
    pthread_create(&b, NULL, worker, NULL);
    pthread_join(a, NULL);
    pthread_join(b, NULL);
    printf("counter = %ld\n", counter);      // 2000000
    return 0;
}
```

```bash
gcc -Wall -O2 futex_mutex.c -o futex_mutex -pthread
strace -f -c ./futex_mutex        # 通常 futex 次数远少于加锁次数
```

---

## 24.8 socket 编程

### 24.8.1 流程

```
TCP 服务器: socket → bind → listen → accept → read/write → close
TCP 客户端: socket →                connect → read/write → close
UDP:        socket → (bind) → sendto / recvfrom
```

要点：

- 端口和地址用网络字节序：`htons`、`htonl`
- TCP 是**字节流**，没有消息边界；应用层要自己定协议（长度前缀、分隔符等）
- `read` 返回 0 表示对端关闭

### 24.8.2 示例：epoll 回显服务器

```c
// echo_epoll.c
#include <arpa/inet.h>
#include <errno.h>
#include <signal.h>
#include <stdio.h>
#include <sys/epoll.h>
#include <sys/socket.h>
#include <unistd.h>

#define PORT 9000
#define MAX_EVENTS 64

int main(void)
{
    signal(SIGPIPE, SIG_IGN);

    int lfd = socket(AF_INET, SOCK_STREAM, 0);
    if (lfd < 0) { perror("socket"); return 1; }
    int on = 1;
    setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &on, sizeof on);

    struct sockaddr_in addr = {
        .sin_family = AF_INET,
        .sin_port = htons(PORT),
        .sin_addr.s_addr = htonl(INADDR_LOOPBACK),
    };
    if (bind(lfd, (struct sockaddr *)&addr, sizeof addr) < 0) { perror("bind"); return 1; }
    if (listen(lfd, 128) < 0) { perror("listen"); return 1; }

    int ep = epoll_create1(0);
    if (ep < 0) { perror("epoll_create1"); return 1; }
    struct epoll_event ev = { .events = EPOLLIN, .data.fd = lfd };
    epoll_ctl(ep, EPOLL_CTL_ADD, lfd, &ev);

    printf("监听 127.0.0.1:%d\n", PORT);
    fflush(stdout);

    for (;;) {
        struct epoll_event events[MAX_EVENTS];
        int n = epoll_wait(ep, events, MAX_EVENTS, -1);
        if (n < 0) {
            if (errno == EINTR) continue;
            perror("epoll_wait");
            break;
        }
        for (int i = 0; i < n; i++) {
            int fd = events[i].data.fd;
            if (fd == lfd) {
                int c = accept(lfd, NULL, NULL);
                if (c < 0) continue;
                struct epoll_event cev = { .events = EPOLLIN, .data.fd = c };
                epoll_ctl(ep, EPOLL_CTL_ADD, c, &cev);
                continue;
            }
            char buf[4096];
            ssize_t r = read(fd, buf, sizeof buf);
            if (r <= 0) { close(fd); continue; }
            ssize_t off = 0;
            while (off < r) {
                ssize_t w = write(fd, buf + off, (size_t)(r - off));
                if (w <= 0) { close(fd); break; }
                off += w;
            }
        }
    }
    close(lfd);
    return 0;
}
```

```bash
gcc -Wall echo_epoll.c -o echo_epoll
./echo_epoll
nc 127.0.0.1 9000        # 另一个终端
ss -ltnp | grep 9000
```

局限：这里用阻塞套接字，一个不读数据的慢客户端可能卡住整个循环。生产级做法是非阻塞套接字 + 每连接发送缓冲区 + 监听 `EPOLLOUT`。

| 并发模型 | 特点 |
|---|---|
| 每连接一进程 | 隔离好，开销大 |
| 每连接一线程 | 简单，连接很多时开销大 |
| I/O 多路复用（epoll） | 单线程管理大量连接 |
| io_uring | 基于提交/完成队列的异步接口 |

---

## 24.9 练习

1. 给 `run.c` 加上 `>` 重定向（提示：`open` + `dup2`）。
2. 写一个迷你 shell：支持单个管道和 `SIGINT` 处理。
3. 用 `strace -c` 对比逐字节 `write` 与缓冲写的系统调用次数。
4. 把 `futex_mutex.c` 换成 `pthread_mutex_t`，对比 `strace -f -c` 结果。
5. 把回显服务器改成非阻塞版本。

## 24.10 自测问题

- 系统调用和库函数调用有什么区别？
- 为什么管道两端用完要 `close`？
- 信号处理函数里为什么不能 `printf`？
- `FUTEX_WAIT` 为什么要传期望值？

## 参考手册

`man 2 syscalls`、`man 2 syscall`、`man 7 signal`、`man 7 pipe`、`man 7 mq_overview`、`man 7 shm_overview`、`man 7 sem_overview`、`man 2 futex`、`man 7 epoll`
