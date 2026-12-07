# 第 8 章 为什么 Redis 快

> 本章涉及一些实现细节（具体数字、源码结构），不同版本会有差异。我会把"原理层面"（基本稳定）和"实现细节"（可能随版本变化）区分开写。需要精确数据时，请以你所用版本的源码或官方文档为准。

常见的说法："Redis 快，因为它是内存数据库。"这只说对了一部分。Redis 快是下面四点共同作用的结果：

1. **内存操作**：没有磁盘 I/O 的瓶颈。
2. **命令执行单线程**：没有锁竞争和线程切换。
3. **I/O 多路复用**：一个线程同时服务大量连接。
4. **高效的底层数据结构**：每种类型都用适合的结构，操作复杂度低。

---

## 8.1 内存操作

### 8.1.1 数量级对比

下面是常见的**数量级**参考（具体数值取决于硬件，仅用于建立直觉）：

| 访问对象 | 典型延迟数量级 |
| --- | --- |
| 内存 | 约 100 纳秒 |
| SSD 随机读 | 约几十到上百微秒 |
| 机械硬盘寻道 | 约毫秒级 |

内存比磁盘快几个数量级。Redis 把数据放内存，读写不用等磁盘。

### 8.1.2 持久化不拖慢主流程

你可能会问：Redis 也会写 RDB/AOF，不是也有磁盘 I/O 吗？

- RDB 由 `fork` 出的**子进程**写盘，主线程不参与。
- AOF 先写到内存缓冲区，`everysec` 模式下由**后台线程**负责 fsync，主线程只做追加。（`always` 模式下每次写命令都要等 fsync，所以会慢。）

所以在合理配置下，磁盘 I/O 不在命令处理的主路径上，这就是第 6 章内容与本章的联系。

---

## 8.2 命令执行的单线程模型

### 8.2.1 先澄清一个常见误解

> "Redis 是单线程的"——这句话**不严谨**。

更准确的说法：**Redis 执行命令的主逻辑是单线程的**（一个线程按顺序取命令、执行、写回结果）。但 Redis 进程里还有别的线程或子进程：

- 后台线程：关闭文件、AOF fsync、`UNLINK` 的异步释放等。
- 子进程：`BGSAVE`、`BGREWRITEAOF`。
- **Redis 6.0 起**：可选的 **I/O 线程**，用来并行处理网络数据的读写（解析、发送），但**命令本身仍然由主线程串行执行**。默认不启用，需要配置 `io-threads`（配置细节随版本有调整，请查对应文档）。

### 8.2.2 为什么单线程反而快

多线程访问共享数据，需要加锁；加锁带来：

- 锁竞争（线程互相等待）
- 线程上下文切换开销
- 死锁风险、代码复杂度

Redis 的瓶颈通常**不在 CPU**，而在内存和网络。命令执行很快（多数是微秒级），单线程就能把一个核心跑满网络处理能力，没必要引入多线程的复杂度。单线程还带来一个重要的**好处**：**每条命令天然原子**，不需要额外加锁——这也是第 5 章事务和 Lua 能"原子"的根基。

### 8.2.3 代价：一条慢命令会卡住所有人

由于命令串行执行，只要有一条命令执行很久，后面所有客户端都在排队。典型"杀手"：

- `KEYS *`：遍历所有 key（O(N)），线上不要用，改用 `SCAN`。
- 对大集合的 `SMEMBERS`、`HGETALL`、`LRANGE 0 -1`。
- 删除大 key 的 `DEL`（改用 `UNLINK`）。
- 执行很久的 Lua 脚本（第 5 章）。

查慢命令：

```
127.0.0.1:6379> CONFIG SET slowlog-log-slower-than 10000   # 超过 10000 微秒（10ms）记录
OK
127.0.0.1:6379> SLOWLOG GET 5
```

### 8.2.4 动手实验：亲眼看到"一个慢命令卡住所有人"

准备一个有大量 key 的实例，然后开两个终端。

终端 1：

```bash
# 写入 100 万个 key（需要几十秒）
for i in $(seq 1 1000000); do echo "SET k:$i v"; done | redis-cli --pipe
```

终端 1 继续（执行慢命令）：

```bash
redis-cli KEYS "*" > /dev/null
```

终端 2（在终端 1 执行 `KEYS` 的同时）：

```bash
redis-cli PING
```

你会发现 `PING` 的响应被拖慢，甚至要等 `KEYS` 完成。这就是单线程的代价。

---

## 8.3 I/O 多路复用

### 8.3.1 要解决什么问题

一台 Redis 要同时服务成千上万个客户端连接。如果每个连接开一个线程，线程数量和切换开销会很大；而如果用一个线程"挨个询问每个连接有没有数据"，又会浪费大量时间。

**I/O 多路复用**：让操作系统帮忙盯着很多连接，**只告诉我"哪些连接现在有事件（可读/可写）"**。线程只处理有事件的连接，其余时间睡觉。

### 8.3.2 常见系统调用

- `select` / `poll`：较老，连接多时效率下降。
- `epoll`（Linux）、`kqueue`（macOS/BSD）：就绪事件通知，连接多时依然高效。

Redis 对这些做了一层封装（源码中的 `ae` 事件库），编译时根据平台选择最合适的实现。

### 8.3.3 事件循环（Event Loop）

Redis 主线程本质是一个循环，每轮做的事情大致是：

```
while (运行中) {
    1. 等待事件（epoll_wait），带超时
    2. 处理"文件事件"：有连接可读 → 读取并解析命令 → 执行 → 把结果写入回复缓冲区
                       有连接可写 → 把回复发出去
    3. 处理"时间事件"：定时任务，如定期删除过期键、统计、主从心跳等
}
```

两类事件：

- **文件事件**：套接字上的读写事件。
- **时间事件**：定时执行的任务（比如第 7 章的定期删除就是通过定时任务驱动的）。

### 8.3.4 用 C 写一个最小的 epoll 事件循环（示意）

如果你熟悉 C，下面的简化代码能帮你理解 Redis 的网络模型。它是一个单线程回显服务器，**仅用于说明原理，省略了错误处理和非阻塞设置，不能用于生产。**

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <sys/epoll.h>
#include <netinet/in.h>

#define MAX_EVENTS 64

int main(void) {
    /* 1. 创建监听套接字 */
    int listen_fd = socket(AF_INET, SOCK_STREAM, 0);
    int opt = 1;
    setsockopt(listen_fd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));

    struct sockaddr_in addr;
    memset(&addr, 0, sizeof(addr));
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_ANY);
    addr.sin_port = htons(6380);
    bind(listen_fd, (struct sockaddr *)&addr, sizeof(addr));
    listen(listen_fd, 128);

    /* 2. 创建 epoll 实例，注册监听套接字 */
    int epfd = epoll_create1(0);
    struct epoll_event ev;
    ev.events = EPOLLIN;
    ev.data.fd = listen_fd;
    epoll_ctl(epfd, EPOLL_CTL_ADD, listen_fd, &ev);

    struct epoll_event events[MAX_EVENTS];

    /* 3. 事件循环 */
    for (;;) {
        int n = epoll_wait(epfd, events, MAX_EVENTS, -1);   /* 阻塞，直到有事件 */
        for (int i = 0; i < n; i++) {
            int fd = events[i].data.fd;

            if (fd == listen_fd) {
                /* 新连接：accept 并加入 epoll 监听 */
                int client_fd = accept(listen_fd, NULL, NULL);
                struct epoll_event cev;
                cev.events = EPOLLIN;
                cev.data.fd = client_fd;
                epoll_ctl(epfd, EPOLL_CTL_ADD, client_fd, &cev);
            } else {
                /* 已有连接可读：读数据、"执行命令"、写回 */
                char buf[1024];
                ssize_t len = read(fd, buf, sizeof(buf));
                if (len <= 0) {
                    epoll_ctl(epfd, EPOLL_CTL_DEL, fd, NULL);
                    close(fd);
                } else {
                    write(fd, buf, (size_t)len);   /* 这里相当于"执行命令并回复" */
                }
            }
        }
    }
    return 0;
}
```

对应关系：

- `epoll_wait` ≈ Redis 事件循环里"等待事件"这一步。
- 新连接 / 可读事件的分支 ≈ Redis 的文件事件处理。
- `write(fd, buf, len)` 那一行，在 Redis 里对应的是"解析命令 → 执行 → 构造回复"。

编译运行（Linux）：

```bash
gcc -o echo_server echo_server.c && ./echo_server
# 另开终端：nc 127.0.0.1 6380，输入文字回车，看到原样返回
```

一个线程，同时服务多个 `nc` 连接——这就是多路复用。

### 8.3.5 一条命令的完整生命周期

```
客户端发送 "SET a 1"
   ↓ 网络
操作系统把数据放入套接字缓冲区，epoll 通知"该连接可读"
   ↓
主线程读取数据，按 RESP 协议解析出命令和参数
   ↓
在命令表中找到 SET 的处理函数，在内存的哈希表里写入
   ↓
把 "+OK\r\n" 放入该连接的回复缓冲区
   ↓
连接可写时，把回复发回客户端
```

整条链路没有磁盘等待、没有锁，所以单个命令耗时通常很短。

---

## 8.4 底层数据结构

命令执行得快，还因为数据结构选得好。Redis 对外是 String、List、Hash、Set、ZSet，对内每种类型会根据数据情况选择不同的底层实现（用 `OBJECT ENCODING key` 可以查看，第 7 章已用过）。

下面是**常见的对应关系**（不同版本会有变化，例如 7.0 起 ziplist 逐步被 listpack 取代）：

| 类型 | 小数据时 | 大数据时 |
| --- | --- | --- |
| String | int / embstr | raw（SDS） |
| List | listpack（旧版 ziplist） | quicklist |
| Hash | listpack（旧版 ziplist） | hashtable |
| Set | intset（纯整数）/ listpack（较新版本） | hashtable |
| ZSet | listpack（旧版 ziplist） | skiplist + hashtable |

### 8.4.1 SDS：Redis 的字符串

Redis 没有直接用 C 的 `char*`，而是自己实现了 **SDS（Simple Dynamic String）**。它记录了字符串的**长度**和**已分配容量**，带来几个好处：

- 获取长度是 O(1)（C 字符串需要遍历到 `\0`，O(N)）。
- 二进制安全：长度显式记录，内容里可以包含 `\0`。
- 减少修改时的内存重新分配（有预分配空间）。
- 避免缓冲区溢出：修改前会检查空间。

用 C 的话来说，大致像这样：

```c
struct sds_like {
    size_t len;     /* 已使用长度 */
    size_t alloc;   /* 已分配容量 */
    char buf[];     /* 实际数据 */
};
```

（真实结构为了省内存有多种头部变体，这里只是示意思路。）

### 8.4.2 哈希表（dict）

Redis 的键空间本身就是一个大哈希表；Hash、Set 类型在数据较大时也用它。

- 查找、插入、删除平均 **O(1)**。
- **冲突处理：** 链地址法（同一个桶里用链表串起来）。
- **渐进式 rehash（重点）：**

  哈希表元素变多时需要扩容，把所有元素重新计算位置迁移到更大的表里。如果数据量巨大，一次性迁移会长时间阻塞单线程。Redis 的做法是：

  1. 同时持有**两张表**（旧表 `ht[0]` 和新表 `ht[1]`）。
  2. 每次对哈希表做增删改查时，**顺带迁移一小部分桶**；后台定时任务也会推进迁移。
  3. rehash 期间，查找会先查旧表、再查新表；新增元素直接放新表。
  4. 迁移完成后，新表变成主表。

  这样把一次大开销"摊"到很多次小操作里，避免一次长卡顿。

  扩容的触发条件大致与"负载因子"（元素数 / 桶数）有关，并受是否正在做 `BGSAVE` 等因素影响（持久化期间会尽量避免扩容，减少写时复制的内存放大，见第 6 章）。具体阈值属于实现细节，我没有逐版本核对，不在此给出精确数字。

### 8.4.3 跳表（skiplist）

跳表用于有序集合（ZSet），支持按分数排序、范围查询。

**直觉：** 有序链表查找要从头走到尾，O(N)。给链表加几层"快速通道"（索引），就能跳着走：

```
第3层:  1 ───────────────────────────▶ 50
第2层:  1 ─────────▶ 20 ───────────▶ 50
第1层:  1 ──▶ 10 ──▶ 20 ──▶ 30 ──▶ 50
```

查找 30 的过程：

1. 从最高层起点出发，下一个是 50，大于 30，**下沉**到第 2 层。
2. 第 2 层下一个是 20，小于 30，**前进**到 20；再下一个是 50，大于 30，**下沉**到第 1 层。
3. 第 1 层下一个是 30，找到。

- 查找、插入、删除的平均复杂度是 **O(log N)**。
- 每个新节点的层数是**随机**决定的（层数越高概率越小），不需要像平衡树那样做复杂的旋转调整，实现简单。
- 范围查询（`ZRANGE`、`ZRANGEBYSCORE`）：先 O(log N) 定位起点，再沿最底层链表顺序走，很适合。

Redis 的 ZSet 在元素较多时，同时使用 **跳表 + 哈希表**：

- 跳表：按分数排序、范围查询。
- 哈希表：O(1) 通过成员名查分数（`ZSCORE`）。

### 8.4.4 紧凑结构：listpack / ziplist、intset

小数据量时，Redis 用一块**连续内存**存放所有元素（listpack/ziplist 用于 List、Hash、ZSet；intset 用于只含整数的 Set）。

- 优点：没有大量指针，**省内存**；连续内存对 CPU 缓存友好。
- 缺点：元素多了，查找和修改要线性扫描、可能整块搬移，效率下降。

所以只在元素少、值小的时候用，超过阈值（第 7 章里的 `hash-max-listpack-entries` 等）就转换成 hashtable/skiplist 等结构。**这是用"小数据线性扫描很快"换"内存占用小"的典型权衡。**

### 8.4.5 quicklist

List 在元素多时用 quicklist：把多个 listpack/ziplist 节点用**双向链表**串起来，兼顾紧凑存储和两端 O(1) 的插入弹出。

### 8.4.6 动手实验：观察编码切换

```
127.0.0.1:6379> ZADD rank 100 alice
(integer) 1
127.0.0.1:6379> OBJECT ENCODING rank
"listpack"                   # 小，用紧凑结构（旧版显示 ziplist）

# 批量添加大量成员后：
127.0.0.1:6379> OBJECT ENCODING rank
"skiplist"                   # 超过阈值，转为跳表
```

可以用脚本添加成员，直到编码变化，同时用 `MEMORY USAGE rank` 观察内存变化。触发转换的具体阈值由 `zset-max-listpack-entries` 等配置决定（旧版是 `zset-max-ziplist-*`）。

---

## 8.5 用 redis-benchmark 感受性能

```bash
redis-benchmark -q -n 100000 -t set,get
```

典型输出会给出每秒请求数（requests per second）。在普通现代机器上，没有 Pipeline 时数量级通常在几万到十几万 QPS，使用 `-P` 开启 Pipeline 后还会大幅上升。**具体数值强烈依赖硬件、网络和配置**，我无法给出一个可信的固定数字，请以你自己机器的测试为准。

对比实验：

```bash
redis-benchmark -q -n 100000 -t set        # 无 pipeline
redis-benchmark -q -n 100000 -t set -P 16  # 每批 16 条，对应第 5 章的 Pipeline
```

观察 QPS 差距，印证第 5 章"网络往返是主要开销"的结论。

---

## 本章小结

| 原因 | 一句话 |
| --- | --- |
| 内存操作 | 数据在内存，持久化由子进程/后台线程负责，不挡主路径 |
| 单线程执行命令 | 无锁、无上下文切换，命令天然原子；代价是慢命令会阻塞所有人 |
| I/O 多路复用 | 一个线程用 epoll 等机制同时服务大量连接 |
| 数据结构 | SDS、渐进式 rehash 的哈希表、跳表、紧凑编码，各取所长 |

**使用建议：** 理解了"快"的原因，也就理解了"怎么变慢"——大 key、O(N) 命令、耗时脚本、内存不足触发 swap，都是在破坏上面某一条。

## 练习

1. 运行 8.3.4 中的 C 代码，用多个 `nc` 连接同时测试。尝试在 `read` 之后加一个 `sleep(5)`，观察其他连接的表现，体会"单线程被一次慢处理阻塞"。
2. 完成 8.2.4 的实验，记录 `PING` 被延迟的时间。
3. 用 `OBJECT ENCODING` 观察 String、List、Hash、Set、ZSet 在小数据和大数据时的编码变化，整理成一张自己的表格，并与 8.4 的表对照。
4. 画出跳表中查找一个元素的过程（可以自己编一组数据），并解释为什么 ZSet 还需要额外的哈希表。
