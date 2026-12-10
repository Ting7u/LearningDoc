# 第 26 章 TypeScript

> 本章主线：**TypeScript = JavaScript + 编译期类型检查**。类型只存在于"写代码和检查代码"的阶段，运行时全部消失。
> 示例延续 MiniShop：用户、订单、统一响应、仓储接口。

**阅读说明（关于准确性）**：
- 类型系统基础（接口、泛型、工具类型）是稳定知识，我有把握。
- `tsconfig.json` 的选项、Node 的 TS 运行支持**随版本变化**。我在写本章时查阅了 Node.js 官方文档（nightly 文档镜像）确认了"类型剥离"的版本状态（见第 5 节），但**选项的具体推荐值、TypeScript 版本细节，仍请以你安装版本的官方文档为准**。标有 ⚠ 的是我不确定、需要你核对的点。

---

## 目录

1. 为什么用 TypeScript
2. 类型系统基础
3. 接口与类型别名
4. 泛型
5. 工具类型
6. 类型收窄与可辨识联合
7. `tsconfig.json` 与模块解析
8. 类型声明与 `@types/node`
9. 运行方式：tsc、tsx、Node 内置类型剥离
10. 综合示例：MiniShop 类型化 API
11. 常见坑
12. 本章小结与练习

---

## 1. 为什么用 TypeScript

```js
function calcTotal(order) {
  return order.items.reduce((s, i) => s + i.price * i.qty, 0);
}
calcTotal({ item: [] }); // 拼错了 items → 运行时才炸：Cannot read properties of undefined
```

TypeScript 在**写代码时**就能发现：

```ts
interface Order { items: { price: number; qty: number }[] }
calcTotal({ item: [] }); // ❌ 编译期报错：对象字面量只能指定已知属性，'item' 不在类型 'Order' 中
```

收益：提前发现拼写/类型错误、编辑器补全、重构更安全、类型即文档。
代价：多一层学习与构建配置；**类型检查不等于运行时校验**（见第 11 节）。

---

## 2. 类型系统基础

### 2.1 基本类型与标注

```ts
const name: string = 'Tom';
const age: number = 18;
const ok: boolean = true;
const nothing: null = null;
const notSet: undefined = undefined;
const big: bigint = 10n;
const id: symbol = Symbol('id');

// 多数时候不用手写，TS 会推断
const price = 99;            // 推断为 number
const tags = ['a', 'b'];     // 推断为 string[]
```

**原则**：**变量让它推断，函数参数和公共 API 的返回值手动标注**。

### 2.2 数组、元组、对象

```ts
const ids: number[] = [1, 2, 3];
const names: Array<string> = ['a'];            // 等价写法

const pair: [string, number] = ['age', 18];     // 元组：定长、各位置类型固定

const user: { id: number; name: string; email?: string } = { id: 1, name: 'Tom' };
// email? 表示可选属性，类型是 string | undefined
```

### 2.3 联合类型与字面量类型

```ts
type OrderStatus = 'pending' | 'paid' | 'shipped' | 'closed'; // 字面量联合 —— 替代枚举的常见做法

let s: OrderStatus = 'paid';
s = 'done'; // ❌ 不在联合内

function show(id: string | number) {
  // id 此时是 string | number，只能使用两者共有的操作
}
```

### 2.4 `any`、`unknown`、`never`

| 类型 | 含义 | 使用建议 |
|---|---|---|
| `any` | 关闭类型检查，什么都能做 | **尽量避免**；它会"传染" |
| `unknown` | "不知道是什么"，使用前必须先收窄 | **处理外部输入首选** |
| `never` | 永不存在的值（如永远抛错的函数返回值、穷尽检查） | 用于穷尽检查 |
| `void` | 函数不返回有意义的值 | 回调/无返回函数 |

```ts
function parse(input: unknown) {
  if (typeof input === 'string') return input.toUpperCase(); // 收窄后才可用
  throw new Error('需要字符串');
}
```

### 2.5 函数类型

```ts
function add(a: number, b: number): number { return a + b; }

const greet = (name: string, greeting = 'Hi'): string => `${greeting}, ${name}`;

// 函数类型别名
type Handler = (req: { id: string }) => Promise<void>;

// 可选参数、剩余参数
function log(msg: string, ...rest: unknown[]) {}
```

### 2.6 `as const` 与 `satisfies`

```ts
const ROLES = ['admin', 'user'] as const;       // 推断为只读元组 readonly ['admin','user']
type Role = typeof ROLES[number];               // 'admin' | 'user'

const config = {
  port: 3000,
  mode: 'dev',
} satisfies { port: number; mode: 'dev' | 'prod' };
// satisfies：校验"符合该类型"，但保留更精确的推断（port 仍是 number，mode 是 'dev'）
```

---

## 3. 接口与类型别名

### 3.1 interface

```ts
interface User {
  id: string;
  name: string;
  email?: string;          // 可选
  readonly createdAt: Date; // 只读：初始化后不能改
}

interface Admin extends User {
  permissions: string[];
}

// interface 可以"声明合并"（同名多次声明会合并），第 8 节扩展 Express 类型会用到
interface User { age?: number }
```

### 3.2 type 别名

```ts
type ID = string | number;
type Point = { x: number; y: number };
type Pair<T> = [T, T];
type Callback = (err: Error | null, data?: string) => void;

// 交叉类型：同时满足
type AdminUser = User & { permissions: string[] };
```

### 3.3 interface 与 type 怎么选

- 描述**对象形状**：两者几乎等价，团队统一即可。
- 需要**联合、元组、映射类型、条件类型**：只能用 `type`。
- 需要**声明合并**（扩展第三方类型）：只能用 `interface`。

我的建议（经验性，不是规定）：对象形状优先 `interface`，其余用 `type`。

### 3.4 索引签名与 Record

```ts
interface Dict { [key: string]: number }
const stock: Record<string, number> = { apple: 10, pear: 5 }; // 更常用
```

---

## 4. 泛型

泛型 = **类型层面的参数**，让一段代码适用于多种类型而不丢失类型信息。

### 4.1 函数泛型

```ts
function first<T>(arr: T[]): T | undefined {
  return arr[0];
}
const a = first([1, 2, 3]);   // a: number | undefined
const b = first(['x']);        // b: string | undefined
```

### 4.2 约束：`extends`

```ts
function pluck<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
const u = { id: 'u1', age: 20 };
pluck(u, 'age');  // number
pluck(u, 'nope'); // ❌ 'nope' 不是 keyof typeof u
```

### 4.3 泛型接口与类

```ts
// 统一 API 响应
interface ApiResponse<T> {
  code: number;
  message: string;
  data: T;
}

// 通用仓储接口
interface Repository<T, ID = string> {
  findById(id: ID): Promise<T | null>;
  save(entity: T): Promise<T>;
  delete(id: ID): Promise<void>;
}

class Page<T> {
  constructor(public items: T[], public total: number) {}
}
```

### 4.4 默认类型参数

```ts
interface Result<T = unknown, E = Error> { ok: boolean; value?: T; error?: E }
```

### 4.5 条件类型与 `infer`（进阶，了解即可）

```ts
type ElementOf<T> = T extends (infer U)[] ? U : never;
type X = ElementOf<string[]>; // string

// 内置的 ReturnType 就是这么实现的思路：
type MyReturnType<F> = F extends (...args: any[]) => infer R ? R : never;
```

---

## 5. 工具类型

TypeScript 内置了一批"从已有类型生成新类型"的工具。以下 `User` 为例：

```ts
interface User {
  id: string;
  name: string;
  email: string;
  password: string;
  age?: number;
}
```

| 工具类型 | 作用 | 示例 |
|---|---|---|
| `Partial<T>` | 所有属性变可选 | `Partial<User>`：用于 PATCH 更新 |
| `Required<T>` | 所有属性变必填 | |
| `Readonly<T>` | 所有属性只读 | |
| `Pick<T, K>` | 挑选部分属性 | `Pick<User, 'id' \| 'name'>` |
| `Omit<T, K>` | 排除部分属性 | `Omit<User, 'password'>`：对外返回 |
| `Record<K, V>` | 键值映射类型 | `Record<OrderStatus, number>` |
| `Exclude<U, X>` | 从联合中去掉某些成员 | `Exclude<'a'\|'b', 'a'>` → `'b'` |
| `Extract<U, X>` | 从联合中保留某些成员 | |
| `NonNullable<T>` | 去掉 `null`/`undefined` | |
| `ReturnType<F>` | 函数返回值类型 | `ReturnType<typeof fn>` |
| `Parameters<F>` | 函数参数元组类型 | |
| `Awaited<T>` | 展开 Promise | `Awaited<Promise<string>>` → `string` |

### 5.1 MiniShop 中的实际用法

```ts
type CreateUserDto = Omit<User, 'id'>;                      // 创建时不需要 id
type UpdateUserDto = Partial<Omit<User, 'id' | 'password'>>; // 更新：可选字段，不能改 id/password
type PublicUser    = Omit<User, 'password'>;                // 返回给前端时去掉密码

type StatusCount = Record<OrderStatus, number>;
const counts: StatusCount = { pending: 3, paid: 5, shipped: 2, closed: 1 }; // 少一个键就报错 → 穷尽性保证

async function loadUser() { return { id: 'u1', name: 'Tom' }; }
type Loaded = Awaited<ReturnType<typeof loadUser>>;         // { id: string; name: string }
```

### 5.2 自定义映射类型

```ts
type Nullable<T> = { [K in keyof T]: T[K] | null };
type Getters<T> = { [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K] };
// Getters<{ name: string }> → { getName: () => string }
```

---

## 6. 类型收窄与可辨识联合

**类型收窄（narrowing）**：通过判断，让 TS 在某个分支内知道更精确的类型。

```ts
function len(x: string | string[] | null) {
  if (x === null) return 0;               // 此处 x 排除 null
  if (typeof x === 'string') return x.length;   // 此处 x: string
  return x.length;                              // 此处 x: string[]
}

// instanceof、in、自定义类型守卫
function isError(e: unknown): e is Error {
  return e instanceof Error;
}
try { /* ... */ } catch (e) {          // 注意：catch 里的 e 类型是 unknown（严格模式下）或 any
  if (isError(e)) console.error(e.message);
}
```

### 6.1 可辨识联合（Discriminated Union）

用一个**公共的字面量字段**（"判别字段"）区分联合成员，非常适合建模"多种结果/事件/状态"：

```ts
type Result<T> =
  | { ok: true;  value: T }
  | { ok: false; error: string };

function handle(r: Result<number>) {
  if (r.ok) {
    console.log(r.value);   // 此处 r 被收窄为 { ok: true; value: number }
  } else {
    console.log(r.error);   // 此处 r 被收窄为 { ok: false; error: string }
  }
}

// 事件建模，对应第 24 章的消息
type OrderEvent =
  | { type: 'created'; orderId: string; amount: number }
  | { type: 'paid';    orderId: string; paidAt: string }
  | { type: 'closed';  orderId: string; reason: string };

function on(e: OrderEvent) {
  switch (e.type) {
    case 'created': return e.amount;
    case 'paid':    return e.paidAt;
    case 'closed':  return e.reason;
    default: {
      // 穷尽检查：如果将来新增事件类型却忘了在这里处理，这一行会编译报错
      const _exhaustive: never = e;
      return _exhaustive;
    }
  }
}
```

---

## 7. `tsconfig.json` 与模块解析

### 7.1 最小配置（面向 Node 的现代写法）

```jsonc
{
  "compilerOptions": {
    // ---- 输出相关 ----
    "target": "ES2022",          // 编译到的 JS 版本；Node 18+ 基本都支持 ES2022（⚠ 按你的 Node 版本选）
    "module": "NodeNext",        // 模块系统：按 Node 规则（根据 package.json 的 type 决定 ESM/CJS）
    "moduleResolution": "NodeNext",
    "outDir": "dist",
    "rootDir": "src",
    "sourceMap": true,

    // ---- 严格性 ----
    "strict": true,                       // 一键开启一组严格检查（强烈建议）
    "noUncheckedIndexedAccess": true,     // arr[0] 的类型变成 T | undefined，更安全
    "noImplicitOverride": true,

    // ---- 互操作 & 体验 ----
    "esModuleInterop": true,
    "skipLibCheck": true,                 // 跳过 node_modules 里 .d.ts 的检查，加快编译
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist"]
}
```

### 7.2 关键选项解释

| 选项 | 作用 |
|---|---|
| `strict` | 开启 `strictNullChecks`、`noImplicitAny` 等一组严格选项。**新项目必开** |
| `target` | 生成的 JS 语法版本；不影响类型库 |
| `lib` | 可用的内置类型库（如 `DOM`）。Node 项目通常**不需要 DOM**；不写则按 `target` 给默认值 ⚠ |
| `module` / `moduleResolution` | 决定如何解析 `import`；Node 直接运行用 `NodeNext`，交给打包器处理则常用 `bundler` |
| `outDir` / `rootDir` | 输出目录 / 源码根目录 |
| `noEmit` | 只做类型检查，不产出文件（配合 tsx / 打包器 / Node 直接运行 `.ts` 时使用） |
| `skipLibCheck` | 跳过 `.d.ts` 检查，提速，常开 |
| `esModuleInterop` | 改善 CJS 模块的默认导入体验 |
| `verbatimModuleSyntax` | 强制：仅类型的导入必须写 `import type`，让"哪些导入会被擦除"一目了然 |
| `erasableSyntaxOnly` | **只允许"可擦除"的 TS 语法**（禁止 enum、带运行时代码的 namespace、构造函数参数属性等）。需要较新的 TypeScript（我记得是 5.8 起 ⚠） |
| `allowImportingTsExtensions` | 允许 `import './a.ts'`（必须配合 `noEmit` 等，⚠ 具体约束请查文档） |
| `rewriteRelativeImportExtensions` | 编译时把相对路径中的 `.ts` 改写成 `.js`（⚠ 需要较新的 TS 版本，请查文档确认） |

### 7.3 模块解析：最容易踩坑的地方

在 **Node 原生 ESM**（`package.json` 里 `"type": "module"`）下，相对导入**必须带扩展名**：

```ts
// ✅ 在 NodeNext 下，即使源码是 .ts，导入时也要写 .js（指向"编译后"的文件）
import { foo } from './foo.js';

// ❌ 没有扩展名，Node ESM 解析不了
import { foo } from './foo';
```

这很反直觉：**写 `.js` 但磁盘上是 `.ts`**。TS 在 `NodeNext` 模式下会把 `./foo.js` 映射回 `./foo.ts` 做类型检查。

如果你让 **Node 直接运行 `.ts`**（第 9 节），则要写 `./foo.ts`（真实存在的文件名），并配合 `allowImportingTsExtensions` 等选项。两种风格不要混用。

### 7.4 路径别名 `paths`

```jsonc
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": { "@/*": ["src/*"] }
  }
}
```

⚠ **`paths` 只影响类型检查，不会改写运行时的路径！** `tsc` 编译后 `@/foo` 依然是 `@/foo`，Node 找不到。需要打包器（esbuild/tsup）、`tsx`，或额外的运行时解析方案。另外据 Node 官方文档，Node 自身**忽略** `tsconfig.json`，所以不支持 `paths`（见第 9 节）。

---

## 8. 类型声明与 `@types/node`

### 8.1 为什么需要声明文件

JS 库没有类型信息。TS 用 `.d.ts`（声明文件）描述"这个库长什么样"。获取方式有三种：

1. **库自带**：`package.json` 里有 `types`/`typings` 字段（现代库大多自带，如 `zod`、`bullmq`、`@aws-sdk/*`）。
2. **DefinitelyTyped**：社区维护，包名 `@types/xxx`（如 `@types/express`、`@types/node`）。
3. **自己写**：`declare module 'xxx'`。

```bash
npm i -D typescript @types/node
npm i express
npm i -D @types/express
```

### 8.2 `@types/node`

提供 Node 内置模块（`fs`、`path`、`process`、`Buffer`……）的类型。

- 没装它，`import fs from 'node:fs'` 会报"找不到模块或类型声明"。
- **版本要与你运行的 Node 主版本对应**（如用 Node 22，装 `@types/node@22`），否则可能提示你用了运行时不存在的 API，或看不到新 API。
- `tsconfig` 里的 `types` 选项如果设置了，只会加载列出的全局类型包；需要时写 `"types": ["node"]`。

### 8.3 自己写声明

**为没有类型的库写最简声明**（放在 `src/types/legacy-lib.d.ts`）：

```ts
declare module 'legacy-lib' {
  export function doIt(input: string): number;
}
```

**扩展第三方类型**（最常见：给 Express 的 `Request` 加上 `user` 字段）：

```ts
// src/types/express.d.ts
import 'express';

declare global {
  namespace Express {
    interface Request {
      user?: { id: string; role: 'admin' | 'user' };
    }
  }
}
export {}; // 让该文件成为"模块"
```

之后在中间件里 `req.user = {...}`，处处都有类型。这里用到的是接口**声明合并**。

⚠ 这个写法依赖 `@types/express` 的内部结构（`Express` 全局命名空间），**不同版本可能有差异**，请以你安装的版本为准。要让 TS 发现这个 `.d.ts`，需要它被 `tsconfig.json` 的 `include` 覆盖。

### 8.4 `import type` 与 `export type`

```ts
import type { User } from './types.js';       // 只导入类型，编译后整行删除
import { type User, createUser } from './u.js'; // 混合写法：只标记 User 为类型
```

作用：明确"这是类型"，避免循环依赖，并且**对第 9 节的"类型剥离"是必需的**。

---

## 9. 运行方式：tsc、tsx、Node 内置类型剥离

TS 不能被 Node 直接理解（传统上）。主要有三条路。

### 9.1 方式一：`tsc` 编译后运行（最传统，产物最可控）

```bash
npm i -D typescript @types/node
npx tsc --init          # 生成 tsconfig.json（⚠ 默认内容随 TS 版本变化，请自行检查）
npx tsc                 # 按 tsconfig 编译，产出到 outDir
node dist/index.js      # 运行编译后的 JS
```

```jsonc
// package.json
{
  "type": "module",
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js",
    "typecheck": "tsc --noEmit"
  }
}
```

- 优点：官方工具，类型检查 + 产出一步到位；生产环境运行的是纯 JS，启动快、依赖少。
- 缺点：开发时每次改动要重编译（可用 `tsc --watch`）。

### 9.2 方式二：`tsx`（开发期最方便）

`tsx` 是第三方工具，**直接运行 `.ts` 文件**，支持 ESM/CJS、`watch` 模式，**不做类型检查**（只转译）。

```bash
npm i -D tsx
npx tsx src/index.ts
npx tsx watch src/index.ts   # 文件变化自动重启
```

```jsonc
{
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "typecheck": "tsc --noEmit"   // 类型检查要单独跑！
  }
}
```

据 Node 官方文档，若想要"对所有 TS 语法与特性的完整支持"（包括 `tsconfig.json`），推荐使用第三方包如 `tsx`。（`tsx` 的具体能力、选项以其文档为准。）

### 9.3 方式三：Node 内置"类型剥离"（type stripping）

**这是什么**：Node 把 `.ts` 文件中的**类型标注**直接**替换为空白**，剩下的就是合法 JS，然后运行。**不做类型检查**，也**不转换**需要生成代码的语法。

**版本状态**（我查阅 Node.js 官方文档确认的信息）：

| 版本 | 状态 |
|---|---|
| v22.6.0 | 首次加入（需要实验标志） |
| v23.6.0 / v22.18.0 | **默认启用** |
| v24.12.0 / v25.2.0 | 标记为 **stable**，且不再输出实验性警告 |
| v26.0.0 | `--experimental-transform-types` 标志被移除 |

⚠ 这些版本号来自文档的变更记录；**你实际使用的 Node 版本是否支持、行为是否一致，请用 `node --version` 对照官方文档确认**。文档里还提到：想关闭可使用 `--no-strip-types`。

**用法**：

```bash
node src/index.ts     # 在支持且默认启用的版本上，直接运行
```

**它的限制（这是重点）**：

1. **不做类型检查**。类型错了照样运行，所以仍需 `tsc --noEmit` 来检查。
2. **只支持"可擦除语法"**。会"生成代码"的 TS 特性会报 `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX`：

```ts
// ❌ enum：需要生成对象
enum Color { Red, Green }

// ❌ 含运行时代码的 namespace
namespace A { export let x = 1 }

// ❌ 构造函数参数属性：需要生成赋值语句
class User {
  constructor(private name: string) {}
}

// ✅ 只含类型的 namespace 可以（官方文档给出的例子）
namespace TypeOnly { export type A = string }

// ✅ 改写：用字面量联合代替 enum；显式声明字段代替参数属性
type Color = 'red' | 'green';
class User2 {
  private name: string;
  constructor(name: string) { this.name = name; }
}
```

3. **导入类型必须写 `type`**。Node 无法判断一个导入是类型还是值，不写 `type` 会被当成值导入，运行时报错：

```ts
// ❌ 运行时会尝试去 './types.ts' 里找名为 User 的导出值
import { User } from './types.ts';

// ✅
import type { User } from './types.ts';
```

`tsconfig` 的 `verbatimModuleSyntax` 可以让编译器帮你检查这一点（官方文档也提到了这个选项）。

4. **导入路径要写真实扩展名**（`./foo.ts`），因为 Node 只是剥离类型，不会改写路径。
5. **Node 不读取 `tsconfig.json`**。因此依赖 tsconfig 的特性（如 `paths` 别名、把新语法降级到旧语法）**都不支持**。
6. **不处理 `node_modules` 里的 `.ts`**：官方文档明确，Node 拒绝处理 `node_modules` 路径下的 TS 文件（用意是不鼓励发布 TS 源码包）。
7. **装饰器**：官方文档指出由于装饰器当时是 TC39 stage 3 提案，Node 不转换它们，会出现解析错误；之后是否变化，请查看你版本的文档。
8. 官方文档推荐配合 TypeScript 5.8+，并给出了一组推荐的 `tsconfig` 选项用于让 `tsc` 的检查与 Node 行为一致。**具体选项我在检索结果中没有看到完整内容，请直接查阅 Node.js 文档的 "Modules: TypeScript" 一节**，这里不凭记忆列出以免出错。

### 9.4 三种方式如何选

| 场景 | 建议 |
|---|---|
| 生产构建、对产物有要求 | `tsc`（或第 27 章的打包器）编译成 JS，运行 JS |
| 日常开发、想要热重载 | `tsx watch` |
| 小脚本、工具、学习 | `node file.ts`（版本满足、且只用可擦除语法时） |
| 需要 `paths`、装饰器、`enum` 等 | `tsx` 或打包器，而不是 Node 内置剥离 |
| **所有方式通用** | 一定要单独跑 `tsc --noEmit` 做类型检查（CI 里必跑） |

> 一个容易混淆的点：**"能运行"不等于"类型正确"**。tsx 和 Node 内置剥离都不检查类型。

---

## 10. 综合示例：MiniShop 类型化 API

**目录**

```
src/
  types.ts
  repo.ts
  service.ts
  index.ts
```

**types.ts**

```ts
export type OrderStatus = 'pending' | 'paid' | 'shipped' | 'closed';

export interface OrderItem {
  productId: string;
  price: number;
  qty: number;
}

export interface Order {
  id: string;
  userId: string;
  items: OrderItem[];
  status: OrderStatus;
  createdAt: Date;
}

export type CreateOrderDto = Pick<Order, 'userId' | 'items'>;

export interface Repository<T, ID = string> {
  findById(id: ID): Promise<T | null>;
  save(entity: T): Promise<T>;
}

export type Result<T, E = string> =
  | { ok: true; value: T }
  | { ok: false; error: E };
```

**repo.ts**（内存实现，便于练习）

```ts
import type { Order, Repository } from './types.ts';  // 注意 import type；扩展名写 .ts（面向 Node 直接运行；用 tsc/NodeNext 时请按第 7.3 节调整）

export class InMemoryOrderRepo implements Repository<Order> {
  private store = new Map<string, Order>();

  async findById(id: string): Promise<Order | null> {
    return this.store.get(id) ?? null;
  }

  async save(order: Order): Promise<Order> {
    this.store.set(order.id, order);
    return order;
  }
}
```

**service.ts**

```ts
import { randomUUID } from 'node:crypto';
import type { CreateOrderDto, Order, Repository, Result } from './types.ts';

export class OrderService {
  private repo: Repository<Order>;
  constructor(repo: Repository<Order>) { this.repo = repo; }

  async create(dto: CreateOrderDto): Promise<Result<Order>> {
    if (dto.items.length === 0) return { ok: false, error: '订单不能为空' };

    const order: Order = {
      id: randomUUID(),
      userId: dto.userId,
      items: dto.items,
      status: 'pending',
      createdAt: new Date(),
    };
    return { ok: true, value: await this.repo.save(order) };
  }

  static total(order: Order): number {
    return order.items.reduce((sum, i) => sum + i.price * i.qty, 0);
  }
}
```

**index.ts**

```ts
import { InMemoryOrderRepo } from './repo.ts';
import { OrderService } from './service.ts';

const svc = new OrderService(new InMemoryOrderRepo());

const r = await svc.create({
  userId: 'u1',
  items: [{ productId: 'p1', price: 100, qty: 2 }],
});

if (r.ok) {
  console.log('订单创建成功', r.value.id, OrderService.total(r.value));
} else {
  console.error(r.error);
}
```

**运行（三种任选）**

```bash
npx tsx src/index.ts          # 方式二
node src/index.ts             # 方式三（需满足第 9.3 节的版本与语法条件）
npx tsc --noEmit              # 任何方式下都要单独做类型检查
```

⚠ 本示例同时用了 `import ... from './x.ts'`（带 `.ts`）。如果你选择 `tsc` + `NodeNext` 编译到 JS，则按 7.3 节应写 `.js`，或使用相应的 `tsconfig` 选项；两种风格需要统一，具体组合请查阅官方文档。

**这里用到的类型技巧**：`Pick`（DTO）、泛型接口 `Repository<T>`、可辨识联合 `Result<T>`、`import type`、不使用 `enum` 和参数属性（保证能被 Node 类型剥离直接运行）。

---

## 11. 常见坑

1. **把"类型"当成"运行时校验"**：
   ```ts
   const body = req.body as CreateOrderDto; // 只是"告诉编译器相信我"，运行时不会检查！
   ```
   用户真的传来 `{ items: 'abc' }`，程序照样炸。**外部输入（HTTP、队列消息、第三方响应、环境变量）必须做运行时校验**，可以用 schema 校验库（如 zod 等，选型自行评估），先 `unknown`，校验后再得到有类型的数据。第 27 章配置校验会演示。
2. **滥用 `as` 断言和 `any`**：把类型错误"静音"，隐患推迟到运行时。
3. **`!` 非空断言滥用**：`user!.name` 如果 `user` 真是 `null`，照样崩。
4. **`tsx` / `node file.ts` 不检查类型**，却以为"跑起来了就没错"。CI 里务必有 `tsc --noEmit`。
5. **`paths` 别名只在类型层生效**，运行时找不到模块。
6. **ESM 下忘了写扩展名**，或 `.js`/`.ts` 风格混用。
7. **`@types/node` 版本与 Node 主版本不匹配**。
8. **`enum`/构造函数参数属性/运行时 `namespace`** 在 Node 内置类型剥离下报错；开启 `erasableSyntaxOnly`（版本允许时）可以提前发现。
9. **`import { Type }` 忘写 `type`**：在类型剥离或 `verbatimModuleSyntax` 下出错。
10. **`catch (e)` 里直接用 `e.message`**：严格模式下 `e` 是 `unknown`，要先收窄。
11. **日期序列化**：`Date` 经 JSON 后是字符串，类型却还写 `Date`，这是类型"撒谎"的典型。传输层（DTO）应声明为 `string`。
12. **`strict: false` 起步**：后期再开会产生海量报错。新项目直接开 `strict`。
13. **过度类型体操**：花哨的条件类型难读难维护。简单直白的类型更重要。
14. **`Object.keys(obj)` 返回 `string[]`** 而不是 `(keyof T)[]`（这是故意的设计，因为对象运行时可能有额外键），别强行断言。

---

## 12. 本章小结与练习

**小结**

- TS 的类型**只在编译期存在**；运行时校验需要另外做。
- 基础：联合/字面量类型、`interface`/`type`、泛型（带约束）、工具类型（`Partial`/`Pick`/`Omit`/`Record`/`ReturnType`/`Awaited` 等）、类型收窄与可辨识联合。
- `tsconfig`：新项目开 `strict`；理解 `module`/`moduleResolution`；注意 `paths` 只影响类型层。
- `@types/node` 版本与 Node 主版本对齐；用 `declare module`/声明合并补充类型。
- 运行三选一：`tsc` 编译、`tsx`、Node 内置类型剥离（只擦除类型、不检查类型、只支持可擦除语法；是否可用以你的 Node 版本和官方文档为准）。**无论哪种方式，类型检查都要单独跑 `tsc --noEmit`。**

**练习**

1. 给第 24 章的 `OrderEvent` 写出可辨识联合，并写一个带穷尽检查的 `handleEvent`；新增一种事件类型，确认编译报错。
2. 定义 `User`，用工具类型派生出 `CreateUserDto`、`UpdateUserDto`、`PublicUser`，并写一个函数 `toPublic(user: User): PublicUser`（注意不要靠 `as` 断言）。
3. 写一个泛型函数 `groupBy<T, K extends string | number>(arr: T[], key: (x: T) => K): Record<K, T[]>`。
4. 把一段含 `enum` 的代码改写成字面量联合 + `as const`，并确认 `node file.ts` 可运行（在版本满足时）。
5. 故意写一个类型错误，分别用 `tsx`、`node file.ts`、`tsc --noEmit` 运行，对比三者的反应，理解"能运行"与"类型正确"的区别。
6. 给 Express 的 `Request` 增加 `user` 字段，写一个鉴权中间件并在路由里使用 `req.user`。
7. 写一个 `parseEnv(input: unknown)` 函数：用手写的类型守卫校验 `PORT` 与 `DATABASE_URL`，返回 `Result<Config>`。
8. （思考）`const x = JSON.parse(s)` 的类型是 `any`。为什么这是危险的？如何让它变成"先 `unknown` 再校验"的流程？
