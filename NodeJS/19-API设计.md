# 第 19 章 API 设计

> 目标：学会设计**好用、稳定、安全**的 API，并掌握校验、文档、限流、幂等等工程实践。
> 示例以 Express 为主（概念通用于其他框架）。第三方库的 API 请以你安装版本的官方文档为准。

---

## 19.1 RESTful 规范

### 19.1.1 核心思想

REST 以**资源**为中心：URL 表示资源（名词），HTTP 方法表示动作。

| 操作 | 方法 + 路径 | 成功状态码 |
|---|---|---|
| 列表 | `GET /users` | 200 |
| 详情 | `GET /users/42` | 200 |
| 创建 | `POST /users` | 201（并带 `Location` 头） |
| 整体替换 | `PUT /users/42` | 200 / 204 |
| 局部更新 | `PATCH /users/42` | 200 |
| 删除 | `DELETE /users/42` | 204 |
| 子资源 | `GET /users/42/orders` | 200 |

### 19.1.2 命名与设计建议

- 用**复数名词**：`/users`，避免动词：❌ `/getUsers`、`/deleteUser`。
- 层级不宜过深（一般不超过 2 层）：`/users/42/orders`，更深可改为 `/orders?userId=42`。
- 无法用 CRUD 表达的动作，可把动作视为子资源或使用动作子路径：`POST /orders/42/cancel`。
- 状态码要准确：参数错误 400，未登录 401，无权限 403，不存在 404，冲突 409，语义校验失败 422，限流 429。
- 路径与字段命名风格保持一致（如全部 `camelCase` 或全部 `snake_case`）。

### 19.1.3 版本管理

| 方式 | 示例 | 特点 |
|---|---|---|
| URL 路径 | `/v1/users` | 最直观、最常见，便于缓存与调试 |
| 请求头 | `Accept: application/vnd.myapp.v1+json` | URL 干净，但不直观 |
| 查询参数 | `/users?version=1` | 简单，但不够规范 |

原则：**向后兼容的改动**（新增可选字段、新增接口）不需要升版本；**破坏性改动**（删除/重命名字段、改变语义）才升版本，并给旧版本留出弃用期，通过响应头或文档告知。

```js
// Express 中按版本拆分路由
const v1 = require('./routes/v1');
const v2 = require('./routes/v2');
app.use('/v1', v1);
app.use('/v2', v2);
```

### 19.1.4 分页、过滤、排序

**偏移分页（offset/page）**：简单，适合后台管理；数据量大时越往后越慢，且并发写入时可能重复或漏数据。

```
GET /todos?page=2&pageSize=20
```

**游标分页（cursor）**：以“上一页最后一条”为起点，性能稳定、翻页一致，适合无限滚动和大数据量。

```
GET /todos?limit=20&cursor=eyJpZCI6MTAwfQ
```

示例：

```js
const express = require('express');
const app = express();

// 假数据
const all = Array.from({ length: 95 }, (_, i) => ({
  id: i + 1,
  title: `todo ${i + 1}`,
  done: i % 3 === 0,
  createdAt: new Date(2024, 0, 1 + i).toISOString(),
}));

// ---- 偏移分页 + 过滤 + 排序 ----
app.get('/todos', (req, res) => {
  const page = Math.max(1, parseInt(req.query.page, 10) || 1);
  const pageSize = Math.min(100, Math.max(1, parseInt(req.query.pageSize, 10) || 20)); // 限制上限

  let list = all;
  if (req.query.done !== undefined) {
    list = list.filter((t) => String(t.done) === req.query.done);   // 过滤 ?done=true
  }

  // 排序 ?sort=-createdAt,title   （- 表示降序）
  const ALLOWED_SORT = new Set(['id', 'title', 'createdAt']);        // 白名单
  const sorts = String(req.query.sort || 'id').split(',').filter(Boolean);
  for (const s of sorts.reverse()) {
    const desc = s.startsWith('-');
    const key = desc ? s.slice(1) : s;
    if (!ALLOWED_SORT.has(key)) {
      return res.status(400).json({ error: { code: 'INVALID_SORT', message: `不支持的排序字段: ${key}` } });
    }
    list = [...list].sort((a, b) => (a[key] > b[key] ? 1 : a[key] < b[key] ? -1 : 0) * (desc ? -1 : 1));
  }

  const total = list.length;
  const data = list.slice((page - 1) * pageSize, page * pageSize);
  res.json({ data, meta: { page, pageSize, total, totalPages: Math.ceil(total / pageSize) } });
});

// ---- 游标分页（按 id 升序）----
const encode = (o) => Buffer.from(JSON.stringify(o)).toString('base64url');
const decode = (s) => JSON.parse(Buffer.from(s, 'base64url').toString());

app.get('/v2/todos', (req, res) => {
  const limit = Math.min(100, parseInt(req.query.limit, 10) || 20);
  let lastId = 0;
  if (req.query.cursor) {
    try { lastId = decode(req.query.cursor).id; }
    catch { return res.status(400).json({ error: { code: 'INVALID_CURSOR', message: 'cursor 无效' } }); }
  }
  const rows = all.filter((t) => t.id > lastId).slice(0, limit + 1); // 多取一条判断是否还有下一页
  const hasMore = rows.length > limit;
  const data = hasMore ? rows.slice(0, limit) : rows;
  res.json({
    data,
    meta: { nextCursor: hasMore ? encode({ id: data[data.length - 1].id }) : null },
  });
});

app.listen(3000);
```

要点：**始终限制 `pageSize` 上限；排序字段使用白名单**（防止被用来探测内部字段，或在数据库层引发注入/性能问题）。

---

## 19.2 参数校验（Zod、Joi、Ajv）

**永远不要信任客户端输入**。校验应在进入业务逻辑前完成，同时完成**类型转换**与**清洗**（剔除未知字段）。

| 库 | 风格 | 特点 |
|---|---|---|
| Zod | TypeScript 优先，链式 | 可从 Schema 推导 TS 类型，现代项目常用 |
| Joi | 链式 | 老牌、功能丰富、纯 JS 友好 |
| Ajv | JSON Schema | 标准、性能好，Fastify 内部使用 |

### 19.2.1 Zod

```bash
npm i zod
```

```js
const { z } = require('zod');

const createUserSchema = z.object({
  name: z.string().trim().min(1).max(50),
  email: z.string().email(),
  age: z.coerce.number().int().min(0).max(150).optional(), // coerce：字符串 "18" → 数字 18
  role: z.enum(['user', 'admin']).default('user'),
});

const result = createUserSchema.safeParse({ name: ' Tom ', email: 'tom@x.com', age: '18' });
if (result.success) {
  console.log(result.data); // { name: 'Tom', email: 'tom@x.com', age: 18, role: 'user' }
} else {
  console.log(result.error.issues); // [{ path: [...], message: '...', code: '...' }]
}
```

默认情况下，`z.object` 会**剔除**未声明的字段；需要严格拒绝可用 `.strict()`。

封装成 Express 中间件：

```js
const validate = (schemas) => (req, res, next) => {
  for (const part of ['params', 'query', 'body']) {
    if (!schemas[part]) continue;
    const parsed = schemas[part].safeParse(req[part]);
    if (!parsed.success) {
      return res.status(422).json({
        error: {
          code: 'VALIDATION_ERROR',
          message: '参数校验失败',
          details: parsed.error.issues.map((i) => ({ path: i.path.join('.'), message: i.message })),
        },
      });
    }
    // 注意：在较新的 Express 版本中 req.query 可能是只读 getter，
    // 因此把解析结果放到单独属性更稳妥
    req.valid = { ...req.valid, [part]: parsed.data };
  }
  next();
};

app.post('/users', express.json(), validate({ body: createUserSchema }), (req, res) => {
  res.status(201).json(req.valid.body);
});
```

> 关于 `req.query` 是否可赋值：我记得 Express 5 中它变为了 getter，但不能完全确定细节，所以示例选择把结果存到 `req.valid`，这样在 4 和 5 中都安全。

### 19.2.2 Joi

```bash
npm i joi
```

```js
const Joi = require('joi');

const schema = Joi.object({
  name: Joi.string().trim().min(1).max(50).required(),
  email: Joi.string().email().required(),
  age: Joi.number().integer().min(0).max(150),
});

const { value, error } = schema.validate(
  { name: 'Tom', email: 'bad', age: 18 },
  { abortEarly: false, stripUnknown: true } // 收集全部错误；剔除未知字段
);
if (error) console.log(error.details.map((d) => d.message));
else console.log(value);
```

### 19.2.3 Ajv（JSON Schema）

```bash
npm i ajv ajv-formats
```

```js
const Ajv = require('ajv');
const addFormats = require('ajv-formats');

const ajv = new Ajv({ allErrors: true, removeAdditional: true, coerceTypes: true });
addFormats(ajv); // 支持 format: 'email' 等

const validate = ajv.compile({
  type: 'object',
  required: ['name', 'email'],
  properties: {
    name: { type: 'string', minLength: 1, maxLength: 50 },
    email: { type: 'string', format: 'email' },
    age: { type: 'integer', minimum: 0, maximum: 150 },
  },
  additionalProperties: false,
});

const data = { name: 'Tom', email: 'tom@x.com', age: '18' };
if (!validate(data)) console.log(validate.errors);
else console.log(data); // age 已被转为数字 18（coerceTypes 会就地修改数据）
```

### 19.2.4 选择建议

- TypeScript 项目、希望“Schema 即类型” → Zod。
- 需要与 OpenAPI/JSON Schema 互通、或使用 Fastify → Ajv / JSON Schema。
- 旧项目或团队熟悉 → Joi。

---

## 19.3 统一响应与错误格式

### 19.3.1 为什么要统一

客户端可以用同一套逻辑处理所有接口；日志与监控更容易分类；错误可定位、可翻译。

### 19.3.2 成功响应

两种常见风格：

```jsonc
// 风格 A：直接返回资源，状态码表达结果（更贴近 REST）
{ "id": 1, "title": "学习 Node", "done": false }

// 风格 B：外层包装（便于附加元信息，如分页）
{ "data": { "id": 1 }, "meta": { "requestId": "abc" } }
```

注意：不要“HTTP 永远 200，靠 `code` 字段区分成败”，这会让缓存、监控、网关都失去语义。

### 19.3.3 错误响应

推荐固定结构；也可参考 IETF 的 **Problem Details（RFC 9457，取代了 RFC 7807）**，其媒体类型为 `application/problem+json`。

```jsonc
// 自定义风格
{
  "error": {
    "code": "VALIDATION_ERROR",       // 机器可读，稳定不变
    "message": "参数校验失败",         // 人类可读，可变
    "details": [{ "path": "email", "message": "邮箱格式不正确" }],
    "requestId": "7f3c..."
  }
}

// Problem Details 风格
{
  "type": "https://example.com/errors/validation",
  "title": "Validation failed",
  "status": 422,
  "detail": "email 格式不正确",
  "instance": "/users"
}
```

### 19.3.4 Express 实现

```js
const crypto = require('node:crypto');

class AppError extends Error {
  constructor(status, code, message, details) {
    super(message);
    this.status = status;
    this.code = code;
    this.details = details;
  }
}

// 请求 ID 中间件
app.use((req, res, next) => {
  req.id = req.headers['x-request-id'] || crypto.randomUUID();
  res.setHeader('X-Request-Id', req.id);
  next();
});

// 业务中抛出
app.get('/users/:id', async (req, res) => {
  const user = await findUser(req.params.id);
  if (!user) throw new AppError(404, 'USER_NOT_FOUND', '用户不存在'); // Express 5 可直接抛；Express 4 需包装后 next(err)
  res.json(user);
});

// 统一错误处理（最后注册）
app.use((err, req, res, next) => {
  if (res.headersSent) return next(err);

  // body-parser 的 JSON 解析错误
  if (err.type === 'entity.parse.failed') {
    err = new AppError(400, 'INVALID_JSON', '请求体不是合法 JSON');
  }

  const status = err.status || 500;
  if (status >= 500) console.error(req.id, err);

  res.status(status).json({
    error: {
      code: err.code || (status >= 500 ? 'INTERNAL_ERROR' : 'BAD_REQUEST'),
      message: status >= 500 ? '服务器内部错误' : err.message, // 不要把内部细节泄露给客户端
      details: err.details,
      requestId: req.id,
    },
  });
});
```

---

## 19.4 OpenAPI 文档

**OpenAPI** 是描述 REST API 的标准规范（以 YAML/JSON 编写）。好处：

- 机器可读：可生成交互式文档（Swagger UI / Redoc）、客户端 SDK、Mock 服务；
- 契约先行：前后端并行开发；
- 可用于自动化测试与校验。

### 19.4.1 最小示例

```yaml
openapi: 3.0.3
info:
  title: Todo API
  version: 1.0.0
servers:
  - url: http://localhost:3000
paths:
  /todos:
    get:
      summary: 获取待办列表
      parameters:
        - in: query
          name: done
          schema: { type: boolean }
      responses:
        '200':
          description: 成功
          content:
            application/json:
              schema:
                type: array
                items: { $ref: '#/components/schemas/Todo' }
    post:
      summary: 创建待办
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: '#/components/schemas/CreateTodo' }
      responses:
        '201':
          description: 已创建
          content:
            application/json:
              schema: { $ref: '#/components/schemas/Todo' }
        '422':
          description: 校验失败
components:
  schemas:
    Todo:
      type: object
      required: [id, title, done]
      properties:
        id: { type: integer }
        title: { type: string }
        done: { type: boolean }
    CreateTodo:
      type: object
      required: [title]
      properties:
        title: { type: string, minLength: 1, maxLength: 100 }
```

### 19.4.2 在 Node.js 中提供文档页面

**Express + swagger-ui-express：**

```bash
npm i swagger-ui-express yaml
```

```js
const fs = require('node:fs');
const YAML = require('yaml');
const swaggerUi = require('swagger-ui-express');

const spec = YAML.parse(fs.readFileSync('./openapi.yaml', 'utf8'));
app.use('/docs', swaggerUi.serve, swaggerUi.setup(spec));
// 访问 http://localhost:3000/docs
```

**其他框架的生成方案（均为第三方/官方插件，请查阅文档）：**

| 框架 | 方案 |
|---|---|
| Fastify | `@fastify/swagger` + `@fastify/swagger-ui`，直接从路由 Schema 生成文档 |
| NestJS | `@nestjs/swagger`，通过装饰器生成 |
| Express + Zod | 可借助 `zod-to-openapi` 之类的社区库（我对具体库的成熟度没有把握，选用前请自行评估） |

---

## 19.5 GraphQL 与 gRPC

### 19.5.1 GraphQL

**特点：** 客户端**精确声明**需要的字段，单个端点（通常 `/graphql`）；强类型 Schema；适合前端需求多变、聚合多个数据源的场景。

| 对比 | REST | GraphQL |
|---|---|---|
| 端点 | 多个 | 通常单个 |
| 返回字段 | 服务端决定 | 客户端决定 |
| 过度/不足获取 | 常见 | 可避免 |
| 缓存 | 利用 HTTP 缓存简单 | 较复杂 |
| 注意点 | — | N+1 查询（需 DataLoader）、查询深度/复杂度限制 |

使用 Apollo Server 的最小示例（ESM，`package.json` 里加 `"type": "module"`）：

```bash
npm i @apollo/server graphql
```

```js
// graphql-server.js
import { ApolloServer } from '@apollo/server';
import { startStandaloneServer } from '@apollo/server/standalone';

const typeDefs = `#graphql
  type Todo { id: ID!  title: String!  done: Boolean! }

  type Query {
    todos(done: Boolean): [Todo!]!
    todo(id: ID!): Todo
  }

  type Mutation {
    addTodo(title: String!): Todo!
    toggleTodo(id: ID!): Todo
  }
`;

let nextId = 1;
const todos = [];

const resolvers = {
  Query: {
    todos: (_, { done }) => (done === undefined || done === null ? todos : todos.filter((t) => t.done === done)),
    todo: (_, { id }) => todos.find((t) => t.id === id) ?? null,
  },
  Mutation: {
    addTodo: (_, { title }) => {
      const todo = { id: String(nextId++), title, done: false };
      todos.push(todo);
      return todo;
    },
    toggleTodo: (_, { id }) => {
      const todo = todos.find((t) => t.id === id);
      if (todo) todo.done = !todo.done;
      return todo ?? null;
    },
  },
};

const server = new ApolloServer({ typeDefs, resolvers });
const { url } = await startStandaloneServer(server, { listen: { port: 4000 } });
console.log(`GraphQL 运行在 ${url}`);
```

用 curl 调用：

```bash
curl -s localhost:4000/ -H 'Content-Type: application/json' \
  -d '{"query":"mutation { addTodo(title: \"学 GraphQL\") { id title done } }"}'

curl -s localhost:4000/ -H 'Content-Type: application/json' \
  -d '{"query":"{ todos { id title } }"}'
```

> 生产使用 GraphQL 时，务必限制查询深度/复杂度、关闭或限制内省、做好授权，防止恶意复杂查询拖垮服务。

### 19.5.2 gRPC

**特点：** 基于 HTTP/2 + Protocol Buffers（二进制，体积小、速度快）；通过 `.proto` 文件定义接口并生成代码；支持流式通信；适合**微服务内部**通信。浏览器直接调用需要额外代理（如 gRPC-Web）。

```bash
npm i @grpc/grpc-js @grpc/proto-loader
```

**1）定义接口 `todo.proto`：**

```proto
syntax = "proto3";
package todo;

service TodoService {
  rpc GetTodo (GetTodoRequest) returns (Todo);                 // 一元调用
  rpc ListTodos (ListTodosRequest) returns (stream Todo);      // 服务端流
}

message GetTodoRequest   { int32 id = 1; }
message ListTodosRequest { bool only_done = 1; }
message Todo { int32 id = 1; string title = 2; bool done = 3; }
```

**2）服务端：**

```js
// grpc-server.js
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');

const def = protoLoader.loadSync('todo.proto', {
  keepCase: true, longs: String, enums: String, defaults: true, oneofs: true,
});
const pkg = grpc.loadPackageDefinition(def).todo;

const data = [
  { id: 1, title: '学 gRPC', done: false },
  { id: 2, title: '写示例', done: true },
];

const server = new grpc.Server();
server.addService(pkg.TodoService.service, {
  GetTodo(call, callback) {
    const todo = data.find((t) => t.id === call.request.id);
    if (!todo) {
      return callback({ code: grpc.status.NOT_FOUND, message: 'Todo 不存在' });
    }
    callback(null, todo);
  },
  ListTodos(call) {
    for (const t of data) {
      if (!call.request.only_done || t.done) call.write(t);
    }
    call.end();
  },
});

server.bindAsync('0.0.0.0:50051', grpc.ServerCredentials.createInsecure(), (err, port) => {
  if (err) throw err;
  console.log('gRPC 监听', port);
  // 注意：旧版 @grpc/grpc-js 在 bindAsync 之后还需要调用 server.start()；
  // 新版本中该调用已被弃用。我不确定你安装版本的具体要求，请查阅其文档。
});
```

**3）客户端：**

```js
// grpc-client.js
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');

const def = protoLoader.loadSync('todo.proto', { keepCase: true, defaults: true });
const pkg = grpc.loadPackageDefinition(def).todo;

const client = new pkg.TodoService('localhost:50051', grpc.credentials.createInsecure());

client.GetTodo({ id: 1 }, (err, todo) => {
  if (err) return console.error(err.code, err.message);
  console.log('GetTodo:', todo);
});

const stream = client.ListTodos({ only_done: false });
stream.on('data', (t) => console.log('stream:', t));
stream.on('end', () => console.log('流结束'));
stream.on('error', (e) => console.error(e.message));
```

### 19.5.3 三者选型

| 场景 | 推荐 |
|---|---|
| 面向公众/第三方的开放 API | REST（通用、易调试、可缓存） |
| 前端页面需求多变、聚合多数据源 | GraphQL |
| 微服务内部、高性能、强类型、流式 | gRPC |

---

## 19.6 幂等性、限流、CORS

### 19.6.1 幂等性

**幂等**：同一请求执行一次和多次，对系统产生的影响相同。

- `GET`、`PUT`、`DELETE` 按语义天然幂等；`POST` 不是。
- 网络超时、客户端重试、用户连点，都会让 `POST`（如下单、支付）重复执行，必须设计防重。

**方案：`Idempotency-Key` 请求头。** 客户端为每次“逻辑操作”生成唯一 key（如 UUID），重试时携带相同 key；服务端记录 key 与结果，重复请求直接返回首次结果。

```js
// idempotency.js —— 内存版演示（生产应使用 Redis 或数据库，并设置过期时间）
const store = new Map(); // key -> { status: 'processing' | 'done', response }

function idempotency(req, res, next) {
  const key = req.get('Idempotency-Key');
  if (!key) return next(); // 也可以改为对关键接口强制要求

  const cacheKey = `${req.method}:${req.path}:${key}`;
  const hit = store.get(cacheKey);

  if (hit?.status === 'done') {
    res.setHeader('Idempotent-Replayed', 'true');
    return res.status(hit.response.status).json(hit.response.body); // 直接重放首次结果
  }
  if (hit?.status === 'processing') {
    return res.status(409).json({ error: { code: 'REQUEST_IN_PROGRESS', message: '相同请求正在处理中' } });
  }

  store.set(cacheKey, { status: 'processing' });

  // 拦截 res.json，记录首次结果
  const originalJson = res.json.bind(res);
  res.json = (body) => {
    store.set(cacheKey, { status: 'done', response: { status: res.statusCode, body } });
    return originalJson(body);
  };

  // 请求中断/失败时释放占位，允许重试
  res.on('close', () => {
    if (store.get(cacheKey)?.status === 'processing') store.delete(cacheKey);
  });

  next();
}

app.post('/orders', express.json(), idempotency, async (req, res) => {
  const order = { id: Date.now(), ...req.body };
  res.status(201).json(order);
});
```

测试：

```bash
curl -i -X POST localhost:3000/orders -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: abc-123' -d '{"item":"book"}'
# 再发一次相同的请求，响应相同，并带有 Idempotent-Replayed: true
```

真正的生产实现还需要：把 key 与**请求内容摘要**绑定（同 key 不同内容应拒绝）、原子的“检查并占位”（Redis `SET NX`）、过期策略。数据库层面也常配合**唯一约束**作为最后一道防线。

### 19.6.2 限流（Rate Limiting）

**目的：** 防止滥用与暴力破解，保护后端资源。超限返回 `429 Too Many Requests`，并建议带 `Retry-After` 头。

常见算法：

| 算法 | 特点 |
|---|---|
| 固定窗口 | 实现最简单；窗口边界可能出现双倍突发 |
| 滑动窗口 | 更平滑，开销较大 |
| 令牌桶 | 允许一定突发，长期速率受控，最常用 |
| 漏桶 | 输出速率恒定，平滑流量 |

**手写固定窗口限流中间件：**

```js
// rate-limit.js
function rateLimit({ windowMs = 60_000, max = 100, keyFn = (req) => req.ip } = {}) {
  const hits = new Map(); // key -> { count, resetAt }

  // 定期清理过期记录，避免内存无限增长
  setInterval(() => {
    const now = Date.now();
    for (const [k, v] of hits) if (v.resetAt <= now) hits.delete(k);
  }, windowMs).unref();

  return (req, res, next) => {
    const key = keyFn(req);
    const now = Date.now();
    let rec = hits.get(key);
    if (!rec || rec.resetAt <= now) {
      rec = { count: 0, resetAt: now + windowMs };
      hits.set(key, rec);
    }
    rec.count++;

    res.setHeader('X-RateLimit-Limit', max);
    res.setHeader('X-RateLimit-Remaining', Math.max(0, max - rec.count));

    if (rec.count > max) {
      res.setHeader('Retry-After', Math.ceil((rec.resetAt - now) / 1000));
      return res.status(429).json({ error: { code: 'RATE_LIMITED', message: '请求过于频繁，请稍后再试' } });
    }
    next();
  };
}

app.use('/api', rateLimit({ windowMs: 60_000, max: 60 }));
app.use('/login', rateLimit({ windowMs: 15 * 60_000, max: 5 })); // 登录接口更严格
```

注意事项：

1. **多实例部署**时内存计数不共享，应改用 Redis 等集中存储。
2. 在反向代理后面，`req.ip` 可能是代理地址，需要正确配置 Express 的 `trust proxy`，否则所有用户会被当成同一个 IP（该设置配置不当会引发安全问题，请参考官方文档）。
3. 成熟的现成方案如 `express-rate-limit`、Fastify 的 `@fastify/rate-limit`，也可以在网关/CDN 层做限流（具体 API 请查阅文档）。

### 19.6.3 CORS（跨域资源共享）

**同源策略**：浏览器限制网页脚本访问不同源（协议 + 域名 + 端口任一不同）的资源。CORS 是服务端通过响应头**授权**跨域访问的机制。

**注意：** CORS 是**浏览器**的限制，curl、服务端调用、Postman 不受影响；它**不是**服务端的安全防护手段。

**简单请求 vs 预检请求：**

- 简单请求（如 `GET`、表单类型的 `POST`）：浏览器直接发出，检查响应头。
- 非简单请求（如带 `Authorization` 头、`Content-Type: application/json`、`PUT/DELETE`）：浏览器先发 `OPTIONS` **预检**请求，服务端同意后才发真正请求。

预检请求与响应：

```
OPTIONS /todos HTTP/1.1
Origin: https://app.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: content-type, authorization

HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 600
Vary: Origin
```

**手写 CORS 中间件（白名单）：**

```js
const ALLOWED = new Set(['https://app.example.com', 'http://localhost:5173']);

function cors(req, res, next) {
  const origin = req.headers.origin;
  if (origin && ALLOWED.has(origin)) {
    res.setHeader('Access-Control-Allow-Origin', origin);   // 回显白名单中的 Origin
    res.setHeader('Vary', 'Origin');                        // 避免缓存错乱
    res.setHeader('Access-Control-Allow-Credentials', 'true'); // 允许携带 Cookie（需前端 credentials: 'include'）
    res.setHeader('Access-Control-Expose-Headers', 'X-Request-Id');
  }
  if (req.method === 'OPTIONS') {                           // 预检请求
    res.setHeader('Access-Control-Allow-Methods', 'GET,POST,PUT,PATCH,DELETE');
    res.setHeader('Access-Control-Allow-Headers', req.headers['access-control-request-headers'] || 'Content-Type, Authorization');
    res.setHeader('Access-Control-Max-Age', '600');
    return res.status(204).end();
  }
  next();
}
app.use(cors);
```

**使用 `cors` 包：**

```bash
npm i cors
```

```js
const cors = require('cors');
app.use(cors({
  origin: ['https://app.example.com', 'http://localhost:5173'],
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  maxAge: 600,
}));
```

**必须记住的规则：**

1. 带凭证（Cookie）时，`Access-Control-Allow-Origin` **不能**是 `*`，必须是具体的源。
2. 不要无脑反射任意 `Origin` 并同时允许凭证，这等同于对所有网站开放，存在严重安全风险。
3. 生产中使用来源**白名单**。
4. 预检请求需要在认证中间件**之前**处理，否则 `OPTIONS` 会因没带凭证被拒绝。

---

## 本章小结

1. REST 以资源为中心；状态码要准确；破坏性变更才升版本；**分页必须设上限、排序字段用白名单**。
2. 所有输入都要校验：TS 项目用 Zod，Schema 驱动用 Ajv，旧项目用 Joi。
3. 统一的错误格式（稳定的 `code` + 可读 `message` + `requestId`），不要泄露内部细节。
4. 用 OpenAPI 描述契约，并生成交互式文档。
5. REST 面向开放接口，GraphQL 灵活聚合，gRPC 擅长内部高性能通信。
6. `POST` 要靠幂等键防重；限流返回 429 并带 `Retry-After`；CORS 用白名单，并理解预检机制。

## 综合练习

把前几章的待办 API 升级为一个“生产风格”的小项目：

1. 路由前缀 `/v1`，支持分页（`page/pageSize`）、过滤（`done`）、排序（`sort`，白名单）。
2. 使用 Zod（或 Ajv）校验所有入参，校验失败返回统一的 `422` 错误结构。
3. 加入请求 ID、统一错误处理、全局限流（登录接口更严格）。
4. 为 `POST /v1/todos` 实现 `Idempotency-Key` 支持。
5. 配置 CORS 白名单，并用浏览器前端页面验证预检请求。
6. 编写 `openapi.yaml` 并通过 `/docs` 暴露 Swagger UI。
7. （进阶）用 GraphQL 或 gRPC 再暴露一份相同能力的接口，对比三种风格的差异。

---

> 说明：本文中涉及的第三方库（Express、Koa、Fastify、NestJS、Zod、Joi、Ajv、Apollo Server、gRPC 等）版本迭代较快，**具体 API 以所安装版本的官方文档为准**；文中标注“不确定”的位置，是我无法确认的细节，请自行核实。
