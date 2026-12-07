# 第 1 章 认识 Node.js

> 本章目标：搞清楚 Node.js **到底是什么**、内部由哪些部分组成、为什么"单线程"还能高并发、适合/不适合做什么。这些认知会贯穿后面所有章节。

---

## 1.1 定义：Node.js 是什么，不是什么

**Node.js 是一个基于 V8 引擎的 JavaScript 运行时（runtime）。**

逐词拆解：

| 词 | 含义 |
|---|---|
| JavaScript | 它执行的是 JS 代码（语言本身由 ECMAScript 标准定义） |
| 运行时 | 提供"让 JS 能在浏览器之外跑起来"的完整环境：引擎 + 系统能力（文件、网络、进程……） |
| 基于 V8 | JS 的解析、编译、执行由 Google 的 V8 引擎完成（Chrome 用的也是它） |

### 常见误解

| 误解 | 事实 |
|---|---|
| Node.js 是一门语言 | 不是。语言是 JavaScript，Node.js 是执行它的环境 |
| Node.js 是框架 | 不是。Express、Koa、NestJS 才是框架，它们**运行在** Node.js 上 |
| Node.js 是 JS 引擎 | 不是。引擎是 V8，Node.js 是"V8 + 一堆系统能力" |
| Node.js 完全是单线程 | 不准确。**执行你的 JS 代码**的主线程只有一个，但底层有线程池、还可以开 Worker |

> 类比（你学过 C）：JavaScript 像 C 语言本身；V8 像编译器/虚拟机；Node.js 像"C 标准库 + 操作系统接口 + 运行环境"的组合，让你的代码能读文件、开 socket。

---

## 1.2 组成：V8、libuv、内置模块、C/C++ 绑定

```
┌──────────────────────────────────────────────┐
│               你的 JavaScript 代码              │
├──────────────────────────────────────────────┤
│  Node.js 内置模块 (fs, http, path, crypto …)   │  ← 大部分是 JS 写的
├──────────────────────────────────────────────┤
│         C/C++ 绑定 (bindings / addons)         │  ← JS 与 C++ 的桥
├────────────────────┬─────────────────────────┤
│   V8 引擎           │   libuv                  │
│ 解析/编译/执行 JS    │ 事件循环 + 异步 I/O + 线程池 │
├────────────────────┴─────────────────────────┤
│  其他 C 库: OpenSSL, zlib, c-ares(DNS), llhttp… │
├──────────────────────────────────────────────┤
│               操作系统 (Linux/macOS/Win)         │
└──────────────────────────────────────────────┘
```

### 1) V8
- 负责把 JS 代码解析成 AST、编译成字节码、热点代码再 JIT 编译成机器码。
- 管理 JS 堆内存与垃圾回收（GC）。
- **V8 本身不知道文件、网络、`setTimeout` 是什么**——这些都不属于 ECMAScript 标准，由宿主环境提供。

### 2) libuv
- 一个跨平台的 C 库，提供：
  - **事件循环（event loop）**
  - **异步 I/O**（封装了 Linux 的 epoll、macOS 的 kqueue、Windows 的 IOCP）
  - **线程池**（处理没有系统级异步接口的操作）
  - 定时器、子进程、信号等的抽象

### 3) Node 内置模块
`fs`、`path`、`http`、`net`、`crypto`、`os`、`child_process`、`stream`、`worker_threads`、`events`、`url`、`zlib`…… 不需要 `npm install`，直接 `require`/`import` 即可。

```js
import os from 'node:os';
console.log(os.platform(), os.cpus().length); // 例如: linux 8
```

> 推荐给内置模块加 `node:` 前缀：能一眼区分"内置"与"第三方"，也避免被同名 npm 包混淆。

### 4) C/C++ 绑定
内置模块里的 JS 代码最终要调用系统能力，这一步通过 C++ 绑定完成。例如你调用 `fs.readFile`：

```
fs.readFile (JS)  →  C++ binding  →  libuv 提交读文件请求  →  完成后回调回 JS
```

另外，你也可以自己写 **原生插件（Node-API / N-API）** 用 C/C++ 扩展 Node——这是你的 C 基础将来能派上用场的地方。

---

## 1.3 特点

### 特点一：事件驱动

程序的流程不是"从头到尾顺序等结果"，而是**注册回调 → 事件发生 → 执行回调**。

```js
import { createServer } from 'node:http';

const server = createServer((req, res) => {   // 注册"有请求来时"的处理函数
  res.end('hello');
});

server.listen(3000, () => {                   // 注册"开始监听成功时"的处理函数
  console.log('listening on 3000');
});
console.log('这行先于上面的回调执行');
```

运行后会先看到 `这行先于上面的回调执行`，再看到 `listening on 3000`。

### 特点二：非阻塞 I/O

对比两种读文件方式：

```js
import { readFileSync, readFile } from 'node:fs';

// ① 同步（阻塞）：这一行没完成之前，后面所有代码都得等
const a = readFileSync('./a.txt', 'utf8');
console.log('sync done');

// ② 异步（非阻塞）：提交请求后立刻往下走，读完再回调
readFile('./a.txt', 'utf8', (err, data) => {
  console.log('async done');
});
console.log('我不会等文件读完');
```

**关键点**：非阻塞 ≠ 更快完成这次读取，而是**等待期间主线程可以去处理别的请求**。服务器同时有 1000 个连接在等数据库/磁盘/网络，主线程不会被"等待"占满。

### 特点三：主线程单线程执行 JS

- 你写的 JS 代码（回调、Promise 的 then 等）**同一时刻只有一段在执行**，不会出现两段 JS 同时改同一个变量的数据竞争，所以日常不需要锁。
- 代价：**任何一段 JS 跑太久，就会卡住所有人**（见 1.5）。

---

## 1.4 事件循环：为什么单线程能扛高并发

### 一张简化的流程

```
   ┌───────────────────────────┐
┌─>│ timers         (setTimeout/setInterval 到期的回调) │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │ pending callbacks (少量系统级回调)                  │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │ idle, prepare (内部使用)                           │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │ poll           (取新的 I/O 事件，执行 I/O 回调)       │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │ check          (setImmediate 回调)                 │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │ close callbacks (如 socket.on('close'))            │
└──┴───────────────────────────┘
```

每个阶段之间（以及每个回调执行完后），Node 会先清空两个"插队队列"：

1. `process.nextTick` 队列（优先级最高）
2. 微任务队列（Promise 的 `.then` / `await` 之后的代码、`queueMicrotask`）

### 执行顺序实验

```js
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));
process.nextTick(() => console.log('nextTick'));
Promise.resolve().then(() => console.log('promise'));
console.log('sync');
```

输出：

```
sync
nextTick
promise
timeout / immediate   ← 这两个的先后在"主模块"里不保证
```

规律：**同步代码 → nextTick → 微任务（Promise）→ 事件循环各阶段**。

在 I/O 回调内部，则有确定顺序：

```js
import { readFile } from 'node:fs';
readFile(import.meta.filename, () => {
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate'));
});
// 一定是 immediate 先，timeout 后（因为 I/O 回调后紧接着就是 check 阶段）
```

> `import.meta.filename` 在较新的 Node 版本可用（ESM 中）；如果你的版本不支持，用 `fileURLToPath(import.meta.url)`。具体从哪个版本开始支持，我不确定，请以官方文档为准。

### 谁在"并行"干活？——线程池

"单线程"指的是执行 JS 的线程。实际上：

| 类别 | 由谁处理 |
|---|---|
| 网络 I/O（TCP、HTTP） | 操作系统内核的异步机制（epoll 等），不占线程池 |
| 文件 I/O、`dns.lookup`、`crypto.pbkdf2`、`zlib` 等 | **libuv 线程池**（默认 4 个线程，可用环境变量 `UV_THREADPOOL_SIZE` 调整） |
| 你的 JS 代码 | 主线程 |
| `worker_threads` | 额外的 JS 线程（各有自己的 V8 实例） |

```js
import { pbkdf2 } from 'node:crypto';

console.time('all');
for (let i = 0; i < 4; i++) {
  pbkdf2('pwd', 'salt', 300000, 64, 'sha512', () => {
    console.timeEnd('all'); // 会打印 4 次，观察每次累计耗时
  });
}
```

在多核机器上，4 个任务会**并行**跑在线程池里（总耗时接近单个耗时）；如果改成 8 个任务，后 4 个要排队。这就是线程池的体现。

---

## 1.5 适用场景与不擅长

### 适用：I/O 密集型

| 场景 | 为什么合适 |
|---|---|
| API 服务（REST/GraphQL） | 大部分时间在等数据库/缓存/下游服务，非阻塞模型很划算 |
| BFF（Backend For Frontend） | 聚合多个后端接口、裁剪数据给前端，且与前端同为 JS，便于共享类型/校验 |
| 实时应用（聊天、推送、协作） | WebSocket 长连接数量大、每个连接的计算量小 |
| CLI 工具 | 启动快、npm 生态丰富（脚手架、格式化、构建工具大量用 Node 写） |
| 构建工具 | Vite、webpack、ESLint、Prettier 等都基于 Node |

### 不擅长：在主线程做 CPU 密集计算

```js
// 反例：递归斐波那契，纯 CPU 计算
function fib(n) { return n < 2 ? n : fib(n - 1) + fib(n - 2); }

import { createServer } from 'node:http';
createServer((req, res) => {
  if (req.url === '/fib') {
    res.end(String(fib(42)));  // 这几秒内，整个服务器无法响应任何其他请求
  } else {
    res.end('ok');
  }
}).listen(3000);
```

先访问 `/fib`，再立刻访问 `/`，会发现 `/` 也被卡住——因为主线程正忙。

**解决思路：**

1. **`worker_threads`**：把计算放到工作线程。

```js
// main.mjs
import { Worker } from 'node:worker_threads';

function runFib(n) {
  return new Promise((resolve, reject) => {
    const w = new Worker(new URL('./fib-worker.mjs', import.meta.url), { workerData: n });
    w.once('message', resolve);
    w.once('error', reject);
  });
}
console.log(await runFib(42));
```

```js
// fib-worker.mjs
import { parentPort, workerData } from 'node:worker_threads';
const fib = n => (n < 2 ? n : fib(n - 1) + fib(n - 2));
parentPort.postMessage(fib(workerData));
```

2. 多进程（`cluster` / `child_process` / PM2 / 容器多副本）。
3. 把重计算交给专门的服务，或用 C/C++/Rust 写原生插件。

---

## 1.6 与浏览器的区别

两者都用 V8（Chrome），都跑 JS，但"宿主"提供的能力不同：

| 方面 | 浏览器 | Node.js |
|---|---|---|
| 全局对象 | `window`（`globalThis` 也指向它） | `globalThis`（没有 `window`） |
| DOM / BOM | 有（`document`、`location`、`localStorage`） | **没有** |
| 文件系统 | 受限（沙箱） | 完整的 `fs` |
| 进程/系统信息 | 无 | `process`、`os`、`child_process` |
| 网络 | `fetch`、XHR、WebSocket（受同源/CORS 限制） | `http`/`net`/`dgram` 等底层，也内置 `fetch`（较新版本）；**无 CORS 限制** |
| 模块系统 | ESM（`<script type="module">`） | CommonJS 与 ESM 并存 |
| 安全模型 | 代码默认不可信，沙箱隔离 | 代码拥有当前用户的权限（所以要警惕依赖包与注入） |
| 事件循环 | 与渲染、用户交互交织 | libuv 阶段模型，有 `nextTick` / `setImmediate` |

验证一下：

```js
console.log(typeof window);      // 'undefined'
console.log(typeof document);    // 'undefined'
console.log(typeof process);     // 'object'
console.log(typeof globalThis);  // 'object'
console.log(typeof fetch);       // 较新的 Node 版本为 'function'
```

---

## 1.7 一个最小可运行的 HTTP 服务（把概念串起来）

```js
// server.mjs
import { createServer } from 'node:http';

const server = createServer((req, res) => {
  res.setHeader('Content-Type', 'application/json; charset=utf-8');
  res.end(JSON.stringify({ path: req.url, time: Date.now() }));
});

server.listen(3000, () => console.log('http://localhost:3000'));
```

运行 `node server.mjs`，浏览器访问 `http://localhost:3000/hello`。你已经用到了：内置模块（`http`）、事件驱动（回调）、非阻塞 I/O（监听 socket）、单线程执行 JS。

---

## 1.8 本章小结

- Node.js = V8 + libuv + 内置模块 + C++ 绑定；**不是语言，不是框架**。
- 事件驱动 + 非阻塞 I/O 让一个线程可以同时"挂起"成千上万个等待中的 I/O。
- JS 执行是单线程的：**不要在主线程里长时间占用 CPU**。
- 执行顺序记忆：同步 → `nextTick` → 微任务 → 事件循环各阶段。
- 与浏览器的核心差异：没有 DOM/BOM，有文件、进程、完整网络能力。

## 1.9 练习

1. 在 `server.mjs` 里加一个 `/block` 路由，用 `while` 循环忙等 5 秒，观察此时访问 `/` 是否被阻塞。
2. 用 `worker_threads` 改写 1.5 的 `/fib`，验证 `/` 不再被卡住。
3. 预测并验证：下面代码的输出顺序是什么？

```js
console.log(1);
setTimeout(() => console.log(2), 0);
Promise.resolve().then(() => console.log(3));
process.nextTick(() => console.log(4));
console.log(5);
```

<details><summary>答案</summary>

`1 5 4 3 2`

</details>
