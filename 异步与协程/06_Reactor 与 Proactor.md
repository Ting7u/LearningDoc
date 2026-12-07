# 第二篇　事件驱动 · 第 6 章　Reactor 与 Proactor

> **本章定位**：第 3 章讲了 `epoll` 这类 I/O 多路复用"原料"，第 4 章讲了 `io_uring`/AIO 这类真正的异步 I/O 原料。本章回答的是：**怎样把这些原料组装成一个可以长期运行的、工程化的事件驱动程序**。这套"组装方法"有名字：Reactor 与 Proactor。
>
> **阅读建议**：先通读第 1、2 节（事件循环骨架 + 一个完整可运行的 Reactor），之后各节是围绕这个骨架的"零部件"（定时器、信号、跨线程唤醒、缓冲区、连接管理），最后一节是源码阅读地图。
>
> **代码说明**：本章所有 C 示例我都在 Linux 环境下实际编译并运行过（带 `-Wall -Wextra`，大部分还开了 ASan/UBSan 或 TSan）。唯一例外是第 4 节的 `io_uring` 片段，因为当前环境没有 liburing，**未经编译验证**，文中已标注。第 10 节的"源码阅读"部分是我凭记忆整理的阅读路线，函数名/结构名可能随版本变化，**请以你手上那份源码为准**，我在不确定处都做了标注。

---

## 目录

1. 事件循环的完整结构
2. Reactor 模式本体（含完整 echo 服务器）
3. Reactor 的四种变体
4. Proactor 以及在 Linux 上的模拟方式
5. 定时器：最小堆、红黑树、时间轮、`timerfd`
6. 信号处理：self-pipe trick 与 `signalfd`
7. 线程间唤醒：`eventfd`
8. 应用层缓冲区设计：环形缓冲、`readv`/`writev`
9. 连接管理、超时、背压与流控
10. 源码阅读：Redis `ae`、nginx event、libevent、libev、libuv
11. 本章小结、自测题与练习
12. 附：示例代码清单

---

## 1. 事件循环的完整结构

### 1.1 先说"为什么需要一个循环"

事件驱动程序的本质只有一句话：

> **不主动去"等"某件事，而是把"想知道的事"登记给内核/框架，然后在一个地方统一等待"任何一件事发生"，发生了哪个就去处理哪个。**

这个"统一等待并分发"的地方，就是**事件循环（event loop）**。第 3 章的 `epoll_wait` 只是其中"等待"这一步；一个**完整**的事件循环要处理的东西比这多得多。

### 1.2 一轮迭代里到底做了什么

把各个成熟库（后面第 10 节会逐个看）的共性抽出来，一个完整事件循环的一轮迭代长这样：

```
while (!stop) {
    ① 更新"当前时间"缓存（一轮只取一次时钟，避免每个回调都 clock_gettime）
    ② 计算本轮最多能睡多久 timeout：
         - 没有任何定时器       → 永久阻塞（-1）
         - 有最近到期的定时器   → 睡到它到期为止
         - 有待执行的 pending/idle 任务 → 不睡（0）
         - 有人调用了 stop      → 不睡（0）
    ③ 阻塞等待 I/O 事件：epoll_wait(epfd, events, N, timeout)
    ④ 再次更新时间（因为刚才可能睡了很久）
    ⑤ 分发 I/O 事件：对每个就绪 fd，调用它登记的回调
    ⑥ 处理到期的定时器：把所有 expire <= now 的定时器取出并回调
    ⑦ 执行 pending 队列：跨线程投递来的任务、延后执行的任务（"下一轮再做"）
    ⑧ （可选）处理待关闭的句柄，释放资源
}
```

各步骤的设计要点：

| 步骤 | 要点 |
|---|---|
| ① ④ 时间缓存 | 一轮内所有回调看到同一个"现在"，既省系统调用，也让"同一轮到期的定时器"语义一致。libuv 的 `uv_now()`、libev 的 `ev_now()` 就是这个缓存值。**必须用单调时钟 `CLOCK_MONOTONIC`**，否则系统改时间会让定时器乱套。 |
| ② 计算 timeout | 这是"定时器"和"I/O 等待"的接合点：**定时器本身不会唤醒你，是 `epoll_wait` 的超时参数让你醒来**（或者用 `timerfd` 把定时器变成 fd，见第 5 节）。 |
| ③ 阻塞等待 | 整个线程**唯一**允许阻塞的位置。其他任何地方阻塞，都等于卡死整个循环。 |
| ⑤ 分发 | 回调必须**短小、不阻塞**。一个回调跑 100ms，所有其他连接的延迟就都多 100ms。 |
| ⑥ 定时器 | 回调里允许再添加/取消定时器，所以实现必须是"每次循环重新读最小值"（见 5.2 的代码）。 |
| ⑦ pending 队列 | 解决"我想做点事，但不想在当前调用栈里做"：比如在回调里关闭一个连接，却不想立刻 `free` 当前正在执行的对象；或者别的线程想让这个线程做点事（第 7 节）。 |

### 1.3 几个容易被忽略的结构问题

**（1）公平性与饥饿**
`epoll_wait` 返回的一批事件里，如果某个 fd 一直有数据（比如一个高速上传的连接），而你在回调里写成 `while (read(...) > 0)` 一直读到空，其他连接就被饿死。常见做法：
- 每次事件只读有限次数（水平触发时读一次即可，下次循环 `epoll` 还会再报）；
- 或者边缘触发时设"单次最大读取字节数"，超了就把这个 fd 记入 pending 队列，下一轮继续。

**（2）循环内重入与"悬空事件"**
同一批 `epoll_wait` 返回的事件，A 的回调里可能关闭了 B 连接并 `free` 了 B 的对象；随后循环轮到 B 的事件，如果你保存的是裸指针，就是 **use-after-free**。这个问题在第 7 章会作为"回调模型的核心难点"展开；这里先记住：**事件循环里对象的生命周期必须被显式管理**（引用计数、延迟销毁、或者 epoll 返回的是 fd 而不是指针并重新查表）。

**（3）停止与退出**
`stop` 标志通常由信号（第 6 节）或其他线程（第 7 节）设置，循环要能被"唤醒"并检查它。

**（4）长任务怎么办**
CPU 密集或阻塞型任务（磁盘 I/O、`getaddrinfo`、数据库同步驱动）不能放在循环线程里。解决办法是**线程池 + 完成后通知循环**——也就是第 7 节的 `eventfd` 机制。libuv 的文件操作和 DNS 就是这么做的。

**（5）事件循环 ≠ epoll**
`epoll` 只是第 ③ 步的一个"后端"（backend）。成熟库都把后端抽象出来：Linux 用 `epoll`，BSD/macOS 用 `kqueue`，Solaris 用 event ports，Windows 用 IOCP，最差退化到 `poll`/`select`。这也是为什么这些库的源码里都有一张"后端函数表"（第 10 节）。

### 1.4 最小事件循环骨架（伪代码 → 可运行）

```c
typedef struct handler handler_t;
struct handler {
    int fd;
    void (*on_event)(handler_t *self, uint32_t events);   // 就绪时被调用
};

for (;;) {
    int timeout = next_timer_timeout_ms();          // ②
    if (has_pending_tasks()) timeout = 0;
    int n = epoll_wait(epfd, evs, MAX_EVENTS, timeout);   // ③
    update_time();                                   // ④
    for (int i = 0; i < n; i++) {                    // ⑤
        handler_t *h = evs[i].data.ptr;
        h->on_event(h, evs[i].events);
    }
    run_expired_timers();                            // ⑥
    run_pending_tasks();                             // ⑦
}
```

下一节把这个骨架填成一个真正能跑的服务器。

---

## 2. Reactor 模式本体

### 2.1 Reactor 的四个角色

Reactor（反应器）出自 Douglas Schmidt 的模式论文，核心是"**同步事件分离器 + 事件处理器分发**"。落到 Linux 上：

| 角色 | 含义 | 在代码里对应 |
|---|---|---|
| **Handle（句柄）** | 操作系统资源，事件源 | socket fd、timerfd、eventfd… |
| **Synchronous Event Demultiplexer（同步事件分离器）** | 阻塞等待一批句柄上的事件 | `epoll_wait` / `select` / `poll` |
| **Event Handler（事件处理器）** | 定义"事件来了该做什么"的接口 | 本节代码里的 `handler_t.on_event` |
| **Reactor（反应器）** | 管理 handler 注册、运行循环、分发事件 | `main` 里的循环 + `epoll_ctl` 封装 |

**Reactor 的关键特征**：框架通知你的是 "**fd 现在可读/可写了**"（就绪通知）；**真正的 `read`/`write` 仍由你的回调自己调用**。这是它和 Proactor（"操作已经完成了"，第 4 节）最根本的区别。

### 2.2 一个完整的单 Reactor 单线程 echo 服务器

下面这个例子不是玩具：它处理了部分写（`EAGAIN`）、按需关注可写事件、高水位背压、`EMFILE` 的 idle-fd 技巧、`SIGPIPE`、非阻塞 `accept` 循环。我用 Python 客户端测试过：小消息回显、8MB 数据在慢速读取方下完整回显且内容一致（会触发背压路径）。

```c
// ---- echo_reactor.c ----
// echo_reactor.c —— 单 Reactor 单线程 echo 服务器（水平触发 LT）
// 编译：gcc -O2 -Wall -Wextra -o echo_reactor echo_reactor.c
#define _GNU_SOURCE
#include <arpa/inet.h>
#include <errno.h>
#include <fcntl.h>
#include <netinet/in.h>
#include <signal.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/epoll.h>
#include <sys/socket.h>
#include <unistd.h>

#define MAX_EVENTS 128
#define BUF_SIZE   4096
#define HIGH_WATER (64 * 1024)   // 待发送数据超过它就暂停读（背压）

/* ---------- Reactor 的核心抽象：Handler = fd + 回调 ---------- */
typedef struct handler handler_t;
struct handler {
    int fd;
    void (*on_event)(handler_t *self, uint32_t events);
};

typedef struct {
    handler_t h;            // 必须是第一个成员，便于强转
    char  *out;             // 应用层发送缓冲区（线性）
    size_t len, off, cap;   // [off, len) 是待发送数据
    uint32_t ev;            // 当前在 epoll 中注册的事件
} conn_t;

static int epfd;
static int idle_fd = -1;    // 预留一个 fd，用于应对 EMFILE

static void ep_ctl(int op, int fd, uint32_t ev, void *ptr) {
    struct epoll_event e = { .events = ev, .data.ptr = ptr };
    if (epoll_ctl(epfd, op, fd, &e) < 0) perror("epoll_ctl");
}

static void conn_close(conn_t *c) {
    epoll_ctl(epfd, EPOLL_CTL_DEL, c->h.fd, NULL);
    close(c->h.fd);
    free(c->out);
    free(c);
}

static int conn_append(conn_t *c, const char *p, size_t n) {
    if (c->off == c->len) c->off = c->len = 0;          // 空了就回到起点
    if (c->len + n > c->cap) {
        size_t nc = c->cap ? c->cap : 1024;
        while (nc < c->len + n) nc *= 2;
        char *t = realloc(c->out, nc);
        if (!t) return -1;
        c->out = t; c->cap = nc;
    }
    memcpy(c->out + c->len, p, n);
    c->len += n;
    return 0;
}

// 返回 0=全部发完, 1=内核缓冲区满(EAGAIN), -1=出错
static int conn_flush(conn_t *c) {
    while (c->off < c->len) {
        ssize_t n = send(c->h.fd, c->out + c->off, c->len - c->off, MSG_NOSIGNAL);
        if (n > 0) { c->off += (size_t)n; continue; }
        if (n < 0 && errno == EINTR) continue;
        if (n < 0 && (errno == EAGAIN || errno == EWOULDBLOCK)) return 1;
        return -1;
    }
    c->off = c->len = 0;
    return 0;
}

static void on_conn(handler_t *h, uint32_t ev) {
    conn_t *c = (conn_t *)h;
    if (ev & (EPOLLERR | EPOLLHUP)) { conn_close(c); return; }

    if (ev & EPOLLIN) {
        char buf[BUF_SIZE];
        ssize_t n = read(c->h.fd, buf, sizeof buf);   // LT 模式：每次事件读一次即可，保证公平
        if (n == 0) { conn_close(c); return; }        // 对端关闭
        if (n < 0) {
            if (errno != EAGAIN && errno != EWOULDBLOCK && errno != EINTR) { conn_close(c); return; }
        } else if (c->len == c->off) {                // 没有积压：先尝试直接写
            ssize_t w = send(c->h.fd, buf, (size_t)n, MSG_NOSIGNAL);
            if (w < 0) {
                if (errno == EAGAIN || errno == EWOULDBLOCK || errno == EINTR) w = 0;
                else { conn_close(c); return; }
            }
            if (w < n && conn_append(c, buf + w, (size_t)(n - w)) < 0) { conn_close(c); return; }
        } else if (conn_append(c, buf, (size_t)n) < 0) { conn_close(c); return; }
    }
    if (ev & EPOLLOUT) {
        if (conn_flush(c) < 0) { conn_close(c); return; }
    }

    // 根据缓冲区状态调整关注的事件：这就是“背压”与“按需关注可写”
    size_t pending = c->len - c->off;
    uint32_t want = 0;
    if (pending < HIGH_WATER) want |= EPOLLIN;    // 积压太多就不再读，让对端的 TCP 窗口收缩
    if (pending > 0)          want |= EPOLLOUT;   // 有数据没发完才关注可写，否则 LT 会疯狂触发
    if (want != c->ev) { ep_ctl(EPOLL_CTL_MOD, c->h.fd, want, c); c->ev = want; }
}

static void on_listen(handler_t *h, uint32_t ev) {
    (void)ev;
    for (;;) {
        int fd = accept4(h->fd, NULL, NULL, SOCK_NONBLOCK | SOCK_CLOEXEC);
        if (fd < 0) {
            if (errno == EAGAIN || errno == EWOULDBLOCK) break;
            if (errno == EINTR || errno == ECONNABORTED) continue;
            if (errno == EMFILE || errno == ENFILE) {   // idle fd 技巧：腾出一个 fd，accept 后立刻关闭，清空队列
                close(idle_fd);
                int t = accept(h->fd, NULL, NULL);
                if (t >= 0) close(t);
                idle_fd = open("/dev/null", O_RDONLY | O_CLOEXEC);
                continue;
            }
            perror("accept4"); break;
        }
        conn_t *c = calloc(1, sizeof *c);
        if (!c) { close(fd); continue; }
        c->h.fd = fd; c->h.on_event = on_conn; c->ev = EPOLLIN;
        ep_ctl(EPOLL_CTL_ADD, fd, EPOLLIN, c);
    }
}

int main(int argc, char **argv) {
    int port = argc > 1 ? atoi(argv[1]) : 9000;
    signal(SIGPIPE, SIG_IGN);
    idle_fd = open("/dev/null", O_RDONLY | O_CLOEXEC);

    int lfd = socket(AF_INET, SOCK_STREAM | SOCK_NONBLOCK | SOCK_CLOEXEC, 0);
    int one = 1;
    setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &one, sizeof one);
    struct sockaddr_in addr = { .sin_family = AF_INET, .sin_port = htons((uint16_t)port),
                                .sin_addr.s_addr = htonl(INADDR_ANY) };
    if (bind(lfd, (struct sockaddr *)&addr, sizeof addr) < 0 || listen(lfd, 511) < 0) { perror("bind/listen"); return 1; }

    epfd = epoll_create1(EPOLL_CLOEXEC);
    static handler_t lh;
    lh.fd = lfd; lh.on_event = on_listen;
    ep_ctl(EPOLL_CTL_ADD, lfd, EPOLLIN, &lh);
    fprintf(stderr, "echo server on :%d\n", port);

    struct epoll_event evs[MAX_EVENTS];
    for (;;) {                                           // ===== 事件循环 =====
        int n = epoll_wait(epfd, evs, MAX_EVENTS, -1);
        if (n < 0) { if (errno == EINTR) continue; perror("epoll_wait"); break; }
        for (int i = 0; i < n; i++) {
            handler_t *h = evs[i].data.ptr;
            h->on_event(h, evs[i].events);               // 分发
        }
    }
    return 0;
}
```

### 2.3 逐段拆解这个例子

**（1）`handler_t` 就是"事件处理器接口"**
`conn_t` 把 `handler_t` 放在第一个成员，所以 `(conn_t *)h` 的强转是合法的。这是 C 里实现"继承 + 虚函数"的惯用法（nginx 的 `ngx_event_t`、libuv 的 `uv_handle_t` 也是类似思路）。epoll 的 `data.ptr` 存的就是这个指针，循环里不需要任何 `switch(fd类型)`。

**（2）为什么要有应用层发送缓冲区（`out`）**
非阻塞 `send` 可能只发出一部分，甚至一个字节都发不出（`EAGAIN`，内核发送缓冲区满）。**剩下的数据必须由应用自己保管**，等到 `EPOLLOUT` 再继续发。如果你省掉它，要么丢数据，要么只能阻塞——都违背了事件驱动的初衷。

**（3）"按需关注可写"为什么重要**
在水平触发（LT）模式下，只要发送缓冲区有空位，`EPOLLOUT` 就一直就绪。如果永远关注 `EPOLLOUT`，`epoll_wait` 会立刻返回、循环空转、CPU 100%。所以：
- 有积压数据才加 `EPOLLOUT`；
- 积压清空后立刻去掉。
这也就是代码末尾那段"根据 `pending` 调整 `want`"的由来。

**（4）高水位背压**
如果对端发得快、读得慢，而我们不停读入并追加到 `out`，内存会无限增长。这里 `pending >= HIGH_WATER` 时**干脆停止关注 `EPOLLIN`**——不读了，内核接收缓冲区会满，TCP 窗口收缩，对端的 `send` 自然被减速。**这就是"用 TCP 本身的流控实现背压"**，第 9 节会系统讲。

**（5）accept 为什么是循环**
LT 模式下，一次 `accept` 也行（下次还会通知）；循环 `accept` 到 `EAGAIN` 是"边缘触发友好"的写法，也能减少系统调用次数。如果这里 `EMFILE`（进程 fd 用尽）直接 `break`，因为连接还留在队列里，LT 的监听 fd 会一直就绪 → 空转 100% CPU。idle-fd 技巧：事先留一个空闲 fd，出现 `EMFILE` 时关掉它，`accept` 一个连接再立刻关闭（优雅地"拒绝"），再重新占住一个 fd。

**（6）一个没在 echo 里暴露、但你会遇到的坑**
本例里只有连接自己会关闭自己，所以安全。但如果一个回调里可能关闭**别的**连接（代理、广播、踢人），则同一批 `epoll_wait` 结果里"被关闭连接的事件"仍会被分发 → 悬空指针。这个问题的解法在第 7 章。

### 2.4 水平触发 vs 边缘触发：在 Reactor 里怎么选

（第 3 章已讲机制，这里只讲对架构的影响）

| | LT（默认） | ET（`EPOLLET`） |
|---|---|---|
| 编程心智 | 简单："有数据就会一直通知" | 严格："必须读/写到 `EAGAIN`，否则丢通知" |
| 公平性 | 好：每次事件只读一次，其他连接不被饿死 | 需自己限额，否则一个大流量连接独占 |
| 系统调用 | 略多 | 略少 |
| 使用者 | Redis（`ae` 用 LT）、libevent 默认 | nginx（我印象中默认 `EPOLLET`）、Netty 的 native epoll 可选 |

**建议**：学习与大多数业务使用 LT；理解 ET 的"读到 EAGAIN"契约即可，不要为了"听说更快"盲目用 ET。

---

## 3. Reactor 的四种变体

所有变体都是回答同一个问题：**"I/O 就绪检测、I/O 读写、业务处理，分别在哪个线程里做？"**

### 3.1 单 Reactor 单线程

```
              ┌─────────────────────────────────────────┐
  clients ──▶ │  Reactor 线程： epoll_wait               │
              │    ├─ accept                             │
              │    ├─ read → 解码 → 业务处理 → 编码 → write│
              │    └─ timer / signal                     │
              └─────────────────────────────────────────┘
```

- **代表**：Redis（命令执行始终在主线程）、前面的 `echo_reactor.c`。
- **优点**：没有锁，没有线程间竞争，数据结构可以完全不加同步；行为可预测，调试简单。
- **缺点**：只用一个核；任何一个慢回调（大 key 删除、复杂计算）都会阻塞所有连接。
- **适用**：业务处理极快且 CPU 不是瓶颈（内存型 KV、网关转发）。

### 3.2 单 Reactor + 线程池

```
  Reactor 线程（I/O：accept/read/write）
        │ 解码出一条完整请求
        ▼
   ┌──────────┐        ┌────────────┐
   │ 任务队列  │ ─────▶ │ Worker 线程池 │ 执行业务（可能阻塞/耗 CPU）
   └──────────┘        └─────┬──────┘
        ▲                    │ 结果
        └──── eventfd 唤醒 ◀──┘   Reactor 线程负责把响应写回连接
```

- **解决**：业务处理耗时/阻塞（查数据库、复杂计算），不让它卡住 I/O 线程。
- **新引入的难题**（面试与实战都爱考）：
  1. **同一连接的请求顺序**：线程池乱序执行，响应顺序可能与请求顺序不一致。解法：按连接哈希到固定 worker，或给每个连接一个"串行队列"。
  2. **连接生命周期**：任务在线程池里排队时，连接可能已被关闭。需要引用计数（如 `shared_ptr`/手写 refcount）或"连接 ID + 回到 Reactor 线程后再查表"。
  3. **写回响应谁来做**：推荐 worker 把结果通过 `queue_in_loop`（第 7 节）交回 Reactor 线程再写——这样连接对象仍然只被一个线程访问。
  4. **队列无界 = 内存炸弹**：线程池忙不过来时必须有上限，拒绝或让 Reactor 停止读取（背压）。
- **相关实例**：我记得 Redis 6 引入的 `io-threads` 只把"读 socket / 写 socket"并行化，命令执行仍在主线程；它不是"业务线程池"，细节请以官方文档为准。

### 3.3 主从 Reactor（Multi-Reactor）

```
            ┌──────────────┐  新连接 fd（round-robin）
 clients ─▶ │ Main Reactor │ ─────────────┬──────────────┐
            │ 只负责 accept │              ▼              ▼
            └──────────────┘      ┌────────────┐  ┌────────────┐
                                  │ Sub Reactor │  │ Sub Reactor │  … 每个有自己的 epoll
                                  │  线程 1     │  │  线程 2     │
                                  └────────────┘  └────────────┘
                                 （连接一旦分配，终身归这个线程）
```

- **要点**：main 只做 `accept`；新连接 fd 以某种策略（轮询/最少连接）交给某个 sub reactor。交接方式：直接 `epoll_ctl(sub_epfd, ADD, fd)`（Linux 允许一个线程在另一个线程阻塞于 `epoll_wait` 时往同一 epoll 实例里加 fd），或把 fd 投递到 sub 的任务队列并用 `eventfd` 唤醒它再注册（更清晰，对象创建在目标线程）。
- **代表**：Netty 的 boss/worker group 是这个思路；memcached 我记得是"主线程 accept + 工作线程各自一个 libevent base"，通过管道交接（凭记忆，请以源码为准）。
- **好处**：多核扩展；accept 压力和读写压力隔离；每个连接只在一个线程里处理 → 连接对象无需加锁。

### 3.4 one loop per thread

这是 muduo（陈硕）强调的模型：**每个线程恰好一个事件循环，每个连接绑定到一个循环**。与"主从 Reactor"的区别在于：**没有专职的 acceptor 线程**，每个 loop 既 accept 又处理读写。Linux 3.9+ 的 `SO_REUSEPORT` 让多个 socket 绑定同一端口，由内核分流新连接，每个线程拥有自己的监听 socket，连 accept 都不用争。

下面是实际编译并测试通过的最小实现（4 线程，12 个连接均成功回显）：

```c
// ---- reuseport_workers.c ----
// reuseport_workers.c —— one loop per thread：每个线程一个独立的 epoll + 独立监听 socket（SO_REUSEPORT）
// 连接一旦被某个线程 accept，就永远只由这个线程处理：连接对象不需要锁。
// 编译：gcc -O2 -Wall -Wextra -pthread -o reuseport_workers reuseport_workers.c
#define _GNU_SOURCE
#include <arpa/inet.h>
#include <errno.h>
#include <netinet/in.h>
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/epoll.h>
#include <sys/socket.h>
#include <unistd.h>

static int port = 9000;

static void *worker(void *arg) {
    long idx = (long)arg;
    int lfd = socket(AF_INET, SOCK_STREAM | SOCK_NONBLOCK | SOCK_CLOEXEC, 0);
    int one = 1;
    setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &one, sizeof one);
    setsockopt(lfd, SOL_SOCKET, SO_REUSEPORT, &one, sizeof one);      // 多个 socket 绑定同一端口，由内核分流新连接
    struct sockaddr_in a = { .sin_family = AF_INET, .sin_port = htons((uint16_t)port), .sin_addr.s_addr = htonl(INADDR_ANY) };
    if (bind(lfd, (struct sockaddr *)&a, sizeof a) < 0 || listen(lfd, 511) < 0) { perror("bind/listen"); return NULL; }

    int ep = epoll_create1(EPOLL_CLOEXEC);                            // 每线程私有的 epoll 实例 = 私有的事件循环
    struct epoll_event ev = { .events = EPOLLIN, .data.fd = lfd };
    epoll_ctl(ep, EPOLL_CTL_ADD, lfd, &ev);

    struct epoll_event evs[64];
    for (;;) {
        int n = epoll_wait(ep, evs, 64, -1);
        for (int i = 0; i < n; i++) {
            int fd = evs[i].data.fd;
            if (fd == lfd) {
                int c;
                while ((c = accept4(lfd, NULL, NULL, SOCK_NONBLOCK | SOCK_CLOEXEC)) >= 0) {
                    struct epoll_event ce = { .events = EPOLLIN, .data.fd = c };
                    epoll_ctl(ep, EPOLL_CTL_ADD, c, &ce);
                    printf("[loop %ld] accepted fd=%d\n", idx, c);
                }
            } else {
                char buf[4096];
                ssize_t r = read(fd, buf, sizeof buf);
                if (r > 0) { ssize_t w = write(fd, buf, (size_t)r); (void)w; }   // 演示：省略部分写与背压（见 echo_reactor.c）
                else if (r == 0 || (errno != EAGAIN && errno != EINTR)) { epoll_ctl(ep, EPOLL_CTL_DEL, fd, NULL); close(fd); }
            }
        }
    }
    return NULL;
}

int main(int argc, char **argv) {
    if (argc > 1) port = atoi(argv[1]);
    long nthreads = argc > 2 ? atol(argv[2]) : 4;
    pthread_t th[64];
    if (nthreads > 64) nthreads = 64;
    for (long i = 0; i < nthreads; i++) pthread_create(&th[i], NULL, worker, (void *)i);
    for (long i = 0; i < nthreads; i++) pthread_join(th[i], NULL);
    return 0;
}
```

- **优点**：几乎无共享；缓存友好；水平扩展到多核最接近线性。Seastar 的"thread-per-core, shared-nothing"是它的极端版本；nginx 是"多进程版"的同一理念。
- **缺点/坑**：
  - 内核按 4 元组哈希分流，**负载不一定均衡**（少量长连接 + 重活可能落在同一线程）；
  - 跨 loop 通信（比如聊天室广播）必须通过队列 + `eventfd`；
  - 一个慢回调只拖累它自己所在的 loop，但那个 loop 上的所有连接都会受影响。
  - 具体 `SO_REUSEPORT` 的分流算法与新旧内核行为差异，我不展开，以你的内核版本文档为准。

### 3.4.1 四种变体对照

| 变体 | I/O 线程数 | 业务在哪执行 | 连接是否会被多线程访问 | 典型问题 |
|---|---|---|---|---|
| 单 Reactor 单线程 | 1 | I/O 线程 | 否 | 单核；慢回调阻塞全部 |
| 单 Reactor + 线程池 | 1 | 线程池 | **是**（需同步/生命周期管理） | 顺序、生命周期、队列上限 |
| 主从 Reactor | 1 acceptor + N | sub reactor 线程（或再加线程池） | 否（绑定到 sub） | 分配均衡、跨连接通信 |
| one loop per thread | N | 各自 loop | 否 | 负载倾斜、跨 loop 通信 |

---

## 4. Proactor 以及在 Linux 上的模拟方式

### 4.1 Proactor 的定义

Proactor 与 Reactor 的关键差别在于**"通知的是什么"**：

- **Reactor**：通知你"**可以做了**"——"fd 可读"。你再自己 `read`。
- **Proactor**：你先提交"**请把这 4KB 读到这块内存里**"，系统在后台完成，之后通知你"**做完了**，读到了 N 字节"。

```
 Reactor：  [注册兴趣] → [就绪通知] → [应用自己 read] → [处理数据]
 Proactor： [提交 read(buf)] → ………内核/系统在后台搬数据………→ [完成通知(N 字节)] → [处理数据]
```

Proactor 的角色（同样出自 Schmidt 的论文）：
- **Initiator**：发起异步操作的一方（你的业务代码）；
- **Asynchronous Operation Processor**：真正执行操作的一方（内核或库）；
- **Completion Queue / Event Queue**：存放已完成操作；
- **Asynchronous Event Demultiplexer（完成事件分离器）**：等待完成事件；
- **Completion Handler**：完成时被调用的回调。

| | Reactor | Proactor |
|---|---|---|
| 通知含义 | fd **就绪** | 操作**完成** |
| 谁做 I/O | 应用自己（回调里 `read`/`write`） | 系统（应用只提供 buffer） |
| 缓冲区 | 就绪后才需要 | **提交时就必须给出并保持有效**直到完成 |
| 取消语义 | 取消订阅即可 | 操作可能已在内核飞行中，取消复杂（第 7 章再谈） |
| 典型实现 | `epoll`/`kqueue` | Windows IOCP、`io_uring`、POSIX AIO（语义上） |

> **一个重要的"缓冲区生命周期"差异**：Reactor 里你只在回调内使用缓冲区；Proactor 里你把缓冲区"借"给了内核，**在完成通知到来之前，这块内存不能释放、不能移动**。这是 Proactor 风格 C 代码里最常见的内存安全问题来源。

### 4.2 Linux 上怎么"得到" Proactor

Linux 历史上没有对 socket 的、通用的真正异步 I/O（第 4 章已详述 AIO 的局限）。因此有三条路：

**路线 A：用 Reactor 模拟 Proactor（"框架代你读"）**
应用调用 `async_read(fd, buf, len, handler)` → 框架把 `(fd, buf, len, handler)` 记为一个"待完成操作"并向 `epoll` 注册可读 → 就绪时**框架自己调用 `read`** → 把结果交给 `handler`。
对应用来说是 Proactor 接口（"提交读，等完成"），内部其实是 Reactor。Boost.Asio 在 Linux 上的 socket 实现就是这个思路（我对其内部类名不做保证，但"epoll 就绪后由库执行实际 `recv` 再分发完成处理器"的结构是我确信的）。

下面是最小演示（核心只有 40 行逻辑）——"用 Reactor 模拟 Proactor"的概念草图，**未编译验证**，仅用于说明结构：

```c
// 概念草图（未编译）：Reactor 内部模拟 async_read
typedef struct read_op {
    int    fd;
    char  *buf;           // 调用者借出的缓冲区，完成前必须保持有效
    size_t len;
    void (*done)(struct read_op *op, ssize_t nread, int err);
    struct read_op *next; // 同一 fd 上可能有多个排队的操作
} read_op;

void async_read(loop_t *l, read_op *op) {
    enqueue(l, op->fd, op);
    epoll_ctl(l->epfd, EPOLL_CTL_ADD_or_MOD, op->fd, EPOLLIN);   // 向 Reactor 注册兴趣
}

// Reactor 回调：fd 可读 → 框架代为执行 read，再触发“完成”回调
void on_readable(loop_t *l, int fd) {
    read_op *op = dequeue(l, fd);
    ssize_t n = read(fd, op->buf, op->len);        // I/O 由“框架”做，而不是业务代码
    if (n < 0 && errno == EAGAIN) { requeue(l, op); return; }
    op->done(op, n, n < 0 ? errno : 0);            // 对业务来说，这是“操作完成”的通知
}
```

**路线 B：线程池 + 阻塞 I/O（"把阻塞丢给别的线程"）**
提交 → 线程池里某线程做阻塞的 `read`/`pread` → 完成后通过 `eventfd`（第 7 节）通知事件循环线程 → 回调。
- libuv 的文件系统操作和 `getaddrinfo` 就是这样（默认线程池大小为 4，可通过环境变量 `UV_THREADPOOL_SIZE` 调整——这点我比较确定）。
- glibc 的 `aio_read` 我记得也是用用户态线程实现的，性能不如预期，通常不推荐用于高性能场景（凭记忆，请自行核实）。

**路线 C：`io_uring`（Linux 上最接近"真"Proactor 的方案）**
提交队列（SQ）放"操作"，完成队列（CQ）取"结果"。下面是最小接收片段（**未编译验证**，当前环境无 liburing；API 名称为 liburing 的常用接口，如有出入以头文件为准）：

```c
// 示意（未编译）：用 liburing 提交一个 recv，并等待完成
#include <liburing.h>

struct io_uring ring;
io_uring_queue_init(256, &ring, 0);

struct op { int type; int fd; char buf[4096]; } *op = calloc(1, sizeof *op);
op->fd = client_fd;

struct io_uring_sqe *sqe = io_uring_get_sqe(&ring);
io_uring_prep_recv(sqe, op->fd, op->buf, sizeof op->buf, 0);   // “请把数据读进 op->buf”
io_uring_sqe_set_data(sqe, op);                                 // 完成时带回的“用户数据”
io_uring_submit(&ring);

struct io_uring_cqe *cqe;
io_uring_wait_cqe(&ring, &cqe);                                 // 等待“完成事件”
struct op *done = io_uring_cqe_get_data(cqe);
int res = cqe->res;                                             // 读到的字节数，或 -errno
io_uring_cqe_seen(&ring, cqe);
/* 此时 done->buf 里已经有数据 —— 这才是 Proactor：通知时数据已就位 */
```

### 4.3 一张图看清三种实现

```
应用接口(Proactor 风格)     async_read(buf) ─ 完成回调
                               │
        ┌──────────────────────┼───────────────────────┐
        ▼                      ▼                       ▼
  A. epoll 就绪后          B. 线程池里             C. io_uring
     框架代做 read           阻塞 read             内核直接完成
  （Asio/Linux socket）   （libuv fs, glibc aio）   （真异步）
```

### 4.4 该选哪个？

- **学习 / 大多数网络服务**：Reactor（epoll）+ 必要时线程池。成熟、生态完善、可调试。
- **需要极致 I/O 吞吐、尤其是磁盘/批量 I/O**：评估 `io_uring`，但要接受它的复杂度、内核版本要求、以及（历史上）出现过的安全问题，对容器/沙箱环境的限制我不确定，请自行核实。
- **跨平台**：用封装好的库（libuv / Asio），让它们为你选后端。

---

## 5. 定时器

### 5.1 为什么事件循环必须内置定时器

网络程序里"时间"无处不在：空闲连接超时、请求超时、心跳、重试退避、限流令牌补充、周期任务（Redis 的 `serverCron`）。事件循环既然是线程的"唯一等待点"，**定时器就必须由它统一管理**：在第 ② 步把"最近的到期时间"换算成 `epoll_wait` 的超时参数。

定时器数据结构要回答三个问题的开销：**添加、取消、取最近到期**。

| 结构 | 添加 | 取消 | 取最近 | 触发 | 特点 / 代表 |
|---|---|---|---|---|---|
| 无序链表 | O(1) | O(1) | O(n) | O(n) | 最简单，定时器很少时可用（我印象中 Redis `ae` 的时间事件是无序链表，查最近需遍历；新版本是否变化请核实） |
| **最小堆** | O(log n) | O(log n)（需下标回填） | **O(1)** | O(log n) | libuv、libevent 常用；libev 用的是 4 叉堆（凭记忆） |
| **红黑树** | O(log n) | O(log n) | O(log n)（或缓存最左） | O(log n) | nginx（`ngx_event_timer_rbtree`） |
| **时间轮** | **O(1)** | **O(1)** | 取决于实现 | 每 tick O(槽内元素) | Linux 内核、Kafka、Netty `HashedWheelTimer`；超大量定时器（百万连接超时）首选 |

### 5.2 最小堆

思路：堆顶永远是**最先到期**的定时器。取最近到期 O(1)；添加/删除 O(log n)。

**关键技巧：下标回填**。每个定时器节点记住自己在堆数组里的位置（`idx`），这样"取消一个定时器"不用 O(n) 扫描，可以直接定位并删除。这是 libuv 之外也很常见的实现细节。

```c
// ---- timer_heap.c ----
// timer_heap.c —— 带“下标回填”的最小堆定时器：O(log n) 添加 / 删除 / 取消，O(1) 取最近到期
// 编译：gcc -O2 -Wall -Wextra -o timer_heap timer_heap.c
#include <limits.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

typedef struct mtimer {
    uint64_t expire_ms;               // 绝对到期时间（单调时钟）
    void   (*cb)(void *);
    void    *arg;
    size_t   idx;                     // 在堆数组中的位置；取消时靠它 O(log n) 定位
} mtimer;

typedef struct { mtimer **a; size_t n, cap; } theap;

static int less(const mtimer *x, const mtimer *y) { return x->expire_ms < y->expire_ms; }

static void swap_(theap *h, size_t i, size_t j) {
    mtimer *t = h->a[i]; h->a[i] = h->a[j]; h->a[j] = t;
    h->a[i]->idx = i; h->a[j]->idx = j;
}
static void sift_up(theap *h, size_t i) {
    while (i > 0) {
        size_t p = (i - 1) / 2;
        if (!less(h->a[i], h->a[p])) break;
        swap_(h, i, p); i = p;
    }
}
static void sift_down(theap *h, size_t i) {
    for (;;) {
        size_t l = 2 * i + 1, r = l + 1, m = i;
        if (l < h->n && less(h->a[l], h->a[m])) m = l;
        if (r < h->n && less(h->a[r], h->a[m])) m = r;
        if (m == i) break;
        swap_(h, i, m); i = m;
    }
}

int theap_add(theap *h, mtimer *t) {
    if (h->n == h->cap) {
        size_t nc = h->cap ? h->cap * 2 : 16;
        mtimer **p = realloc(h->a, nc * sizeof *p);
        if (!p) return -1;
        h->a = p; h->cap = nc;
    }
    t->idx = h->n; h->a[h->n++] = t;
    sift_up(h, t->idx);
    return 0;
}

void theap_del(theap *h, mtimer *t) {              // 取消定时器
    size_t i = t->idx, last = --h->n;
    if (i != last) {
        mtimer *m = h->a[last];
        h->a[i] = m; m->idx = i;
        sift_down(h, i);
        if (m->idx == i) sift_up(h, i);            // 没往下沉，才可能需要上浮
    }
    t->idx = (size_t)-1;
}

// 给 epoll_wait 用的超时：-1 表示没有定时器，可以一直睡
int theap_timeout_ms(const theap *h, uint64_t now) {
    if (!h->n) return -1;
    uint64_t e = h->a[0]->expire_ms;
    if (e <= now) return 0;
    uint64_t d = e - now;
    return d > INT_MAX ? INT_MAX : (int)d;
}

// 注意：回调里允许再 add / del 定时器，所以每轮都重新读堆顶
void theap_run_expired(theap *h, uint64_t now) {
    while (h->n && h->a[0]->expire_ms <= now) {
        mtimer *t = h->a[0];
        theap_del(h, t);
        t->cb(t->arg);
    }
}

/* ---------------- 演示：用“假时钟”驱动 ---------------- */
static void say(void *arg) { printf("fire: %s\n", (const char *)arg); }

int main(void) {
    theap h = {0};
    mtimer a = { 300, say, "A@300", 0 }, b = { 100, say, "B@100", 0 },
           c = { 200, say, "C@200 (will be cancelled)", 0 }, d = { 100, say, "D@100", 0 };
    theap_add(&h, &a); theap_add(&h, &b); theap_add(&h, &c); theap_add(&h, &d);
    printf("next timeout at now=0: %d ms\n", theap_timeout_ms(&h, 0));
    theap_del(&h, &c);                              // 取消 C
    theap_run_expired(&h, 100);                     // B、D 到期
    printf("next timeout at now=100: %d ms\n", theap_timeout_ms(&h, 100));
    theap_run_expired(&h, 1000);                    // A 到期
    printf("next timeout when empty: %d\n", theap_timeout_ms(&h, 1000));
    free(h.a);
    return 0;
}
```

要点：
- `theap_timeout_ms` 就是第 1 节第 ② 步的 timeout 来源，直接传给 `epoll_wait`。
- `theap_run_expired` **每轮重新读堆顶**，所以回调里再 `add`/`del` 定时器是安全的。
- 一个常见坑：回调里重新 `add` 一个"延迟 0 或很小"的定时器，如果判断条件用实时时钟而不是"本轮快照时间 `now`"，会在同一轮里无限触发，饿死 I/O。这就是要缓存本轮时间的原因。

### 5.3 红黑树（nginx 的选择）

红黑树按到期时间排序，**最左节点就是最小值**。和堆相比：
- 取消、添加同样 O(log n)；
- 可以按序遍历（例如"取出所有 ≤ now 的定时器"）更自然；
- 实现复杂得多，对缓存更不友好，但 nginx 已有成熟的 `ngx_rbtree`，并且我印象中它的 `ngx_event_t` 内嵌了 rbtree 节点，因此 add/del 不需要额外内存分配。

在实现层面你只需要抓住：**堆和红黑树都是"有序结构上的 O(log n) 操作"，区别是常数与实现复杂度。**

### 5.4 时间轮（Timing Wheel）

当定时器数量巨大（比如 100 万连接各有一个空闲超时），而且**精度要求不高**（秒级即可）时，O(log n) 也嫌慢，时间轮可以做到 O(1)。

**单层时间轮**：一个环形数组，每个槽对应一个 tick（如 100ms）；指针每 tick 前进一格；"延迟 d" 的定时器放到 `(cur + d/tick) % N` 号槽。如果 `d` 超过一圈（`N * tick`），就记录"还需要转几圈 `rounds`"。

```
        cur
         ↓
 slot:  [0][1][2][3][4][5][6][7]      N = 8, tick = 100ms
 A(300ms) → 放进 slot 3
 B(800ms) → ticks=8 → rounds=(8-1)/8=0, 放进 (cur+8)%8 = cur 槽（再转满一圈回到这里时触发）
 C(1050ms)→ ticks=11 → rounds=(11-1)/8=1, 放进 (cur+11)%8 = 3 号槽，第一次经过时 rounds-- ，第二次才触发
```

下面这份实现带 `rounds`，并且 tick 时先把槽整体摘下来再处理（这样回调里再添加/取消定时器是安全的）。运行结果见代码后面。

```c
// ---- timer_wheel.c ----
// timer_wheel.c —— 单层时间轮（带 rounds 圈数），O(1) 添加 / 取消 / 每 tick 处理一个槽
// 编译：gcc -O2 -Wall -Wextra -o timer_wheel timer_wheel.c
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>

#define WHEEL_SIZE 8          // 演示用 8 槽；真实场景常见 256/512/…
#define TICK_MS    100

typedef struct wnode {
    struct wnode *prev, *next;
    uint32_t rounds;          // 还要“转几圈”才到期
    void   (*cb)(void *);
    void    *arg;
} wnode;

typedef struct { wnode slots[WHEEL_SIZE]; size_t cur; } wheel;

static void list_init(wnode *h) { h->prev = h->next = h; }
static int  list_empty(const wnode *h) { return h->next == h; }
static void list_add_tail(wnode *h, wnode *n) {
    n->prev = h->prev; n->next = h; h->prev->next = n; h->prev = n;
}
static void list_del(wnode *n) {
    n->prev->next = n->next; n->next->prev = n->prev; list_init(n);
}
static void list_move_all(wnode *src, wnode *dst) {   // 把 src 链上全部节点搬到空链 dst
    if (list_empty(src)) { list_init(dst); return; }
    dst->next = src->next; dst->prev = src->prev;
    dst->next->prev = dst; dst->prev->next = dst;
    list_init(src);
}

void wheel_init(wheel *w) {
    w->cur = 0;
    for (size_t i = 0; i < WHEEL_SIZE; i++) list_init(&w->slots[i]);
}

void wheel_add(wheel *w, wnode *n, uint64_t delay_ms) {
    uint64_t ticks = (delay_ms + TICK_MS - 1) / TICK_MS;   // 向上取整：宁可晚一点，不能早
    if (ticks == 0) ticks = 1;
    n->rounds = (uint32_t)((ticks - 1) / WHEEL_SIZE);
    list_add_tail(&w->slots[(w->cur + ticks) % WHEEL_SIZE], n);
}

void wheel_cancel(wnode *n) { list_del(n); }               // O(1)：双向链表摘除

// 前进一格，处理当前槽
void wheel_tick(wheel *w) {
    w->cur = (w->cur + 1) % WHEEL_SIZE;
    wnode *slot = &w->slots[w->cur], tmp;
    list_move_all(slot, &tmp);                             // 先整体摘下来：回调里再 add/cancel 才安全
    while (!list_empty(&tmp)) {
        wnode *n = tmp.next;
        list_del(n);
        if (n->rounds > 0) { n->rounds--; list_add_tail(slot, n); }
        else n->cb(n->arg);
    }
}

/* ---------------- 演示 ---------------- */
static void say(void *arg) { printf("fire: %s\n", (const char *)arg); }

int main(void) {
    wheel w; wheel_init(&w);
    wnode a = {0}, b = {0}, c = {0}, d = {0};
    a.cb = b.cb = c.cb = d.cb = say;
    a.arg = "A  delay=300ms  (3 ticks)";
    b.arg = "B  delay=800ms  (8 ticks = 刚好一圈)";
    c.arg = "C  delay=1050ms (11 ticks = 一圈多)";
    d.arg = "D  delay=200ms  (取消，不应该触发)";
    wheel_add(&w, &a, 300); wheel_add(&w, &b, 800); wheel_add(&w, &c, 1050); wheel_add(&w, &d, 200);
    wheel_cancel(&d);
    for (int t = 1; t <= 12; t++) { printf("-- tick %d (t=%dms)\n", t, t * TICK_MS); wheel_tick(&w); }
    return 0;
}
```

输出里可以验证：A 在 tick 3（300ms）触发；B 在 tick 8（800ms）刚好一圈触发；C 在 tick 11（1100ms，向上取整）触发；D 被取消，没有触发。

**设计要点**：
- **精度 = tick**：时间轮不是精确定时器，到期时间被"向上取整到 tick"。把它用于"超时检测"（晚几十 ms 无所谓）很合适，用于需要毫秒级精度的任务不合适。
- **取消是 O(1)**：双向链表摘除。对"几乎所有定时器都会被取消"的场景（请求超时，绝大多数请求在超时前就完成了）极其友好——这是时间轮在网络库里流行的真正原因。
- **槽内处理要摘链**：见代码里 `list_move_all`。
- **rounds 的缺点**：长延迟的定时器每转一圈都会被"碰"一次（`rounds--`），一圈槽数 × 长延迟定时器数 = 额外开销。层级时间轮解决这个问题。

**层级时间轮（Hierarchical Timing Wheel）**
像钟表：秒针轮、分针轮、时针轮。

```
 第 1 层：256 槽，每槽 1 ms       覆盖 0 ~ 255 ms
 第 2 层：64  槽，每槽 256 ms     覆盖 256 ms ~ 16 s
 第 3 层：64  槽，每槽 16 s       覆盖 ~16 s ~ 17 min   …
```

- 添加：看剩余时间落在哪一层的范围里，放入那层对应槽（只放一次，不需要 `rounds`）。
- **级联（cascade）**：第 1 层转完一圈时，把第 2 层当前槽里的定时器全部**重新插入**（此时它们的剩余时间变短，会落入第 1 层）；同理第 2 层转完一圈，再从第 3 层降级。
- 经典案例：Linux 内核早期的 `tvec_base`（`tv1` 256 槽 + `tv2~tv5` 各 64 槽，这个数字我确定）。**我记得内核 4.8 之后重做过时间轮（取消了级联、各层粒度逐层放大，层数与每层槽数的具体数值请以内核源码为准）**，所以读内核代码时要注意版本。
- Kafka 的延迟操作用的是层级时间轮，配合 `DelayQueue` 只对"有任务的槽"做定时推进（我对其实现细节的记忆是概括性的，请以源码为准）。

**如何选**：

| 场景 | 推荐 |
|---|---|
| 定时器几十~几千个，要求精确 | 最小堆（或直接用库） |
| 百万连接空闲超时，精度秒级 | 时间轮（单层 + rounds，或层级） |
| 已有红黑树基础设施（C 里自己没有 rbtree 实现） | 最小堆更省事 |

### 5.5 `timerfd`：把定时器变成文件描述符

`timerfd_create` 返回一个 fd，到期时它变得"可读"，读出的是"自上次读取以来的到期次数"（一个 `uint64_t`）。好处是**定时器与 I/O 在 epoll 里统一**：

```c
// ---- timerfd_demo.c ----
// timerfd_demo.c —— 把定时器变成一个 fd，统一交给 epoll 管理
// 编译：gcc -O2 -Wall -Wextra -o timerfd_demo timerfd_demo.c
#define _GNU_SOURCE
#include <stdint.h>
#include <stdio.h>
#include <sys/epoll.h>
#include <sys/timerfd.h>
#include <time.h>
#include <unistd.h>

int main(void) {
    int tfd = timerfd_create(CLOCK_MONOTONIC, TFD_NONBLOCK | TFD_CLOEXEC);
    struct itimerspec its = {
        .it_value    = { .tv_sec = 0, .tv_nsec = 200 * 1000 * 1000 },   // 首次 200ms 后到期
        .it_interval = { .tv_sec = 0, .tv_nsec = 200 * 1000 * 1000 },   // 之后每 200ms 一次；全 0 表示一次性
    };
    timerfd_settime(tfd, 0 /* 0=相对时间, TFD_TIMER_ABSTIME=绝对时间 */, &its, NULL);

    int ep = epoll_create1(EPOLL_CLOEXEC);
    struct epoll_event ev = { .events = EPOLLIN, .data.fd = tfd };
    epoll_ctl(ep, EPOLL_CTL_ADD, tfd, &ev);

    for (int fired = 0; fired < 3;) {
        struct epoll_event out;
        if (epoll_wait(ep, &out, 1, -1) <= 0) continue;
        uint64_t expirations;                           // 自上次 read 以来到期的次数
        if (read(tfd, &expirations, sizeof expirations) == sizeof expirations) {
            struct timespec ts; clock_gettime(CLOCK_MONOTONIC, &ts);
            printf("timerfd fired, expirations=%llu, mono=%ld.%03ld\n",
                   (unsigned long long)expirations, (long)ts.tv_sec % 1000, ts.tv_nsec / 1000000);
            fired++;
        }
    }
    return 0;
}
```

怎么和前面的数据结构搭配？两种主流做法：

1. **用 `epoll_wait` 的超时参数**（libuv、libev、Redis 的做法）：自己维护堆/树，每轮算出 timeout。简单、跨平台。精度是毫秒级（`epoll_pwait2` 提供纳秒级超时，我记得是 Linux 5.11 引入，请核实）。
2. **只用一个 `timerfd`，永远设到"最近到期时间"**（muduo 的做法）：堆里放所有定时器，每次堆顶变化就 `timerfd_settime` 一次。这样整个循环的等待只有 `epoll_wait`，没有特殊的 timeout 计算。

`timerfd` 的注意点：
- 使用 `CLOCK_MONOTONIC`，避免墙钟被调整的影响；
- 必须 `read` 它，否则 LT 会一直报可读；
- 每个 `timerfd` 占一个 fd，**不要一个定时器一个 `timerfd`**（fd 数量与内核对象开销），而是"一个循环一个 `timerfd` + 自己的堆"。

---

## 6. 信号处理

### 6.1 信号为什么和事件循环"不兼容"

信号是**异步打断**：内核可以在你的线程执行任意一条指令时跳去执行 handler。在 handler 里只能调用 **async-signal-safe** 函数（`write`、`_exit`、`sigaction` 等；**`malloc`、`printf`、加锁都不行**，因为被打断的代码可能正持有同一个锁/正在修改同一个数据结构）。而事件循环希望的是："一切处理都在循环里、有序、可使用任意数据结构"。

所以标准做法是：**让信号只做一件最小的事——通知循环，真正的处理在循环里做**。

### 6.2 方法一：self-pipe trick

创建一个管道；信号 handler 里往管道写一个字节；循环里把管道读端当普通 fd 放进 `epoll`。

要点：
1. 管道两端都设**非阻塞**：handler 里 `write` 绝不能阻塞（管道满了就丢弃，因为读端本来就已经有"待处理"的通知）；
2. handler 里**保存/恢复 `errno`**，否则可能破坏被打断代码的 `errno`；
3. 写入的字节可以就是信号编号，读端一次读空、逐个分发；
4. 标准信号**不排队**（同一信号多次到达可能合并成一次），所以业务要容忍合并。

### 6.3 方法二：`signalfd`

Linux 特有。把信号变成"可读的 fd"，**不需要 handler**：

1. 用 `sigprocmask`/`pthread_sigmask` **先屏蔽**这些信号（否则信号会走默认处理或 handler，而不会排队给 `signalfd`）；
2. `signalfd(-1, &mask, flags)` 得到 fd；
3. 放进 `epoll`，可读时 `read` 出 `struct signalfd_siginfo`，里面有信号号、发送者 pid 等。

两种方法的可运行对比演示：

```c
// ---- signal_demo.c ----
// signal_demo.c —— 两种把“信号”变成“事件”的方法：self-pipe trick 与 signalfd
// 编译：gcc -O2 -Wall -Wextra -o signal_demo signal_demo.c
#define _GNU_SOURCE
#include <errno.h>
#include <fcntl.h>
#include <signal.h>
#include <stdio.h>
#include <string.h>
#include <sys/epoll.h>
#include <sys/signalfd.h>
#include <unistd.h>

/* ---------- 方法一：self-pipe trick ---------- */
static int sigpipe[2];

static void on_signal(int signo) {           // 信号处理函数里只做 async-signal-safe 的事
    int saved = errno;                       // write 可能改 errno，必须保存/恢复
    unsigned char b = (unsigned char)signo;
    ssize_t r = write(sigpipe[1], &b, 1);    // 管道已满（EAGAIN）就丢弃：反正读端已经有“待处理”的通知
    (void)r;
    errno = saved;
}

static void demo_self_pipe(void) {
    if (pipe2(sigpipe, O_NONBLOCK | O_CLOEXEC) < 0) { perror("pipe2"); return; }  // 读写两端都要非阻塞
    struct sigaction sa;
    memset(&sa, 0, sizeof sa);
    sa.sa_handler = on_signal;
    sa.sa_flags = SA_RESTART;
    sigemptyset(&sa.sa_mask);
    sigaction(SIGUSR1, &sa, NULL);

    int ep = epoll_create1(EPOLL_CLOEXEC);
    struct epoll_event ev = { .events = EPOLLIN, .data.fd = sigpipe[0] };
    epoll_ctl(ep, EPOLL_CTL_ADD, sigpipe[0], &ev);

    raise(SIGUSR1);                          // 模拟外部发来一个信号
    struct epoll_event out;
    if (epoll_wait(ep, &out, 1, 1000) == 1) {
        unsigned char buf[64];
        ssize_t n = read(sigpipe[0], buf, sizeof buf);   // 一次读空，可能合并了多个信号
        for (ssize_t i = 0; i < n; i++)
            printf("[self-pipe] event loop got signal %d (%s)\n", buf[i], strsignal(buf[i]));
    }
    close(ep); close(sigpipe[0]); close(sigpipe[1]);
}

/* ---------- 方法二：signalfd ---------- */
static void demo_signalfd(void) {
    sigset_t mask;
    sigemptyset(&mask);
    sigaddset(&mask, SIGUSR2);
    sigprocmask(SIG_BLOCK, &mask, NULL);     // 必须先屏蔽，否则信号会走默认处理而不是排队给 signalfd
    int sfd = signalfd(-1, &mask, SFD_NONBLOCK | SFD_CLOEXEC);

    int ep = epoll_create1(EPOLL_CLOEXEC);
    struct epoll_event ev = { .events = EPOLLIN, .data.fd = sfd };
    epoll_ctl(ep, EPOLL_CTL_ADD, sfd, &ev);

    raise(SIGUSR2);
    struct epoll_event out;
    if (epoll_wait(ep, &out, 1, 1000) == 1) {
        struct signalfd_siginfo ssi;
        if (read(sfd, &ssi, sizeof ssi) == sizeof ssi)
            printf("[signalfd] event loop got signal %u (%s), sender pid=%u\n",
                   ssi.ssi_signo, strsignal((int)ssi.ssi_signo), ssi.ssi_pid);
    }
    close(ep); close(sfd);
}

int main(void) { demo_self_pipe(); demo_signalfd(); return 0; }
```

### 6.4 `signalfd` 的坑

- **多线程**：信号只会被投递给"没有屏蔽它的某个线程"。要在创建任何线程**之前**屏蔽，让所有线程都继承屏蔽字，否则某个线程可能按默认动作终止整个进程。
- **`fork`/`exec`**：屏蔽字会被子进程继承（`exec` 后依然保留）。子进程里如果不解除屏蔽，可能导致"子进程收不到 `SIGTERM`"这种诡异现象。
- **同步信号不适用**：`SIGSEGV`、`SIGFPE` 等由错误指令触发，必须当场处理，不能延后，不要用 `signalfd`/self-pipe 处理它们。
- **标准信号会合并**（同样适用于 self-pipe）。
- **可移植性**：`signalfd` 只有 Linux 有。跨平台库（libevent、libev、libuv）一般用 self-pipe（或 socketpair/eventfd）方案。（具体每个库用的是 pipe、socketpair 还是 eventfd，我只有印象，请以源码为准。）

### 6.5 常见的"信号 → 事件"用法清单

| 信号 | 常见处理（在事件循环里） |
|---|---|
| `SIGINT`/`SIGTERM` | 设置 `stop` 标志，优雅退出：停止 accept、等待在途请求完成、关闭连接 |
| `SIGHUP` | 重新加载配置 |
| `SIGCHLD` | 回收子进程（`waitpid(-1, WNOHANG)` 循环到返回 0），因为信号会合并，一个信号可能对应多个子进程退出 |
| `SIGPIPE` | 通常直接忽略（`SIG_IGN`），并用 `send(..., MSG_NOSIGNAL)`；错误通过返回值 `EPIPE` 处理 |
| `SIGUSR1/2` | 自定义：切日志、打印状态 |

---

## 7. 线程间唤醒：`eventfd`

### 7.1 问题

事件循环线程大部分时间睡在 `epoll_wait` 里。别的线程想让它做点事（比如 worker 线程完成了业务计算，要它把结果写回连接；或者主线程想让它退出），**必须能把它从 `epoll_wait` 里叫醒**。

### 7.2 `eventfd` 的语义

`eventfd(initval, flags)` 创建一个 fd，内核里维护一个 64 位计数器：
- `write(fd, &u64, 8)`：计数器 += u64；
- `read(fd, &u64, 8)`：读出当前值并**清零**（默认）；若为 `EFD_SEMAPHORE`，每次读只减 1 并返回 1；
- 计数器非 0 时 fd 可读（`epoll` 报 `EPOLLIN`）；
- 计数器为 0 时 `read`：阻塞，或在 `EFD_NONBLOCK` 下返回 `EAGAIN`。

它比 `pipe` 轻：只有一个 fd（pipe 两个）、没有缓冲区拷贝、写多次会**自动合并**成一次唤醒（我们本来就只需要"醒一下"）。

### 7.3 完整示例：`queue_in_loop`

这是几乎所有"多线程 + 事件循环"网络库里都有的原语（muduo 叫 `queueInLoop`）：**把一个任务投递给目标循环线程执行**。我用 ThreadSanitizer 验证过它没有数据竞争。

```c
// ---- eventfd_loop.c ----
// eventfd_loop.c —— 跨线程把任务投递到事件循环线程，并用 eventfd 唤醒它（muduo 的 queueInLoop 思路）
// 编译：gcc -O2 -Wall -Wextra -pthread -o eventfd_loop eventfd_loop.c
#define _GNU_SOURCE
#include <errno.h>
#include <pthread.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/epoll.h>
#include <sys/eventfd.h>
#include <unistd.h>

typedef struct task { void (*fn)(void *); void *arg; struct task *next; } task;

typedef struct {
    int epfd, wakefd;
    pthread_t tid;
    pthread_mutex_t mu;
    task *head, *tail;       // 待执行队列（被 mu 保护）
    int quit;                // 只在 loop 线程内读写（由 quit_task 设置），无需原子
} loop_t;

static void loop_wakeup(loop_t *l) {
    uint64_t one = 1;
    ssize_t r = write(l->wakefd, &one, sizeof one);   // 计数器 +1；已经有未读的唤醒也没关系，会合并
    (void)r;
}

void loop_queue_in_loop(loop_t *l, void (*fn)(void *), void *arg) {
    task *t = malloc(sizeof *t);
    t->fn = fn; t->arg = arg; t->next = NULL;
    pthread_mutex_lock(&l->mu);                       // 临界区只做“入队”，很短
    if (l->tail) l->tail->next = t; else l->head = t;
    l->tail = t;
    pthread_mutex_unlock(&l->mu);
    if (!pthread_equal(pthread_self(), l->tid)) loop_wakeup(l);   // 在 loop 线程内调用，不用唤醒
    // 如果是在“执行 pending 任务”的过程中入队，还需要唤醒，否则要等下一次 I/O 事件才会执行；
    // muduo 用 callingPendingFunctors_ 标志处理这一点，本例每轮都会检查队列，所以省略。
}

static void run_pending(loop_t *l) {
    pthread_mutex_lock(&l->mu);
    task *list = l->head; l->head = l->tail = NULL;   // 整体摘走，减少持锁时间，也避免回调里再入队造成死锁
    pthread_mutex_unlock(&l->mu);
    while (list) { task *n = list->next; list->fn(list->arg); free(list); list = n; }
}

static void *loop_thread(void *p) {
    loop_t *l = p;
    struct epoll_event evs[16];
    while (!l->quit) {
        int n = epoll_wait(l->epfd, evs, 16, -1);
        for (int i = 0; i < n; i++) {
            if (evs[i].data.fd == l->wakefd) {
                uint64_t v;
                ssize_t r = read(l->wakefd, &v, sizeof v);   // 读一次即清零计数器
                (void)r;
            }
            /* 其它 fd 的事件分发略 */
        }
        run_pending(l);                               // 每轮循环末尾执行跨线程投递来的任务
    }
    return NULL;
}

static void hello(void *arg) {
    printf("task '%s' runs in loop thread\n", (const char *)arg);
}
static void quit_task(void *arg) { ((loop_t *)arg)->quit = 1; }

int main(void) {
    loop_t l = { .mu = PTHREAD_MUTEX_INITIALIZER };
    l.epfd = epoll_create1(EPOLL_CLOEXEC);
    l.wakefd = eventfd(0, EFD_NONBLOCK | EFD_CLOEXEC);
    struct epoll_event ev = { .events = EPOLLIN, .data.fd = l.wakefd };
    epoll_ctl(l.epfd, EPOLL_CTL_ADD, l.wakefd, &ev);

    pthread_create(&l.tid, NULL, loop_thread, &l);   // tid 由创建者写入，loop 线程不写它
    usleep(100 * 1000);                               // 让 loop 线程先进入 epoll_wait 睡眠

    loop_queue_in_loop(&l, hello, "from main #1");    // loop 线程此刻在 epoll_wait 里沉睡，靠 eventfd 唤醒
    loop_queue_in_loop(&l, hello, "from main #2");
    loop_queue_in_loop(&l, quit_task, &l);
    pthread_join(l.tid, NULL);
    puts("loop exited");
    return 0;
}
```

设计要点：
1. **队列用 mutex 保护，临界区只做入队**；执行任务时先把整个链表"整体摘走"，再在锁外执行。避免回调里再入队造成死锁，也缩短持锁时间。
2. **写 `eventfd` 的时机**：不在 loop 线程里调用就需要唤醒；**在 loop 线程里、但正在执行 pending 任务时再入队**，也要保证"下一轮"会被执行（示例每轮结尾都检查队列；muduo 用一个标志位处理这个情形）。
3. **读 `eventfd` 必须清零**，否则 LT 一直就绪。
4. 这套机制天然支持"线程池 → 循环线程"的回传，也是 libuv 的 `uv_async_send` 的原理（我记得 Linux 上它基于 eventfd，请核实）。

### 7.4 `eventfd` 与 `pipe` 的取舍

| | `eventfd` | `pipe`/self-pipe |
|---|---|---|
| fd 数量 | 1 | 2 |
| 携带数据 | 一个 64 位计数 | 任意字节流 |
| 可移植性 | Linux | POSIX 通用 |
| 适用 | 纯"唤醒"通知 | 需要带信息（如信号编号）、跨平台 |

---

## 8. 应用层缓冲区设计

### 8.1 为什么 TCP 必须配应用层缓冲区

1. **TCP 是字节流，没有消息边界**：一次 `read` 可能只读到半条消息（"半包"），也可能读到一条半（"粘包"）。必须把已读到的数据留在某处，等凑齐再解码。
2. **非阻塞写可能只写一部分**：剩下的必须保管到 `EPOLLOUT`（第 2 节已演示）。
3. **减少系统调用**：把多次小写合并成一次 `writev`。

因此每个连接通常有**输入缓冲区**和**输出缓冲区**。

### 8.2 设计目标与取舍

| 目标 | 手段 |
|---|---|
| 不浪费内存（百万空闲连接） | 初始容量很小；读时借助栈上 extra 缓冲区临时放大 |
| 少拷贝 | `readv`/`writev` 直接对缓冲区的多段内存收发 |
| 读写指针移动简单 | 线性缓冲区（`[r, w)`）或环形缓冲区 |
| 解析友好（想拿到连续内存） | 线性缓冲区更方便；环形缓冲区跨界时需要拼接或二次拷贝 |
| 有上限 | 防止恶意/异常连接撑爆内存（与背压联动） |

### 8.3 环形缓冲区 + `readv`/`writev`

环形缓冲区：固定容量（取 2 的幂，用位与代替取模），读写计数器**自由增长**（`unsigned` 回绕下 `tail - head` 仍然正确）。因为可写区域/可读区域在环绕时是**两段不连续内存**，天然对应 `readv`/`writev` 的 `iovec[2]`：一次系统调用就能把数据读进（或写出）两段，**零额外拷贝**。

### 8.4 muduo 风格的线性缓冲 + 栈上 extra

线性缓冲区保存 `[r, w)`。读数据时用 `readv` 的两个 iovec：第一个指向缓冲区剩余空间，第二个指向**栈上 64KB 的临时区**。读到的数据若超过缓冲区剩余空间，把溢出部分 append 进去（触发扩容）。这样：
- 空闲连接的缓冲区可以保持很小（比如几百字节）；
- 大包到来时一次系统调用就能读多达"剩余空间 + 64KB"，不必预先给每个连接分配大 buffer。

这个技巧的价值：**百万连接下，每个连接省 4KB 就是 4GB**。

### 8.5 完整演示（含环绕）

下面代码实测通过（ASan + UBSan）：把环形缓冲区的位置设在末尾附近，强制一次 `readv` 写成 4+6 两段，再用一次 `writev` 发出；另有线性缓冲区在 8 字节初始容量下一次读入 100 字节。

```c
// ---- buffers.c ----
// buffers.c —— 应用层缓冲区：环形缓冲（readv/writev 两段 iovec） + muduo 风格“栈上 extra 缓冲”读取
// 编译：gcc -O2 -Wall -Wextra -o buffers buffers.c
#define _GNU_SOURCE
#include <errno.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/socket.h>
#include <sys/uio.h>
#include <unistd.h>

/* =============== 1. 环形缓冲区（容量必须是 2 的幂） =============== */
typedef struct {
    char  *data;
    size_t cap;              // 2^k
    size_t head, tail;       // 自由增长的计数器：读位置 / 写位置；下标 = 计数 & (cap-1)
} rb_t;

int rb_init(rb_t *b, size_t cap_pow2) {
    b->data = malloc(cap_pow2); b->cap = cap_pow2; b->head = b->tail = 0;
    return b->data ? 0 : -1;
}
static inline size_t rb_len(const rb_t *b)   { return b->tail - b->head; }      // 无符号回绕下依然正确
static inline size_t rb_space(const rb_t *b) { return b->cap - rb_len(b); }

// 可写区域最多两段（环绕时），正好对应 readv 的两个 iovec
static int rb_write_iov(rb_t *b, struct iovec iov[2]) {
    size_t sp = rb_space(b);
    if (!sp) return 0;
    size_t pos = b->tail & (b->cap - 1), first = b->cap - pos;
    if (first > sp) first = sp;
    iov[0].iov_base = b->data + pos; iov[0].iov_len = first;
    if (sp > first) { iov[1].iov_base = b->data; iov[1].iov_len = sp - first; return 2; }
    return 1;
}
// 可读区域（待发送数据）最多两段，对应 writev
static int rb_read_iov(rb_t *b, struct iovec iov[2]) {
    size_t n = rb_len(b);
    if (!n) return 0;
    size_t pos = b->head & (b->cap - 1), first = b->cap - pos;
    if (first > n) first = n;
    iov[0].iov_base = b->data + pos; iov[0].iov_len = first;
    if (n > first) { iov[1].iov_base = b->data; iov[1].iov_len = n - first; return 2; }
    return 1;
}

// 从 fd 直接读进环形缓冲区（零额外拷贝）。返回值同 readv；缓冲区满时返回 -2 提示上层“暂停读/背压”
ssize_t rb_fill_from_fd(rb_t *b, int fd) {
    struct iovec iov[2];
    int cnt = rb_write_iov(b, iov);
    if (!cnt) return -2;
    ssize_t n = readv(fd, iov, cnt);
    if (n > 0) b->tail += (size_t)n;
    return n;
}
// 把缓冲区里的数据直接发往 fd
ssize_t rb_drain_to_fd(rb_t *b, int fd) {
    struct iovec iov[2];
    int cnt = rb_read_iov(b, iov);
    if (!cnt) return 0;
    ssize_t n = writev(fd, iov, cnt);
    if (n > 0) b->head += (size_t)n;
    return n;
}

/* =============== 2. muduo 风格：线性缓冲 + 栈上 extra，读时自动扩容 =============== */
typedef struct { char *data; size_t cap, r, w; } lbuf_t;   // [r, w) 是可读数据

static void lbuf_ensure(lbuf_t *b, size_t n) {
    if (b->cap - b->w >= n) return;
    if (b->cap - (b->w - b->r) >= n) {                      // 前面“已读空洞”加起来够用：搬移数据
        memmove(b->data, b->data + b->r, b->w - b->r);
        b->w -= b->r; b->r = 0;
        return;
    }
    size_t nc = b->cap ? b->cap : 64;
    while (nc - (b->w - b->r) < n) nc *= 2;
    char *t = malloc(nc);
    if (b->w > b->r) memcpy(t, b->data + b->r, b->w - b->r);
    free(b->data);
    b->w -= b->r; b->r = 0; b->data = t; b->cap = nc;
}
void lbuf_append(lbuf_t *b, const char *p, size_t n) { lbuf_ensure(b, n); memcpy(b->data + b->w, p, n); b->w += n; }

ssize_t lbuf_read_fd(lbuf_t *b, int fd) {
    char extra[65536];                                      // 栈上 64KB：空闲连接的 lbuf 可以很小，来大包时再扩
    struct iovec iov[2];
    size_t writable = b->cap - b->w;
    iov[0].iov_base = b->data + b->w; iov[0].iov_len = writable;
    iov[1].iov_base = extra;          iov[1].iov_len = sizeof extra;
    int cnt = writable < sizeof extra ? 2 : 1;              // 本身够大就不用 extra
    ssize_t n = readv(fd, iov, cnt);
    if (n <= 0) return n;
    if ((size_t)n <= writable) b->w += (size_t)n;
    else { b->w = b->cap; lbuf_append(b, extra, (size_t)n - writable); }
    return n;
}

/* =============== 演示 =============== */
int main(void) {
    int sv[2];
    socketpair(AF_UNIX, SOCK_STREAM, 0, sv);

    // --- 环形缓冲区：制造“环绕” ---
    rb_t rb; rb_init(&rb, 16);
    rb.head = rb.tail = 12;                                // 让写位置靠近末尾，下一次读必然跨界
    const char *msg = "0123456789";                        // 10 字节，会被拆成 4 + 6 两段
    if (write(sv[0], msg, 10) != 10) return 1;
    ssize_t n = rb_fill_from_fd(&rb, sv[1]);
    printf("[ring] readv got %zd bytes, len=%zu, tail_idx=%zu (wrapped)\n", n, rb_len(&rb), rb.tail & (rb.cap - 1));
    struct iovec iov[2];
    int cnt = rb_read_iov(&rb, iov);
    printf("[ring] readable iov count=%d (%zu + %zu)\n", cnt, iov[0].iov_len, cnt == 2 ? iov[1].iov_len : 0);
    n = rb_drain_to_fd(&rb, sv[0]);                        // writev 一次发出两段
    char tmp[32] = {0};
    n = read(sv[1], tmp, sizeof tmp - 1);
    printf("[ring] after writev round-trip: \"%s\" (%zd bytes)\n", tmp, n);

    // --- 线性缓冲区 + extra：初始容量仅 8 字节，却一次读入 100 字节 ---
    lbuf_t lb = {0};
    lbuf_ensure(&lb, 8);
    char big[100]; memset(big, 'x', sizeof big);
    if (write(sv[0], big, sizeof big) != (ssize_t)sizeof big) return 1;
    n = lbuf_read_fd(&lb, sv[1]);
    printf("[linear] readv got %zd bytes with initial cap 8 -> cap now %zu, readable=%zu\n", n, lb.cap, lb.w - lb.r);

    free(rb.data); free(lb.data); close(sv[0]); close(sv[1]);
    return 0;
}
```

### 8.6 零拷贝的进一步方向（了解即可）

- **镜像映射环形缓冲区**：用 `memfd_create` + 连续两次 `mmap` 同一段内存，使"环绕处"在虚拟地址上也是连续的，解析代码永远看到连续内存。
- `sendfile`/`splice`：文件到 socket 不经过用户态。
- `MSG_ZEROCOPY`、`io_uring` 的注册缓冲区：我知道存在，但只有概念层面的了解，使用细节和适用阈值请查官方文档。

### 8.7 与协议解码的衔接：解码必须是"可中断"的

收到的数据可能在**任何字节处**被切断。因此"解码器"必须是可以随时暂停、之后继续的——这引出下一章的主题：状态机（第 7 章有完整示例 `frame_decoder.c`）。

---

## 9. 连接管理、超时、背压与流控

### 9.1 连接对象的生命周期

典型状态机：

```
 CONNECTING ──连接成功──▶ CONNECTED ──主动/被动关闭──▶ DISCONNECTING ──缓冲区发完/超时──▶ DISCONNECTED（销毁）
     │                                                      ▲
     └──────────────────── 连接失败 ──────────────────────────┘
```

设计要点：
- **谁负责销毁**：一般由"所属 loop"在回调结束后的 pending 阶段销毁，而不是在回调栈内部 `free(self)`；
- **半关闭**：`shutdown(fd, SHUT_WR)` 表示"我不再发送了，但还可以接收"。"优雅关闭"要先把输出缓冲区发完再 `shutdown`/`close`；
- **`close` 前先从 `epoll` 摘除**（`close` 会自动移除，但如果 fd 被 `dup` 过则不会——这是经典陷阱）；
- **fd 复用**：`close` 后 fd 号马上可能被新连接复用，旧事件如果还在队列里，会被错误地作用到新连接——这也是为什么推荐用"连接 ID/代数（generation）"而不是裸 fd 去标识连接。

### 9.2 超时管理

| 超时类型 | 含义 | 处理 |
|---|---|---|
| 连接超时 | `connect` 太久 | 非阻塞 connect + 定时器 |
| 空闲超时 | 一段时间没有任何读写 | 活动时刷新；到期关闭 |
| 读/写超时 | 请求头没收完/响应发不出去 | 防 slowloris（慢速攻击）、防慢消费者 |
| 总超时 | 一次请求从开始到结束 | 外层兜底 |

**高效的"空闲超时"刷新**：每次读写都"取消旧定时器 + 添加新定时器"在百万连接下很贵。常见优化：
1. 只记录 `last_active` 时间戳（O(1)），定时器到期时检查：`now - last_active < timeout` 就**重新设置剩余时间**而不是关闭；
2. 时间轮 + 活动时把节点移到更晚的槽（O(1)）；
3. muduo 的"环形桶 + 引用计数"方案（我对细节只有概念性记忆）。

### 9.3 背压（Backpressure）与流控（Flow Control）

**概念**：生产者比消费者快时，要让压力**向上游传递**，而不是在中间无限堆积内存。

在一个 Reactor 服务里，数据流通常是：`对端 → 内核接收缓冲区 → 应用输入缓冲区 → 业务处理 → 应用输出缓冲区 → 内核发送缓冲区 → 对端`。每一段都可能成为瓶颈，我们要在每一段设"阀门"：

| 位置 | 症状 | 阀门 |
|---|---|---|
| 应用输出缓冲区变大 | 对端读得慢 | **高水位**：超过就停止从上游读（`EPOLLIN` 摘掉）；**低水位**：降回去再恢复 |
| 应用输入缓冲区变大 | 业务处理慢于到达速度 | 达到上限就停止读；超过协议最大消息长度直接断开 |
| 代理场景（A→我→B） | B 慢 | 暂停读 A，B 的输出缓冲区降到低水位再恢复 |
| 线程池队列变长 | 业务过载 | 队列有界；满了拒绝/返回繁忙/暂停读 |
| 连接数 | fd 耗尽 | 最大连接数；`EMFILE` 的 idle-fd 技巧（第 2 节） |

**为什么"停止读"就能让对端变慢？** 因为你不 `read` 了，内核接收缓冲区会满，TCP 的**接收窗口**通告为 0（或很小），对端的 TCP 栈就停止发送，对端应用的 `send` 就会 `EAGAIN`（非阻塞）或阻塞。**TCP 自带端到端流控，你只需要不"偷偷把数据吞进应用内存"。**

对照第 2 节 `echo_reactor.c` 的末尾：`pending < HIGH_WATER` 才关注 `EPOLLIN`，就是一个最简的高水位阀门。（完整实现常用高/低水位两个阈值形成滞回，避免在阈值附近反复开关。）

### 9.4 应用层流控（超越 TCP）

- 多路复用协议（HTTP/2、gRPC、自定义 RPC）里，一个 TCP 连接承载多个逻辑流，需要**应用层窗口/信用额度（credit）**：接收方告诉发送方"我还能接收 N 字节"，否则一个慢流会堵住整条连接。HTTP/2 的 `WINDOW_UPDATE` 是典型例子。
- **限速/令牌桶**：用定时器周期补充令牌，没有令牌时暂停读写。

### 9.5 连接管理常见攻击与防护（了解）

| 攻击 | 原理 | 防护 |
|---|---|---|
| Slowloris | 慢速发送请求头，占住连接 | 请求头读超时、每 IP 连接数上限 |
| 巨型消息 | 长度前缀写个 4GB | 协议最大长度（见 `frame_decoder.c` 中的 `MAX_MSG`） |
| 半开连接 | 对端消失，没有 FIN/RST | 应用心跳、TCP keepalive（`SO_KEEPALIVE`） |
| 连接风暴 | 大量连接耗尽 fd | 上限 + idle-fd 技巧 + backlog 调优 |

---

## 10. 源码阅读：五个库的阅读地图

> **可信度声明**：这一节的文件名、结构体名、函数名是我凭记忆整理的阅读路线。它们在大版本之间可能有改动。**打开源码后以实际内容为准**；我在不太确定的点上做了"我记得/我印象中"的标注。

### 10.1 阅读方法（通用）

读任何事件库，按这个顺序问五个问题，就不会迷路：
1. **后端抽象**：epoll/kqueue/select 怎么被统一成一组函数？
2. **事件注册表**：fd → 回调 的映射用什么结构（数组下标、哈希、链表）？
3. **一轮循环**：计算 timeout → poll → 分发 I/O → 处理定时器 → 其他任务，具体顺序是什么？
4. **定时器结构**：堆/红黑树/链表/时间轮？
5. **跨线程/信号**：怎么唤醒、怎么处理信号？

### 10.2 Redis `ae`（最小、最适合入门）

- **文件**：`src/ae.c`、`src/ae.h`，后端实现 `ae_epoll.c`、`ae_kqueue.c`、`ae_select.c`、`ae_evport.c`，编译期通过宏选择（我印象中 `ae.c` 里按 `HAVE_EPOLL`/`HAVE_KQUEUE`/`HAVE_EVPORT` 依次判断，最后退到 select）。
- **核心结构**：
  - `aeEventLoop`：持有 `events`（按 fd 直接下标索引的数组！）、`fired`（本轮就绪列表）、时间事件链表头、`stop` 标志、`apidata`（后端私有数据）、`beforesleep`/`aftersleep` 钩子。
  - `aeFileEvent`：`mask`、读回调 `rfileProc`、写回调 `wfileProc`、`clientData`。
  - `aeTimeEvent`：`id`、到期时间、`timeProc`、`finalizerProc`、`clientData`、链表指针。
- **主循环**：`aeMain` 里 `while (!stop) aeProcessEvents(...)`；`aeProcessEvents` 先找最近的时间事件算 timeout，调用后端的 `aeApiPoll`，分发读写回调，最后 `processTimeEvents`。
- **值得体会**：
  - fd 直接当数组下标 → 取回调 O(1)，没有哈希；
  - `beforesleep` 钩子：Redis 在"进入睡眠前"集中做一批事情（比如处理待写出的客户端、AOF 刷盘），这是"loop 阶段钩子"的好例子；
  - 时间事件我印象中是无序链表，找最近的要线性扫描（定时器很少，所以够用）；
  - 有一个"读写顺序反转"的 `AE_BARRIER` 标志（我记得用于保证"先 fsync 再回复"的场景）。
- **与本章对照**：它就是第 3.1 节"单 Reactor 单线程"的教科书实现；`beforesleep` 对应本章第 ⑦ 步的 pending 处理。

### 10.3 nginx event

- **目录**：`src/event/`：`ngx_event.c`（调度）、`ngx_event_timer.c`（定时器）、`ngx_event_accept.c`（接入）、`ngx_event_posted.c`（延后事件队列）、`modules/ngx_epoll_module.c` 等后端。
- **后端抽象**：我记得是一个 `ngx_event_actions_t` 函数表，包含 `add`/`del`/`enable`/`disable`/`add_conn`/`del_conn`/`process_events`/`init`/`done` 等；各后端模块填充它。
- **主流程**：`ngx_process_events_and_timers`：算最近定时器 → 可能抢 `accept_mutex` → `process_events`（即 epoll_wait + 把事件放进"posted 队列"）→ 处理 posted accept 事件 → 释放锁 → 处理 posted 普通事件 → 处理过期定时器。
- **定时器**：红黑树（`ngx_event_timer_rbtree`），接口 `ngx_event_add_timer`、`ngx_event_find_timer`、`ngx_event_expire_timers`。
- **多进程模型**：master 管理多个单线程 worker；每个 worker 一个事件循环。**`accept_mutex`** 用于避免"惊群"和平衡各 worker 的 accept 负担（新内核/`reuseport` 下作用有变化，细节请自行核实）。
- **值得体会**：
  - "posted 队列"：先收集事件、释放 accept 锁，再处理——缩短持锁时间；
  - 事件对象 `ngx_event_t` 里内嵌定时器节点，减少分配；
  - 我印象中 nginx 在 Linux 上默认使用边缘触发（`EPOLLET`），所以回调必须读写到 `EAGAIN`。

### 10.4 libevent

- **核心概念**：`event_base`（一个事件循环）、`event`（一个被监视的事件，可同时包含 fd、信号或定时器）、`event_new`/`event_add`/`event_base_dispatch`/`event_base_loop`。
- **后端**：`struct eventop` 函数表（名字、`init`、`add`、`del`、`dispatch`、`dealloc` 等），实现分布在 `epoll.c`、`select.c`、`poll.c`、`kqueue.c`、`evport.c`、`devpoll.c`、Windows 的 select 实现等。
- **fd→事件映射**：`evmap.c`（按 fd 的 map，以及按信号的 map）。
- **定时器**：最小堆（`minheap-internal.h`）；另有一个"common timeout"优化（大量相同超时时间的事件合并为队列）——我记得有，细节请看 `event.h` 文档。
- **优先级**：活跃事件按优先级放进多个队列，先处理高优先级。
- **信号**：`signal.c` 里的 `evsig_*` 系列，我印象中用 `socketpair` 通知（self-pipe 变体）。
- **衍生组件**：`evbuffer`（缓冲区，链式）、`bufferevent`（把 socket + 缓冲 + 读写回调打包），对照本章第 8 节。
- **多线程**：需要调用 `evthread_use_pthreads()` 之类启用锁；跨线程唤醒用 `event_base_once`/`event_active`/`evthread_make_base_notifiable`（我对确切 API 名的把握一般，请查 `event2/thread.h`）。

### 10.4.1 libev

- **特点**：极简、轻量，没有"event"这个统一对象，而是**多种 watcher**：`ev_io`、`ev_timer`、`ev_periodic`（绝对时间/墙钟，支持时间跳变）、`ev_signal`、`ev_child`、`ev_stat`、`ev_idle`、`ev_prepare`、`ev_check`、`ev_fork`、`ev_async`。
- **主循环**：`ev_run`。结构上依次：fork 处理 → `ev_prepare` 回调 → 提交 fd 变更给后端 → 计算等待时间（取 timer/periodic 最近值）→ 后端 poll → 处理 timers/periodics → `ev_idle` → `ev_check` 回调 → 调用 pending。
- **`prepare`/`check`**：循环"睡眠前/睡眠后"的钩子，与 Redis 的 `beforesleep/aftersleep` 同构。很多"把别的事件系统（如 GLib）接进来"的集成靠它们完成。
- **定时器**：我记得是堆（默认 4 叉堆，有编译选项），细节请看 `ev.c`。
- **`ev_async`**：线程安全唤醒，后端通常靠 `eventfd` 或管道。
- **阅读建议**：它是"一个文件讲完"的风格（`ev.c` 很长，宏很多），先读头文件和文档 `ev.pod`，再读 `ev_run`。

### 10.5 libuv（Node.js 的底层）

- **核心结构**：`uv_loop_t`（循环）、`uv_handle_t`（长期存在的对象：`uv_tcp_t`、`uv_timer_t`、`uv_async_t`、`uv_signal_t`…）、`uv_req_t`（一次性请求：`uv_write_t`、`uv_fs_t`、`uv_getaddrinfo_t`…）。**handle = 长寿的事件源；request = 一次性操作**，这个区分很有教学价值。
- **主循环 `uv_run` 的阶段**（我对阶段顺序的记忆比较确定，对应 Node 事件循环文档里的各 phase）：
  1. 更新循环时间；
  2. **运行到期的定时器**（`uv__run_timers`）；
  3. 处理 pending 回调（上一轮延后的 I/O 回调）；
  4. idle（`uv__run_idle`）；
  5. prepare（`uv__run_prepare`）；
  6. **I/O 轮询**（`uv__io_poll`，Linux 上是 epoll，超时由最近定时器与是否还有活跃 handle 决定）；
  7. check（`uv__run_check`，Node 的 `setImmediate` 就在这一阶段）；
  8. closing 回调（`uv__run_closing_handles`，处理 `uv_close` 的善后）。
  
  运行模式有 `UV_RUN_DEFAULT`、`UV_RUN_ONCE`、`UV_RUN_NOWAIT`。
- **定时器**：最小堆（`heap-inl.h`）。
- **线程池**：`threadpool.c`，默认 4 线程，用于文件系统操作、`getaddrinfo`/`getnameinfo`，以及用户的 `uv_queue_work`。完成后通过 `uv_async` 机制通知循环线程。我记得新版本在 Linux 上对文件 I/O 尝试过使用 `io_uring`，但具体启用状态我不确定，以官方 changelog 为准。
- **`uv_async_t`**：线程安全的 `uv_async_send`，Linux 上我记得基于 `eventfd`。
- **对照本章**：阶段 2、6、7 对应第 1 节 ⑥⑤⑦；线程池 + async 对应第 7 节；"文件 I/O 走线程池"对应第 4 节路线 B。

### 10.6 五个库对照总表

| | Redis `ae` | nginx event | libevent | libev | libuv |
|---|---|---|---|---|---|
| 并发模型 | 单线程循环 | 多进程，每进程单线程循环 | 每个 `event_base` 一个循环，可多线程各自一个 | 每个 `ev_loop` 一个循环 | 单循环为主 + 线程池 |
| fd→回调 | 数组按 fd 下标 | 连接/事件对象 | `evmap` | 按 fd 的数组 | 按 fd 的 watcher |
| 定时器结构 | 无序链表（我印象） | 红黑树 | 最小堆 | 堆（4 叉，我记得） | 最小堆 |
| 后端 | epoll/kqueue/evport/select | epoll/kqueue/… | epoll/kqueue/poll/select/… | epoll/kqueue/poll/select/… | epoll/kqueue/IOCP/… |
| 信号处理 | （自身不做通用封装，我印象） | 信号由 master 处理，通知 worker | `evsig`（socketpair，我印象） | `ev_signal`（pipe/eventfd 通知，我印象） | `uv_signal_t` |
| 跨线程唤醒 | 无（单线程） | 进程间用信号/共享内存 | `event_active` + notify | `ev_async` | `uv_async_send` |
| 带缓冲区抽象 | `sds`/客户端缓冲 | `ngx_buf_t`/chain | `evbuffer` | 无（自己做） | `uv_buf_t` + 自己管理 |

> 此表中带"我印象/我记得"的格子是未验证的记忆，建议你读源码时逐格核对，这本身就是很好的练习。

### 10.7 建议的阅读顺序

1. **Redis `ae`**（约 1000 行，一晚上读完，建立"最小 Reactor"心智模型）；
2. **libuv 的 `uv_run`**（理解"阶段化的事件循环"与"handle/request"）；
3. **libevent 的 `event_base_loop`**（理解后端抽象、优先级、`evbuffer`）；
4. **nginx 的 `ngx_process_events_and_timers`**（理解多进程、posted 队列、accept 互斥）；
5. **libev**（对比"watcher + 钩子"的极简设计）。

---

## 11. 本章小结、自测题与练习

### 11.1 本章要点

1. 事件循环不只是 `epoll_wait`：**时间缓存 → 算 timeout → 等待 → 分发 I/O → 定时器 → pending 队列** 才是完整一轮。
2. **Reactor = 就绪通知 + 应用自己做 I/O**；**Proactor = 提交操作 + 完成通知 + 系统做 I/O**。Linux 上 Proactor 要靠"Reactor 模拟 / 线程池 / io_uring"得到。
3. 线程模型四选一：单线程、+ 线程池、主从、one loop per thread；核心问题是"**连接对象会不会被多线程访问**"。
4. 定时器：堆（通用）、红黑树（nginx）、时间轮（海量、低精度、取消极多）、`timerfd`（融入 epoll）。
5. 信号 → 事件：self-pipe 或 `signalfd`；线程唤醒 → `eventfd`。
6. 应用层缓冲区是非阻塞 I/O 的必需品；`readv`/`writev` + 环形/线性缓冲 + 栈上 extra 是常见组合。
7. **背压 = 不要把压力吞进内存**：高水位停止读，借助 TCP 窗口把压力传回上游。

### 11.2 自测题

1. 为什么 LT 模式下"永远关注 `EPOLLOUT`"会导致 CPU 100%？应该怎么做？
2. 事件循环里为什么要缓存"当前时间"？用 `CLOCK_REALTIME` 会出什么问题？
3. 单 Reactor + 线程池里，worker 线程算完后直接 `write(fd, ...)` 有什么风险？更推荐的做法是什么？
4. 单层时间轮里，`ticks = 11, N = 8` 的定时器 `rounds` 是多少？放在哪一槽？（对照 5.4 的代码验证）
5. self-pipe 的 handler 里为什么要保存/恢复 `errno`？管道为什么必须非阻塞？
6. 用 `signalfd` 之前，为什么必须先 `sigprocmask(SIG_BLOCK, ...)`？
7. 解释"停止关注 `EPOLLIN`"为什么能让对端发送变慢。
8. 为什么说 Asio 在 Linux 上的 socket 异步 I/O 本质上是"用 Reactor 模拟 Proactor"？这种模拟和 `io_uring` 的差异在哪（提示：谁执行了 `read`、缓冲区何时被占用）？

### 11.3 动手练习（由易到难）

1. **改造 `echo_reactor.c`**：加一个"空闲 10 秒自动断开"功能，先用 `timer_heap.c` 的堆，再换成 `timer_wheel.c`。观察两种实现在"1 万个连接都在活跃"时的差异。
2. **给 echo 服务器加优雅退出**：用 `signalfd` 接 `SIGINT/SIGTERM`，收到后停止 accept，等所有连接输出缓冲区发空再退出。
3. **把单 Reactor 改为"单 Reactor + 线程池"**：业务是"把收到的行倒序后回显"，用 `eventfd` 回传结果；注意连接在任务排队期间被关闭的情况（提示：引用计数）。
4. **在 `echo_reactor.c` 里把线性 `out` 换成 `buffers.c` 的环形缓冲区 + `writev`**，并实现高/低水位两个阈值。
5. **阅读 Redis `ae.c`**：画出 `aeProcessEvents` 的流程图，对照本章第 1.2 节标注每一步。

### 11.4 与下一章的衔接

你在第 2 节的 `on_conn` 里已经能感觉到：**一个"读一条请求 → 查一次数据库 → 再回复"的逻辑，在事件驱动里要被切成好几个回调，状态散落在 `conn_t` 的各个字段里**。当业务逻辑变复杂（多步异步、需要重试、需要取消）时，这种写法会迅速变得难以维护。这就是第 7 章的主题：**回调、状态机与"栈撕裂"**——以及它所引出的"协程要解决的核心问题"。

---

## 12. 附：示例代码清单

| 文件 | 对应章节 | 验证情况 |
|---|---|---|
| `echo_reactor.c` | 2 | 编译通过（`-Wall -Wextra`）；Python 客户端测试小消息与 8MB 慢读回显一致 |
| `reuseport_workers.c` | 3.4 | 编译通过；4 线程，12 个连接回显成功 |
| `timer_heap.c` | 5.2 | ASan + UBSan 运行通过（含取消、同时刻到期、空堆） |
| `timer_wheel.c` | 5.4 | ASan + UBSan 运行通过（含取消、整圈、多圈） |
| `timerfd_demo.c` | 5.5 | 运行通过，间隔约 200ms |
| `signal_demo.c` | 6 | 运行通过（self-pipe 与 signalfd 各一次） |
| `eventfd_loop.c` | 7 | 编译通过；TSan 无数据竞争报告 |
| `buffers.c` | 8 | ASan + UBSan 运行通过（含环绕） |
| 4.2 的 `async_read` 草图、`io_uring` 片段 | 4 | **未编译**，仅为说明结构 |

**统一编译命令示例**：

```bash
gcc -O2 -Wall -Wextra -o echo_reactor echo_reactor.c
gcc -O2 -Wall -Wextra -pthread -o eventfd_loop eventfd_loop.c
# 想要更严格的检查：加 -fsanitize=address,undefined（多线程代码用 -fsanitize=thread）
```
