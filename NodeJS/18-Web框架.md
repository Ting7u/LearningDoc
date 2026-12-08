# 第 18 章 Web 框架

> 目标：理解主流 Node.js Web 框架的设计思想与基本用法。
> **建议：先精通一个，再了解其他。** 初学推荐从 Express 入手（资料最多，概念最基础），做企业级项目可选 NestJS，追求性能与 Schema 驱动可看 Fastify。
>
> ⚠️ 框架版本更新较快，本章 API 基于我所了解的主流版本，安装后请对照对应版本官方文档确认。

---

## 18.0 框架到底帮我们做了什么

回顾第 17 章手写的待办 API：路由匹配、读取并解析请求体、统一错误处理、校验……这些重复工作就是框架要解决的问题。

| 能力 | 原生 `http` | 框架 |
|---|---|---|
| 路由 | 手写正则 | 声明式路由 |
| 请求体解析 | 手写流读取 | 内置/插件 |
| 中间件 | 无 | 有，可组合 |
| 错误处理 | 手写 try/catch | 统一入口 |
| 校验/序列化 | 手写 | 插件或内置 |

---

## 18.1 Express

### 18.1.1 安装与第一个应用

```bash
mkdir express-demo && cd express-demo
npm init -y
npm i express
```

```js
// app.js
const express = require('express');
const app = express();

app.use(express.json()); // 解析 JSON 请求体

app.get('/', (req, res) => {
  res.send('Hello Express');
});

app.listen(3000, () => console.log('http://localhost:3000'));
```

### 18.1.2 路由

```js
// 路径参数、查询参数、请求体
app.get('/users/:id', (req, res) => {
  res.json({ id: req.params.id, verbose: req.query.verbose });
});

app.post('/users', (req, res) => {
  res.status(201).json({ created: req.body });
});
```

使用 `express.Router` 拆分模块：

```js
// routes/todos.js
const { Router } = require('express');
const router = Router();

let nextId = 1;
const todos = [];

router.get('/', (req, res) => res.json(todos));

router.post('/', (req, res) => {
  const { title } = req.body ?? {};
  if (typeof title !== 'string' || !title.trim()) {
    return res.status(400).json({ error: 'title 必填' });
  }
  const todo = { id: nextId++, title: title.trim(), done: false };
  todos.push(todo);
  res.status(201).json(todo);
});

router.get('/:id', (req, res, next) => {
  const todo = todos.find((t) => t.id === Number(req.params.id));
  if (!todo) {
    const err = new Error('Todo 不存在');
    err.status = 404;
    return next(err); // 交给错误处理中间件
  }
  res.json(todo);
});

module.exports = router;
```

```js
// app.js
const express = require('express');
const todosRouter = require('./routes/todos');

const app = express();
app.use(express.json());
app.use('/todos', todosRouter);
```

### 18.1.3 中间件

**中间件**是形如 `(req, res, next)` 的函数，按注册顺序依次执行，调用 `next()` 进入下一个；不调用 `next()` 则必须自己结束响应。

```js
// 1. 日志中间件
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    console.log(`${req.method} ${req.originalUrl} ${res.statusCode} ${Date.now() - start}ms`);
  });
  next();
});

// 2. 认证中间件（只作用于某个路径）
function auth(req, res, next) {
  const token = req.headers.authorization?.replace(/^Bearer\s+/i, '');
  if (token !== 'secret-token') {
    return res.status(401).json({ error: '未认证' });
  }
  req.user = { id: 1, name: 'demo' };
  next();
}
app.use('/admin', auth);

// 3. 路由级中间件
app.get('/profile', auth, (req, res) => res.json(req.user));
```

常用的官方/社区中间件（使用前请查阅各自文档）：

| 中间件 | 作用 |
|---|---|
| `express.json()` / `express.urlencoded()` | 解析请求体 |
| `express.static()` | 静态文件 |
| `cors` | 跨域 |
| `helmet` | 设置安全响应头 |
| `morgan` | 访问日志 |
| `compression` | 响应压缩 |
| `multer` | 文件上传 |

### 18.1.4 错误处理

**错误处理中间件**有 4 个参数 `(err, req, res, next)`，必须放在所有路由之后。

```js
// 404 兜底：放在所有路由之后
app.use((req, res) => {
  res.status(404).json({ error: 'Not Found' });
});

// 统一错误处理：放在最后
app.use((err, req, res, next) => {
  const status = err.status || 500;
  if (status >= 500) console.error(err);
  if (res.headersSent) return next(err); // 已经开始响应，交给 Express 默认处理
  res.status(status).json({
    error: status >= 500 ? 'Internal Server Error' : err.message,
  });
});
```

**异步错误**：

- Express 4：`async` 处理函数里抛出的错误/rejected Promise **不会**自动进入错误中间件，需要手动 `try/catch` 后 `next(err)`，或自己封装包装函数。
- Express 5：会自动把被 reject 的 Promise 转交给错误处理中间件。

```js
// 适用于 Express 4 的包装函数（在 Express 5 中也能正常工作）
const wrap = (fn) => (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next);

app.get('/users/:id', wrap(async (req, res) => {
  const user = await db.findUser(req.params.id); // 抛错会被 catch 转给 next
  if (!user) throw Object.assign(new Error('用户不存在'), { status: 404 });
  res.json(user);
}));
```

### 18.1.4 Express 小结

- 优点：简单、生态最大、资料最多。
- 缺点：本身只提供最小核心，校验、结构、类型都靠自己搭配；约定较少，项目大了容易混乱。

---

## 18.2 Koa

由 Express 原班团队打造，更精简，核心思想是**洋葱模型**与**基于 `async/await` 的中间件**。

```bash
npm i koa @koa/router koa-bodyparser
```

### 18.2.1 洋葱模型

中间件通过 `await next()` 把控制权交给下一层，下一层结束后再“回到”本层继续执行。执行顺序像剥洋葱：由外向内，再由内向外。

```js
// koa-onion.js
const Koa = require('koa');
const app = new Koa();

app.use(async (ctx, next) => {
  console.log('1 进入');
  await next();
  console.log('1 退出');
});

app.use(async (ctx, next) => {
  console.log('2 进入');
  await next();
  console.log('2 退出');
});

app.use(async (ctx) => {
  console.log('3 处理请求');
  ctx.body = 'Hello Koa';
});

app.listen(3000);
// 输出顺序：1 进入 → 2 进入 → 3 处理请求 → 2 退出 → 1 退出
```

这种模型使得“计时”“统一错误捕获”这类需要包裹后续逻辑的功能非常自然：

```js
// 计时中间件
app.use(async (ctx, next) => {
  const start = Date.now();
  await next();
  ctx.set('X-Response-Time', `${Date.now() - start}ms`);
});

// 全局错误捕获：放在最外层
app.use(async (ctx, next) => {
  try {
    await next();
  } catch (err) {
    ctx.status = err.status || 500;
    ctx.body = { error: ctx.status >= 500 ? 'Internal Server Error' : err.message };
    if (ctx.status >= 500) ctx.app.emit('error', err, ctx); // 触发应用级 error 事件用于记录日志
  }
});
```

### 18.2.2 `ctx` 上下文

Koa 把 `req`、`res` 封装在 `ctx` 中，并提供许多简写：

| 写法 | 含义 |
|---|---|
| `ctx.request` / `ctx.response` | Koa 封装的请求、响应对象 |
| `ctx.req` / `ctx.res` | Node 原生对象 |
| `ctx.method`、`ctx.path`、`ctx.query` | 请求方法、路径、查询对象 |
| `ctx.params` | 路径参数（由路由库提供） |
| `ctx.request.body` | 请求体（由 `koa-bodyparser` 等中间件提供） |
| `ctx.body = ...` | 设置响应体（对象自动转 JSON） |
| `ctx.status = 201` | 设置状态码 |
| `ctx.set(name, value)` | 设置响应头 |
| `ctx.throw(404, 'msg')` | 抛出带状态码的 HTTP 错误 |
| `ctx.state` | 推荐用来在中间件之间传递数据 |

### 18.2.3 完整示例

```js
// koa-app.js
const Koa = require('koa');
const Router = require('@koa/router');
const bodyParser = require('koa-bodyparser');

const app = new Koa();
const router = new Router({ prefix: '/todos' });

let nextId = 1;
const todos = [];

router.get('/', (ctx) => {
  ctx.body = todos;
});

router.post('/', (ctx) => {
  const { title } = ctx.request.body ?? {};
  if (typeof title !== 'string' || !title.trim()) {
    ctx.throw(400, 'title 必填');
  }
  const todo = { id: nextId++, title: title.trim(), done: false };
  todos.push(todo);
  ctx.status = 201;
  ctx.body = todo;
});

router.get('/:id', (ctx) => {
  const todo = todos.find((t) => t.id === Number(ctx.params.id));
  if (!todo) ctx.throw(404, 'Todo 不存在');
  ctx.body = todo;
});

app.use(async (ctx, next) => {            // 错误处理放最前
  try { await next(); }
  catch (err) {
    ctx.status = err.status || 500;
    ctx.body = { error: ctx.status >= 500 ? 'Internal Server Error' : err.message };
  }
});
app.use(bodyParser());
app.use(router.routes()).use(router.allowedMethods());

app.listen(3000, () => console.log('http://localhost:3000'));
```

### 18.2.4 与 Express 的区别

| 点 | Express | Koa |
|---|---|---|
| 中间件风格 | 回调 `next()`，线性 | `async/await` + 洋葱模型 |
| 内置能力 | 路由、静态文件、body 解析 | 几乎只有核心，其余靠插件 |
| 上下文 | `req` / `res` | 统一的 `ctx` |
| 错误处理 | 专用 4 参数中间件 | `try/catch` 包裹 `await next()` |

---

## 18.3 Fastify

特点：**高性能**、**插件体系**、**基于 JSON Schema 的校验与序列化**、内置日志（pino）。

```bash
npm i fastify
```

### 18.3.1 基本使用

```js
// fastify-app.js
const fastify = require('fastify')({ logger: true });

fastify.get('/', async (request, reply) => {
  return { hello: 'fastify' }; // 直接返回对象，自动序列化为 JSON
});

fastify.listen({ port: 3000 }).catch((err) => {
  fastify.log.error(err);
  process.exit(1);
});
```

Fastify 原生支持 `async` 处理函数：**返回值就是响应**，抛出异常会进入错误处理。

### 18.3.2 Schema 校验与序列化

给路由声明 JSON Schema，Fastify 会：

1. **校验**输入（`body`、`querystring`、`params`、`headers`），不合法自动返回 400；
2. **序列化**输出（`response`），只输出 Schema 中声明的字段（既提速，又能避免意外泄露字段如 `password`）。

```js
const createTodoSchema = {
  body: {
    type: 'object',
    required: ['title'],
    additionalProperties: false,
    properties: {
      title: { type: 'string', minLength: 1, maxLength: 100 },
    },
  },
  response: {
    201: {
      type: 'object',
      properties: {
        id: { type: 'integer' },
        title: { type: 'string' },
        done: { type: 'boolean' },
      },
    },
  },
};

let nextId = 1;
const todos = [];

fastify.post('/todos', { schema: createTodoSchema }, async (request, reply) => {
  const todo = { id: nextId++, title: request.body.title, done: false, secret: 'x' };
  todos.push(todo);
  reply.code(201);
  return todo; // secret 不在 response schema 中，不会被输出
});

fastify.get('/todos/:id', {
  schema: {
    params: {
      type: 'object',
      properties: { id: { type: 'integer' } }, // 路径参数字符串会被自动转换为整数
    },
  },
}, async (request, reply) => {
  const todo = todos.find((t) => t.id === request.params.id);
  if (!todo) return reply.code(404).send({ error: 'Not Found' });
  return todo;
});
```

> 校验在 Fastify 内部由 Ajv 完成，默认会做类型转换（coercion）等行为，具体默认选项请查阅所装版本的文档。

### 18.3.3 插件与封装

Fastify 一切皆插件。`fastify.register()` 注册的插件拥有**封装的作用域**：插件内部添加的装饰器、钩子、路由默认不会泄露到外部（父级）。

```js
// plugins/todos.js
async function todosPlugin(fastify, opts) {
  fastify.get('/', async () => []);
  fastify.get('/:id', async (req) => ({ id: req.params.id }));
}
module.exports = todosPlugin;
```

```js
// 注册，并加路径前缀
fastify.register(require('./plugins/todos'), { prefix: '/todos' });
```

需要让装饰器对外可见（跨作用域共享）时，使用 `fastify-plugin` 包装（第三方包，请参考官方文档）：

```js
const fp = require('fastify-plugin');

async function dbPlugin(fastify) {
  fastify.decorate('db', { /* 数据库连接 */ });
}
module.exports = fp(dbPlugin); // 其他路由里可使用 fastify.db
```

### 18.3.4 生命周期钩子与错误处理

```js
// 钩子：请求生命周期中的各个阶段
fastify.addHook('onRequest', async (request, reply) => {
  // 例如认证
});

fastify.addHook('onResponse', async (request, reply) => {
  request.log.info({ ms: reply.elapsedTime }, 'done'); // elapsedTime 需所装版本支持，请核对文档
});

// 统一错误处理
fastify.setErrorHandler((error, request, reply) => {
  if (error.validation) {
    return reply.code(400).send({ error: 'Bad Request', details: error.validation });
  }
  request.log.error(error);
  reply.code(error.statusCode || 500).send({
    error: (error.statusCode || 500) >= 500 ? 'Internal Server Error' : error.message,
  });
});
```

### 18.3.5 Fastify 小结

- 优点：性能好、Schema 驱动（校验、序列化、文档可联动）、插件封装清晰、内置日志。
- 学习点：理解“封装作用域”和 `fastify-plugin` 的用途。

---

## 18.4 NestJS

NestJS 是一个**基于 TypeScript 的渐进式框架**，设计灵感来自 Angular，强调**模块化、依赖注入、装饰器**。底层默认使用 Express，也可切换为 Fastify。适合中大型团队项目。

```bash
npm i -g @nestjs/cli
nest new nest-demo
cd nest-demo
npm i class-validator class-transformer
```

### 18.4.1 核心概念速览

| 概念 | 作用 | 类比 |
|---|---|---|
| Module（模块） | 组织代码的单元，声明控制器与提供者 | 一个功能域 |
| Controller（控制器） | 处理请求，定义路由 | 路由层 |
| Provider / Service（服务） | 业务逻辑，可被注入 | 业务层 |
| 依赖注入（DI） | 由框架创建并注入依赖，而不是自己 `new` | IoC 容器 |
| Guard（守卫） | 决定请求是否放行（认证/授权） | 权限检查 |
| Pipe（管道） | 转换与校验入参 | 参数处理 |
| Interceptor（拦截器） | 在处理前后插入逻辑（日志、响应包装、缓存） | AOP |
| Exception Filter | 统一处理异常 | 错误处理 |

请求流转的大致顺序（简化）：**中间件 → 守卫 → 拦截器（前）→ 管道 → 控制器 → 服务 → 拦截器（后）→ 异常过滤器（出错时）**。

### 18.4.2 一个完整的 Todos 模块

目录结构：

```
src/
├── main.ts
├── app.module.ts
└── todos/
    ├── todos.module.ts
    ├── todos.controller.ts
    ├── todos.service.ts
    └── dto/create-todo.dto.ts
```

```ts
// src/main.ts
import { NestFactory } from '@nestjs/core';
import { ValidationPipe } from '@nestjs/common';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,            // 自动剔除 DTO 中未声明的属性
      forbidNonWhitelisted: true, // 出现多余属性时直接报错
      transform: true,            // 自动转换为 DTO 实例及基础类型
    }),
  );
  await app.listen(3000);
}
bootstrap();
```

```ts
// src/app.module.ts
import { Module } from '@nestjs/common';
import { TodosModule } from './todos/todos.module';

@Module({ imports: [TodosModule] })
export class AppModule {}
```

```ts
// src/todos/dto/create-todo.dto.ts
import { IsString, IsNotEmpty, MaxLength } from 'class-validator';

export class CreateTodoDto {
  @IsString()
  @IsNotEmpty()
  @MaxLength(100)
  title!: string;
}
```

```ts
// src/todos/todos.service.ts
import { Injectable, NotFoundException } from '@nestjs/common';
import { CreateTodoDto } from './dto/create-todo.dto';

export interface Todo { id: number; title: string; done: boolean }

@Injectable()
export class TodosService {
  private nextId = 1;
  private todos: Todo[] = [];

  findAll(): Todo[] {
    return this.todos;
  }

  findOne(id: number): Todo {
    const todo = this.todos.find((t) => t.id === id);
    if (!todo) throw new NotFoundException(`Todo ${id} 不存在`);
    return todo;
  }

  create(dto: CreateTodoDto): Todo {
    const todo = { id: this.nextId++, title: dto.title, done: false };
    this.todos.push(todo);
    return todo;
  }
}
```

```ts
// src/todos/todos.controller.ts
import { Body, Controller, Get, Param, ParseIntPipe, Post, UseGuards, UseInterceptors } from '@nestjs/common';
import { TodosService } from './todos.service';
import { CreateTodoDto } from './dto/create-todo.dto';
import { AuthGuard } from '../common/auth.guard';
import { LoggingInterceptor } from '../common/logging.interceptor';

@Controller('todos')
@UseInterceptors(LoggingInterceptor)
export class TodosController {
  // 依赖注入：Nest 自动创建 TodosService 并传入
  constructor(private readonly todosService: TodosService) {}

  @Get()
  findAll() {
    return this.todosService.findAll();
  }

  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) { // 管道：字符串 → 整数，失败自动 400
    return this.todosService.findOne(id);
  }

  @Post()
  @UseGuards(AuthGuard)                              // 守卫：需要认证
  create(@Body() dto: CreateTodoDto) {               // 全局 ValidationPipe 自动校验
    return this.todosService.create(dto);
  }
}
```

```ts
// src/todos/todos.module.ts
import { Module } from '@nestjs/common';
import { TodosController } from './todos.controller';
import { TodosService } from './todos.service';

@Module({
  controllers: [TodosController],
  providers: [TodosService],
})
export class TodosModule {}
```

### 18.4.3 守卫、拦截器示例

```ts
// src/common/auth.guard.ts
import { CanActivate, ExecutionContext, Injectable, UnauthorizedException } from '@nestjs/common';

@Injectable()
export class AuthGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const req = context.switchToHttp().getRequest();
    const token = req.headers['authorization']?.replace(/^Bearer\s+/i, '');
    if (token !== 'secret-token') throw new UnauthorizedException();
    req.user = { id: 1 };
    return true; // 返回 true 放行，false 拒绝（默认 403）
  }
}
```

```ts
// src/common/logging.interceptor.ts
import { CallHandler, ExecutionContext, Injectable, NestInterceptor } from '@nestjs/common';
import { Observable, tap } from 'rxjs';

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<unknown> {
    const start = Date.now();
    return next.handle().pipe(
      tap(() => console.log(`处理耗时 ${Date.now() - start}ms`)),
    );
  }
}
```

拦截器也可以用 `map` 操作符统一包装响应（见第 19 章统一响应格式）。

### 18.4.3 NestJS 小结

- 优点：结构规范、依赖注入便于测试与解耦、TypeScript 友好、官方模块丰富（配置、ORM、Swagger、微服务等）。
- 缺点：概念较多、学习曲线陡，小项目可能“过重”。
- 学习顺序建议：先掌握 Express 与 TypeScript，再学 Nest，会更容易理解它“为什么这样设计”。

---

## 18.5 四个框架对比与选型

| 维度 | Express | Koa | Fastify | NestJS |
|---|---|---|---|---|
| 学习曲线 | 低 | 低-中 | 中 | 较高 |
| 风格 | 回调中间件 | async 洋葱模型 | 插件 + Schema | 模块 + DI + 装饰器 |
| 内置功能 | 较少 | 极少 | 较多（校验、日志） | 很多（体系完整） |
| TypeScript | 靠类型包 | 靠类型包 | 支持良好 | 一等公民 |
| 适合 | 入门、小中型、原型 | 喜欢精简与自由组合 | 追求性能、Schema 驱动 | 大型团队、长期维护 |

关于“谁性能更高”：Fastify 官方宣称性能优于 Express 与 Koa，但具体数值取决于测试场景与版本，**我没有可核实的统一基准数据，请以你自己的压测为准**。多数业务中瓶颈在数据库和外部调用，而不是框架本身。

---

## 本章小结

1. 框架的本质：路由 + 中间件 + 请求/响应抽象 + 错误处理。
2. Express 的错误中间件有 4 个参数；Express 4 中 async 错误需手动转交，Express 5 会自动处理。
3. Koa 的洋葱模型适合“包裹式”逻辑，`ctx` 统一了请求响应。
4. Fastify 以 JSON Schema 驱动校验与序列化，插件有封装作用域。
5. NestJS 用模块、DI、装饰器组织大型应用，Guard/Pipe/Interceptor 各司其职。

## 练习

1. 用 Express 实现完整的待办 CRUD（含 PATCH、DELETE），并写统一错误处理。
2. 用 Koa 写一个“请求耗时 + 请求 ID”中间件，并在日志中输出。
3. 用 Fastify 为待办接口增加 `querystring` Schema（`done` 布尔、`limit` 整数，设默认值与最大值）。
4. 用 NestJS 为 Todos 增加 `PATCH /todos/:id` 与 `DELETE /todos/:id`，并加一个全局异常过滤器返回统一错误格式。
