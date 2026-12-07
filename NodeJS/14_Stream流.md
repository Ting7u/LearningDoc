# 第 14 章 Stream 流

Stream 把数据当成"一段一段流过来的块（chunk）"来处理，而不是一次性读进内存。好处：**内存占用小**、**可以边读边处理**、**可以组合成管道**。处理几 GB 的文件，用 `fs.readFile` 会撑爆内存，用 Stream 则只占用几十 KB。

> 示例使用 ESM（`.mjs` 或 `"type": "module"`）。

---

## 1. 四类流

| 类型 | 说明 | 典型例子 |
| --- | --- | --- |
| **Readable** | 可读流，数据来源 | `fs.createReadStream`、HTTP 请求（服务端）、`process.stdin` |
| **Writable** | 可写流，数据去向 | `fs.createWriteStream`、HTTP 响应（服务端）、`process.stdout` |
| **Duplex** | 既可读又可写，两侧相互独立 | TCP `net.Socket` |
| **Transform** | 特殊的 Duplex，输出由输入变换而来 | `zlib.createGzip`、`crypto` 的 Hash |

所有流都是 `EventEmitter`，常见事件：

- Readable：`data`、`end`、`error`、`close`、`readable`
- Writable：`drain`、`finish`、`error`、`close`

### 最简单的例子：读文件并输出

```js
import { createReadStream } from 'node:fs';

const rs = createReadStream('./big.txt', { encoding: 'utf8' });

rs.on('data', (chunk) => console.log('收到一块，长度', chunk.length));
rs.on('end', () => console.log('读取结束'));
rs.on('error', (err) => console.error('出错', err.message));
```

---

## 2. 流动模式与暂停模式（Readable）

Readable 有两种工作模式：

- **暂停模式（paused）**：初始状态。需要显式调用 `read()` 拿数据，或监听 `'readable'` 事件。
- **流动模式（flowing）**：数据自动产生，并通过 `'data'` 事件推给你。

切换到流动模式的方式：添加 `'data'` 监听器、调用 `resume()`、调用 `pipe()`。
切回暂停模式：调用 `pause()`（前提是没有 `pipe` 目标需要数据）。

```js
import { Readable } from 'node:stream';

// Readable.from 从可迭代对象创建流
const r = Readable.from(['a', 'b', 'c']);

// 暂停模式：监听 readable，手动 read()
r.on('readable', () => {
  let chunk;
  while ((chunk = r.read()) !== null) {
    console.log('读到', chunk);
  }
});
r.on('end', () => console.log('结束'));
```

```js
// 流动模式 + 手动暂停/恢复
const r2 = Readable.from(['1', '2', '3', '4']);
r2.on('data', (chunk) => {
  console.log('处理', chunk);
  r2.pause();                       // 暂停，等待某个异步操作
  setTimeout(() => r2.resume(), 200); // 200ms 后恢复
});
```

### 最推荐的消费方式：`for await...of`

```js
import { createReadStream } from 'node:fs';

for await (const chunk of createReadStream('./big.txt')) {
  console.log('chunk 字节数', chunk.length);
}
```

写法简洁，错误可以用 `try/catch` 捕获，并自动处理背压。

---

## 3. 背压（backpressure）与 `highWaterMark`

**问题**：读取速度 > 写入速度时（例如从磁盘读得快、写到慢速网络），数据会在内存里堆积。

**机制**：

- 每个流有内部缓冲区，大小阈值是 `highWaterMark`。
  - 字节流的默认值：历史上是 16 KiB；较新的 Node 版本调整为更大的值（`fs` 的文件流本身默认是 64 KiB）。具体数值以你所用版本为准，可以用 `stream.getDefaultHighWaterMark(false)` 查看。
  - 对象模式默认是 16 个对象。
- `writable.write(chunk)` 返回 `false` 表示缓冲区已达到阈值，**应当暂停写入**，等 `'drain'` 事件后再继续。

### 手动处理背压

```js
import { createWriteStream } from 'node:fs';
import { once } from 'node:events';

const ws = createWriteStream('./out.txt');

async function writeMany(n) {
  for (let i = 0; i < n; i++) {
    const ok = ws.write(`第 ${i} 行\n`);
    if (!ok) {
      await once(ws, 'drain');   // 缓冲区满了，等它排空
    }
  }
  ws.end();
}

await writeMany(1_000_000);
console.log('写完');
```

如果忽略 `write` 的返回值，一直猛写，缓冲区会无限增长，内存飙升。

### 设置 `highWaterMark`

```js
import { createReadStream } from 'node:fs';

const rs = createReadStream('./big.txt', { highWaterMark: 1024 * 1024 }); // 每块最多 1MB
```

调大 → 系统调用次数少、吞吐可能更高，但占内存更多；调小则相反。

---

## 4. `pipe` 与 `pipeline`、错误处理

### 4.1 `pipe`

`a.pipe(b)` 把可读流接到可写流，**自动处理背压**。

```js
import { createReadStream, createWriteStream } from 'node:fs';

createReadStream('./a.txt').pipe(createWriteStream('./b.txt'));
```

**`pipe` 的缺陷**：不会转发错误，也不会在出错时帮你销毁其他流。

```js
const src = createReadStream('./不存在.txt');
const dst = createWriteStream('./b.txt');
src.pipe(dst);
// src 出错时，dst 不会被关闭（文件描述符泄漏），而且需要给每个流单独挂 error 监听器
```

### 4.2 `pipeline`（推荐）

`pipeline` 会：①把多个流串起来；②任意一个流出错，**销毁所有流**；③结束或出错时统一回调/resolve/reject。

```js
import { pipeline } from 'node:stream/promises';
import { createReadStream, createWriteStream } from 'node:fs';
import { createGzip } from 'node:zlib';

try {
  await pipeline(
    createReadStream('./input.txt'),
    createGzip(),
    createWriteStream('./input.txt.gz'),
  );
  console.log('压缩完成');
} catch (err) {
  console.error('管道失败:', err.message);
}
```

回调版本：`import { pipeline } from 'node:stream'`，最后一个参数是 `(err) => {}`。

`pipeline` 还允许直接传入**异步生成器函数**作为转换步骤：

```js
import { pipeline } from 'node:stream/promises';
import { Readable } from 'node:stream';

await pipeline(
  Readable.from(['hello', 'world']),
  async function* (source) {
    for await (const chunk of source) {
      yield chunk.toUpperCase() + '\n';
    }
  },
  process.stdout,
);
// HELLO
// WORLD
```

> 注意：`process.stdout` 不会被 `pipeline` 关闭，这是 Node 的特殊处理。

### 4.3 错误处理要点

- 流的错误通过 `'error'` 事件发出；**没有监听器会抛出未捕获异常**（见第 12 章）。
- 优先使用 `pipeline`，或用 `for await` + `try/catch`。
- 手动销毁流：`stream.destroy(err)`，会触发 `'error'`（若传了 err）和 `'close'`。
- `stream.finished(stream, cb)` / `stream/promises` 里的 `finished` 可以等待流结束或出错。

---

## 5. 对象模式

默认流只处理 `Buffer` / `string`。对象模式（`objectMode: true`）允许传递任意 JS 值（`null` 除外，它表示流结束）。

```js
import { Readable, Transform, Writable } from 'node:stream';
import { pipeline } from 'node:stream/promises';

const users = Readable.from([
  { name: 'Tom', age: 17 },
  { name: 'Amy', age: 25 },
  { name: 'Bob', age: 30 },
]); // Readable.from 默认就是对象模式

const adults = new Transform({
  objectMode: true,
  transform(user, _enc, cb) {
    if (user.age >= 18) this.push(user); // 过滤
    cb();
  },
});

const printer = new Writable({
  objectMode: true,
  write(user, _enc, cb) {
    console.log('成年人:', user.name);
    cb();
  },
});

await pipeline(users, adults, printer);
// 成年人: Amy
// 成年人: Bob
```

对象模式的 `highWaterMark` 单位是"对象个数"，不是字节数。

---

## 6. 实现自定义流

### 6.1 自定义 Readable

```js
import { Readable } from 'node:stream';

class Counter extends Readable {
  constructor(max) {
    super();
    this.max = max;
    this.n = 0;
  }
  _read() {
    this.n++;
    if (this.n > this.max) {
      this.push(null);          // null 表示数据结束
    } else {
      this.push(String(this.n) + '\n');
    }
  }
}

new Counter(3).pipe(process.stdout);
// 1
// 2
// 3
```

### 6.2 自定义 Writable

```js
import { Writable } from 'node:stream';

class UpperLogger extends Writable {
  _write(chunk, encoding, callback) {
    console.log(chunk.toString().toUpperCase());
    callback();                 // 必须调用，告诉流"这块处理完了"；传 err 表示失败
  }
}

const w = new UpperLogger();
w.write('hello');
w.end('world');
```

### 6.3 自定义 Transform（行转换示例）

```js
import { Transform } from 'node:stream';

class LineNumber extends Transform {
  constructor() {
    super();
    this.n = 0;
    this.rest = '';
  }
  _transform(chunk, _enc, cb) {
    const lines = (this.rest + chunk.toString()).split('\n');
    this.rest = lines.pop();                     // 最后一段可能不完整，留到下次
    for (const line of lines) this.push(`${++this.n}: ${line}\n`);
    cb();
  }
  _flush(cb) {                                   // 输入结束时调用
    if (this.rest) this.push(`${++this.n}: ${this.rest}\n`);
    cb();
  }
}
```

用简化写法（不必写类）：

```js
const upper = new Transform({
  transform(chunk, _enc, cb) {
    cb(null, chunk.toString().toUpperCase()); // cb(err, data)
  },
});
process.stdin.pipe(upper).pipe(process.stdout);
```

### 6.4 Duplex 与 PassThrough

- `Duplex`：同时实现 `_read` 与 `_write`，读写两端互相独立。
- `PassThrough`：什么都不改的 Transform，常用于"在管道中间插入一个观察点/占位符"。

---

## 7. Web Streams API

Node 也实现了浏览器同款的 Web Streams（`ReadableStream`、`WritableStream`、`TransformStream`），在较新的版本中为全局对象。`fetch` 返回的 `response.body` 就是一个 `ReadableStream`。

```js
const rs = new ReadableStream({
  start(controller) {
    controller.enqueue('A');
    controller.enqueue('B');
    controller.close();
  },
});

const upper = new TransformStream({
  transform(chunk, controller) {
    controller.enqueue(chunk.toLowerCase());
  },
});

const reader = rs.pipeThrough(upper).getReader();
while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  console.log(value); // a, b
}
```

Node 流与 Web 流互转：

```js
import { Readable, Writable } from 'node:stream';

const webReadable = Readable.toWeb(Readable.from(['x', 'y']));
const nodeReadable = Readable.fromWeb(webReadable);
// 对应还有 Writable.toWeb / Writable.fromWeb
```

浏览器同款的压缩流也可用：

```js
const compressed = new Blob(['hello hello hello'])
  .stream()
  .pipeThrough(new CompressionStream('gzip'));
```

> Web Streams 在各 Node 版本里的稳定程度和全局可用性不一，使用前请查阅你所用版本的文档。选择建议：在 Node 服务端代码里，继续使用 Node Streams；需要与 `fetch`、浏览器共享代码时用 Web Streams。

---

## 8. 实践一：处理大文件

### 8.1 先生成一个大文件（演示用，约 100 万行）

```js
// make-big.mjs
import { createWriteStream } from 'node:fs';
import { once } from 'node:events';

const ws = createWriteStream('./big.txt');
for (let i = 1; i <= 1_000_000; i++) {
  if (!ws.write(`这是第 ${i} 行，hello stream\n`)) await once(ws, 'drain');
}
ws.end();
await once(ws, 'finish');
console.log('生成完毕');
```

### 8.2 逐行统计，内存占用很低

```js
// count.mjs
import { createReadStream } from 'node:fs';
import { createInterface } from 'node:readline';

const rl = createInterface({
  input: createReadStream('./big.txt', 'utf8'),
  crlfDelay: Infinity,   // 把 \r\n 视为一个换行
});

let lines = 0;
let hello = 0;
for await (const line of rl) {
  lines++;
  if (line.includes('hello')) hello++;
}
console.log({ lines, hello });
console.log('堆内存(MB):', (process.memoryUsage().heapUsed / 1024 / 1024).toFixed(1));
```

### 8.3 流式复制并过滤

```js
// filter.mjs：只保留行号为 10 的倍数的行
import { createReadStream, createWriteStream } from 'node:fs';
import { pipeline } from 'node:stream/promises';
import { createInterface } from 'node:readline';
import { Readable } from 'node:stream';

const rl = createInterface({ input: createReadStream('./big.txt') });

await pipeline(
  Readable.from((async function* () {
    let n = 0;
    for await (const line of rl) {
      if (++n % 10 === 0) yield line + '\n';
    }
  })()),
  createWriteStream('./filtered.txt'),
);
```

---

## 9. 实践二：`zlib` 压缩与解压

```js
import { pipeline } from 'node:stream/promises';
import { createReadStream, createWriteStream } from 'node:fs';
import { createGzip, createGunzip } from 'node:zlib';

// 压缩
await pipeline(
  createReadStream('./big.txt'),
  createGzip(),
  createWriteStream('./big.txt.gz'),
);

// 解压
await pipeline(
  createReadStream('./big.txt.gz'),
  createGunzip(),
  createWriteStream('./big.restored.txt'),
);
```

在 HTTP 服务器中边读边压缩再发送：

```js
import http from 'node:http';
import { createReadStream } from 'node:fs';
import { createGzip } from 'node:zlib';
import { pipeline } from 'node:stream';

http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Encoding': 'gzip' });
  pipeline(createReadStream('./big.txt'), createGzip(), res, (err) => {
    if (err) console.error('发送失败', err.message);
  });
}).listen(3000);
```

压缩算法还有 `createDeflate`、`createBrotliCompress` 等，用法相同。

---

## 小结

- 四类流：Readable / Writable / Duplex / Transform。
- Readable 有流动与暂停两种模式，推荐 `for await...of` 消费。
- 背压：`write()` 返回 `false` 就等 `drain`；`pipe` / `pipeline` 会自动处理。
- 错误处理：用 `pipeline`，而不是裸 `pipe`。
- 对象模式用于传递 JS 对象；自定义流重写 `_read` / `_write` / `_transform`。
- Web Streams 适合与 `fetch`、浏览器通用代码配合。

## 练习

1. 写一个 Transform，把输入的 CSV 行转成 JSON 对象（对象模式输出）。
2. 把 `make-big.mjs` 里的 `if (!ws.write(...))` 去掉背压处理，观察内存峰值有什么变化（用 `process.memoryUsage()`）。
3. 用 `pipeline` 实现"读取文件 → 计算 SHA-256 哈希"（提示：`crypto.createHash` 返回的对象是一个 Transform 流）。
