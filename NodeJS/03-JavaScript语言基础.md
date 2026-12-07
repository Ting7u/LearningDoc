# 第 3 章 JavaScript 语言基础

> 本章目标：补齐写 Node 后端必须掌握的 JS 语言核心。你有 C 语言基础，所以文中会时常和 C 做对照。
>
> 运行方式：把示例保存为 `.mjs` 文件用 `node xxx.mjs` 运行，或直接在 REPL 里试。
>
> 关于版本：少数较新的 API（如 `toSorted`、`Object.groupBy`、Set 新方法）依赖 Node 版本，文中已标注，具体从哪个版本起支持请以 MDN / Node 官方文档为准。

目录

- 3.1 数据类型
- 3.2 类型转换
- 3.3 相等判断
- 3.4 作用域、提升、暂时性死区
- 3.5 闭包
- 3.6 this、call/apply/bind、箭头函数
- 3.7 原型、原型链、class、继承、私有字段
- 3.8 解构、展开/剩余、模板字符串、可选链、空值合并
- 3.9 数组与对象常用方法；Map、Set、WeakMap、WeakRef
- 3.10 迭代器、生成器、Symbol
- 3.11 Proxy、Reflect、正则、Date、JSON、BigInt
- 3.12 错误对象与 try/catch/finally

---

## 3.1 数据类型

### 8 种类型

| 分类 | 类型 | 示例 |
|---|---|---|
| 原始类型（primitive） | `string` | `'hi'` |
| | `number` | `42`, `3.14`, `NaN`, `Infinity` |
| | `bigint` | `10n` |
| | `boolean` | `true` |
| | `undefined` | 声明了但未赋值 |
| | `null` | 表示"有意为空" |
| | `symbol` | `Symbol('id')` |
| 引用类型 | `object` | `{}`、`[]`、函数、`Date`、`Map` …… |

> 函数、数组本质都是 object（函数是"可调用的对象"）。

### typeof

```js
typeof 'a'        // 'string'
typeof 1          // 'number'
typeof 1n         // 'bigint'
typeof true       // 'boolean'
typeof undefined  // 'undefined'
typeof Symbol()   // 'symbol'
typeof {}         // 'object'
typeof []         // 'object'   ← 数组也是 object，判断数组用 Array.isArray
typeof null       // 'object'   ← 历史遗留 bug，判断 null 用 x === null
typeof function(){} // 'function'
```

更精确的判断：

```js
Object.prototype.toString.call([])      // '[object Array]'
Object.prototype.toString.call(null)    // '[object Null]'
Array.isArray([])                       // true
```

### 原始类型 vs 引用类型：赋值语义

```js
// 原始值：按值拷贝，且不可变
let a = 1;
let b = a;
b = 2;
console.log(a); // 1

// 对象：变量保存的是"引用"（类似 C 的指针），赋值只复制引用
const o1 = { n: 1 };
const o2 = o1;
o2.n = 2;
console.log(o1.n); // 2  ← 两个变量指向同一对象

// 字符串不可变
const s = 'abc';
s[0] = 'X';        // 静默失败（严格模式下报错）
console.log(s);    // 'abc'
```

`const` 只保证**变量绑定不能重新赋值**，不保证对象内容不可变：

```js
const arr = [1];
arr.push(2);   // 可以
// arr = [];   // TypeError
Object.freeze(arr); // 浅冻结，之后 push 会报错
```

拷贝：

```js
const src = { a: 1, nested: { b: 2 } };
const shallow = { ...src };            // 浅拷贝：nested 仍共享
const deep = structuredClone(src);     // 深拷贝（Node 17+ 内置；不能拷贝函数）
```

### number 的坑

JS 的 number 是 IEEE 754 双精度浮点数（没有单独的 int）。

```js
0.1 + 0.2                    // 0.30000000000000004
0.1 + 0.2 === 0.3            // false
Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON  // true，浮点比较方法

Number.MAX_SAFE_INTEGER      // 9007199254740991 (2^53 - 1)
9007199254740992 === 9007199254740993 // true！超过安全整数会丢精度
```

**业务提示**：金额不要直接用浮点数。常见做法：用"分"为单位存整数，或使用 `BigInt`/专门的十进制库，数据库里用 `numeric` 类型。

`NaN`：

```js
NaN === NaN            // false（唯一不等于自己的值）
Number.isNaN(NaN)      // true  ← 推荐
isNaN('abc')           // true  ← 全局 isNaN 会先转换类型，容易误判，避免使用
```

### undefined 与 null

```js
let x;            // undefined：没赋值
function f(a) { return a; }
f();              // undefined：缺参数
({}).foo;         // undefined：属性不存在

const u = null;   // null：开发者明确表示"没有值"
```

经验：**自己的代码里表示"空"统一用一种**（多数团队选 `null` 表示数据库里的 NULL，`undefined` 表示"未提供"）。

---

## 3.2 类型转换

### 显式转换

```js
String(123)        // '123'
String(null)       // 'null'
String([1,2])      // '1,2'
String({})         // '[object Object]'

Number('42')       // 42
Number(' 42 ')     // 42   前后空白被忽略
Number('')         // 0    ← 空字符串是 0，容易踩坑
Number('12px')     // NaN
Number(null)       // 0
Number(undefined)  // NaN
Number(true)       // 1
Number([])         // 0
Number([5])        // 5
Number({})         // NaN

parseInt('12px')   // 12   从头解析直到非法字符
parseInt('08', 10) // 8    始终传入进制
parseFloat('3.14abc') // 3.14

Boolean('')        // false
Boolean('0')       // true  ← 非空字符串都是 true
Boolean([])        // true  ← 空数组、空对象都是 true
```

### 假值（falsy）一共 8 个

```
false, 0, -0, 0n, "", null, undefined, NaN
```

其他一律是真值（truthy），包括 `'0'`、`'false'`、`[]`、`{}`。

### 隐式转换

**`+` 运算符**：只要有一边是字符串，就做字符串拼接；否则做数值相加。

```js
1 + 2         // 3
'1' + 2       // '12'
1 + '2'       // '12'
1 + 2 + '3'   // '33'   从左到右：(1+2) + '3'
'3' + 1 + 2   // '312'
```

**其他算术运算符**（`- * / %`）：把两边转成数字。

```js
'6' - 2       // 4
'6' * '2'     // 12
'a' - 1       // NaN
true + 1      // 2
null + 1      // 1
undefined + 1 // NaN
```

**对象转原始值（ToPrimitive）**：对象参与运算时，会依次尝试 `Symbol.toPrimitive`、`valueOf`、`toString`。

```js
[] + []        // ''           （两个空数组都转成 ''）
[] + {}        // '[object Object]'
[1,2] + [3]    // '1,23'

const money = {
  amount: 100,
  [Symbol.toPrimitive](hint) {          // hint: 'number' | 'string' | 'default'
    return hint === 'string' ? `¥${this.amount}` : this.amount;
  },
};
console.log(+money);        // 100
console.log(`${money}`);    // ¥100
console.log(money + 1);     // 101（hint 为 default，这里返回了数字）
```

**条件判断中的隐式布尔转换**：

```js
if ('0') {}     // 进入
if ([]) {}      // 进入
if (0) {}       // 不进入
const name = input || '匿名';   // || 对所有假值生效，0 和 '' 也会被替换（见 3.8 的 ??）
```

### 实践建议
- 业务代码里**显式转换**，不要依赖隐式规则。
- 解析用户输入的数字：`Number(str)` 后检查 `Number.isNaN`；空字符串要单独处理。

---

## 3.3 相等判断

### `==`（宽松）与 `===`（严格）

`===`：类型不同直接 false，类型相同再比较值。**默认永远用 `===` / `!==`。**

`==`：类型不同会先转换，规则复杂：

```js
1 == '1'            // true
0 == ''             // true
0 == '0'            // true
'' == '0'           // false   ← 不满足传递性！
null == undefined   // true
null == 0           // false
false == 'false'    // false
false == '0'        // true
[] == false         // true
NaN == NaN          // false
```

唯一被广泛接受的用法：`x == null` 同时判断 `null` 或 `undefined`：

```js
if (value == null) { /* value 是 null 或 undefined */ }
```

### 对象比较的是引用

```js
({}) === ({})       // false
[1] === [1]         // false
const a = {}; const b = a;
a === b             // true
```

深比较需要自己实现或使用库，Node 内置 `assert.deepStrictEqual`、`util.isDeepStrictEqual`：

```js
import { isDeepStrictEqual } from 'node:util';
isDeepStrictEqual({ a: [1, 2] }, { a: [1, 2] }); // true
```

### Object.is 与 SameValueZero

```js
Object.is(NaN, NaN)  // true
Object.is(0, -0)     // false
NaN === NaN          // false
0 === -0             // true

[NaN].includes(NaN)  // true   includes 使用 SameValueZero（NaN 等于 NaN，0 等于 -0）
[NaN].indexOf(NaN)   // -1     indexOf 使用 ===
new Set([NaN, NaN]).size // 1  Set/Map 的键也用 SameValueZero
```

---

## 3.4 作用域、提升、暂时性死区

### var / let / const

| | var | let | const |
|---|---|---|---|
| 作用域 | 函数作用域 | 块作用域 | 块作用域 |
| 重复声明 | 允许 | 不允许 | 不允许 |
| 提升 | 提升且初始化为 undefined | 提升但处于 TDZ | 同 let |
| 重新赋值 | 可 | 可 | 不可 |
| 挂到全局对象 | 浏览器顶层会 | 不会 | 不会 |

**规范：默认 `const`，需要重新赋值才用 `let`，不用 `var`。**

### 函数作用域 vs 块作用域

```js
function demo() {
  if (true) {
    var a = 1;
    let b = 2;
  }
  console.log(a); // 1  ← var 泄露出块
  console.log(b); // ReferenceError
}
```

### 提升（hoisting）

```js
console.log(x); // undefined（var 声明被提升，赋值没有）
var x = 5;

// 等价于：
// var x; console.log(x); x = 5;
```

**函数声明**整体提升（可以先调用后声明）：

```js
hello();                     // OK
function hello() { console.log('hi'); }
```

**函数表达式**只提升变量名：

```js
world();                     // TypeError: world is not a function
var world = function () {};
```

### 暂时性死区（TDZ）

`let`/`const` 也会被"提升"（在块顶部就已知道这个名字存在），但**在声明语句执行之前访问会抛错**，这段区域就是 TDZ。

```js
{
  // ← TDZ 开始
  console.log(a);  // ReferenceError: Cannot access 'a' before initialization
  let a = 1;       // ← TDZ 结束
}
```

TDZ 的意义：尽早暴露"先用后声明"的错误。

### 循环中的闭包经典问题

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// 3 3 3   ← 只有一个 i（函数作用域），回调执行时循环早已结束

for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log(j), 0);
}
// 0 1 2   ← let 每次迭代创建新的绑定
```

---

## 3.5 闭包

**定义**：函数 + 它创建时所处的词法环境。即使外层函数已经返回，内层函数仍然能访问外层变量。

```js
function makeCounter() {
  let count = 0;                 // 被闭包"捕获"
  return {
    inc: () => ++count,
    get: () => count,
  };
}
const c1 = makeCounter();
const c2 = makeCounter();
c1.inc(); c1.inc();
console.log(c1.get()); // 2
console.log(c2.get()); // 0   ← 各自独立的环境
```

> 对照 C：C 里局部变量函数返回就销毁；JS 里被闭包引用的变量会继续存活在堆上，由 GC 管理。

### 典型用途

**1) 私有状态/封装**（上面计数器）。

**2) 函数工厂 / 柯里化**

```js
const multiply = a => b => a * b;
const double = multiply(2);
double(5); // 10
```

**3) 防抖/缓存（记忆化）**

```js
function memoize(fn) {
  const cache = new Map();
  return arg => {
    if (cache.has(arg)) return cache.get(arg);
    const v = fn(arg);
    cache.set(arg, v);
    return v;
  };
}
const slowSquare = n => n * n;
const fast = memoize(slowSquare);
```

**4) 模块模式**：ESM/CJS 出现之前用 IIFE 做作用域隔离。

```js
const counter = (function () {
  let n = 0;
  return { next: () => ++n };
})();
```

### 常见陷阱：内存泄漏

闭包会让被引用的变量一直存活。如果它引用了大对象，且闭包本身被长期持有（比如挂在全局缓存、事件监听器上没有移除），就会泄漏：

```js
const handlers = [];
function register() {
  const bigData = new Array(1e6).fill('x');
  handlers.push(() => bigData.length);  // handlers 持有闭包 → bigData 无法回收
}
```

解决：不用时移除监听/清除引用；缓存加上限或使用 `WeakMap`（见 3.9）。

---

## 3.6 `this`、`call` / `apply` / `bind`、箭头函数

### `this` 由"怎么调用"决定（箭头函数除外）

| 调用方式 | this |
|---|---|
| `obj.method()` | `obj` |
| `fn()`（普通调用） | 严格模式下 `undefined`；非严格模式下全局对象 |
| `new Fn()` | 新创建的对象 |
| `fn.call(x)` / `fn.apply(x)` / `fn.bind(x)` | 显式指定为 `x` |
| 箭头函数 | 不绑定自己的 this，使用**定义时外层**的 this |

> ESM 文件自动是严格模式；class 内部也始终严格模式。

```js
const user = {
  name: 'Tom',
  hello() { return `hi ${this.name}`; },
};
user.hello();                // 'hi Tom'

const fn = user.hello;       // 取出方法
fn();                        // TypeError（严格模式：this 是 undefined）
// 非严格模式下会得到 'hi undefined'

setTimeout(user.hello, 0);   // 同样丢失 this
```

### 修复"丢失 this"

```js
const f1 = user.hello.bind(user);         // 绑定
setTimeout(f1, 0);

setTimeout(() => user.hello(), 0);        // 用箭头函数包一层
```

### call / apply / bind

```js
function intro(greeting, punct) {
  return `${greeting}, I'm ${this.name}${punct}`;
}
const p = { name: 'Ann' };

intro.call(p, 'Hello', '!');        // 参数逐个传
intro.apply(p, ['Hello', '!']);     // 参数用数组传
const bound = intro.bind(p, 'Hi');  // 返回新函数，可预填参数（偏函数）
bound('?');                         // "Hi, I'm Ann?"
```

`bind` 返回的函数 this 固定，之后再 `call` 也无法改变。

### 箭头函数

```js
const obj = {
  name: 'Bob',
  regular() {
    setTimeout(function () { console.log(this?.name); }, 0);  // this 不是 obj
    setTimeout(() => console.log(this.name), 0);              // 'Bob'，继承 regular 的 this
  },
};
obj.regular();
```

箭头函数的限制：
- 没有自己的 `this`、`arguments`、`super`、`new.target`；
- 不能用作构造函数（`new` 会报错）；
- 不适合做对象方法（需要 this 指向对象时）或原型方法。

### Node 中模块顶层的 this

```js
// CommonJS 模块顶层：this === module.exports（一个空对象 {}）
// ESM 模块顶层：this === undefined
```

---

## 3.7 原型、原型链、class、继承、私有字段

### 原型与原型链

每个对象有一个内部链接 `[[Prototype]]`（可用 `Object.getPrototypeOf(obj)` 读取，历史上也暴露为 `__proto__`）。访问属性时，先找自己，找不到沿着链往上找，直到 `null`。

```js
const animal = {
  eat() { return `${this.name} eats`; },
};
const dog = Object.create(animal);   // dog 的原型是 animal
dog.name = 'Rex';
dog.eat();                           // 'Rex eats'（在 animal 上找到）

console.log(Object.getPrototypeOf(dog) === animal);   // true
console.log(Object.hasOwn(dog, 'eat'));               // false：不是自有属性
console.log('eat' in dog);                            // true：原型链上有
```

### 构造函数与 `prototype`

```js
function Person(name) {
  this.name = name;
}
Person.prototype.say = function () { return `I am ${this.name}`; };

const p = new Person('Li');
p.say();
Object.getPrototypeOf(p) === Person.prototype;  // true
p.constructor === Person;                        // true
```

`new Person('Li')` 做了四件事：
1. 创建一个空对象；
2. 把该对象的 `[[Prototype]]` 设为 `Person.prototype`；
3. 以该对象为 `this` 执行构造函数；
4. 如果构造函数没有返回对象，就返回这个新对象。

链条：`p → Person.prototype → Object.prototype → null`。

> 方法放在 `prototype` 上，所有实例**共享**一份，省内存。

### class：原型的语法糖

```js
class Animal {
  // 公有字段
  legs = 4;
  // 私有字段（真正的私有，外部访问会语法错误）
  #energy = 10;
  // 静态字段/方法
  static count = 0;
  static create(name) { return new this(name); }

  constructor(name) {
    this.name = name;
    Animal.count++;
  }

  // 方法（放在 Animal.prototype 上）
  eat() {
    this.#energy += 1;
    return `${this.name} eats, energy=${this.#energy}`;
  }

  // getter / setter
  get energy() { return this.#energy; }
  set energy(v) {
    if (v < 0) throw new RangeError('energy must be >= 0');
    this.#energy = v;
  }

  // 私有方法
  #log(msg) { console.log(`[${this.name}] ${msg}`); }
  speak() { this.#log('...'); }

  // 静态初始化块
  static { Animal.kind = 'animal'; }
}

const a = Animal.create('Tom');
a.eat();               // 'Tom eats, energy=11'
// a.#energy;          // SyntaxError：类外不能访问
console.log(a.energy); // 11
```

注意：
- class 声明**也有 TDZ**，不会像函数声明那样被提前可用。
- class 内的代码始终是严格模式。
- 私有字段以 `#` 开头，**不能用 `obj['#x']` 访问**；检测存在可用 `#x in obj`。
- 方法被单独取出后同样会丢 this（见 3.6）。

### 继承

```js
class Dog extends Animal {
  #tricks = [];

  constructor(name) {
    super(name);          // 必须先调用 super，之后才能用 this
    this.kind = 'dog';
  }

  learn(trick) { this.#tricks.push(trick); return this; }

  eat() {                 // 重写
    return super.eat() + ' (wags tail)';
  }

  get tricks() { return [...this.#tricks]; }
}

const d = new Dog('Rex').learn('sit').learn('roll');
d.eat();                       // 'Rex eats, energy=11 (wags tail)'
d instanceof Dog;              // true
d instanceof Animal;           // true
Object.getPrototypeOf(Dog.prototype) === Animal.prototype; // true
```

继承内置类（尤其常用于自定义错误）：

```js
class AppError extends Error {}
```

### 组合优于继承（简述）

继承层级一深就难维护。后端业务代码里更常见的做法是**组合**：

```js
const canLog = { log(msg) { console.log(msg); } };
class Service {}
Object.assign(Service.prototype, canLog);   // 简单的 mixin
```

### instanceof 与类型判断

```js
[] instanceof Array          // true
[] instanceof Object         // true（原型链上有 Object.prototype）
Object.create(null) instanceof Object // false：无原型对象
```

---

## 3.8 解构、展开与剩余参数、模板字符串、可选链、空值合并

### 解构

```js
// 数组解构（按位置）
const [first, , third = 'default', ...rest] = [1, 2, undefined, 4, 5];
// first=1, third='default'（因为是 undefined 才使用默认值）, rest=[4,5]

// 交换变量
let a = 1, b = 2;
[a, b] = [b, a];

// 对象解构（按属性名）
const user = { id: 1, name: 'Ann', address: { city: 'Taipei', zip: '100' } };
const { id, name: userName, role = 'user' } = user;
const { address: { city } } = user;          // 嵌套
// 注意：默认值只在值为 undefined 时生效，null 不会触发

// 函数参数解构（常用于"选项对象"）
function createUser({ name, age = 18, tags = [] } = {}) {
  return { name, age, tags };
}
createUser({ name: 'Tom' });

// 动态键
const key = 'name';
const { [key]: v } = user;
```

### 展开（spread）与剩余（rest）

同样是 `...`，位置不同含义不同：

```js
// 剩余：把"多个"收成一个数组/对象（出现在参数列表或解构的左侧）
function sum(...nums) { return nums.reduce((a, b) => a + b, 0); }
const { id: _id, ...others } = user;       // others 是除 id 外的属性

// 展开：把"一个"拆成多个（出现在调用参数、数组/对象字面量中）
Math.max(...[1, 5, 3]);                    // 5
const merged = [...[1, 2], ...[3, 4]];     // [1,2,3,4]
const updated = { ...user, name: 'New' };  // 复制并覆盖（浅拷贝）
```

**业务提示**：不可变更新——"不修改原对象，返回新对象"，用展开很方便。注意只是浅拷贝。

### 模板字符串

```js
const n = 3;
const s = `共 ${n} 件，合计 ${(n * 9.9).toFixed(2)} 元`;

// 多行
const sql = `
  SELECT *
  FROM users
  WHERE id = 1
`;

// 标签模板：函数处理模板（可用来防注入、做 i18n）
function safe(strings, ...values) {
  return strings.reduce((out, str, i) =>
    out + str + (i < values.length ? String(values[i]).replace(/</g, '&lt;') : ''), '');
}
const input = '<script>';
safe`<p>${input}</p>`;   // '<p>&lt;script></p>'
```

> **安全警告**：不要用模板字符串拼接 SQL 并包含用户输入（SQL 注入）。应使用参数化查询。

### 可选链 `?.`

```js
const order = { customer: { profile: null } };

order.customer.profile?.avatar;      // undefined，不报错
order.customer?.address?.city;       // undefined
order.items?.[0];                    // 数组索引
order.getTotal?.();                  // 方法存在才调用
```

短路：左侧是 `null`/`undefined` 时，整个链直接返回 `undefined`，右侧不再求值。

### 空值合并 `??` 与逻辑赋值

```js
0 || 10         // 10    ← || 对所有假值生效
0 ?? 10         // 0     ← ?? 只对 null/undefined 生效
'' ?? 'x'       // ''
null ?? 'x'     // 'x'

const port = config.port ?? 3000;     // 允许 port 为 0

// 逻辑赋值
obj.a ??= 1;   // 仅当 obj.a 是 null/undefined 时赋值
obj.b ||= 2;   // 仅当 obj.b 为假值时赋值
obj.c &&= 3;   // 仅当 obj.c 为真值时赋值
```

混用 `??` 与 `||`/`&&` 需要加括号，否则语法错误。

---

## 3.9 数组与对象常用方法；Map、Set、WeakMap、WeakRef

### 数组

**遍历/转换（不修改原数组）**

```js
const nums = [1, 2, 3, 4, 5];

nums.map(n => n * 2);                    // [2,4,6,8,10]
nums.filter(n => n % 2 === 0);           // [2,4]
nums.reduce((acc, n) => acc + n, 0);     // 15（务必给初始值）
nums.find(n => n > 2);                   // 3
nums.findIndex(n => n > 2);              // 2
nums.findLast(n => n < 4);               // 3  (较新)
nums.some(n => n > 4);                   // true
nums.every(n => n > 0);                  // true
nums.includes(3);                        // true
nums.at(-1);                             // 5
nums.slice(1, 3);                        // [2,3]
nums.concat([6]);                        // [1..6]
nums.flat();                             // 展平一层
[[1, 2], [3]].flatMap(a => a);           // [1,2,3]
nums.join('-');                          // '1-2-3-4-5'
Array.from({ length: 3 }, (_, i) => i);  // [0,1,2]
Array.from(new Set([1, 1, 2]));          // 去重 [1,2]
```

**修改原数组（会变更！）**

```js
const arr = [3, 1, 2];
arr.push(4);       // 末尾加
arr.pop();         // 末尾删
arr.unshift(0);    // 开头加
arr.shift();       // 开头删
arr.splice(1, 1);  // 从下标1删1个
arr.reverse();
arr.sort();        // ⚠ 默认按字符串排序！
```

`sort` 的坑：

```js
[10, 9, 1].sort();                 // [1, 10, 9]   按字符串比较
[10, 9, 1].sort((a, b) => a - b);  // [1, 9, 10]   数字排序需要比较函数
```

较新版本提供**不修改原数组**的版本：`toSorted()`、`toReversed()`、`toSpliced()`、`with()`（Node 20+ 支持，请核实你的版本）。

对象数组排序与分组：

```js
const users = [
  { name: 'A', age: 30, dept: 'x' },
  { name: 'B', age: 25, dept: 'y' },
  { name: 'C', age: 28, dept: 'x' },
];
users.toSorted((a, b) => a.age - b.age);

// 分组：Object.groupBy / Map.groupBy（Node 21+，请核实）
Object.groupBy(users, u => u.dept);
// 兼容写法：
const byDept = users.reduce((m, u) => {
  (m[u.dept] ??= []).push(u);
  return m;
}, {});
```

**注意**：`forEach` 不能 `break`，也不能配合 `await` 做顺序等待；需要中途退出/await 时用 `for...of`。

```js
for (const n of nums) {
  if (n > 3) break;
}
```

### 对象

```js
const o = { a: 1, b: 2 };

Object.keys(o);          // ['a','b']
Object.values(o);        // [1,2]
Object.entries(o);       // [['a',1],['b',2]]
Object.fromEntries([['x', 1], ['y', 2]]);   // { x:1, y:2 }

Object.assign({}, o, { c: 3 });   // 合并（浅）
Object.hasOwn(o, 'a');            // true（推荐替代 hasOwnProperty）
Object.freeze(o);                 // 冻结（浅）
Object.getOwnPropertyDescriptor(o, 'a'); // { value:1, writable:..., enumerable:..., configurable:... }

Object.defineProperty(o2 = {}, 'id', { value: 1, enumerable: false });
```

```js
// 对对象的值做变换
const prices = { apple: 1, pear: 2 };
Object.fromEntries(Object.entries(prices).map(([k, v]) => [k, v * 2]));
// { apple: 2, pear: 4 }
```

### Map

键可以是**任意类型**，保持插入顺序，有 `size`。

```js
const m = new Map();
m.set('a', 1).set({ id: 1 }, 'obj-key');
m.get('a');       // 1
m.has('a');       // true
m.delete('a');
m.size;           // 1
for (const [k, v] of m) console.log(k, v);
[...m.keys()];
new Map(Object.entries({ x: 1 }));
```

Map vs 普通对象：

| | Map | Object |
|---|---|---|
| 键类型 | 任意 | 字符串/Symbol |
| 顺序 | 插入顺序 | 整数键会被优先升序排列 |
| 大小 | `.size` | 需 `Object.keys().length` |
| 频繁增删 | 更适合 | 一般 |
| 与 JSON 互转 | 需手动 | 直接 |
| 原型污染风险 | 无 | 有（如键为 `__proto__`） |

### Set

```js
const s = new Set([1, 2, 2, 3]);
s.add(4); s.has(2); s.delete(1); s.size;   // 3（2,3,4）
[...new Set(arr)];                          // 数组去重

// 集合运算：较新的 Set 方法 union/intersection/difference 等
// （大约 Node 22+，请核实）；兼容写法：
const A = new Set([1, 2, 3]), B = new Set([2, 3, 4]);
const inter = new Set([...A].filter(x => B.has(x)));   // {2,3}
```

### WeakMap / WeakSet

- 键必须是**对象**（或非全局注册的 Symbol），且是**弱引用**：当键对象没有其他引用时，条目会被 GC 回收。
- 不能遍历、没有 `size`。

典型用途：给对象附加元数据/缓存，而不阻止其回收；以及"伪私有数据"。

```js
const meta = new WeakMap();
function track(obj) {
  meta.set(obj, { createdAt: Date.now() });
}
let user = { id: 1 };
track(user);
meta.get(user);     // { createdAt: ... }
user = null;        // user 对象可被回收，对应条目随之消失
```

### WeakRef 与 FinalizationRegistry

`WeakRef` 持有对象的弱引用，对象被回收后 `deref()` 返回 `undefined`。

```js
let big = { data: new Array(1e6).fill(0) };
const ref = new WeakRef(big);

big = null;                    // 去掉强引用
const maybe = ref.deref();     // 可能还在，也可能已被回收（取决于 GC 时机）
if (maybe) { /* 使用 */ }
```

注意：
- GC 时机**不可预测**，不要依赖它做业务逻辑；
- 一般只用于"可丢弃的缓存"，大多数业务代码用不上。
- `FinalizationRegistry` 可在对象被回收后收到回调，同样**不保证**一定被调用或何时被调用。

---

## 3.10 迭代器、生成器、Symbol

### Symbol

唯一且不可变的原始值，常用作"不会冲突的属性键"。

```js
const id1 = Symbol('id');
const id2 = Symbol('id');
id1 === id2;               // false

const user = { name: 'A', [id1]: 123 };
Object.keys(user);         // ['name']    Symbol 键不出现在常规遍历中
user[id1];                 // 123

Symbol.for('app.key') === Symbol.for('app.key'); // true（全局注册表）
```

**知名 Symbol**（让对象接入语言机制）：`Symbol.iterator`、`Symbol.asyncIterator`、`Symbol.toPrimitive`、`Symbol.toStringTag`、`Symbol.hasInstance` 等。

### 迭代协议

- **可迭代对象（iterable）**：有 `[Symbol.iterator]()` 方法，返回迭代器。
- **迭代器（iterator）**：有 `next()` 方法，返回 `{ value, done }`。

`for...of`、展开 `...`、解构、`Array.from`、`new Map/Set` 都基于这个协议。数组、字符串、Map、Set 都是可迭代的；**普通对象不是**。

```js
const it = [10, 20][Symbol.iterator]();
it.next();  // { value: 10, done: false }
it.next();  // { value: 20, done: false }
it.next();  // { value: undefined, done: true }
```

自定义可迭代对象：

```js
class Range {
  constructor(start, end) { this.start = start; this.end = end; }
  [Symbol.iterator]() {
    let cur = this.start;
    const end = this.end;
    return {
      next: () => cur <= end ? { value: cur++, done: false } : { value: undefined, done: true },
    };
  }
}
console.log([...new Range(1, 5)]);   // [1,2,3,4,5]
```

### 生成器（generator）

`function*` 定义，用 `yield` 暂停并产出值；调用后返回的是一个迭代器，函数体**惰性执行**。

```js
function* idGen() {
  let id = 1;
  while (true) yield id++;     // 无限序列，也不会卡死，因为是惰性的
}
const g = idGen();
g.next().value;   // 1
g.next().value;   // 2

// 用 for...of 并在合适时 break（会调用 return 清理）
for (const id of idGen()) {
  if (id > 3) break;
  console.log(id);
}
```

双向通信：

```js
function* conv() {
  const name = yield 'your name?';
  const age = yield `hi ${name}, your age?`;
  return `${name}:${age}`;
}
const c = conv();
c.next();          // { value: 'your name?', done: false }
c.next('Tom');     // { value: 'hi Tom, your age?', done: false }
c.next(20);        // { value: 'Tom:20', done: true }
```

委托：`yield* otherIterable`。

```js
function* flatten(arr) {
  for (const x of arr) {
    if (Array.isArray(x)) yield* flatten(x);
    else yield x;
  }
}
[...flatten([1, [2, [3]], 4])];   // [1,2,3,4]
```

### 异步迭代（预览，后续章节深入）

`Symbol.asyncIterator` + `for await...of`，Node 的**流（stream）**、`readline` 都支持：

```js
import { createReadStream } from 'node:fs';
import { createInterface } from 'node:readline';

const rl = createInterface({ input: createReadStream('big.log') });
for await (const line of rl) {
  // 逐行处理超大文件而不占满内存
}
```

`async function*` 是异步生成器。`async/await` 本身的原理（与生成器有渊源）会在后续的异步章节中深入讲解。

---

## 3.11 Proxy、Reflect、正则表达式、Date、JSON、BigInt

### Proxy 与 Reflect

`Proxy` 包装一个对象，**拦截**对它的基本操作（读、写、删除、`in`、调用等）。`Reflect` 提供与这些操作一一对应的默认实现。

```js
const target = { name: 'A', age: 20 };

const proxy = new Proxy(target, {
  get(t, key, receiver) {
    console.log('get', String(key));
    return Reflect.get(t, key, receiver);   // 默认行为
  },
  set(t, key, value, receiver) {
    if (key === 'age' && typeof value !== 'number') {
      throw new TypeError('age must be number');
    }
    return Reflect.set(t, key, value, receiver);   // 必须返回布尔值，严格模式下 false 会抛错
  },
  has(t, key) { return !String(key).startsWith('_') && Reflect.has(t, key); },
  deleteProperty(t, key) { console.log('delete', key); return Reflect.deleteProperty(t, key); },
});

proxy.name;          // 打印 get name
proxy.age = 21;      // OK
proxy.age = 'x';     // TypeError
```

应用：数据校验、响应式（Vue 3 的响应式基于 Proxy）、默认值、访问日志、ORM 惰性加载。

默认值示例：

```js
const withDefault = (obj, def) => new Proxy(obj, {
  get: (t, k) => (k in t ? t[k] : def),
});
const counts = withDefault({}, 0);
counts.apple;   // 0
```

注意：Proxy 有性能开销；有些内置对象的内部槽（如 `Map`、`Date`）直接被代理时方法会报错，需要把方法 bind 回原对象。

### 正则表达式

创建：`/pattern/flags` 或 `new RegExp('pattern', 'flags')`。

常用标志：`g` 全局、`i` 忽略大小写、`m` 多行、`s` 让 `.` 匹配换行、`u` Unicode、`y` 粘性匹配、`d` 返回匹配下标。

```js
const re = /(\d{4})-(\d{2})-(\d{2})/;
re.test('2026-12-05');                 // true
'2026-12-05'.match(re);                // ['2026-12-05','2026','12','05', index:0, ...]

// 命名捕获组
const m = '2026-12-05'.match(/(?<y>\d{4})-(?<m>\d{2})-(?<d>\d{2})/);
m.groups.y;                            // '2026'

// 全部匹配
for (const x of 'a1b22c333'.matchAll(/\d+/g)) console.log(x[0], x.index);

// 替换
'a-b-c'.replaceAll('-', '_');                       // 'a_b_c'
'2026-12-05'.replace(/(\d+)-(\d+)-(\d+)/, '$3/$2/$1'); // '05/12/2026'
'hello world'.replace(/\b\w/g, c => c.toUpperCase());  // 'Hello World'

// 断言
/(?<=\$)\d+/.exec('cost $100')[0];       // '100'  后行断言
/\d+(?=元)/.exec('100元')[0];             // '100'  先行断言
```

**`g` 标志的坑：`lastIndex` 状态**

```js
const r = /a/g;
r.test('aaa');  // true  (lastIndex=1)
r.test('aaa');  // true  (lastIndex=2)
r.test('aaa');  // true  (lastIndex=3)
r.test('aaa');  // false (lastIndex 重置为 0)
// 带 g 的正则对象复用时会"记住"位置；只做 test 时不要加 g，或每次新建
```

**ReDoS（正则拒绝服务）**：嵌套量词会导致指数级回溯，在 Node 单线程里会把整个服务卡死。

```js
/^(a+)+$/.test('a'.repeat(30) + 'b');   // 极慢，别在服务端对用户输入这样写
```

对用户输入使用的正则：避免嵌套量词、限制输入长度。

### Date

```js
const now = new Date();
now.getTime();                  // 毫秒时间戳，同 Date.now()
now.toISOString();              // '2026-12-05T08:00:00.000Z'（UTC）
new Date('2026-12-05T08:00:00Z');       // 带时区标记，明确
new Date('2026-12-05');                  // 仅日期：按 UTC 解析
new Date('2026-12-05T08:00:00');         // 无时区标记：按本地时间解析
new Date(2026, 11, 5);                   // ⚠ 月份从 0 开始：11 = 十二月
```

要点：
- `getMonth()` 范围 0–11；`getDay()` 是星期几（0 为周日），`getDate()` 才是几号。
- 本地时间方法（`getHours`）与 UTC 方法（`getUTCHours`）不同。
- **后端建议：存储与传输用 UTC 时间戳或 ISO 字符串，展示时才转本地时区。**
- 格式化与时区：

```js
now.toLocaleString('zh-TW', { timeZone: 'Asia/Taipei', hour12: false });
new Intl.DateTimeFormat('en-US', { dateStyle: 'medium', timeStyle: 'short', timeZone: 'UTC' }).format(now);
```

- 日期运算：

```js
const d = new Date('2026-12-05T00:00:00Z');
d.setUTCDate(d.getUTCDate() + 30);   // 自动进位
const diffDays = (b - a) / 86400000; // 相减得到毫秒
```

- `Date` 是可变对象；复杂的时区/日历运算常借助第三方库（如 date-fns、Luxon、dayjs）。`Temporal` 是新提案/API，在 Node 中的可用状态我不确定，请查阅 Node 与 MDN 文档。

### JSON

```js
JSON.stringify({ a: 1, b: [1, 2], c: { d: 'x' } });
JSON.stringify(obj, null, 2);                // 美化输出，缩进2空格
JSON.parse('{"a":1}');                       // { a: 1 }
```

`stringify` 的规则（容易踩坑）：

```js
JSON.stringify({ a: undefined, b: () => 1, c: Symbol('x') });  // '{}'      这些值的属性被忽略
JSON.stringify([undefined, () => 1]);                           // '[null,null]'  数组里变成 null
JSON.stringify(NaN);                                            // 'null'
JSON.stringify(new Date(0));                                    // '"1970-01-01T00:00:00.000Z"'  Date 有 toJSON
JSON.stringify(new Map([[1, 2]]));                              // '{}'      Map/Set 不会被正确序列化
JSON.stringify({ n: 10n });                                     // TypeError: BigInt 不能序列化
const circ = {}; circ.self = circ;
JSON.stringify(circ);                                           // TypeError: 循环引用
```

`replacer` 与 `toJSON`：

```js
// 过滤字段
JSON.stringify(user, ['id', 'name']);
// 函数形式：隐藏敏感字段、处理 BigInt
JSON.stringify(data, (key, value) => {
  if (key === 'password') return undefined;
  if (typeof value === 'bigint') return value.toString();
  return value;
});

// 对象自定义
class User {
  constructor(id, pwd) { this.id = id; this.pwd = pwd; }
  toJSON() { return { id: this.id }; }
}
JSON.stringify(new User(1, 'secret'));   // '{"id":1}'
```

`parse` 的 `reviver` 与错误处理：

```js
JSON.parse('{"t":"2026-12-05T00:00:00.000Z"}', (k, v) => (k === 't' ? new Date(v) : v));

try {
  JSON.parse('{bad json}');
} catch (e) {
  console.log(e.name);   // 'SyntaxError'
}
```

**后端实践**：`JSON.parse` 处理外部输入必须用 try/catch；解析后还要**校验结构**（可用 zod 等库），不要信任数据形状。

### BigInt

用于任意精度整数，解决 `Number.MAX_SAFE_INTEGER` 限制（如雪花 ID、数据库 bigint 主键）。

```js
const big = 9007199254740993n;       // 字面量后缀 n
BigInt(123);                         // 123n
BigInt('9007199254740993');          // 来自字符串更安全
2n ** 64n;                           // 18446744073709551616n

1n + 2n;      // 3n
5n / 2n;      // 2n   整数除法，向零截断
// 1n + 1;    // TypeError：不能与 number 混合运算
1n + BigInt(1);
Number(10n);  // 10  可能丢精度
1n < 2;       // true  比较可以混合
1n == 1;      // true
1n === 1;     // false（类型不同）
typeof 1n;    // 'bigint'
```

注意：
- `Math.*` 不支持 BigInt；
- `JSON.stringify` 不支持 BigInt（见上，需自定义转换，通常转字符串）；
- 业务中如果 ID 是 64 位整数，API 往往以**字符串**传给前端，避免前端 number 丢精度。

---

## 3.12 错误对象与 try/catch/finally

### Error 对象

```js
const e = new Error('something wrong', { cause: originalErr });  // cause: ES2022
e.name;      // 'Error'
e.message;   // 'something wrong'
e.stack;     // 调用栈字符串（排查问题的关键）
e.cause;     // 原始错误
```

内置错误类型：

| 类型 | 典型场景 |
|---|---|
| `Error` | 通用基类 |
| `TypeError` | 类型不对，如对 undefined 调用方法 |
| `RangeError` | 数值超出范围，如 `new Array(-1)` |
| `ReferenceError` | 访问未声明变量/TDZ |
| `SyntaxError` | 语法错误、`JSON.parse` 失败 |
| `URIError` | `decodeURIComponent('%')` |
| `AggregateError` | 多个错误合并（如 `Promise.any` 全失败） |

Node 的系统错误对象还会带 `code`（如 `ENOENT`、`EADDRINUSE`、`ECONNREFUSED`），判断错误类型时优先看 `code`，不要匹配 message 文本。

```js
import { readFileSync } from 'node:fs';
try {
  readFileSync('./not-exist.txt');
} catch (err) {
  if (err.code === 'ENOENT') console.log('文件不存在');
  else throw err;                     // 不认识的错误继续往上抛
}
```

### throw 可以抛任何值，但只应该抛 Error

```js
throw 'oops';            // 可以，但没有 stack，不推荐
throw new Error('oops'); // 推荐
```

### try / catch / finally

```js
function parse(text) {
  try {
    return JSON.parse(text);
  } catch (err) {
    console.error('parse failed:', err.message);
    return null;
  } finally {
    console.log('always runs');      // 无论是否出错、是否 return 都会执行
  }
}
```

`catch` 绑定可省略：`catch { ... }`。

**finally 的细节**

```js
function f() {
  try { return 'try'; }
  finally { console.log('cleanup'); }    // 先打印 cleanup，函数返回 'try'
}

function g() {
  try { return 'try'; }
  finally { return 'finally'; }          // finally 中的 return 会覆盖！返回 'finally'
}
```

→ 不要在 `finally` 里 `return` 或 `throw`（会吞掉原有错误/返回值）。`finally` 用来释放资源（关文件、关连接、解锁）。

### 自定义错误

```js
class AppError extends Error {
  constructor(message, { code = 'APP_ERROR', status = 500, cause } = {}) {
    super(message, { cause });
    this.name = this.constructor.name;
    this.code = code;
    this.status = status;
  }
}
class NotFoundError extends AppError {
  constructor(what) {
    super(`${what} not found`, { code: 'NOT_FOUND', status: 404 });
  }
}

try {
  throw new NotFoundError('user');
} catch (err) {
  if (err instanceof NotFoundError) console.log(err.status, err.message); // 404 user not found
}
```

### 错误包装（保留原因链）

```js
async function loadUser(id) {
  try {
    return await db.query('...', [id]);
  } catch (err) {
    throw new AppError('load user failed', { code: 'DB_ERROR', cause: err });
  }
}
```

### 异步错误（预览）

- **同步 try/catch 抓不到回调里的错误**：

```js
try {
  setTimeout(() => { throw new Error('boom'); }, 0);   // 不会被外层 catch 捕获
} catch {}
```

- Promise：用 `.catch()` 或在 `async` 函数里 `try { await ... } catch {}`。
- 未处理的 Promise 拒绝（rejection）在 Node 中默认会让进程以错误退出（较新版本的默认行为，具体版本请核实）；可用 `process.on('unhandledRejection', ...)` 与 `process.on('uncaughtException', ...)` 记录日志，但**这是最后防线**，不是正常的错误处理方式。

```js
process.on('unhandledRejection', (reason) => {
  console.error('unhandledRejection', reason);
  process.exitCode = 1;
});
```

- Node 回调风格的"错误优先（error-first）"约定：`callback(err, result)`，回调第一个参数永远是 err。

### 错误处理原则

1. 只捕获你**能处理**的错误；处理不了就继续抛。
2. 不要吞错误（空 `catch {}`）。
3. 错误信息要有上下文，保留 `cause`。
4. 区分"预期错误"（校验失败、资源不存在，返回 4xx）与"非预期错误"（bug、依赖故障，记日志、返回 5xx）。
5. 对外返回的错误**不要暴露堆栈和内部细节**。

---

## 3.13 本章小结（速记）

- 8 种类型；原始值按值，对象按引用；`typeof null === 'object'`；浮点数不精确，金额用整数/分。
- 默认 `===`；理解假值表；用 `Number.isNaN`、`Object.is`。
- `const` > `let`，不用 `var`；TDZ 让"先用后声明"报错；闭包会捕获变量，注意泄漏。
- `this` 看调用方式；箭头函数用外层 this；`bind` 修复丢失 this。
- 原型链是继承的本质；`class` 是语法糖；`#private` 是真私有。
- 解构/展开/`?.`/`??` 让代码更简洁；`??` 与 `||` 的差别在 0 和 `''`。
- `Map`/`Set` 取代滥用对象；`WeakMap` 做不阻止回收的关联；`WeakRef` 谨慎用。
- 迭代器协议是 `for...of` 的根基；生成器是惰性序列的利器。
- `JSON.stringify` 会丢 `undefined`/函数、不支持 BigInt/循环引用；`JSON.parse` 外部输入要 try/catch 并校验。
- 错误用 `Error` 子类，保留 `cause`，用 `err.code` 判断系统错误，`finally` 里别 `return`。

## 3.14 练习

1. 不运行，预测输出，然后验证：

```js
console.log([] + [], [] + {}, 1 + '2', '3' - 1, null + 1, undefined + 1);
console.log(0 || 'a', 0 ?? 'a', '' || 'b', '' ?? 'b');
console.log(typeof null, typeof [], typeof NaN, [10, 9, 1].sort());
```

2. 写一个 `once(fn)`：返回的函数只会执行 `fn` 一次，之后直接返回第一次的结果（用闭包）。
3. 用 `class` 实现 `Stack`（私有数组 `#items`，`push/pop/peek/size`），并让它可迭代（`[Symbol.iterator]`）。
4. 用生成器实现 `take(iterable, n)` 与 `fibonacci()`，输出前 10 个斐波那契数。
5. 实现 `deepGet(obj, 'a.b[0].c', defaultValue)`（提示：可选链、正则或 split）。
6. 写一个 `safeJsonParse(text)`，失败返回 `{ ok: false, error }`，成功返回 `{ ok: true, value }`。
7. 自定义 `ValidationError` 与 `NotFoundError`，在函数里抛出，并在调用方用 `instanceof` 区分处理。
8. 用 `Proxy` 实现一个"只读对象"（任何 set/delete 都抛错），并验证读取正常。
9. 用正则从日志行 `2026-12-05 10:23:45 [ERROR] user=42 msg="db timeout"` 中提取日期、级别、user、msg（使用命名捕获组）。
