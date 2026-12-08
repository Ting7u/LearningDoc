# 第 14 章　Future / Promise 与 async/await

> 第四篇 并发工具与异步抽象 · 第 2 章
>
> 上一章的 channel 是"多次、持续"的通信；这一章讲的是"**一次性**的结果占位符"——Future / Promise，以及建立在它之上的 `async/await` 语法。
>
> 本章所有示例都是**纯 C、单文件、能直接编译运行**（gcc + Linux）。文中"运行输出"是真实跑出来的，用一个带**逻辑时钟**的小事件循环，保证每次输出都一样。

---

## 目录

1. 先回答一个问题：为什么需要 Future/Promise
2. 概念分工：Future、Promise、Task、Executor（以及 Reactor、Waker）
3. 两种驱动模型：回调（completion）vs 轮询（poll / Waker）
4. 在 C 中实现 Promise：回调模型（含 `then` 链、`all`/`any`/`race`）
5. 取消语义与 `drop` 语义
6. 在 C 中实现 Future：轮询模型（Waker、手写状态机、`drop`、`join`/`race`）
7. async/await 本质：编译器生成的状态机 + 调度器
8. 几种实现路线对照 & 常见坑
9. 小结与自测

---

## 1. 为什么需要 Future/Promise

异步操作"现在发起、将来才有结果"。最原始的写法是**回调**：

```text
read_file(path, on_done)         // 发起，立即返回
on_done(result)                  // 将来某个时刻被调用
```

回调的问题第 7 章已经讲过（"栈撕裂"：控制流被拆成碎片、错误处理分散、嵌套成"回调地狱"）。Future/Promise 的思路是：**把"将来的结果"变成一个一等公民的值**，函数立即返回这个值，调用者可以保存它、传递它、组合它，而不是被迫在发起的那一刻就决定"完成后做什么"。

```text
Future<T> f = read_file(path);   // 立即返回一个"将来会有 T"的对象
Future<U> g = f.then(parse);     // 组合：f 完成后做 parse
```

这样异步操作就拥有了**可组合性**（`then`、`all`、`race`）、**统一的错误通道**、以及**可以被取消/超时包装**的对象。再往上一步，`async/await` 让组合的代码看起来像同步代码。

---

## 2. 概念分工：Future、Promise、Task、Executor

这几个词在不同语言里被混用，**先把"职责"分清**，换语言时才不会迷路。

| 概念 | 职责 | 一句话 |
|---|---|---|
| **Future**（读端） | 代表"将来才有的值"，消费者用它**取结果 / 注册后续** | 只读 |
| **Promise**（写端） | 生产者用它**兑现（resolve）或拒绝（reject）**一次 | 只写，且只能写一次 |
| **Task** | 已经被**提交给执行器**、有自己的调度状态（是否在队列里、是否完成、可否取消）的"顶层 Future" | 被调度的单位 |
| **Executor（执行器 / 调度器）** | 决定**何时、在哪个线程**运行/轮询 Task | 第 11 章的调度器 |
| **Reactor** | 监听 I/O/定时器事件（epoll/kqueue/io_uring），事件到来时**触发唤醒** | 第 6 章 |
| **Waker** | Reactor 通知 Executor "这个 Task 可以再试一次了"的句柄 | 两者之间的桥 |

关系图：

```text
          创建                        提交
 用户代码 ─────▶ Future ───spawn───▶ Task ─────▶ Executor（就绪队列）
                   ▲                               │ poll
                   │ 兑现/Waker                    ▼
               Reactor ◀──── 注册感兴趣的事件 ──── Future 内部
              (epoll等)
```

各语言的对应关系（我基于这些语言公开文档中的通用约定来写；版本细节请以官方文档为准）：

| 语言 | Future（读端） | Promise（写端） | 是否"懒" |
|---|---|---|---|
| C++ 标准库 | `std::future` | `std::promise`（读写端**分开**） | `std::async` 视策略而定 |
| JavaScript | `Promise` | `resolve/reject` 函数（读写端**合一**） | **急切**：构造时 executor 函数立刻执行 |
| Rust | `Future` trait | 没有统一的 Promise；常见是 `oneshot::channel` 的发送端 | **懒惰**：不 `poll` 就什么都不做 |
| Python asyncio | `Future` / `Task` | `future.set_result()` | 协程对象是懒的，`create_task` 后被调度 |

**"急切 vs 懒惰"是影响深远的差别**：

- 急切（JS）：创建即开始。好处：简单；坏处：很难"先构造、后决定要不要运行"，取消也难做；
- 懒惰（Rust）：只有被 `poll` 才推进，**丢弃（drop）一个没跑完的 Future = 取消它**，天然支持组合子的"取消失败者"（第 6 节会实现）。

---

## 3. 两种驱动模型：回调（completion）vs 轮询（poll / Waker）

这是理解所有异步运行时的**第一性区分**。

### 3.1 回调 / 完成模型（completion-based）

```text
调用者: "请去读文件，读完把结果放到这里，然后调用 cb"
内核/运行时: 自己完成工作
内核/运行时: 完成后调用 cb(result)
```

- 代表：Windows IOCP、Linux io_uring、POSIX AIO、JS Promise 的 `then`、Node.js 回调；
- 驱动方向：**"推"**——工作完成后，由运行时把结果推给你；
- Future/Promise 在这里是 **"回调的包装"**：`then(f)` = 登记一个完成时调用的回调。

### 3.2 轮询 / 就绪模型（readiness / poll-based）

```text
Executor: poll(future)  → 询问"你好了吗？"
Future:   Pending（并登记 waker：好了请叫我） 或 Ready(value)
...某个事件发生，Reactor 调用 waker.wake()...
Executor: 把 Task 放回就绪队列，再次 poll(future)
```

- 代表：Rust 的 `Future::poll` + `Waker`；epoll 的"就绪通知"思想；
- 驱动方向：**"拉"**——执行器决定何时询问；Future 只在被询问时做事；
- 关键契约：**返回 `Pending` 之前，必须保证事件发生时有人会调用 waker**，否则这个 Task 永远不会再被轮询（**丢失唤醒**）。

### 3.3 对比

| | 回调 / completion | 轮询 / poll + Waker |
|---|---|---|
| 谁推进状态 | 运行时调用你的回调 | 执行器反复 `poll` |
| 每个异步操作的状态存哪 | 堆上的回调上下文（`ctx`） | Future 自身（编译器生成的状态机，可以放栈上/内联） |
| 额外分配 | 通常每个操作一次堆分配 | 可以零分配（状态机内联嵌套） |
| 取消 | 需要运行时提供取消接口，**取消本身也是异步的** | 直接 `drop` Future，立即生效 |
| 与 I/O 的天然契合 | io_uring / IOCP（提交—完成） | epoll（就绪） |
| 常见痛点 | 回调生命周期、重入、回调地狱 | 状态机必须固定在内存里（`Pin`）；唤醒契约容易写错 |

> **一个重要的衔接点**：两种模型可以互相转换。完成模型 → 就绪模型：在回调里把结果存起来并调用 `wake()`，`poll` 时发现结果就绪即返回 `Ready`。就绪模型 → 完成模型：让一个 `poll` 循环在后台驱动 Future，完成时调用回调。
>
> 完成模型下"取消"之所以难：io_uring 这类接口里，**内核可能仍在往你给它的缓冲区里写数据**，所以即使你想取消，缓冲区也必须一直活到内核的完成事件到来——取消请求本身就是另一个异步操作，需要等它的完成通知。这也是为什么基于 io_uring 的 Rust 运行时通常要求"缓冲区的所有权交给运行时"。

---

## 4. 在 C 中实现 Promise：回调模型

### 4.1 微型事件循环（逻辑时钟）

先造一个能"让时间流逝"的循环：就绪任务队列 + 按到期时间排序的定时器。时间用**逻辑 tick**，不依赖真实时钟，输出可复现。

```c
// file: aio.h
#ifndef AIO_H
#define AIO_H
#include <stdio.h>
#include <stdlib.h>

typedef void (*job_fn)(void *);
typedef struct job { job_fn fn; void *arg; long due; struct job *next; } job;

static job *ready_h, *ready_t, *timers;
static long now_tick;

static inline void push_ready(job *j) {
    j->next = NULL;
    if (ready_t) ready_t->next = j; else ready_h = j;
    ready_t = j;
}
/* 投递一个"尽快、但不是现在"执行的任务：不会在当前调用栈内被同步执行 */
static inline void loop_post(job_fn fn, void *arg) {
    job *j = malloc(sizeof *j);
    j->fn = fn; j->arg = arg; j->due = 0;
    push_ready(j);
}
/* delay 个 tick 之后执行；到期时间相同的按登记先后（稳定） */
static inline void loop_after(long delay, job_fn fn, void *arg) {
    job *j = malloc(sizeof *j);
    j->fn = fn; j->arg = arg; j->due = now_tick + delay;
    job **pp = &timers;
    while (*pp && (*pp)->due <= j->due) pp = &(*pp)->next;
    j->next = *pp; *pp = j;
}
static inline void loop_run(void) {
    for (;;) {
        while (ready_h) {                         /* 1. 先跑完所有就绪任务 */
            job *j = ready_h;
            ready_h = j->next; if (!ready_h) ready_t = NULL;
            j->fn(j->arg);
            free(j);
        }
        if (!timers) break;                       /* 2. 没有就绪任务、也没有定时器：结束 */
        now_tick = timers->due;                   /* 3. 时间"快进"到最近的定时器 */
        while (timers && timers->due <= now_tick) {
            job *j = timers; timers = j->next;
            push_ready(j);
        }
    }
}
#endif
```

### 4.2 Promise 的数据结构与三条铁律

```text
状态机：  PENDING ──resolve(v)──▶ FULFILLED(v)
             │
             └─────reject(e)────▶ REJECTED(e)
```

1. **只能 settle 一次**：第二次 `resolve/reject` 被忽略（否则两个生产者互相覆盖，结果不确定）。
2. **状态一旦确定就不可变**：所以任何时候登记 `then` 都能拿到同一个结果，包括"晚到"的。
3. **`then` 的回调永远异步执行**（通过 `loop_post`，绝不在 `then()` / `resolve()` 的调用栈内同步调用）。

第 3 条是 Promises/A+ 规范里明确要求的；理由是避免**行为不一致（"Zalgo"）**：如果有时同步、有时异步，调用者无法推理代码的执行顺序，还会引入重入问题（第 15 章）。

引用计数：这里用最朴素的引用计数管理生命周期——创建者持有 1 个引用；`then` 在回调**被派发期间**额外持有 1 个引用；组合子返回的新 promise 由调用者持有。

### 4.3 实现：`then`、`map`、`flatmap`、`all`/`any`/`race`

三个组合子的语义：

| 组合子 | 成功条件 | 失败条件 | JS 里的对应 |
|---|---|---|---|
| `all` | **全部**成功 | **任一**失败（快速失败） | `Promise.all` |
| `any` | **任一**成功 | **全部**失败 | `Promise.any` |
| `race` | 第一个 settle 的是成功 | 第一个 settle 的是失败 | `Promise.race` |

`flatmap`（也叫 `then` 里返回新的 promise 的情形）负责**"展平"**：回调自己又是一个异步操作，返回一个 promise，结果 promise 要等它完成——这就是为什么 JS 里 `then` 返回的 promise 不会出现 `Promise<Promise<T>>`。

```c
// file: promise.h
#ifndef PROMISE_H
#define PROMISE_H
#include "aio.h"

#define ERR_TIMEOUT   1
#define ERR_CANCELLED 2
#define ERR_BOOM      3
static inline const char *errname(int e) {
    switch (e) { case ERR_TIMEOUT: return "TIMEOUT"; case ERR_CANCELLED: return "CANCELLED";
                 case ERR_BOOM: return "BOOM"; default: return "?"; }
}

typedef enum { P_PENDING, P_FULFILLED, P_REJECTED } pstate;
typedef struct promise promise;
typedef void (*settled_fn)(promise *p, void *ud);
typedef struct cont { settled_fn fn; void *ud; struct cont *next; } cont;
struct promise { pstate st; long val; int err; cont *head, *tail; int refs; };

static inline promise *promise_new(void) { promise *p = calloc(1, sizeof *p); p->refs = 1; return p; }
static inline void promise_ref(promise *p) { p->refs++; }
static inline void promise_unref(promise *p) {
    if (--p->refs > 0) return;
    for (cont *c = p->head, *n; c; c = n) { n = c->next; free(c); }   /* 还有人在等却没人兑现：回调永远不会被调用 */
    free(p);
}

/* ---- 派发：回调总是经过事件循环，绝不同步调用 ---- */
typedef struct { promise *p; settled_fn fn; void *ud; } dispatch;
static void run_dispatch(void *a) {
    dispatch *d = a;
    d->fn(d->p, d->ud);
    promise_unref(d->p);
    free(d);
}
static void schedule_cont(promise *p, settled_fn fn, void *ud) {
    dispatch *d = malloc(sizeof *d);
    d->p = p; promise_ref(p); d->fn = fn; d->ud = ud;
    loop_post(run_dispatch, d);
}
static void settle(promise *p, pstate st, long val, int err) {
    if (p->st != P_PENDING) return;                 /* 铁律 1、2：只能 settle 一次 */
    p->st = st; p->val = val; p->err = err;
    cont *c = p->head; p->head = p->tail = NULL;
    while (c) { cont *n = c->next; schedule_cont(p, c->fn, c->ud); free(c); c = n; }
}
static inline void promise_resolve(promise *p, long v)  { settle(p, P_FULFILLED, v, 0); }
static inline void promise_reject(promise *p, int err)  { settle(p, P_REJECTED, 0, err); }

/* 登记回调：已经 settle 的 promise 也一样异步触发（铁律 3） */
static inline void promise_then(promise *p, settled_fn fn, void *ud) {
    if (p->st != P_PENDING) { schedule_cont(p, fn, ud); return; }
    cont *c = malloc(sizeof *c);
    c->fn = fn; c->ud = ud; c->next = NULL;
    if (p->tail) p->tail->next = c; else p->head = c;
    p->tail = c;
}

/* ---- map：f(value) -> value；失败原样向后传播，f 不会被调用 ---- */
typedef struct { long (*f)(long, void *); void *ud; promise *out; } map_ctx;
static void map_cb(promise *p, void *a) {
    map_ctx *m = a;
    if (p->st == P_FULFILLED) promise_resolve(m->out, m->f(p->val, m->ud));
    else                      promise_reject(m->out, p->err);
    promise_unref(m->out); free(m);
}
static inline promise *promise_map(promise *p, long (*f)(long, void *), void *ud) {
    promise *out = promise_new();
    map_ctx *m = malloc(sizeof *m);
    *m = (map_ctx){ f, ud, out }; promise_ref(out);
    promise_then(p, map_cb, m);
    return out;
}

/* ---- flatmap：f(value) -> promise（回调本身又是异步的），结果被"展平" ---- */
typedef struct { promise *(*f)(long, void *); void *ud; promise *out; } fm_ctx;
static void fm_forward(promise *r, void *a) {
    promise *out = a;
    if (r->st == P_FULFILLED) promise_resolve(out, r->val); else promise_reject(out, r->err);
    promise_unref(out);
}
static void fm_cb(promise *p, void *a) {
    fm_ctx *m = a;
    if (p->st == P_FULFILLED) {
        promise *r = m->f(p->val, m->ud);
        promise_then(r, fm_forward, m->out);       /* out 的引用转交给 fm_forward */
        promise_unref(r);
    } else {
        promise_reject(m->out, p->err);
        promise_unref(m->out);
    }
    free(m);
}
static inline promise *promise_flatmap(promise *p, promise *(*f)(long, void *), void *ud) {
    promise *out = promise_new();
    fm_ctx *m = malloc(sizeof *m);
    *m = (fm_ctx){ f, ud, out }; promise_ref(out);
    promise_then(p, fm_cb, m);
    return out;
}

/* ---- all / any / race ---- */
typedef enum { M_ALL, M_ANY, M_RACE } agg_mode;
typedef struct { agg_mode mode; promise *out; int remaining, cbs, total; } agg;
static void agg_cb(promise *p, void *a) {
    agg *g = a; int ok = (p->st == P_FULFILLED);
    switch (g->mode) {
    case M_ALL:
        if (!ok) promise_reject(g->out, p->err);
        else if (--g->remaining == 0) promise_resolve(g->out, g->total);
        break;
    case M_ANY:
        if (ok) promise_resolve(g->out, p->val);
        else if (--g->remaining == 0) promise_reject(g->out, p->err);
        break;
    case M_RACE:
        if (ok) promise_resolve(g->out, p->val); else promise_reject(g->out, p->err);
        break;
    }
    if (--g->cbs == 0) { promise_unref(g->out); free(g); }   /* 最后一个回调负责清理 */
}
static inline promise *promise_combine(agg_mode m, promise **ps, int n) {
    if (n <= 0) abort();                                      /* 空数组的语义各语言不一，这里不支持 */
    promise *out = promise_new();
    agg *g = malloc(sizeof *g);
    *g = (agg){ m, out, n, n, n }; promise_ref(out);
    for (int i = 0; i < n; i++) promise_then(ps[i], agg_cb, g);
    return out;
}
#define promise_all(ps, n)  promise_combine(M_ALL,  ps, n)
#define promise_any(ps, n)  promise_combine(M_ANY,  ps, n)
#define promise_race(ps, n) promise_combine(M_RACE, ps, n)

/* ---- 生产者：定时器兑现 / 拒绝 ---- */
static int trace_timers;
typedef struct { promise *p; long v; int err; } timer_ctx;
static void timer_cb(void *a) {
    timer_ctx *t = a;
    if (trace_timers) printf("    (t=%ld timer for %s fired)\n", now_tick, t->err ? errname(t->err) : "value");
    if (t->err) promise_reject(t->p, t->err); else promise_resolve(t->p, t->v);
    promise_unref(t->p); free(t);                             /* 生产者持有的那个引用 */
}
static inline promise *sleep_value(long delay, long v) {
    promise *p = promise_new(); promise_ref(p);
    timer_ctx *t = malloc(sizeof *t); *t = (timer_ctx){ p, v, 0 };
    loop_after(delay, timer_cb, t);
    return p;
}
static inline promise *fail_after(long delay, int err) {
    promise *p = promise_new(); promise_ref(p);
    timer_ctx *t = malloc(sizeof *t); *t = (timer_ctx){ p, 0, err };
    loop_after(delay, timer_cb, t);
    return p;
}
#endif
```

### 4.4 示例 1：`then` 链、错误传播、"回调永远异步"

```c
// file: ex14_1_chain.c
// build: gcc -std=gnu11 -Wall -Wextra -g -fsanitize=address,undefined ex14_1_chain.c -o ex14_1_chain
#include "promise.h"

static void report(promise *p, void *ud) {
    printf("[t=%ld] %-18s -> ", now_tick, (const char *)ud);
    if (p->st == P_FULFILLED) printf("fulfilled(%ld)\n", p->val);
    else                      printf("rejected(%s)\n", errname(p->err));
}
static long add1(long v, void *ud) { (void)ud; printf("  [map] add1(%ld)\n", v); return v + 1; }
static promise *then_sleep_double(long v, void *ud) {
    (void)ud;
    printf("  [flatmap] got %ld, start another async step (3 ticks)\n", v);
    return sleep_value(3, v * 2);
}

int main(void) {
    puts("--- 1. map / flatmap 链（flatmap 展平嵌套的 promise） ---");
    {
        promise *a = sleep_value(2, 10);
        promise *b = promise_map(a, add1, NULL);
        promise *c = promise_flatmap(b, then_sleep_double, NULL);
        promise_then(a, report, "a");
        promise_then(b, report, "b = a + 1");
        promise_then(c, report, "c = async(b * 2)");
        loop_run();
        promise_unref(a); promise_unref(b); promise_unref(c);
    }

    puts("--- 2. 错误沿链向后传播，中间的 map/flatmap 回调不会被调用 ---");
    {
        now_tick = 0;
        promise *x = fail_after(1, ERR_BOOM);
        promise *y = promise_map(x, add1, NULL);                    /* 不会被调用 */
        promise *z = promise_flatmap(y, then_sleep_double, NULL);   /* 不会被调用 */
        promise_then(z, report, "z");
        loop_run();
        promise_unref(x); promise_unref(y); promise_unref(z);
    }

    puts("--- 3. 对一个已经 settle 的 promise 调 then：回调仍然是异步的 ---");
    {
        now_tick = 0;
        promise *p = promise_new();
        promise_resolve(p, 7);
        promise_then(p, report, "late then");
        puts("  then() 已经返回，但回调还没有执行");
        loop_run();
        promise_unref(p);
    }
    return 0;
}
```

运行输出：

```text
--- 1. map / flatmap 链（flatmap 展平嵌套的 promise） ---
  [map] add1(10)
[t=2] a                  -> fulfilled(10)
  [flatmap] got 11, start another async step (3 ticks)
[t=2] b = a + 1          -> fulfilled(11)
[t=5] c = async(b * 2)   -> fulfilled(22)
--- 2. 错误沿链向后传播，中间的 map/flatmap 回调不会被调用 ---
[t=1] z                  -> rejected(BOOM)
--- 3. 对一个已经 settle 的 promise 调 then：回调仍然是异步的 ---
  then() 已经返回，但回调还没有执行
[t=0] late then          -> fulfilled(7)
```

### 4.5 示例 2：`all` / `any` / `race` 的语义

```c
// file: ex14_2_combinators.c
// build: gcc -std=gnu11 -Wall -Wextra -g -fsanitize=address,undefined ex14_2_combinators.c -o ex14_2_combinators
#include "promise.h"

static void report(promise *p, void *ud) {
    printf("[t=%ld] %-26s -> ", now_tick, (const char *)ud);
    if (p->st == P_FULFILLED) printf("fulfilled(%ld)\n", p->val);
    else                      printf("rejected(%s)\n", errname(p->err));
}
static void drop_all(promise **ps, int n) { for (int i = 0; i < n; i++) promise_unref(ps[i]); }

int main(void) {
    trace_timers = 1;

    puts("--- all：全部成功 ---");
    now_tick = 0;
    { promise *ps[2] = { sleep_value(2, 20), sleep_value(4, 40) };
      promise *r = promise_all(ps, 2); promise_then(r, report, "all([2,4])");
      loop_run(); drop_all(ps, 2); promise_unref(r); }

    puts("--- all：快速失败。注意：其他操作并没有被取消，仍然跑完了 ---");
    now_tick = 0;
    { promise *ps[3] = { sleep_value(3, 30), fail_after(1, ERR_BOOM), sleep_value(5, 50) };
      promise *r = promise_all(ps, 3); promise_then(r, report, "all([3, fail@1, 5])");
      loop_run(); drop_all(ps, 3); promise_unref(r); }

    puts("--- any：第一个成功的胜出（忽略失败） ---");
    now_tick = 0;
    { promise *ps[3] = { fail_after(1, ERR_BOOM), sleep_value(3, 30), sleep_value(2, 20) };
      promise *r = promise_any(ps, 3); promise_then(r, report, "any([fail@1, 3, 2])");
      loop_run(); drop_all(ps, 3); promise_unref(r); }

    puts("--- any：全部失败才失败 ---");
    now_tick = 0;
    { promise *ps[2] = { fail_after(1, ERR_BOOM), fail_after(2, ERR_TIMEOUT) };
      promise *r = promise_any(ps, 2); promise_then(r, report, "any([fail@1, fail@2])");
      loop_run(); drop_all(ps, 2); promise_unref(r); }

    puts("--- race：第一个 settle 的（无论成败）决定结果 ---");
    now_tick = 0;
    { promise *ps[2] = { sleep_value(4, 40), fail_after(2, ERR_TIMEOUT) };
      promise *r = promise_race(ps, 2); promise_then(r, report, "race([4, fail@2])");
      loop_run(); drop_all(ps, 2); promise_unref(r); }
    return 0;
}
```

运行输出：

```text
--- all：全部成功 ---
    (t=2 timer for value fired)
    (t=4 timer for value fired)
[t=4] all([2,4])                 -> fulfilled(2)
--- all：快速失败。注意：其他操作并没有被取消，仍然跑完了 ---
    (t=1 timer for BOOM fired)
[t=1] all([3, fail@1, 5])        -> rejected(BOOM)
    (t=3 timer for value fired)
    (t=5 timer for value fired)
--- any：第一个成功的胜出（忽略失败） ---
    (t=1 timer for BOOM fired)
    (t=2 timer for value fired)
[t=2] any([fail@1, 3, 2])        -> fulfilled(20)
    (t=3 timer for value fired)
--- any：全部失败才失败 ---
    (t=1 timer for BOOM fired)
    (t=2 timer for TIMEOUT fired)
[t=2] any([fail@1, fail@2])      -> rejected(TIMEOUT)
--- race：第一个 settle 的（无论成败）决定结果 ---
    (t=2 timer for TIMEOUT fired)
[t=2] race([4, fail@2])          -> rejected(TIMEOUT)
    (t=4 timer for value fired)
```

注意第二段：`all` 在 t=1 就失败了，但 t=3、t=5 的定时器**仍然触发**——**没有任何东西取消"失败者"**。这就是回调/Promise 模型里的一个基本事实：**组合子只决定"结果是什么"，不决定"其余工作要不要停"**。下一节专门讲这个。

---

## 5. 取消语义与 `drop` 语义

### 5.1 为什么取消是个独立的难题

一个异步操作启动之后，它占用着：内存、文件描述符、定时器、对方服务器上的资源，甚至在做有副作用的事（写文件、扣款）。**"结果我不要了"并不等于"操作可以立刻消失"**。要回答的问题是：

1. **谁**能取消？（调用者 / 超时 / 父任务结束）
2. **什么时候**生效？（立即 / 下一个检查点 / 等当前步骤完成）
3. 已经做完的**副作用怎么办**？（回滚？补偿？忽略？）
4. 取消和**正常完成**同时发生怎么办？（竞态，第 15 章）

### 5.2 各语言的取消模型

| 语言/框架 | 取消方式 | 性质 |
|---|---|---|
| JavaScript `Promise` | **Promise 本身没有取消**；约定使用 `AbortController` / `AbortSignal`，由具体 API（如 `fetch`）自己响应 | 协作式，靠约定 |
| Python asyncio | `task.cancel()`：在任务下一个 `await` 处注入 `CancelledError`；任务可以捕获，但**应该重新抛出** | 协作式，在 await 点生效 |
| Rust | **`drop` Future 即取消**：运行停在最后一个 `.await`，之后只有析构函数会运行 | 立即、强制，但只能停在 await 点 |
| Go（无 Future） | `context.Context`：函数自己检查 `ctx.Done()` | 协作式 |
| C# | `CancellationToken`：协作式检查 | 协作式 |

共同规律：**真正能"在任意位置立刻终止"的取消几乎不存在**——能停的位置只有"挂起点"，且需要被取消的一方配合（至少是释放资源）。

### 5.3 `drop` 语义：取消 = 析构

在"懒惰 + 轮询"的模型里，一个 Future 就是一个**拥有资源的对象**（它的状态机里存着子 Future、缓冲区、定时器登记……）。取消它就是**销毁它**，销毁时必须：

1. 释放持有的资源（内存、fd）；
2. **从 Reactor/定时器里注销自己**（否则事件到来时会回调一个已经不存在的对象——**悬垂回调**，见第 15 章）；
3. 递归销毁当前挂起点上活着的子 Future（**取消沿着 await 链向下传播**）；
4. 不再回调任何人。

> 这也是 Rust 里"**取消安全（cancel safety）**"这个概念的来源：如果一个 Future 在 await 点之间已经把某些数据从资源里"取出来了"，而后面还没来得及处理，此时被 `drop`，数据就丢了。写 `select!` 时必须知道每个分支的 Future 被丢弃时是否安全。

### 5.4 示例 3：用"取消令牌"实现带超时的操作

Promise 模型里没有 `drop`，所以我们用**协作式取消令牌**：操作在每一步检查令牌；超时发生时设置令牌。对比"不取消"的版本，观察浪费的工作。

```c
// file: ex14_3_cancel.c
// build: gcc -std=gnu11 -Wall -Wextra -g -fsanitize=address,undefined ex14_3_cancel.c -o ex14_3_cancel
#include "promise.h"

typedef struct { int cancelled; } cancel_token;

/* 一个"分 total 步、每步耗时 1 tick"的操作，每一步开始前检查令牌 */
typedef struct { promise *p; cancel_token *tok; int step, total; } op_ctx;
static void op_step(void *a) {
    op_ctx *o = a;
    if (o->tok && o->tok->cancelled) {
        printf("[t=%ld] op: 看到取消令牌（已完成 %d/%d 步），停止并释放资源\n", now_tick, o->step, o->total);
        promise_reject(o->p, ERR_CANCELLED);
        promise_unref(o->p); free(o); return;
    }
    if (o->step == o->total) {
        printf("[t=%ld] op: 全部完成\n", now_tick);
        promise_resolve(o->p, o->total * 100);
        promise_unref(o->p); free(o); return;
    }
    printf("[t=%ld] op: 第 %d/%d 步\n", now_tick, ++o->step, o->total);
    loop_after(1, op_step, o);
}
static promise *start_op(int total, cancel_token *tok) {
    promise *p = promise_new(); promise_ref(p);
    op_ctx *o = malloc(sizeof *o); *o = (op_ctx){ p, tok, 0, total };
    loop_after(1, op_step, o);
    return p;
}

/* 超时：race(op, 定时失败)；如果超时胜出且有令牌，则设置令牌 */
static void on_race_done(promise *r, void *ud) {
    cancel_token *tok = ud;
    if (tok && r->st == P_REJECTED && r->err == ERR_TIMEOUT) {
        printf("[t=%ld] 超时胜出 -> 设置取消令牌\n", now_tick);
        tok->cancelled = 1;
    }
}
static promise *with_timeout(promise *op, long ticks, cancel_token *tok) {
    promise *to = fail_after(ticks, ERR_TIMEOUT);
    promise *arr[2] = { op, to };
    promise *r = promise_race(arr, 2);
    promise_then(r, on_race_done, tok);
    promise_unref(to);
    return r;
}

static void report(promise *p, void *ud) {
    printf("[t=%ld] 调用者收到结果：%s -> ", now_tick, (const char *)ud);
    if (p->st == P_FULFILLED) printf("fulfilled(%ld)\n", p->val); else printf("rejected(%s)\n", errname(p->err));
}

static void scenario(const char *title, int use_cancel, int op_steps, long timeout) {
    printf("--- %s ---\n", title);
    now_tick = 0;
    cancel_token tok = { 0 };
    promise *op = start_op(op_steps, use_cancel ? &tok : NULL);
    promise *r  = with_timeout(op, timeout, use_cancel ? &tok : NULL);
    promise_then(r, report, (void *)title);
    loop_run();
    promise_unref(op); promise_unref(r);
}

int main(void) {
    scenario("A. 超时但不取消（浪费）", 0, 6, 3);
    scenario("B. 超时并协作式取消",     1, 6, 3);
    scenario("C. 在超时之前正常完成",   1, 2, 10);
    return 0;
}
```

运行输出：

```text
--- A. 超时但不取消（浪费） ---
[t=1] op: 第 1/6 步
[t=2] op: 第 2/6 步
[t=3] op: 第 3/6 步
[t=3] 调用者收到结果：A. 超时但不取消（浪费） -> rejected(TIMEOUT)
[t=4] op: 第 4/6 步
[t=5] op: 第 5/6 步
[t=6] op: 第 6/6 步
[t=7] op: 全部完成
--- B. 超时并协作式取消 ---
[t=1] op: 第 1/6 步
[t=2] op: 第 2/6 步
[t=3] op: 第 3/6 步
[t=3] 超时胜出 -> 设置取消令牌
[t=3] 调用者收到结果：B. 超时并协作式取消 -> rejected(TIMEOUT)
[t=4] op: 看到取消令牌（已完成 3/6 步），停止并释放资源
--- C. 在超时之前正常完成 ---
[t=1] op: 第 1/2 步
[t=2] op: 第 2/2 步
[t=3] op: 全部完成
[t=3] 调用者收到结果：C. 在超时之前正常完成 -> fulfilled(200)
```

读输出要注意三点：

1. **A**：调用者在 t=3 就收到 `rejected(TIMEOUT)`，但操作继续跑到 t=7 才结束——**结果已经没人要了，资源却还在被消耗**。
2. **B**：令牌在 t=3 超时之后才被设置，而 op 在 t=3 这一刻已经又走了一步；它在 t=4 的检查点才看到取消。**取消不是瞬间生效的**——这个延迟取决于检查点的间隔。
3. **C**：操作在超时之前完成，超时定时器随后触发（`race` 已经 settle，被忽略），令牌从未被设置。**注意：这里存在一个竞态窗口**——如果"完成"和"超时"几乎同时发生，两边都认为自己赢了，结果就是"操作其实完成了，调用者却被告知超时"。副作用（比如已经扣款）无法撤销。这类问题需要用原子状态机（`PENDING → COMPLETED | CANCELLED`，只有一个能 CAS 成功）解决，见第 15 章。

---

## 6. 在 C 中实现 Future：轮询模型

现在换一种风格——**Rust 风格的轮询模型**：Future 就是一个带 `poll` 函数的结构体；`poll` 返回 `READY` 或 `PENDING`；返回 `PENDING` 前必须把 `waker` 登记到某个事件源。

### 6.1 设计

```text
fut      { poll(self, waker) -> READY|PENDING ; drop(self) ; output }
task     { 根 future ; 是否在就绪队列 ; 是否完成 ; 是否已被 drop }
waker    { 指向 task }    waker_wake(w): 若 task 不在队列里就放进就绪队列
timer    { 到期时间 ; waker }    到期时：waker_wake
executor { 就绪队列 ; 定时器链表 }   循环：取任务 → poll → (PENDING 就等待下一次唤醒)
```

关键设计点（对应前面的概念表）：

- **Reactor** 在这里就是 `timer` 链表：到点了就调用登记的 waker；
- **Waker 是幂等的**：任务已经在队列里时重复唤醒不会重复入队（"合并唤醒"）；
- **每次返回 `PENDING` 都要重新登记 waker**：因为这次 `poll` 传入的 waker 可能和上次不同（任务可能被迁移到别的执行器/线程）；
- **定时器节点内嵌在 Future 里**（侵入式链表）：这样 `drop` 一个 Future 时能 O(1) 把它从定时器里摘掉。

### 6.2 完整实现与示例

示例里包含：

1. `sleep_fut`：叶子 Future；
2. `add_later`：**手写状态机**，等价于 `async fn add_later() { x = sleep(2).await; y = sleep(3).await; return x + y; }`；
3. `add_later2`：用 `ASYNC_BEGIN / AWAIT / ASYNC_END` 宏写的同一个函数，看起来就像 async 函数，展开后就是 `switch` 状态机；
4. `join2`（等价于 `all`）和 `race2`（等价于 `race`）：**轮询模型里组合子就是"依次 poll 子 Future"**；
5. `drop`：演示取消后定时器被摘除，执行器因而提前结束。

```c
// file: ex14_4_poll.c
// build: gcc -std=gnu11 -Wall -Wextra -g -fsanitize=address,undefined ex14_4_poll.c -o ex14_4_poll
#include <stdio.h>
#include <stdlib.h>

typedef enum { POLL_PENDING, POLL_READY } poll_t;
typedef struct fut  fut;
typedef struct task task;
typedef struct { task *t; } waker;

struct fut { poll_t (*poll)(fut *self, waker cx); void (*drop)(fut *self); long output; };

/* ======================= 执行器 + Reactor(定时器) ======================= */
struct task { fut *root; const char *name; int queued, done, dropped; task *next; };
static task *rq_h, *rq_t;
static long now;

static void waker_wake(waker w) {
    task *t = w.t;
    if (t->done || t->dropped || t->queued) return;     /* 已结束/已取消/已在队列：合并唤醒 */
    t->queued = 1; t->next = NULL;
    if (rq_t) rq_t->next = t; else rq_h = t;
    rq_t = t;
}

typedef struct timer { long due; waker w; int armed; struct timer *next, **prevp; } timer;
static timer *timers;
static void timer_cancel(timer *t) {
    if (!t->armed) return;
    *t->prevp = t->next;
    if (t->next) t->next->prevp = t->prevp;
    t->armed = 0;
}
static void timer_arm(timer *t, long due, waker w) {
    timer_cancel(t);
    t->due = due; t->w = w; t->armed = 1;
    timer **pp = &timers;
    while (*pp && (*pp)->due <= due) pp = &(*pp)->next;
    t->next = *pp; if (*pp) (*pp)->prevp = &t->next;
    *pp = t; t->prevp = pp;
}

static void spawn(task *t, fut *f, const char *name) {
    *t = (task){ .root = f, .name = name };
    waker_wake((waker){ t });
}
static void task_drop(task *t) {                         /* 取消 = 销毁 Future 树 */
    if (t->done || t->dropped) return;
    t->dropped = 1;
    t->root->drop(t->root);
    printf("[t=%ld] task %s dropped\n", now, t->name);
}
static void executor_run(void) {
    for (;;) {
        task *t;
        while ((t = rq_h)) {
            rq_h = t->next; if (!rq_h) rq_t = NULL;
            t->queued = 0;
            if (t->done || t->dropped) continue;
            printf("[t=%ld] poll  %s\n", now, t->name);
            if (t->root->poll(t->root, (waker){ t }) == POLL_READY) {
                t->done = 1;
                printf("[t=%ld] task %s READY, output=%ld\n", now, t->name, t->root->output);
            }
        }
        if (!timers) break;
        now = timers->due;                                /* 逻辑时间快进到最近的定时器 */
        while (timers && timers->due <= now) {
            timer *tm = timers; timer_cancel(tm);
            waker_wake(tm->w);
        }
    }
}

/* ======================= 叶子 Future：sleep ======================= */
typedef struct { fut base; long delay, deadline; int started; timer tm; } sleep_fut;
static poll_t sleep_poll(fut *f, waker cx) {
    sleep_fut *s = (sleep_fut *)f;
    if (!s->started) { s->deadline = now + s->delay; s->started = 1; }
    if (now >= s->deadline) { s->base.output = s->delay; return POLL_READY; }
    timer_arm(&s->tm, s->deadline, cx);                  /* 每次 PENDING 都重新登记 waker */
    return POLL_PENDING;
}
static void sleep_drop(fut *f) { timer_cancel(&((sleep_fut *)f)->tm); }
static void sleep_init(sleep_fut *s, long d) {
    *s = (sleep_fut){ .delay = d };
    s->base.poll = sleep_poll; s->base.drop = sleep_drop;
}

/* ======================= 手写状态机：add_later ======================= */
/*   async fn add_later() -> long { let x = sleep(2).await; let y = sleep(3).await; x + y }   */
typedef struct { fut base; int state; sleep_fut s1, s2; long x, y; } add_later;
static poll_t add_later_poll(fut *f, waker cx) {
    add_later *s = (add_later *)f;
    switch (s->state) {
    case 0:                                               /* 起始状态 */
        sleep_init(&s->s1, 2); s->state = 1;
        /* fall through */
    case 1:                                               /* 挂起点 1：await sleep(2) */
        if (s->s1.base.poll(&s->s1.base, cx) == POLL_PENDING) return POLL_PENDING;
        s->x = s->s1.base.output;
        sleep_init(&s->s2, 3); s->state = 2;
        /* fall through */
    case 2:                                               /* 挂起点 2：await sleep(3) */
        if (s->s2.base.poll(&s->s2.base, cx) == POLL_PENDING) return POLL_PENDING;
        s->y = s->s2.base.output;
        s->base.output = s->x + s->y; s->state = 3;
        return POLL_READY;
    default:                                              /* 完成之后又被 poll：违反契约 */
        fprintf(stderr, "panic: future polled after completion\n"); abort();
    }
}
static void add_later_drop(fut *f) {                      /* 只销毁"当前挂起点上活着的"子 Future */
    add_later *s = (add_later *)f;
    if (s->state == 1) s->s1.base.drop(&s->s1.base);
    else if (s->state == 2) s->s2.base.drop(&s->s2.base);
}
static void add_later_init(add_later *s) {
    *s = (add_later){0}; s->base.poll = add_later_poll; s->base.drop = add_later_drop;
}

/* ======================= 宏版本：看起来像 async/await ======================= */
#define ASYNC_BEGIN(s)  switch ((s)->state) { case 0:
#define AWAIT(s, sub)   (s)->state = __LINE__; __attribute__((fallthrough)); case __LINE__: \
                        if ((sub)->poll((sub), cx) == POLL_PENDING) return POLL_PENDING
#define ASYNC_RETURN(s, v) do { (s)->base.output = (v); (s)->state = -1; return POLL_READY; } while (0)
#define ASYNC_END(s)    default: fprintf(stderr, "panic: polled after completion\n"); abort(); }

typedef struct { fut base; int state; sleep_fut s1, s2; long x, y; } add_later2;
static poll_t add_later2_poll(fut *f, waker cx) {
    add_later2 *s = (add_later2 *)f;
    ASYNC_BEGIN(s)
        sleep_init(&s->s1, 2);
        AWAIT(s, &s->s1.base);
        s->x = s->s1.base.output;
        sleep_init(&s->s2, 3);
        AWAIT(s, &s->s2.base);
        s->y = s->s2.base.output;
        ASYNC_RETURN(s, s->x + s->y);
    ASYNC_END(s)
}
static void add_later2_drop(fut *f) {
    add_later2 *s = (add_later2 *)f;
    if (s->s1.tm.armed) s->s1.base.drop(&s->s1.base);
    if (s->s2.tm.armed) s->s2.base.drop(&s->s2.base);
}

/* ======================= 组合子：join2 / race2 ======================= */
typedef struct { fut base; fut *a, *b; int a_done, b_done; } join2;
static poll_t join2_poll(fut *f, waker cx) {
    join2 *j = (join2 *)f;
    if (!j->a_done && j->a->poll(j->a, cx) == POLL_READY) j->a_done = 1;
    if (!j->b_done && j->b->poll(j->b, cx) == POLL_READY) j->b_done = 1;   /* 两个子 Future 共用同一个 waker */
    if (j->a_done && j->b_done) { j->base.output = j->a->output + j->b->output; return POLL_READY; }
    return POLL_PENDING;
}
static void join2_drop(fut *f) {
    join2 *j = (join2 *)f;
    if (!j->a_done) j->a->drop(j->a);
    if (!j->b_done) j->b->drop(j->b);
}
typedef struct { fut base; fut *a, *b; } race2;
static poll_t race2_poll(fut *f, waker cx) {
    race2 *r = (race2 *)f;
    if (r->a->poll(r->a, cx) == POLL_READY) { r->base.output = r->a->output; r->b->drop(r->b); return POLL_READY; }
    if (r->b->poll(r->b, cx) == POLL_READY) { r->base.output = r->b->output; r->a->drop(r->a); return POLL_READY; }
    return POLL_PENDING;
}
static void race2_drop(fut *f) { race2 *r = (race2 *)f; r->a->drop(r->a); r->b->drop(r->b); }

/* 控制者：先 sleep，然后 drop 另一个 task（演示外部取消） */
typedef struct { fut base; int state; sleep_fut s; task *victim; } canceller;
static poll_t canceller_poll(fut *f, waker cx) {
    canceller *c = (canceller *)f;
    if (c->state == 0) { sleep_init(&c->s, 3); c->state = 1; }
    if (c->s.base.poll(&c->s.base, cx) == POLL_PENDING) return POLL_PENDING;
    task_drop(c->victim);
    return POLL_READY;
}
static void noop_drop(fut *f) { (void)f; }

static void reset(void) { now = 0; rq_h = rq_t = NULL; timers = NULL; }

int main(void) {
    puts("=== 1. 手写状态机 add_later：poll 次数 = 唤醒次数，不是忙等 ===");
    { reset(); add_later a; add_later_init(&a); task t; spawn(&t, &a.base, "add_later");
      executor_run(); }

    puts("=== 2. 宏版本（async/await 风格）：行为完全一致 ===");
    { reset(); add_later2 a = {0}; a.base.poll = add_later2_poll; a.base.drop = add_later2_drop;
      task t; spawn(&t, &a.base, "add_later2"); executor_run(); }

    puts("=== 3. join2(sleep 2, sleep 5)：全部完成才 READY ===");
    { reset(); sleep_fut s1, s2; sleep_init(&s1, 2); sleep_init(&s2, 5);
      join2 j = { .a = &s1.base, .b = &s2.base }; j.base.poll = join2_poll; j.base.drop = join2_drop;
      task t; spawn(&t, &j.base, "join2"); executor_run(); }

    puts("=== 4. race2(sleep 2, sleep 5)：赢家完成时，输家被 drop(取消)，其定时器被摘除 ===");
    { reset(); sleep_fut s1, s2; sleep_init(&s1, 2); sleep_init(&s2, 5);
      race2 r = { .a = &s1.base, .b = &s2.base }; r.base.poll = race2_poll; r.base.drop = race2_drop;
      task t; spawn(&t, &r.base, "race2"); executor_run();
      printf("    执行器在 t=%ld 就结束了（若输家没被取消，要等到 t=5）\n", now); }

    puts("=== 5. 外部取消：t=3 时 drop 掉 add_later，其挂起点上的 sleep 定时器被摘除 ===");
    { reset(); add_later a; add_later_init(&a); task victim; spawn(&victim, &a.base, "victim");
      canceller c = {0}; c.base.poll = canceller_poll; c.base.drop = noop_drop; c.victim = &victim;
      task ctl; spawn(&ctl, &c.base, "canceller"); executor_run();
      printf("    victim.done=%d victim.dropped=%d，定时器链表为空=%d\n", victim.done, victim.dropped, timers == NULL); }
    return 0;
}
```

运行输出：

```text
=== 1. 手写状态机 add_later：poll 次数 = 唤醒次数，不是忙等 ===
[t=0] poll  add_later
[t=2] poll  add_later
[t=5] poll  add_later
[t=5] task add_later READY, output=5
=== 2. 宏版本（async/await 风格）：行为完全一致 ===
[t=0] poll  add_later2
[t=2] poll  add_later2
[t=5] poll  add_later2
[t=5] task add_later2 READY, output=5
=== 3. join2(sleep 2, sleep 5)：全部完成才 READY ===
[t=0] poll  join2
[t=2] poll  join2
[t=5] poll  join2
[t=5] task join2 READY, output=7
=== 4. race2(sleep 2, sleep 5)：赢家完成时，输家被 drop(取消)，其定时器被摘除 ===
[t=0] poll  race2
[t=2] poll  race2
[t=2] task race2 READY, output=2
    执行器在 t=2 就结束了（若输家没被取消，要等到 t=5）
=== 5. 外部取消：t=3 时 drop 掉 add_later，其挂起点上的 sleep 定时器被摘除 ===
[t=0] poll  victim
[t=0] poll  canceller
[t=2] poll  victim
[t=3] poll  canceller
[t=3] task victim dropped
[t=3] task canceller READY, output=0
    victim.done=0 victim.dropped=1，定时器链表为空=1
```

逐段解读：

1. **段 1/2**：只有 3 次 `poll`（t=0、t=2、t=5）。执行器**不是**每个 tick 都轮询，而是只在"被唤醒"时才轮询——这正是 Waker 的价值。段 2 的宏版本与手写版本逐行一致。
2. **段 3**：`join2` 的第一次 `poll` 会同时启动两个子 Future 并让它们共用**同一个 waker**；任意一个定时器触发，都会重新 `poll` 整个 `join2`（已完成的子 Future 不会重复 `poll`，所以用 `a_done/b_done` 标记）。
3. **段 4**：`race2` 的赢家完成时，**输家立即被 `drop`，它的定时器被摘除**，所以执行器在 t=2 就结束，而不是白等到 t=5。对照第 4 节示例 2 里 `race` 的"输家照跑不误"——这就是"drop 即取消"相对于"回调模型"的优势。
4. **段 5**：外部 `drop` 之后，`victim` 当前挂起点（状态 1 的 `sleep`）的定时器被摘除，没有任何东西会再去唤醒它。**如果 `sleep_drop` 漏掉 `timer_cancel`，到点后定时器会对一个已销毁的任务调用 waker——悬垂唤醒。** 我们的 `waker_wake` 里用 `dropped` 标志做了兜底，但那只是因为演示里的 `task` 对象没有被释放；在真实运行时中，Waker 必须**持有任务的引用计数**才能保证安全。

### 6.3 轮询模型里必须遵守的契约

| 契约 | 违反的后果 |
|---|---|
| 返回 `PENDING` 之前必须已把 waker 登记到会触发它的事件源 | **丢失唤醒**：任务永远睡着 |
| 每次返回 `PENDING` 都重新登记（可能换了 waker） | 唤醒了旧 waker，新执行器收不到 |
| `READY` 之后不得再次 `poll` | 状态机已经"走完"，行为未定义（Rust 里通常 panic） |
| `poll` 内不得长时间阻塞 | 饿死同一线程上所有其他任务（协作式调度） |
| 第一次 `poll` 之后，Future 不得**移动**（`Pin`） | 状态机内部存在指针（如 `join2` 指向子 Future），移动后变成悬垂指针 |
| `drop` 必须注销所有外部登记 | 悬垂回调 / 悬垂唤醒 |

最后一条 `Pin` 值得多说一句：在 C 里没有人替你检查，你**必须保证**"已经被 poll 过的 Future 不会被 memcpy 到别处"。`join2` 里存的是子 Future 的**指针**，如果 `s1` 被挪动，指针就悬空了。Rust 的 `Pin<&mut T>` 就是把这条规则做成了类型系统的一部分。

---

## 7. async/await 本质：编译器生成的状态机 + 调度器

### 7.1 一句话

> `async fn` 是语法糖：编译器把函数**改写成一个实现了 poll 的状态机结构体**；`await` 是"**poll 子 Future，如果 Pending 就保存状态并把 Pending 向上返回**"；真正让它动起来的是 **Executor（反复 poll）+ Reactor（触发 Waker）**。

### 7.2 改写规则（上面示例 `add_later` 就是手工做了一遍）

| 源码里的东西 | 变成 |
|---|---|
| 函数的**参数**和**跨越 await 仍然活着的局部变量** | 状态机结构体的**字段**（`x`、`y`） |
| **每个 `await`** | 一个 `case` 标号 + 一个存放子 Future 的字段 |
| `await expr` | `state = N; case N: if (poll(sub) == PENDING) return PENDING;` |
| `return v` | 写入 `output`，`state = DONE`，返回 `READY` |
| 局部变量不跨越 await | 仍然是 `poll` 函数里的**普通栈变量**，不进结构体 |
| 调用一个 `async fn` | **只构造状态机，不运行任何代码**（懒） |
| `await` 一个 `async fn` 的结果 | 子状态机作为字段**内联**进外层状态机（无额外堆分配） |
| 被取消（drop） | 按当前 `state` 销毁**该状态下活着的**字段 |
| 整个状态机的大小 | 约等于"所有挂起点中，同时活着数据的最大值"（Rust 用枚举布局做到这一点；我们的 C 示例为简单起见把所有字段都放进去了） |
| 递归 `async fn` | 状态机大小无法静态确定 → 必须把递归的子 Future **装箱（堆分配）** |

### 7.3 宏背后的 trick

```c
#define AWAIT(s, sub)  (s)->state = __LINE__; case __LINE__: \
                       if ((sub)->poll((sub), cx) == POLL_PENDING) return POLL_PENDING
```

- `__LINE__` 是每个挂起点天然唯一的整数，直接当 `case` 标号；
- `case` 标号可以**跳进**一个 `switch` 里任意位置（包括嵌套的 `if`/循环），所以"下次 poll 从上次返回的地方继续"就成立了；
- 限制：**在挂起点之间，不能依赖栈上的局部变量**（`poll` 返回后栈帧就没了）——所以跨越 `AWAIT` 的变量必须写进结构体，这和编译器做的分析完全对应；
- 同一个 `switch` 里不能在 `AWAIT` 之间声明带初始化的局部变量（会跳过初始化），这是宏版本比编译器版本更脆弱的地方。

> 这与第 10 章的无栈协程实现是同一种技术。区别只是接口：无栈协程通常提供 `resume()`，这里提供的是 `poll(waker)`，多了"登记唤醒"这一层，使得它能被一个通用执行器驱动。

### 7.4 `await` 之后发生了什么：一次完整的调用链

```text
spawn(task)                                  执行器把 Task 放进就绪队列
executor: poll(task.root = add_later)        进入 state 0 → 构造 s1 → 落入 state 1
  add_later.poll → s1.poll                   sleep：deadline 未到，登记 (timer, waker)，返回 PENDING
  add_later 返回 PENDING                     "挂起"：什么也不保存在栈上，状态都在结构体里
executor: 就绪队列空了，没事做 → 问 Reactor 要事件
Reactor: 定时器到期 → waker_wake(task)       Task 回到就绪队列
executor: poll(task.root) again              switch(state) 跳到 case 1
  add_later.poll → s1.poll → READY           继续执行 await 之后的代码
  ...
```

**"挂起"这件事，在编译器看来就是 `return PENDING`；"恢复"就是再调用一次 `poll` 并 `switch` 跳回去。** 没有任何栈切换——这就是无栈协程比有栈协程（第 9 章）省内存的根本原因，也是它"函数着色"（`async` 会传染）的根本原因：一个普通函数没法 `return PENDING` 给调用者。

---

## 8. 几种实现路线对照 & 常见坑

### 8.1 在 C 里实现 Future/Promise 的三条路线

| 路线 | 核心 | 优点 | 缺点 | 本章对应 |
|---|---|---|---|---|
| ① 回调 + Promise 对象 | `then` 登记回调，settle 时由事件循环派发 | 简单，贴近 JS 心智模型 | 每个操作堆分配；取消靠约定；回调生命周期要手工管 | 第 4、5 节 |
| ② 轮询 + Waker + 手写/宏状态机 | `poll` + `waker` + 状态机 | 零分配可能、`drop` 即取消、组合子很自然 | 代码机械，状态机易写错；`Pin` 约束靠自觉 | 第 6、7 节 |
| ③ 有栈协程 + Promise | `await(p)` = 登记"唤醒我"的 continuation，然后 `park()` | 业务代码最像同步，不需要状态机 | 每个协程一块栈；取消与 `drop` 语义要另做 | 第 9–11 章的运行时 |

路线 ③ 的骨架（伪代码，示意思路，本章没有编译它）：

```text
long await(promise *p) {
    if (p->state == PENDING) {
        promise_then(p, wake_me_callback, current_coroutine);   // continuation = 唤醒当前协程
        park();                                                  // 挂起，调度器切走
    }
    if (p->state == REJECTED) 抛出/返回错误;
    return p->value;
}
```

### 8.2 常见坑

1. **忘了登记 waker 就返回 `PENDING`** → 任务永远不再被 poll（最难排查的一类，因为没有任何报错）。
2. **在 `poll` 里做阻塞调用**（`sleep()`、阻塞 `read`）→ 整个执行器线程被卡住。
3. **丢失唤醒**：先检查条件、再登记 waker，两步之间事件已经发生。正确顺序：**先登记，再检查**（或在同一个临界区内完成）。
4. **`then` 回调里抛出/失败没有被处理** → 未处理的 rejection 被悄悄丢掉；设计 Promise 库时要决定"没人处理的失败"怎么报告。
5. **`all` 的"失败者没被取消"**（示例 2）→ 资源泄漏、重复副作用。
6. **移动了已经 poll 过的 Future**（违反 `Pin`）→ 悬垂指针。
7. **Promise 被 drop 而从未 settle**（生产者忘了兑现）→ 等待者永远等下去；实践中应该在析构时自动 reject，把它变成"可观测的错误"（C++ 的 `std::promise` 就有类似的 `broken_promise` 语义）。
8. **同步调用回调** → 重入（见第 15 章），保持"回调永远异步"可以避免一大类问题。

---

## 9. 小结与自测

**一句话**：Future/Promise 把"将来的结果"变成值，使异步操作可以组合、可以超时、可以取消；它有两种驱动方式——回调（完成时被推）与轮询（被执行器拉，靠 Waker 回到就绪队列）；`async/await` 只是编译器把函数改写成 `poll` 状态机的语法糖，调度由 Executor + Reactor 完成。

### 自测

1. Future 和 Promise 的读写端分别是什么？JS 的 Promise 为什么被说成"合一"？
2. 回调模型和轮询模型各自"谁推动状态前进"？为什么完成模型下取消更难？
3. Promise 的 `then` 回调为什么必须异步执行？同步执行会引出什么问题？
4. `all` 失败后，其余还在运行的操作会怎样？怎样才能真正停掉它们？
5. 什么是"丢失唤醒"？为什么 poll 模型里必须"先登记 waker，再检查条件"？
6. 为什么 `drop` 一个 Future 时必须把它的定时器/事件登记摘掉？
7. 把下面这个 async 函数手工改写成状态机，列出需要放进结构体的字段：

   ```text
   async fn f(a) { let s = read(a).await; let n = parse(s); let r = write(n).await; r + n }
   ```
   （提示：哪些变量**跨越**了 await？）
8. 为什么 async 函数会"传染"（函数着色）？

### 与相邻章节的联系

- 第 13 章：Future 是"容量为 1、只发送一次"的 channel；`await` 一个 Future 与 `recv` 一个 channel 的挂起机制是同一个；
- 第 15 章：取消与完成的竞态、悬垂回调、重入、对象生命周期，会用本章的代码当"病例"来分析。
