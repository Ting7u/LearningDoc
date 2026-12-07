# 第 12 章　系统调用 Hook 与协程化 I/O

> 第 11 章的调度器里，等 fd 要**显式**调用 `co_wait_fd`。可现实中的业务代码、第三方库写的是普通的 `read/write/connect/sleep`。
> 本章的目标：**不改业务代码**，让这些"阻塞式"调用在协程里自动变成"非阻塞 + 让出 CPU + 就绪后重试"。这就是 libco 一类库的核心卖点。

**验证说明**
- `hook.c`、`offload.c`、`demo12.c` 及第 2 节的 `--wrap` / `LD_PRELOAD` 小例子，已在 x86-64 Linux、gcc 13.3（glibc，Ubuntu 24.04）上编译运行，文中输出为实际输出。
- 本章依赖第 11 章的 `sched.h` / `sched.c`（不重复贴出）。
- `poll/select/epoll`、`gethostbyname` 的协程化只讲设计思路，**我没有实现**；各库（libco 等）的具体做法凭记忆描述，处会标"请核实"。
- 只在 glibc / x86-64 Linux 下验证，musl、macOS、静态链接等环境的行为我没有测。

---

## 目录

1. 为什么要 hook
2. 实现手段：`dlsym(RTLD_NEXT)`、`LD_PRELOAD`、符号覆盖、`--wrap`
3. 需要 hook 的函数
4. 核心流程：非阻塞调用 → `EAGAIN` → 注册事件 → `yield` → 重试
5. 完整实现（源码）
6. `fcntl` / `setsockopt` 的状态维护
7. 无法被 hook 的阻塞与线程池卸载
8. 坑与局限
9. 本章总结与思考题

---

## 1. 为什么要 hook

### 1.1 问题

在协程里直接写：

```c
int fd = socket(...);
connect(fd, ...);          /* 阻塞：整个线程卡住，同线程所有协程都停了 */
read(fd, buf, n);          /* 同上 */
sleep(1);                  /* 整个线程睡 1 秒 */
```

在单线程调度器里，**任何一个阻塞系统调用都会冻结所有协程**（第 8 章讲过）。

### 1.2 两种解法

**解法 A：让业务代码改用协程 API**：`co_connect / co_read / co_sleep`。可行，但：

- 所有业务代码都要改；
- **第三方库**（数据库驱动、HTTP 客户端、Redis 客户端……）内部直接调 `read/write`，你改不了；
- 学习成本、代码风格被"绑架"。

**解法 B：hook（劫持）系统调用**：让业务代码继续写"阻塞式"，但**在协程里**这些调用被偷偷替换成"协程友好"的实现。业务代码、第三方库**零修改**。

```
业务代码         read(fd, buf, n)
                      │ 链接时/加载时被替换
                      ▼
hook 版 read：   内核层非阻塞读 → EAGAIN？ → co_wait_fd → 让出 → 就绪后重试
                      │ 拿到数据
                      ▼
业务代码         继续（以为自己阻塞过）
```

### 1.3 hook 的本质

**欺骗**：对上（业务代码）保持**阻塞语义**；对下（内核）永远用**非阻塞**，把"等"的动作换成协程让出。

---

## 2. 实现手段

### 2.1 `dlsym(RTLD_NEXT, "name")`：拿到"下一个"定义

动态链接下，同一个符号可以有多个定义（比如我们的 `read` 和 libc 的 `read`）。`dlsym(RTLD_NEXT, "read")` 的含义是：**在当前模块之后的搜索顺序里，找下一个叫 `read` 的符号**——也就是被我们遮住的真正的 libc `read`。

```c
static ssize_t (*real_read)(int, void *, size_t);
ssize_t read(int fd, void *buf, size_t n) {
    if (!real_read) real_read = dlsym(RTLD_NEXT, "read");   /* 懒加载真实函数 */
    ...                                                      /* 我们的逻辑 */
    return real_read(fd, buf, n);                            /* 需要时调用原版 */
}
```

（`RTLD_NEXT` 需要定义 `_GNU_SOURCE`。glibc 2.34 起 `dlsym` 并入 libc，所以不需要 `-ldl`；更老的系统需要。）

### 2.2 符号覆盖：自己定义同名函数

最简单的 hook：**在你的可执行文件（或被先加载的库）里直接定义 `read`/`write`**。链接器/动态链接器解析符号时，会优先找到你的定义，而不是 libc 的。本章的 `hook.c` 就是这样——和业务代码一起编译进同一个可执行文件，业务代码里的 `read(...)` 自动绑定到我们的实现。

### 2.3 `LD_PRELOAD`：不重新编译也能 hook

把 hook 编译成共享库，用环境变量让动态链接器**最先加载**它：

```bash
gcc -shared -fPIC -o libhook.so hook.c -ldl
LD_PRELOAD=./libhook.so ./existing_program
```

被预加载库里的符号会排在 libc 之前，现有程序（**无需源码、无需重编译**）的 `read` 调用就被替换了。这是 libco 之类库要 hook **第三方二进制/库**时的手段之一。

**我实测的小例子**（`trace.c`，包装 `write` 并打印日志）：

```c
#define _GNU_SOURCE
#include <dlfcn.h>
#include <stdio.h>
#include <unistd.h>
ssize_t write(int fd, const void *buf, size_t n) {
    static ssize_t (*real)(int, const void *, size_t);
    if (!real) real = dlsym(RTLD_NEXT, "write");
    char m[64]; int l = snprintf(m, sizeof m, "[trace] write(fd=%d, n=%zu)\n", fd, n);
    real(2, m, l);
    return real(fd, buf, n);
}
```

```bash
gcc -shared -fPIC -o libtrace.so trace.c
LD_PRELOAD=./libtrace.so /bin/cat /etc/hostname
```

实际输出：

```
[trace] write(fd=1, n=3)
vm
```

**一个有意思的观察**：我同样用 `LD_PRELOAD=./libtrace.so /bin/echo hi` 试过，**没有**打印 `[trace]` 行。我的推测（**这是我的推测，没有看 glibc 源码确认**）：`echo` 通过 stdio（`fputs`/`printf` 一类）输出，而 glibc 的 stdio 内部是直接调用 libc 内部的 write 实现，**不经过会被插入（interpose）的 PLT 符号**。所以：**hook 只能拦截"通过动态符号解析去调用"的那些调用点；libc 内部互相调用的路径，未必会被你拦到。**（这也是为什么 `printf` 到非阻塞 socket 之类的 stdio 路径要小心，hook `write` 不一定拦得住它。）

### 2.4 链接器 `-Wl,--wrap=symbol`

GNU ld 提供：链接时把对 `read` 的**引用**重定向到 `__wrap_read`，而 `__real_read` 则指向真正的 `read`。

```c
ssize_t __real_read(int, void *, size_t);
ssize_t __wrap_read(int fd, void *buf, size_t n) {
    fprintf(stderr, "[wrap] read(fd=%d, n=%zu)\n", fd, n);
    return __real_read(fd, buf, n);
}
```

```bash
gcc wrap_demo.c -Wl,--wrap=read -o wrap_demo
```

实测输出：

```
[wrap] read(fd=3, n=16)
got 3 bytes
```

**特点和局限**：

- 在**链接时**完成，不依赖 `dlsym`，对**静态链接**也有效；
- **只影响参与这次链接的目标文件/静态库里的调用点**；已经编译好的**共享库**内部对 `read` 的调用不受影响（它们在运行时由动态链接器解析）；
- 需要自己能控制链接命令。

### 2.5 对比

| 手段 | 作用时机 | 需要改源码/重编译 | 能 hook 第三方 `.so` 内部的调用 | 备注 |
|---|---|---|---|---|
| 符号覆盖（本章） | 动态链接时 | 要（在可执行文件里定义） | 能（共享库通过 PLT 解析到我们的） | 最常用、最简单 |
| `LD_PRELOAD` | 进程启动 | **不用** | 能 | 对 setuid 程序等有限制；环境变量可被清除 |
| `--wrap` | 链接时 | 要（链接参数） | **不能**（共享库内部调用） | 静态链接可用 |
| 修改 PLT/GOT、inline hook | 运行时 | 否 | 视做法 | 平台相关、脆弱，这里不展开 |

**经验**：纯 C 项目、自己编译所有东西 → 符号覆盖或 `--wrap`；想对现有程序加协程化 → `LD_PRELOAD`。

### 2.6 一个需要留意的点：hook 函数要"在协程里才生效"

hook 版的 `read` 会被**整个进程**调用（包括没有协程的普通线程、第三方库的后台线程）。所以每个 hook 函数的第一件事是判断：

```c
if (!co_self() || !managed(fd) || user_nonblock) return real_read(...);   /* 不是我们的场景：原样放行 */
```

在 `sched.c` 里 `cur`（当前协程）是 **`__thread`** 变量：协程里它非空，普通线程里是 NULL，这就是"是否在协程里"的判据。

---

## 3. 需要 hook 的函数

按"阻塞的来源"分类：

| 类别 | 函数 | hook 策略 |
|---|---|---|
| **创建 fd** | `socket`、`accept`、`pipe`、`dup*`、`socketpair`、`epoll_create`... | 创建后接管：内核层设 `O_NONBLOCK`，登记到 fd 表 |
| **读写** | `read`、`write`、`readv`、`writev`、`recv`、`send`、`recvfrom`、`sendto`、`recvmsg`、`sendmsg` | 非阻塞尝试 → `EAGAIN` 则等 `EPOLLIN/OUT` 后重试 |
| **连接** | `connect`、`accept`、`accept4` | `connect` 返回 `EINPROGRESS` 后等 `EPOLLOUT`，再读 `SO_ERROR` |
| **时间** | `sleep`、`usleep`、`nanosleep` | 改成 `co_sleep_ms` |
| **多路复用** | `poll`、`select`、`epoll_wait` | 见 3.2 |
| **名字解析** | `gethostbyname`、`getaddrinfo` | 见第 7 节 |
| **fd 控制** | `fcntl`、`ioctl`、`setsockopt`、`getsockopt`、`close` | **维护状态**（第 6 节） |
| **同步** | `pthread_mutex_lock`、`pthread_cond_wait`、`sem_wait` | 视需要：协程版同步原语 |

本章实现了：`socket / pipe / accept / connect / read / write / recv / send / close / fcntl / setsockopt(超时) / sleep / usleep`。

### 3.1 为什么 `close` 也要 hook

**fd 编号会被复用**。如果 `close(5)` 后不清掉 fd 表里 5 的状态，下一个 `open` 得到的 5 会继承旧状态（比如被误认为"已接管"、带着旧的超时设置）。所以 `close` 里要把表项清零。多线程/协程环境下，还要处理"另一个协程正在等这个 fd 时它被关闭"（见第 8 节）。

### 3.2 `poll / select / epoll_wait` 的协程化（设计，未实现）

这是三者里最复杂的：一次调用等**多个** fd + 一个超时。思路：

1. 协程调用 hook 版 `poll(fds, n, timeout)`；
2. 先用 0 超时的真 `poll` 看一眼，已有就绪就直接返回；
3. 否则把 `fds` 里的每个 fd **都注册**到调度器的 epoll（`data.ptr` 指向同一个"等待记录"，记录里知道是哪个协程、第几个 fd），同时加定时器；
4. 协程 `co_park`；**任一**事件或超时唤醒它；
5. 醒来后**注销全部**注册，填好 `revents`，返回就绪数量。

注意：我们第 11 章的 `co_wait_fd` 一次只等一个 fd，所以要先扩展成"一次等多个 fd"。（libco 做了类似的 poll hook，据我所知它是把 `poll` 统一转成自己内部的事件循环；具体实现请对照其源码，我无法确认细节。）

`epoll_wait` 本身是"业务代码自己在用 epoll"，hook 它意味着嵌套事件循环，通常**不 hook**，让这类代码用独立线程跑。

---

## 4. 核心流程

### 4.1 流程图（以 `read` 为例）

```
业务调用 read(fd, buf, n)
   │
   ├─ 不在协程里 / fd 没被接管 / 用户自己设了 O_NONBLOCK ──► 直接调用真 read
   │
   ▼
 循环:
   r = real_read(fd, buf, n)        ← 内核层 fd 是非阻塞的，不会卡线程
   │
   ├─ r >= 0 或 出错但不是 EAGAIN ───► 返回 r（把结果原样交给业务）
   │
   └─ r < 0 且 errno == EAGAIN
        │
        ▼
      co_wait_fd(fd, EPOLLIN, 超时)   ← 注册事件 → 协程挂起 → 调度器去跑别的协程
        │
        ├─ 就绪 ─────────────────────► 回到循环开头，重试 real_read
        ├─ 超时 ─────────────────────► errno = EAGAIN（或 ETIMEDOUT），返回 -1
        └─ 被取消 ───────────────────► errno = ECANCELED，返回 -1
```

### 4.2 为什么是"重试"而不是"就绪后直接读"

就绪通知只说"**此刻**可读"，不保证"**你去读的时候**还可读"：

- 惊群：多个协程/线程等同一个 fd，被一起唤醒，只有一个能读到；
- 水平触发的虚假就绪；
- 边沿触发下，数据可能被读走了一部分。

所以**永远是"就绪 → 再试一次，仍是 EAGAIN 就继续等"**，这是非阻塞 I/O 的标准循环。

### 4.3 `connect` 的特殊流程

```
非阻塞 connect()  → 返回 -1, errno == EINPROGRESS（连接在后台进行）
co_wait_fd(fd, EPOLLOUT, 超时)      ← 可写 = 连接过程结束（成功或失败）
getsockopt(fd, SOL_SOCKET, SO_ERROR) → 0 表示成功，非 0 就是失败原因（如 ECONNREFUSED）
```

**不能**在 `EPOLLOUT` 就绪后直接认为成功——失败的连接同样会触发可写。

### 4.4 `accept` 的特殊处理

`accept` 返回的**新 fd 不继承 `O_NONBLOCK`**（Linux 上如此），所以 hook 里拿到新 fd 后**立刻接管**（设非阻塞 + 进 fd 表）。否则新连接上的 `read` 会是真阻塞的，hook 白做了。

### 4.5 `errno` 的纪律（与第 11 章 10.4 对应）

hook 里每次调用真实函数后，**立刻**判断 `errno`，之后才可能进入 `co_wait_fd`（可能切换线程）。绝不在"读 `errno`"和"调用真实函数"之间放切换点。

---

## 5. 完整实现

### 5.1 文件结构

```
sched.h / sched.c    第 11 章的调度器（需要补一件事：cur 是 __thread，已经是）
hook.c               本章：系统调用 hook
offload.h / offload.c  本章：线程池卸载（第 7 节）
demo12.c             本章：测试
```

### 5.2 `hook.c`

```c
#define _GNU_SOURCE
#include "sched.h"
#include <dlfcn.h>
#include <errno.h>
#include <fcntl.h>
#include <poll.h>
#include <stdarg.h>
#include <unistd.h>
#include <sys/socket.h>
#include <sys/time.h>

/* ---------- 每个 fd 的"用户视角"状态 ---------- */
#define MAXFD 65536
static struct fdinfo {
    unsigned managed : 1;        /* 内核层面已被我们设为 O_NONBLOCK，由 hook 接管 */
    unsigned user_nonblock : 1;  /* 用户自己是否设置了 O_NONBLOCK */
    int rcv_ms, snd_ms;          /* SO_RCVTIMEO / SO_SNDTIMEO（0 = 无限） */
} fdt[MAXFD];

static inline int managed(int fd) { return fd >= 0 && fd < MAXFD && fdt[fd].managed; }

/* ---------- 取得真实函数 ---------- */
#define DECL(ret, name, args) static ret (*real_##name) args
#define LOAD(name) do { if (!real_##name) real_##name = dlsym(RTLD_NEXT, #name); } while (0)

DECL(int,     socket,     (int, int, int));
DECL(int,     accept,     (int, struct sockaddr *, socklen_t *));
DECL(int,     connect,    (int, const struct sockaddr *, socklen_t));
DECL(ssize_t, read,       (int, void *, size_t));
DECL(ssize_t, write,      (int, const void *, size_t));
DECL(ssize_t, recv,       (int, void *, size_t, int));
DECL(ssize_t, send,       (int, const void *, size_t, int));
DECL(int,     close,      (int));
DECL(int,     fcntl,      (int, int, ...));
DECL(int,     setsockopt, (int, int, int, const void *, socklen_t));
DECL(int,     pipe,       (int[2]));
DECL(unsigned,sleep,      (unsigned));
DECL(int,     usleep,     (useconds_t));
DECL(int,     poll,       (struct pollfd *, nfds_t, int));

static void adopt(int fd) {                   /* 接管：内核层设非阻塞，用户层假装仍阻塞 */
    if (fd < 0 || fd >= MAXFD) return;
    LOAD(fcntl);
    int fl = real_fcntl(fd, F_GETFL);
    real_fcntl(fd, F_SETFL, fl | O_NONBLOCK);
    fdt[fd] = (struct fdinfo){ .managed = 1 };
}

/* 等 fd：在协程里让出；在普通线程里退化成真 poll（保持"阻塞"语义）。
   返回约定同 co_wait_fd */
static int wait_io(int fd, uint32_t ev, int tmo_ms) {
    if (co_self()) return co_wait_fd(fd, ev, tmo_ms > 0 ? tmo_ms : -1);
    LOAD(poll);
    struct pollfd p = { fd, (short)ev, 0 };
    int r = real_poll(&p, 1, tmo_ms > 0 ? tmo_ms : -1);
    return r > 0 ? (int)p.revents | 1 : (r == 0 ? 0 : -2);
}
/* 把 wait_io 的失败映射成 errno */
static int wait_failed(int w) {
    if (w == 0)  { errno = EAGAIN; return 1; }       /* 超时：与 SO_RCVTIMEO 语义一致 */
    if (w == -1) { errno = ECANCELED; return 1; }
    if (w == -2) return 1;                            /* errno 已由底层设置 */
    return 0;
}
static int passthrough(int fd) { return !managed(fd) || fdt[fd].user_nonblock; }

/* ================= 创建类：接管新 fd ================= */
int socket(int d, int t, int p) { LOAD(socket); int fd = real_socket(d, t, p); if (fd >= 0) adopt(fd); return fd; }
int pipe(int fds[2])            { LOAD(pipe); int r = real_pipe(fds); if (r == 0) { adopt(fds[0]); adopt(fds[1]); } return r; }

int accept(int fd, struct sockaddr *a, socklen_t *l) {
    LOAD(accept);
    if (passthrough(fd)) return real_accept(fd, a, l);
    for (;;) {
        int c = real_accept(fd, a, l);
        if (c >= 0) { adopt(c); return c; }
        if (errno != EAGAIN && errno != EWOULDBLOCK) return -1;
        if (wait_failed(wait_io(fd, EPOLLIN, fdt[fd].rcv_ms))) return -1;
    }
}

int connect(int fd, const struct sockaddr *a, socklen_t l) {
    LOAD(connect);
    if (passthrough(fd)) return real_connect(fd, a, l);
    int r = real_connect(fd, a, l);
    if (r == 0 || errno != EINPROGRESS) return r;
    int w = wait_io(fd, EPOLLOUT, fdt[fd].snd_ms);
    if (w == 0) { errno = ETIMEDOUT; return -1; }
    if (wait_failed(w)) return -1;
    int err = 0; socklen_t el = sizeof err;
    getsockopt(fd, SOL_SOCKET, SO_ERROR, &err, &el);
    if (err) { errno = err; return -1; }
    return 0;
}

/* ================= 读写类：EAGAIN → 注册事件 → yield → 重试 ================= */
ssize_t read(int fd, void *buf, size_t n) {
    LOAD(read);
    if (passthrough(fd)) return real_read(fd, buf, n);
    for (;;) {
        ssize_t r = real_read(fd, buf, n);
        if (!(r < 0 && (errno == EAGAIN || errno == EWOULDBLOCK))) return r;
        if (wait_failed(wait_io(fd, EPOLLIN, fdt[fd].rcv_ms))) return -1;
    }
}
ssize_t write(int fd, const void *buf, size_t n) {
    LOAD(write);
    if (passthrough(fd)) return real_write(fd, buf, n);
    for (;;) {
        ssize_t r = real_write(fd, buf, n);
        if (!(r < 0 && (errno == EAGAIN || errno == EWOULDBLOCK))) return r;
        if (wait_failed(wait_io(fd, EPOLLOUT, fdt[fd].snd_ms))) return -1;
    }
}
ssize_t recv(int fd, void *buf, size_t n, int fl) {
    LOAD(recv);
    if (passthrough(fd) || (fl & MSG_DONTWAIT)) return real_recv(fd, buf, n, fl);
    for (;;) {
        ssize_t r = real_recv(fd, buf, n, fl);
        if (!(r < 0 && (errno == EAGAIN || errno == EWOULDBLOCK))) return r;
        if (wait_failed(wait_io(fd, EPOLLIN, fdt[fd].rcv_ms))) return -1;
    }
}
ssize_t send(int fd, const void *buf, size_t n, int fl) {
    LOAD(send);
    if (passthrough(fd) || (fl & MSG_DONTWAIT)) return real_send(fd, buf, n, fl);
    for (;;) {
        ssize_t r = real_send(fd, buf, n, fl);
        if (!(r < 0 && (errno == EAGAIN || errno == EWOULDBLOCK))) return r;
        if (wait_failed(wait_io(fd, EPOLLOUT, fdt[fd].snd_ms))) return -1;
    }
}

int close(int fd) {
    LOAD(close);
    if (fd >= 0 && fd < MAXFD) fdt[fd] = (struct fdinfo){0};
    return real_close(fd);
}

/* ================= 状态维护：内核是非阻塞，用户看到的仍是阻塞 ================= */
int fcntl(int fd, int cmd, ...) {
    va_list ap; va_start(ap, cmd); long arg = va_arg(ap, long); va_end(ap);  /* x86-64 上对 int/指针都成立 */
    LOAD(fcntl);
    if (managed(fd)) {
        if (cmd == F_GETFL) {
            int f = real_fcntl(fd, F_GETFL);
            if (f >= 0 && !fdt[fd].user_nonblock) f &= ~O_NONBLOCK;   /* 隐藏我们加的那一位 */
            return f;
        }
        if (cmd == F_SETFL) {
            fdt[fd].user_nonblock = !!(arg & O_NONBLOCK);              /* 记录用户意图 */
            return real_fcntl(fd, F_SETFL, arg | O_NONBLOCK);          /* 内核层永远保持非阻塞 */
        }
    }
    return real_fcntl(fd, cmd, arg);
}

int setsockopt(int fd, int lvl, int opt, const void *v, socklen_t l) {
    LOAD(setsockopt);
    if (managed(fd) && lvl == SOL_SOCKET && (opt == SO_RCVTIMEO || opt == SO_SNDTIMEO)) {
        const struct timeval *tv = v;                                  /* 自己实现超时语义，不交给内核 */
        int ms = (int)(tv->tv_sec * 1000 + tv->tv_usec / 1000);
        if (opt == SO_RCVTIMEO) fdt[fd].rcv_ms = ms; else fdt[fd].snd_ms = ms;
        return 0;
    }
    return real_setsockopt(fd, lvl, opt, v, l);
}

/* ================= 时间类 ================= */
unsigned sleep(unsigned s)   { LOAD(sleep);  if (!co_self()) return real_sleep(s);  co_sleep_ms((int)s * 1000); return 0; }
int usleep(useconds_t us)    { LOAD(usleep); if (!co_self()) return real_usleep(us); co_sleep_ms((int)(us / 1000)); return 0; }
```

### 5.3 `demo12.c`

```c
#define _GNU_SOURCE
#include "sched.h"
#include "offload.h"
#include <stdio.h>
#include <string.h>
#include <errno.h>
#include <fcntl.h>
#include <unistd.h>
#include <netdb.h>
#include <arpa/inet.h>
#include <sys/socket.h>
#include <sys/time.h>

static int64_t t0;
#define LOG(fmt, ...) printf("[%4ld ms] " fmt "\n", (long)(now_ms() - t0), ##__VA_ARGS__)
#define NCLIENTS 3
static volatile int g_port;

/* ===== 业务代码：全是"阻塞式"写法，没有任何 co_ 调用 ===== */
static int conn_handler(void *arg) {
    int fd = (int)(long)arg; char buf[128]; ssize_t n;
    while ((n = read(fd, buf, sizeof buf)) > 0) write(fd, buf, n);   /* echo */
    close(fd);
    return 0;
}
static int server(void *arg) {
    (void)arg;
    int ls = socket(AF_INET, SOCK_STREAM, 0), one = 1;
    setsockopt(ls, SOL_SOCKET, SO_REUSEADDR, &one, sizeof one);
    struct sockaddr_in a = { .sin_family = AF_INET, .sin_addr.s_addr = htonl(INADDR_LOOPBACK) };
    bind(ls, (void *)&a, sizeof a);
    socklen_t l = sizeof a; getsockname(ls, (void *)&a, &l);
    listen(ls, 16);
    g_port = ntohs(a.sin_port);
    for (int i = 0; i < NCLIENTS; i++) {
        int c = accept(ls, NULL, NULL);                               /* 看起来阻塞，实际让出 */
        LOG("server: accepted fd %d", c);
        co_detach(co_spawn(conn_handler, (void *)(long)c));
    }
    close(ls);
    return 0;
}
static int client(void *arg) {
    long id = (long)arg;
    while (!g_port) co_yield();
    int fd = socket(AF_INET, SOCK_STREAM, 0);
    struct sockaddr_in a = { .sin_family = AF_INET, .sin_port = htons(g_port), .sin_addr.s_addr = htonl(INADDR_LOOPBACK) };
    if (connect(fd, (void *)&a, sizeof a) < 0) { perror("connect"); return 1; }
    sleep(1 * 0);                                                     /* hook 过的 sleep(0) 只是让出一次 */
    char msg[32], buf[32] = {0};
    int len = snprintf(msg, sizeof msg, "hello from %ld", id);
    write(fd, msg, len);
    ssize_t n = read(fd, buf, sizeof buf - 1);
    LOG("client %ld got \"%.*s\"", id, (int)n, buf);
    close(fd);
    return 0;
}

/* ===== B. 用户视角的语义 ===== */
static int semantics(void *arg) {
    (void)arg;
    int p[2]; pipe(p);
    int fl = fcntl(p[0], F_GETFL);
    LOG("F_GETFL on managed pipe: O_NONBLOCK visible to user? %s", (fl & O_NONBLOCK) ? "yes" : "no (looks blocking)");

    int u = socket(AF_INET, SOCK_DGRAM, 0);                           /* 一个永远收不到数据的 UDP socket */
    struct sockaddr_in a = { .sin_family = AF_INET, .sin_addr.s_addr = htonl(INADDR_LOOPBACK) };
    bind(u, (void *)&a, sizeof a);
    struct timeval tv = { 0, 50 * 1000 };
    setsockopt(u, SOL_SOCKET, SO_RCVTIMEO, &tv, sizeof tv);           /* hook 自己记录，不交给内核 */
    char c; int64_t s = now_ms();
    ssize_t r = recv(u, &c, 1, 0);
    LOG("recv with SO_RCVTIMEO=50ms -> %zd errno=%s after ~%ld ms", r, strerror(errno), (long)(now_ms() - s));

    fcntl(u, F_SETFL, fcntl(u, F_GETFL) | O_NONBLOCK);                /* 用户主动要非阻塞 */
    s = now_ms();
    r = recv(u, &c, 1, 0);
    LOG("after user sets O_NONBLOCK: recv -> %zd errno=%s immediately (%ld ms)", r, strerror(errno), (long)(now_ms() - s));
    close(u); close(p[0]); close(p[1]);
    return 0;
}

/* ===== C. 无法 hook 的阻塞：线程池卸载 ===== */
static void slow_file_job(void *arg) {
    int *out = arg;
    usleep(150 * 1000);                           /* 模拟慢磁盘；在 worker 线程里是真 usleep */
    int fd = open("/etc/hostname", O_RDONLY);
    char b[64]; ssize_t n = read(fd, b, sizeof b); close(fd);
    *out = (int)n;
}
struct dns { int rc; char ip[64]; };
static void dns_job(void *arg) {
    struct dns *d = arg;
    struct addrinfo h = { .ai_family = AF_INET, .ai_socktype = SOCK_STREAM }, *res;
    d->rc = getaddrinfo("localhost", NULL, &h, &res);
    if (d->rc == 0) { inet_ntop(AF_INET, &((struct sockaddr_in *)res->ai_addr)->sin_addr, d->ip, sizeof d->ip); freeaddrinfo(res); }
}
static int ticker(void *arg) { (void)arg; for (int i = 0; i < 4; i++) { co_sleep_ms(50); LOG("ticker %d (调度线程没被阻塞)", i); } return 0; }
static int offload_demo(void *arg) {
    (void)arg;
    int fd = open("/etc/hostname", O_RDONLY);
    int w = co_wait_fd(fd, EPOLLIN, 10);
    LOG("co_wait_fd on regular file -> %d errno=%s  (普通文件不支持 epoll)", w, strerror(errno));
    close(fd);

    co_t *t = co_spawn(ticker, NULL);
    int n = -1; struct dns d = {0};
    offload(slow_file_job, &n);
    LOG("slow file job done, read %d bytes", n);
    offload(dns_job, &d);
    LOG("getaddrinfo(localhost) -> rc=%d ip=%s", d.rc, d.rc == 0 ? d.ip : "-");
    co_join(t, NULL);
    return 0;
}

static int main_co(void *arg) {
    (void)arg;
    LOG("== A. 协程化 echo：服务端 + %d 个客户端，业务代码是阻塞式写法 ==", NCLIENTS);
    co_t *s = co_spawn(server, NULL), *c[NCLIENTS];
    for (long i = 0; i < NCLIENTS; i++) c[i] = co_spawn(client, (void *)i);
    for (int i = 0; i < NCLIENTS; i++) co_join(c[i], NULL);
    co_join(s, NULL);
    LOG("== B. 用户视角的语义 ==");
    co_join(co_spawn(semantics, NULL), NULL);
    LOG("== C. 无法 hook 的阻塞 → 线程池卸载 ==");
    co_join(co_spawn(offload_demo, NULL), NULL);
    return 0;
}
int main(void) { t0 = now_ms(); co_spawn(main_co, NULL); sched_run(); return 0; }
```

编译：

```bash
gcc -Wall -Wextra -O2 -pthread -o demo12 demo12.c hook.c offload.c sched.c && ./demo12
```

### 5.4 实际输出

```
[   0 ms] == A. 协程化 echo：服务端 + 3 个客户端，业务代码是阻塞式写法 ==
[   0 ms] server: accepted fd 8
[   0 ms] server: accepted fd 9
[   0 ms] server: accepted fd 10
[   0 ms] client 0 got "hello from 0"
[   0 ms] client 1 got "hello from 1"
[   0 ms] client 2 got "hello from 2"
[   0 ms] == B. 用户视角的语义 ==
[   0 ms] F_GETFL on managed pipe: O_NONBLOCK visible to user? no (looks blocking)
[  51 ms] recv with SO_RCVTIMEO=50ms -> -1 errno=Resource temporarily unavailable after ~51 ms
[  51 ms] after user sets O_NONBLOCK: recv -> -1 errno=Resource temporarily unavailable immediately (0 ms)
[  51 ms] == C. 无法 hook 的阻塞 → 线程池卸载 ==
[  51 ms] co_wait_fd on regular file -> -2 errno=Operation not permitted  (普通文件不支持 epoll)
[ 103 ms] ticker 0 (调度线程没被阻塞)
[ 154 ms] ticker 1 (调度线程没被阻塞)
[ 202 ms] slow file job done, read 3 bytes
[ 202 ms] getaddrinfo(localhost) -> rc=0 ip=127.0.0.1
[ 205 ms] ticker 2 (调度线程没被阻塞)
[ 256 ms] ticker 3 (调度线程没被阻塞)
```

### 5.5 读输出

**A. 协程化 echo**：服务端和 3 个客户端全部跑在**同一个线程**里。注意业务代码（`server`、`client`、`conn_handler`）里**一个 `co_` 调用都没有（除了 `co_spawn/co_detach/co_join` 这样的"创建/等待协程"）**：`accept`、`connect`、`read`、`write` 都是普通阻塞式写法。服务端 `accept` 时没有连接就让出，客户端 `connect` 完成才被唤醒，一切都由 hook 完成。

**B. 用户视角的语义**（第 6 节详解）：
- 被接管的 pipe 上 `F_GETFL` **看不到** `O_NONBLOCK`——用户以为它是阻塞的；
- 设了 `SO_RCVTIMEO=50ms` 的 UDP socket 上 `recv` 在约 51ms 后返回 -1/`EAGAIN`——这是真阻塞 socket 超时的标准表现，但实际是 hook 自己实现的；
- 用户主动设 `O_NONBLOCK` 后，`recv` **立刻**返回 `EAGAIN`——用户要的非阻塞语义也得到了尊重。

**C. 卸载**（第 7 节详解）：普通文件不能 `epoll`（`EPERM`），慢磁盘任务和 DNS 被丢给线程池，`ticker` 协程在此期间照常每 50ms 打印——**调度线程没有被阻塞**。（`slow file job` 需要约 150ms，输出在 ticker 1 和 ticker 2 之间，符合预期。）

---

## 6. `fcntl` / `setsockopt` 的状态维护

### 6.1 问题：内核视角与用户视角不一致

我们在内核层把 fd **强制设成非阻塞**，但业务代码以为它是**阻塞**的。如果不加处理，会出现各种矛盾：

| 业务代码做的事 | 如果不 hook 会怎样 |
|---|---|
| `fcntl(fd, F_GETFL)` 检查是否阻塞 | 看到 `O_NONBLOCK` 置位，以为有人改过，逻辑错乱 |
| `fcntl(fd, F_SETFL, flags & ~O_NONBLOCK)` 想设回阻塞 | **把我们的非阻塞给清掉了**，之后真的阻塞整个线程 |
| `fcntl(fd, F_SETFL, flags | O_NONBLOCK)` 想要非阻塞 | 没区别，但我们不知道用户想要"真·非阻塞语义（EAGAIN 直接返回）" |
| `setsockopt(SO_RCVTIMEO)` 设读超时 | 内核层是非阻塞的，**超时选项不再起作用**，`read` 永远立刻返回 EAGAIN → 被我们的重试循环无限等 |

### 6.2 解法：fd 表记录"用户意图"

```c
struct fdinfo {
    unsigned managed : 1;        /* 被我们接管了吗 */
    unsigned user_nonblock : 1;  /* 用户想要非阻塞吗（用户视角） */
    int rcv_ms, snd_ms;          /* 用户设的读/写超时（用户视角） */
};
```

规则：

1. **接管时**：内核层 `O_NONBLOCK` 置位；表里 `user_nonblock = 0`；
2. **`fcntl(F_GETFL)`**：取内核真实标志，**如果用户没要非阻塞，就把 `O_NONBLOCK` 位清掉再返回**（隐藏我们加的）；
3. **`fcntl(F_SETFL, flags)`**：记录 `user_nonblock = !!(flags & O_NONBLOCK)`；传给内核的 flags **永远带上 `O_NONBLOCK`**（内核层始终非阻塞）；
4. **读写函数**：如果 `user_nonblock` 为真，**不进入等待循环**，直接返回内核的结果（含 `EAGAIN`）——忠实地给用户"非阻塞"语义；
5. **`setsockopt(SO_RCVTIMEO/SO_SNDTIMEO)`**：**不传给内核**，记录到表里；等待时把它当作 `co_wait_fd` 的超时；超时后返回 `-1/EAGAIN`（与真实内核行为一致）。

`demo12.c` 的 B 部分就是对这些规则的验证。

### 6.3 `fcntl` 是变参函数

```c
int fcntl(int fd, int cmd, ...);
```

hook 时必须同样声明为变参，并用 `va_arg` 取第三个参数。我的写法是统一按 `long` 取：

```c
va_list ap; va_start(ap, cmd); long arg = va_arg(ap, long); va_end(ap);
```

**这在 x86-64 System V 上对 `int` 和指针参数都能工作，但并非严格符合标准**（取的类型与调用者传入类型不一致属于未定义行为）。其他平台上要按 `cmd` 区分类型取参（`F_SETFL` 取 `int`，`F_SETLK` 取指针等）。这是我实现中的一个妥协，请知悉。

### 6.4 其他需要维护状态的函数（未实现，列出以供参考）

- `getsockopt(SO_RCVTIMEO)`：应返回我们记录的值；
- `dup/dup2/dup3`：新 fd 要**复制**（或共享）原 fd 的表项；
- `ioctl(FIONBIO)`：和 `F_SETFL` 同理；
- `fork`：子进程继承 fd，但调度器状态不应被继承（epoll 实例在子进程里共享内核对象，行为微妙，建议 `fork` 后 `exec`）。

---

## 7. 无法被 hook 的阻塞与线程池卸载

### 7.1 哪些阻塞 hook 不了

| 类型 | 原因 |
|---|---|
| **普通文件 I/O**（`read/write` 到磁盘文件） | 磁盘文件**不支持 epoll**（我实测 `epoll_ctl(ADD)` 返回 `EPERM`，见上面输出）；对内核来说普通文件"永远就绪"，`read` 会同步等磁盘，没有 `EAGAIN` 可言 |
| **DNS 解析**（`getaddrinfo`、`gethostbyname`） | 它们是 libc 里的复杂函数，内部会读配置文件、与 DNS 服务器通信、可能加载 NSS 插件。**其内部发起的网络调用未必经过我们的 hook**（见 2.3 的观察） |
| **第三方库内部的阻塞**（调用了 `pthread_cond_wait`、自己用 `poll`、闭源 SDK） | hook 覆盖不到或语义不对 |
| **CPU 密集的长计算** | 不是阻塞，是占用；本质属于抢占问题（第 11 章 9 节） |
| **长时间的非系统调用等待**（自旋、忙等） | 同上 |

### 7.2 解法：线程池卸载（offload）

思路：**把阻塞的活交给另一个线程干，当前协程挂起等结果；调度线程继续跑别的协程。**

```
 协程 X                线程池 worker                 调度线程的事件循环
   │ offload(fn, arg)       │                               │
   │ ──入队─────────────►   │                               │
   │ co_park() 挂起         │ fn(arg)  ← 随便阻塞             │ 继续跑其他协程
   │                        │ 完成：放进完成链表               │
   │                        │ write(eventfd) ──────────────► epoll_wait 被唤醒
   │                        │                               │ reaper 协程：取完成链表，co_wake(X)
   │ ◄──────────────────────────────────────────────────────┘
   │ 继续往下执行，结果已就绪
```

这套机制同时演示了第 11 章 10.5 讲的**跨线程唤醒**：worker 线程不能碰调度器的就绪队列，只能（1）把完成的任务放进**加锁的完成链表**，（2）往 **eventfd** 写一下把事件循环叫醒。

### 7.3 `offload.c`

```c
#ifndef OFFLOAD_H
#define OFFLOAD_H
/* 在协程里调用：把 fn(arg) 丢给线程池执行，当前协程挂起，不阻塞调度线程 */
void offload(void (*fn)(void *), void *arg);
#endif
```

```c
#define _GNU_SOURCE
#include "offload.h"
#include "sched.h"
#include <pthread.h>
#include <stdint.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/eventfd.h>

typedef struct job { void (*fn)(void *); void *arg; co_t *waiter; int done; struct job *next; } job_t;

static pthread_mutex_t mu = PTHREAD_MUTEX_INITIALIZER;
static pthread_cond_t  cv = PTHREAD_COND_INITIALIZER;
static job_t *q_head, *q_tail;        /* 待执行 */
static job_t *done_list;              /* 已完成，等调度线程取走 */
static int efd = -1;
#define NWORKERS 4

static void *worker(void *unused) {
    (void)unused;
    for (;;) {
        pthread_mutex_lock(&mu);
        while (!q_head) pthread_cond_wait(&cv, &mu);
        job_t *j = q_head; q_head = j->next; if (!q_head) q_tail = NULL;
        pthread_mutex_unlock(&mu);

        j->fn(j->arg);                                 /* 这里可以随便阻塞 */

        pthread_mutex_lock(&mu);
        j->next = done_list; done_list = j;
        pthread_mutex_unlock(&mu);
        uint64_t one = 1; (void)!write(efd, &one, sizeof one);   /* 跨线程唤醒：写 eventfd */
    }
    return NULL;
}

static int reaper(void *unused) {                      /* 调度线程里的"收件员"协程 */
    (void)unused;
    for (;;) {
        if (co_wait_fd(efd, EPOLLIN, -1) <= 0) continue;
        uint64_t cnt; (void)!read(efd, &cnt, sizeof cnt);
        pthread_mutex_lock(&mu);
        job_t *l = done_list; done_list = NULL;
        pthread_mutex_unlock(&mu);
        while (l) { job_t *n = l->next; l->done = 1; co_wake(l->waiter); l = n; }
    }
    return 0;
}

static void init_once(void) {
    if (efd >= 0) return;
    efd = eventfd(0, EFD_NONBLOCK | EFD_CLOEXEC);
    for (int i = 0; i < NWORKERS; i++) { pthread_t t; pthread_create(&t, NULL, worker, NULL); pthread_detach(t); }
    co_set_daemon(co_spawn(reaper, NULL));             /* daemon：不阻止 sched_run 退出 */
}

void offload(void (*fn)(void *), void *arg) {
    init_once();
    job_t job = { .fn = fn, .arg = arg, .waiter = co_self() };   /* job 放在协程栈上：协程必须等到完成 */
    pthread_mutex_lock(&mu);
    if (q_tail) q_tail->next = &job; else q_head = &job;
    q_tail = &job;
    pthread_cond_signal(&cv);
    pthread_mutex_unlock(&mu);
    while (!job.done) co_park();                       /* 不响应取消：否则 worker 会写已释放的栈 */
}
```

### 7.4 设计要点

1. **reaper 是 daemon 协程**：它永远在等 eventfd，如果算入"存活协程数"，`sched_run` 永远退不出。所以 `co_set_daemon`。
2. **`job` 放在协程栈上**：因为协程在 `offload` 返回前一直挂着，栈一直有效，省一次 `malloc`。**代价**：`offload` 期间**不能响应取消**（所以循环 `while (!job.done) co_park();` 忽略取消唤醒）；否则协程提前退出、栈被回收，worker 稍后写 `job.done`/读 `job.arg` 就是**写已回收的栈**。若要支持可取消的卸载，job 必须堆分配并用引用计数。
3. **唤醒时机无竞态**：协程 `offload` 里"入队 → `co_park`"之间**没有切换点**，而 `reaper` 只在调度线程运行，所以 `job.done` 只会在协程已 park 之后被设置。（如果 `co_wake` 发生在 `co_park` 之前，就会丢唤醒——典型的 lost wakeup。）
4. **worker 里 `co_self()` 是 NULL**：所以 worker 线程里调用的 `usleep`/`read` 会被 hook 函数**放行**到真实版本——这就是 2.6 节"hook 要先判断是否在协程里"的作用。
5. **线程池大小**：卸载任务是阻塞的，池大小限制了**同时阻塞的任务数**。池太小，卸载任务排队；太大，线程开销。要按任务的阻塞特性调整，这个常量（`NWORKERS = 4`）只是演示。
6. **worker 线程里的代码必须线程安全**：`fn` 在另一个线程运行，不能碰调度器、不能调用任何协程原语。

### 7.5 替代方案（只提及，未实现）

- **`io_uring`**：Linux 的新异步 I/O 接口，**支持普通文件的真异步读写**，可以不用线程池。（接口较新、内核版本要求、安全限制等情况我没有核实，使用前请查当前文档。）
- **POSIX AIO（`aio_read`）**：glibc 的实现我印象里是用线程模拟的，并不比自己的线程池更好（请核实）。
- **专用的异步 DNS 库**（如 c-ares）：把 DNS 变成事件驱动，可以和协程调度器直接集成。

---

## 8. 坑与局限

### 8.1 本实现的已知局限

| 局限 | 说明 |
|---|---|
| **一个 fd 同时只能一个协程等** | 继承自第 11 章：`epoll_ctl(ADD)` 对同 fd 重复返回 `EEXIST`，`co_wait_fd` 返回 -2。同一个 socket 一读一写两个协程会失败。需要按 fd 维护读/写两个等待槽 |
| **fd 表非线程安全** | 假设只有一个调度线程。多线程调度要给表加锁，或每线程一张表 |
| **fd 上限** | 表大小固定 65536 |
| **`fcntl` 的变参处理** | 见 6.3 |
| **只 hook 了部分函数** | 没有 `readv/writev/sendto/recvfrom/accept4/dup/poll/select` 等 |
| **`EINTR`** | 没有处理被信号打断的情况；严谨的实现要在循环里处理 `EINTR` 并按剩余时间重试 |
| **`SO_RCVTIMEO` 语义是"每次等待"** | 真实内核的 `SO_RCVTIMEO` 对每次阻塞读生效，我们也是每次 `read` 调用里每次等待使用同一个值；对"多次小数据到达"的累计语义没做细究 |
| **仅 x86-64 Linux/glibc** | 汇编切换、变参取值、符号行为都做了这个假设 |

### 8.2 值得警惕的通用陷阱

1. **同一 fd 在别的协程等待时被 `close`**：被等待的 fd 被关闭，epoll 会自动移除它，等待者**永远等不到事件**（直到超时或永远）。生产实现里 `close` 应该**先唤醒所有在该 fd 上等待的协程**（让它们的读写返回 `EBADF`），再真正关闭。我的实现没做这件事。
2. **fd 编号复用的竞态**：协程 A 对 fd 5 的 `read` 刚决定去等，协程 B 把 5 关了又打开成别的东西，A 醒来重试，读的是**另一个连接**的数据。fd 表里可以加一个"代数（generation）"来检测。
3. **hook 与 stdio**：`printf`/`fgets` 等走 libc 内部路径，hook 可能拦不到（2.3 的观察）；若对被接管的 socket 用 `fdopen` + stdio 读写，会遇到非阻塞的 `EAGAIN` 被 stdio 当错误的问题。
4. **hook 里不要用会再次触发 hook 的函数**：比如 hook 的 `read` 里调用 `printf` 做日志，而 `printf` 内部又走到（可能被 hook 的）`write`，可能递归。调试输出要小心。
5. **信号**：被接管的 fd 上，业务代码用 `alarm`/`SIGALRM` 做超时的老式写法会失效（我们在用户态等，不在内核里被信号打断）。
6. **库间不一致**：如果某个第三方库**自己**对 fd 调用了 `fcntl(F_SETFL, O_NONBLOCK)` 或 `ioctl(FIONBIO)`，而你没 hook `ioctl`，状态表就和内核不一致。
7. **安全**：`LD_PRELOAD` 对 setuid 程序默认受限；hook 库本身要避免引入新的攻击面。

### 8.3 与第 11 章的一个重要提醒（`errno`/TLS）

如果调度器升级成多线程 M:N，**协程在 `read` 返回后、读取 `errno` 前绝不能发生迁移**，否则 `errno` 读到别的线程的值。我们的 hook 里 `read` 之后立刻判断 `errno`，并且单线程调度也不会迁移，所以安全；但要改多线程，这条是第一个要审计的点。

---

## 9. 本章总结与思考题

### 总结

1. hook 的目的：**业务代码保持阻塞写法，在协程里自动变成非阻塞 + 让出**，且对第三方库同样有效。
2. 手段：符号覆盖 / `LD_PRELOAD` / `--wrap` / `dlsym(RTLD_NEXT)`，各有适用范围；**libc 内部路径不一定被拦截**（我在 `echo` 上观察到过）。
3. 核心流程：`非阻塞调用 → EAGAIN → 注册事件 → yield → 就绪后重试`；`connect` 要读 `SO_ERROR`；`accept` 出来的新 fd 要立刻接管。
4. 必须维护**用户视角的状态**：`F_GETFL`、`F_SETFL`、`SO_RCVTIMEO`——内核永远非阻塞，用户看到的仍是原来的语义。
5. hook 管不了的（普通文件、DNS、第三方库内部阻塞）用**线程池卸载**，并通过 **eventfd + 完成链表**把结果安全地送回调度线程。
6. 实现中最容易出错的是**生命周期与竞态**：fd 复用、关闭时的等待者、lost wakeup、卸载任务的取消。

### 思考题

1. 给 hook 增加 `readv/writev/sendto/recvfrom/accept4`，思考能否用宏统一生成"EAGAIN 重试循环"，避免复制粘贴。
2. 实现"**同一 fd 一读一写两个协程**"：修改 `sched.c` 的 `co_wait_fd`，按 fd 维护 `reader/writer` 两个槽，并合并 `EPOLLIN|EPOLLOUT` 掩码注册。
3. 实现 `close` 的正确语义：关闭前唤醒所有在该 fd 上等待的协程，让它们的 `read` 返回 `-1/EBADF`。
4. 实现 hook 版 `poll`（3.2 节的设计），并用它让一个"自己用 `poll` 做事件循环"的老旧第三方代码在协程里运行。
5. 把 `offload` 改成**可取消**：job 堆分配 + 引用计数；协程被取消时立即返回，worker 完成后自行释放 job。
6. 用 `--wrap` 把 hook 做成"无需 `dlsym`"的版本，对比和符号覆盖版的差别（尤其是静态库里的调用点）。
7. 把 `hook.c` 编译成共享库，用 `LD_PRELOAD` 注入到一个现成的、使用阻塞 socket 的小程序里。**注意**：现成程序没有创建协程，hook 里 `co_self()` 为 NULL，会全部放行——要让它有意义，你得想一想"怎样让现成程序的主函数运行在协程里"。
8. 用 `strace -f -c` 对比：协程版 echo（本章）与"每连接一个线程"版本，在 1000 个并发连接下的系统调用次数与线程数。

### 三章（11~12）的知识串联

```
第 11 章：调度器 = 就绪队列 + 事件循环(epoll+定时器) + join/取消/结构化并发
        │          └─ 显式 API：co_wait_fd / co_sleep_ms
        ▼
第 12 章：hook = 让普通的 read/write/connect/sleep 自动走上面的显式 API
        │          └─ 管不了的阻塞 → 线程池卸载 + eventfd 跨线程唤醒
        ▼
        业务代码保持同步写法，却拥有事件驱动的并发能力
```

下一步可以讨论：用这个调度器 + hook 做一个真正的**协程 HTTP 服务器/连接池客户端**，把第 11、12 章与第 6、7 章（Reactor、网络编程）合起来。
