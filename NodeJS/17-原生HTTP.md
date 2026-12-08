# 第 17 章 原生 HTTP

> 目标：只用 Node.js 内置模块，完整掌握服务端与客户端的 HTTP 编程。理解这一章，你才能真正明白 Express/Koa/Fastify 在帮你做什么。

---

## 17.1 `http.createServer`、请求与响应对象

### 17.1.1 最小服务

```js
// server-basic.js
const http = require('node:http');

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain; charset=utf-8');
  res.end('你好，Node.js\n');
});

server.listen(3000, () => console.log('http://localhost:3000'));
```

### 17.1.2 `req`（IncomingMessage）常用属性

| 属性 | 说明 |
|---|---|
| `req.method` | 请求方法（大写） |
| `req.url` | 路径 + 查询串，如 `/users?page=2`（**不含域名**） |
| `req.headers` | 请求头对象，**键名全部小写** |
| `req.httpVersion` | HTTP 版本 |
| `req.socket` | 底层 socket，如 `req.socket.remoteAddress` |

`req` 本身是**可读流**，请求体需要通过流读取。

### 17.1.3 `res`（ServerResponse）常用方法

| 方法 | 说明 |
|---|---|
| `res.statusCode = 404` | 设置状态码 |
| `res.setHeader(name, value)` | 设置单个响应头（可多次调用，发送前有效） |
| `res.writeHead(status, headers)` | 一次性设置状态码与头 |
| `res.write(chunk)` | 写入响应体片段 |
| `res.end([chunk])` | 结束响应，**必须调用**，否则客户端会一直等待 |

响应头一旦发出（第一次 `write`/`end` 后），再调用 `setHeader` 会抛出 `ERR_HTTP_HEADERS_SENT`。

### 17.1.4 JSON 响应辅助函数

后面的例子会反复用到：

```js
function sendJson(res, status, data) {
  const body = JSON.stringify(data);
  res.writeHead(status, {
    'Content-Type': 'application/json; charset=utf-8',
    'Content-Length': Buffer.byteLength(body),
  });
  res.end(body);
}
```

---

## 17.2 路由、查询参数、请求体解析

### 17.2.1 解析 URL 与查询参数

用标准的 `URL` 类（旧的 `url.parse` 已不推荐）：

```js
const url = new URL(req.url, `http://${req.headers.host}`);
url.pathname;                      // '/users'
url.searchParams.get('page');      // '2'（字符串或 null）
url.searchParams.getAll('tag');    // 多值
Object.fromEntries(url.searchParams); // 转成对象（重复键只保留最后一个）
```

### 17.2.2 读取请求体

请求体是流，常见写法：

```js
async function readBody(req, limit = 1024 * 1024) {
  const chunks = [];
  let size = 0;
  for await (const chunk of req) {
    size += chunk.length;
    if (size > limit) {
      const err = new Error('Payload Too Large');
      err.status = 413;
      throw err;
    }
    chunks.push(chunk);
  }
  return Buffer.concat(chunks);
}

async function readJson(req) {
  const buf = await readBody(req);
  if (buf.length === 0) return {};
  try {
    return JSON.parse(buf.toString('utf8'));
  } catch {
    const err = new Error('Invalid JSON');
    err.status = 400;
    throw err;
  }
}
```

要点：**一定要限制请求体大小**，否则恶意客户端可以发送超大体耗尽内存。

表单（`application/x-www-form-urlencoded`）的解析：

```js
const form = Object.fromEntries(new URLSearchParams(buf.toString('utf8')));
```

### 17.2.3 手写简易路由：待办事项 API

```js
// todo-api.js
const http = require('node:http');

let nextId = 1;
const todos = new Map(); // id -> { id, title, done }

function sendJson(res, status, data) {
  const body = JSON.stringify(data);
  res.writeHead(status, {
    'Content-Type': 'application/json; charset=utf-8',
    'Content-Length': Buffer.byteLength(body),
  });
  res.end(body);
}

async function readJson(req, limit = 1024 * 1024) {
  const chunks = [];
  let size = 0;
  for await (const c of req) {
    size += c.length;
    if (size > limit) throw Object.assign(new Error('Payload Too Large'), { status: 413 });
    chunks.push(c);
  }
  if (!chunks.length) return {};
  try {
    return JSON.parse(Buffer.concat(chunks).toString('utf8'));
  } catch {
    throw Object.assign(new Error('Invalid JSON'), { status: 400 });
  }
}

// 路由表：[方法, 路径正则, 处理函数]
const routes = [
  ['GET', /^\/todos$/, async (req, res, _m, url) => {
    const done = url.searchParams.get('done'); // ?done=true
    let list = [...todos.values()];
    if (done !== null) list = list.filter((t) => String(t.done) === done);
    sendJson(res, 200, list);
  }],

  ['GET', /^\/todos\/(\d+)$/, async (req, res, m) => {
    const todo = todos.get(Number(m[1]));
    if (!todo) return sendJson(res, 404, { error: 'Not Found' });
    sendJson(res, 200, todo);
  }],

  ['POST', /^\/todos$/, async (req, res) => {
    const { title } = await readJson(req);
    if (typeof title !== 'string' || !title.trim()) {
      return sendJson(res, 400, { error: 'title 必填' });
    }
    const todo = { id: nextId++, title: title.trim(), done: false };
    todos.set(todo.id, todo);
    res.setHeader('Location', `/todos/${todo.id}`);
    sendJson(res, 201, todo);
  }],

  ['PATCH', /^\/todos\/(\d+)$/, async (req, res, m) => {
    const todo = todos.get(Number(m[1]));
    if (!todo) return sendJson(res, 404, { error: 'Not Found' });
    const patch = await readJson(req);
    if (typeof patch.title === 'string') todo.title = patch.title;
    if (typeof patch.done === 'boolean') todo.done = patch.done;
    sendJson(res, 200, todo);
  }],

  ['DELETE', /^\/todos\/(\d+)$/, async (req, res, m) => {
    if (!todos.delete(Number(m[1]))) return sendJson(res, 404, { error: 'Not Found' });
    res.writeHead(204).end();
  }],
];

const server = http.createServer(async (req, res) => {
  try {
    const url = new URL(req.url, `http://${req.headers.host}`);
    let pathMatched = false;

    for (const [method, pattern, handler] of routes) {
      const m = url.pathname.match(pattern);
      if (!m) continue;
      pathMatched = true;
      if (req.method !== method) continue;
      return await handler(req, res, m, url);
    }

    if (pathMatched) return sendJson(res, 405, { error: 'Method Not Allowed' });
    sendJson(res, 404, { error: 'Not Found' });
  } catch (err) {
    const status = err.status || 500;
    if (status === 500) console.error(err);
    if (!res.headersSent) {
      sendJson(res, status, { error: status === 500 ? 'Internal Server Error' : err.message });
    } else {
      res.destroy();
    }
  }
});

server.listen(3000, () => console.log('http://localhost:3000'));
```

测试：

```bash
curl -X POST localhost:3000/todos -H 'Content-Type: application/json' -d '{"title":"学习 Node"}'
curl localhost:3000/todos
curl -X PATCH localhost:3000/todos/1 -H 'Content-Type: application/json' -d '{"done":true}'
curl 'localhost:3000/todos?done=true'
curl -X DELETE localhost:3000/todos/1 -i
```

> 观察：路由匹配、方法分发、错误处理、参数校验，这些都要自己写——这就是后面框架存在的意义。

---

## 17.3 静态文件服务、文件上传与下载

### 17.3.1 静态文件服务

关键点：**路径穿越防护**（防止 `/../../etc/passwd`）、流式传输、正确的 `Content-Type`。

```js
// static-server.js
const http = require('node:http');
const fs = require('node:fs');
const path = require('node:path');
const { pipeline } = require('node:stream/promises');

const ROOT = path.resolve(__dirname, 'public');

const MIME = {
  '.html': 'text/html; charset=utf-8',
  '.css': 'text/css; charset=utf-8',
  '.js': 'text/javascript; charset=utf-8',
  '.json': 'application/json; charset=utf-8',
  '.png': 'image/png',
  '.jpg': 'image/jpeg',
  '.svg': 'image/svg+xml',
  '.txt': 'text/plain; charset=utf-8',
};

async function serveStatic(req, res) {
  if (req.method !== 'GET' && req.method !== 'HEAD') {
    res.writeHead(405, { Allow: 'GET, HEAD' }).end();
    return;
  }

  const { pathname } = new URL(req.url, 'http://localhost');
  let rel;
  try {
    rel = decodeURIComponent(pathname); // 可能抛错：非法百分号编码
  } catch {
    res.writeHead(400).end('Bad Request');
    return;
  }
  if (rel.includes('\0')) { res.writeHead(400).end(); return; }

  const filePath = path.join(ROOT, rel === '/' ? 'index.html' : rel);

  // 路径穿越防护：解析后的路径必须仍在 ROOT 之内
  if (filePath !== ROOT && !filePath.startsWith(ROOT + path.sep)) {
    res.writeHead(403).end('Forbidden');
    return;
  }

  try {
    const stat = await fs.promises.stat(filePath);
    if (!stat.isFile()) throw Object.assign(new Error('not file'), { code: 'ENOENT' });

    const headers = {
      'Content-Type': MIME[path.extname(filePath).toLowerCase()] || 'application/octet-stream',
      'Content-Length': stat.size,
      'Last-Modified': stat.mtime.toUTCString(),
      'Cache-Control': 'public, max-age=60',
    };

    // 简易协商缓存
    const ims = req.headers['if-modified-since'];
    if (ims && new Date(ims) >= new Date(Math.floor(stat.mtimeMs / 1000) * 1000)) {
      res.writeHead(304, headers).end();
      return;
    }

    res.writeHead(200, headers);
    if (req.method === 'HEAD') return res.end();
    await pipeline(fs.createReadStream(filePath), res); // 自动处理背压与错误清理
  } catch (err) {
    if (err.code === 'ENOENT') {
      if (!res.headersSent) res.writeHead(404, { 'Content-Type': 'text/plain; charset=utf-8' }).end('Not Found');
    } else {
      console.error(err);
      if (!res.headersSent) res.writeHead(500).end('Internal Server Error');
      else res.destroy();
    }
  }
}

http.createServer(serveStatic).listen(3000, () => console.log('http://localhost:3000'));
```

在同目录创建 `public/index.html` 即可访问。

> 学习要点：为什么不用 `fs.readFile` 读完再发？因为大文件会占满内存；用 `createReadStream` + `pipeline` 是流式处理，内存占用恒定。

### 17.3.2 文件上传

**方式一：原始二进制上传**（请求体就是文件内容，最简单，适合 API/脚本）

```js
// upload-raw.js
const http = require('node:http');
const fs = require('node:fs');
const path = require('node:path');
const { pipeline } = require('node:stream/promises');
const { Transform } = require('node:stream');

const UPLOAD_DIR = path.resolve(__dirname, 'uploads');
fs.mkdirSync(UPLOAD_DIR, { recursive: true });
const MAX = 10 * 1024 * 1024; // 10MB

http.createServer(async (req, res) => {
  if (req.method !== 'PUT' && req.method !== 'POST') {
    return res.writeHead(405).end();
  }

  const url = new URL(req.url, 'http://localhost');
  // path.basename 去掉目录部分，防止路径穿越
  const name = path.basename(url.searchParams.get('name') || 'upload.bin');
  const dest = path.join(UPLOAD_DIR, `${Date.now()}-${name}`);

  let size = 0;
  const limiter = new Transform({
    transform(chunk, _enc, cb) {
      size += chunk.length;
      if (size > MAX) return cb(Object.assign(new Error('too large'), { status: 413 }));
      cb(null, chunk);
    },
  });

  try {
    await pipeline(req, limiter, fs.createWriteStream(dest));
    res.writeHead(201, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ file: path.basename(dest), size }));
  } catch (err) {
    fs.promises.rm(dest, { force: true }).catch(() => {}); // 清理半成品
    res.writeHead(err.status || 500, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ error: err.message }));
  }
}).listen(3000);
```

```bash
curl -X PUT --data-binary @./photo.png 'http://localhost:3000/?name=photo.png'
```

**方式二：`multipart/form-data`**（浏览器表单上传）

请求体格式大致如下，每个字段用 `boundary` 分隔：

```
Content-Type: multipart/form-data; boundary=----X

------X
Content-Disposition: form-data; name="file"; filename="a.png"
Content-Type: image/png

<二进制内容>
------X--
```

手写 multipart 解析容易出错（边界跨 chunk、编码、大小限制等），实际项目建议使用成熟库，如 `busboy`（Express 常用的 `multer` 就基于它）。这是第三方库，使用前请查阅其当前文档确认 API。

### 17.3.3 文件下载

```js
// download.js
const http = require('node:http');
const fs = require('node:fs');
const path = require('node:path');
const { pipeline } = require('node:stream/promises');

http.createServer(async (req, res) => {
  const filePath = path.resolve(__dirname, 'files', 'report.pdf');
  try {
    const stat = await fs.promises.stat(filePath);
    const filename = '月度报告.pdf';
    res.writeHead(200, {
      'Content-Type': 'application/pdf',
      'Content-Length': stat.size,
      // attachment 触发下载；filename* 支持中文（RFC 5987/6266）
      'Content-Disposition': `attachment; filename*=UTF-8''${encodeURIComponent(filename)}`,
    });
    await pipeline(fs.createReadStream(filePath), res);
  } catch (err) {
    if (!res.headersSent) res.writeHead(err.code === 'ENOENT' ? 404 : 500).end();
    else res.destroy();
  }
}).listen(3000);
```

**断点续传（Range）思路**：客户端发送 `Range: bytes=1000-`，服务端返回 `206 Partial Content`、`Content-Range: bytes 1000-N/总长度`，并用 `fs.createReadStream(file, { start, end })` 读取对应区间。这里只给思路，完整实现需要处理多种 Range 格式与非法范围。

---

## 17.4 发起请求：`http.request`、内置 `fetch`

### 17.4.1 `http.get` / `http.request`

```js
// client-http.js
const http = require('node:http');

// GET
http.get('http://localhost:3000/todos', (res) => {
  console.log('状态码:', res.statusCode, res.headers['content-type']);
  res.setEncoding('utf8');
  let raw = '';
  res.on('data', (c) => (raw += c));
  res.on('end', () => console.log(JSON.parse(raw)));
}).on('error', (e) => console.error('请求失败:', e.message));

// POST JSON
const payload = JSON.stringify({ title: '来自 http.request' });
const req = http.request(
  {
    hostname: 'localhost',
    port: 3000,
    path: '/todos',
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Content-Length': Buffer.byteLength(payload),
    },
    timeout: 5000, // socket 空闲超时，仅触发 'timeout' 事件
  },
  (res) => {
    res.resume(); // 不关心响应体也要消费掉，否则连接无法复用
    res.on('end', () => console.log('POST 完成', res.statusCode));
  }
);
req.on('timeout', () => req.destroy(new Error('请求超时')));
req.on('error', (e) => console.error(e.message));
req.end(payload);
```

注意：`http.request` 基于回调与事件，不会自动处理重定向，也不会自动把响应体拼好，使用起来较繁琐。

### 17.4.2 内置 `fetch`

Node.js 18 起内置全局 `fetch`（基于 undici，在 Node 18/19/20 中曾标记为实验性，Node 21 起稳定；具体以你使用版本的文档为准）。

```js
// client-fetch.js
async function main() {
  // GET
  const res = await fetch('http://localhost:3000/todos', {
    signal: AbortSignal.timeout(5000), // 5 秒超时
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`); // fetch 对 4xx/5xx 不会抛错！
  console.log(await res.json());

  // POST JSON
  const created = await fetch('http://localhost:3000/todos', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ title: '来自 fetch' }),
    signal: AbortSignal.timeout(5000),
  });
  console.log(created.status, await created.json());
}

main().catch((e) => {
  if (e.name === 'TimeoutError') console.error('超时');
  else console.error(e);
});
```

易错点：

1. `fetch` 只有**网络层失败**才会 reject，`404/500` 属于“成功收到响应”，需自己检查 `res.ok`。
2. 要设置超时必须自己传 `AbortSignal`（`AbortSignal.timeout(ms)`）。
3. 响应体只能读取一次（`json()`/`text()`/`arrayBuffer()` 择一）。
4. 默认会跟随重定向，可用 `redirect: 'manual'` 修改。

### 17.4.3 封装一个带重试与超时的请求函数

```js
async function request(url, { retries = 2, timeout = 3000, ...init } = {}) {
  let lastErr;
  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      const res = await fetch(url, { ...init, signal: AbortSignal.timeout(timeout) });
      if (res.status >= 500 && attempt < retries) {
        lastErr = new Error(`HTTP ${res.status}`);
      } else {
        return res;
      }
    } catch (err) {
      lastErr = err; // 网络错误或超时
    }
    await new Promise((r) => setTimeout(r, 200 * 2 ** attempt)); // 指数退避
  }
  throw lastErr;
}
```

> 只对**幂等**请求（GET/PUT/DELETE）做自动重试；对 POST 盲目重试可能造成重复提交（见第 19 章幂等性）。

---

## 17.5 Keep-Alive、连接池、超时设置

### 17.5.1 为什么需要 Keep-Alive

每次请求都新建 TCP（以及 TLS）连接成本很高。Keep-Alive 让连接在请求结束后保持打开，被后续请求复用。HTTP/1.1 默认就是持久连接。

### 17.5.2 客户端：`http.Agent` 与连接池

`http.Agent` 负责管理连接池。

```js
const http = require('node:http');

const agent = new http.Agent({
  keepAlive: true,       // 复用连接
  keepAliveMsecs: 1000,  // TCP keepalive 探测的初始延迟
  maxSockets: 50,        // 每个 host 最大并发连接数
  maxFreeSockets: 10,    // 空闲连接池上限
  timeout: 5000,         // socket 超时
});

http.get({ hostname: 'localhost', port: 3000, path: '/', agent }, (res) => {
  res.resume();
});
```

- 较新的 Node.js（我记得是 19 起）默认的全局 Agent 已启用 keepAlive，但**不同版本默认值不同**，建议显式配置，并以你所用版本的文档为准。
- `https` 同理，使用 `https.Agent`。
- 内置 `fetch` 底层使用 undici，有自己独立的连接池，不使用 `http.Agent`；需要精细控制时应使用 `undici` 包的 `Agent`（第三方依赖，请查阅其文档）。

验证连接复用：

```js
const agent = new http.Agent({ keepAlive: true, maxSockets: 1 });
agent.on('free', () => console.log('连接已归还到池中'));
for (let i = 0; i < 3; i++) {
  http.get({ port: 3000, path: '/', agent }, (res) => res.resume());
}
// 3 个请求排队，复用同一个 socket
```

### 17.5.3 服务端超时参数

| 属性 | 含义 | 备注 |
|---|---|---|
| `server.keepAliveTimeout` | 响应结束后，空闲持久连接保持多久 | 默认 5000ms |
| `server.headersTimeout` | 等待完整请求头的最长时间 | 与 `requestTimeout` 配合防慢速攻击 |
| `server.requestTimeout` | 接收整个请求的最长时间 | Node 18+ 默认约 300 秒 |
| `server.timeout` | socket 不活动超时 | 较新版本默认 0（不限制） |
| `server.setTimeout(ms, cb)` | 设置上面的 `timeout` | 超时触发回调，默认行为是关闭 socket |
| `server.maxRequestsPerSocket` | 单连接最大请求数 | 默认不限制 |

> 上表默认值是我印象中较新 Node 版本的数值，**不同版本可能有差异，请以官方文档为准**。

```js
const server = http.createServer(handler);
server.keepAliveTimeout = 65_000; // 常见做法：大于上游负载均衡器的空闲超时
server.headersTimeout = 66_000;   // 应大于 keepAliveTimeout
server.requestTimeout = 30_000;
```

**为什么常说“keepAliveTimeout 要大于负载均衡器的空闲超时”？** 如果 Node 先关闭了空闲连接，而负载均衡器此时刚好复用该连接发请求，就会出现偶发的 `502` / `ECONNRESET`。（这是一类常见的生产问题，具体数值取决于你所用的负载均衡产品，请查阅其文档。）

### 17.5.4 优雅关闭

```js
const server = http.createServer(handler).listen(3000);

function shutdown() {
  console.log('收到退出信号，停止接收新连接...');
  server.close(() => {            // 等现有请求结束
    console.log('已关闭');
    process.exit(0);
  });
  server.closeIdleConnections();  // 关闭空闲的 keep-alive 连接（Node 18.2+）
  setTimeout(() => process.exit(1), 10_000).unref(); // 兜底强退
}
process.on('SIGTERM', shutdown);
process.on('SIGINT', shutdown);
```

---

## 本章小结

1. `req` 是可读流，`res` 是可写流；读请求体要限制大小，写响应要记得 `end()`。
2. 用 `new URL()` 解析路径与查询参数；路由、校验、错误处理都需自己实现。
3. 静态文件务必**流式传输 + 防路径穿越**；上传要限制大小并清理失败残留；下载用 `Content-Disposition`。
4. `fetch` 不会因 4xx/5xx 抛错，且需要自己设置超时。
5. 使用 Keep-Alive 与连接池能显著降低延迟；服务端要合理配置各类超时并做优雅关闭。

## 练习

1. 在待办 API 上增加：分页（`?page=1&limit=10`）、`Content-Type` 校验（非 JSON 返回 415）。
2. 给静态服务器增加 `Range` 支持，用 `curl -r 0-99` 验证返回 `206`。
3. 写一个脚本并发请求同一个服务 1000 次，分别对比 `keepAlive: true/false` 的总耗时。
4. 为上传接口增加：只允许 `.png/.jpg` 后缀，并将文件内容的前几个字节与魔数比对（如 PNG 为 `89 50 4E 47`）。
