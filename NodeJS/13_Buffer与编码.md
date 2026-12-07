# 第 13 章 Buffer 与编码

计算机里的文件、网络数据本质都是**字节**。JavaScript 的字符串是 UTF-16 文本，不适合直接处理二进制，所以 Node.js 提供了 `Buffer`。`Buffer` 是全局的，无需导入（也可以 `import { Buffer } from 'node:buffer'`）。

---

## 1. 二进制基础：`ArrayBuffer`、`TypedArray`

- **字节（byte）**：8 位，取值 0–255（`0x00`–`0xFF`）。
- **`ArrayBuffer`**：一块固定长度的原始内存，本身不能直接读写。
- **`TypedArray`**（如 `Uint8Array`、`Uint16Array`、`Int32Array`、`Float64Array`）：以某种类型"视图"读写 `ArrayBuffer`。
- **`DataView`**：可指定字节序的灵活读写视图。
- **`Buffer`**：Node 提供的 `Uint8Array` 子类，额外增加了编码转换、读写数字等方法。

```js
const ab = new ArrayBuffer(4);          // 4 个字节，初始全为 0
const u8 = new Uint8Array(ab);          // 按 1 字节一个元素
const u16 = new Uint16Array(ab);        // 按 2 字节一个元素（同一块内存）

u8[0] = 1;
u8[1] = 2;
console.log(u8);   // Uint8Array(4) [ 1, 2, 0, 0 ]
console.log(u16);  // Uint16Array(2) [ 513, 0 ]  （小端机器上 0x0201 = 513）

console.log(Buffer.prototype instanceof Uint8Array); // true
```

> `u16[0]` 的值取决于机器字节序，见本章第 6 节。

---

## 2. `Buffer` 的创建

```js
// 1) 从字符串（默认 utf8）
const b1 = Buffer.from('Hello');
console.log(b1);                  // <Buffer 48 65 6c 6c 6f>

// 2) 指定编码
const b2 = Buffer.from('48656c6c6f', 'hex');
console.log(b2.toString());       // Hello

// 3) 从字节数组
const b3 = Buffer.from([0x48, 0x69]);
console.log(b3.toString());       // Hi

// 4) 从另一个 Buffer：复制一份
const b4 = Buffer.from(b1);

// 5) 从 ArrayBuffer：共享内存（不复制）
const ab = new ArrayBuffer(4);
const view = Buffer.from(ab);
view[0] = 255;
console.log(new Uint8Array(ab)[0]); // 255（原 ArrayBuffer 也变了）

// 6) 分配固定长度
const zero = Buffer.alloc(8);          // 8 字节，全 0
const filled = Buffer.alloc(8, 0xff);  // 全部填 0xff
```

> 不要使用 `new Buffer(...)`，它已被弃用（有安全隐患）。

### `alloc` 与 `allocUnsafe`

| 方法 | 是否清零 | 速度 | 说明 |
| --- | --- | --- | --- |
| `Buffer.alloc(n)` | 是 | 稍慢 | 安全，默认选择 |
| `Buffer.allocUnsafe(n)` | **否** | 更快 | 内容可能是旧内存里的残留数据（可能含敏感信息） |
| `Buffer.allocUnsafeSlow(n)` | 否 | — | 不使用内部共享内存池 |

```js
const safe = Buffer.alloc(10);
const unsafe = Buffer.allocUnsafe(10);
console.log(unsafe);   // 内容不确定，每次运行可能不同

unsafe.fill(0);        // 如果用 allocUnsafe，务必在读取前把整块写满或 fill 清零
```

规则：**默认用 `alloc`**；只有在性能分析证明有必要，并且保证会立刻完整覆盖整块内存时才用 `allocUnsafe`。较小的 `allocUnsafe` 缓冲区会从内部预分配的池里切出来，这也是它快的原因之一。

---

## 3. 读写、切片、拼接

### 3.1 按索引读写

```js
const buf = Buffer.from('abc');
console.log(buf[0]);        // 97（'a' 的 ASCII 码）
buf[0] = 65;                // 'A'
console.log(buf.toString()); // Abc

buf[0] = 256;               // 超出 0–255：对 256 取模，变成 0
console.log(buf[0]);        // 0
console.log(buf.length);    // 3（字节数，不是字符数）
```

### 3.2 字节数 ≠ 字符数

```js
const s = '你好';
console.log(s.length);                 // 2（字符数）
console.log(Buffer.byteLength(s));     // 6（UTF-8 下每个汉字 3 字节）
console.log(Buffer.from(s));           // <Buffer e4 bd a0 e5 a5 bd>
```

### 3.3 读写数字

```js
const b = Buffer.alloc(8);

b.writeUInt16BE(0x1234, 0);   // 在偏移 0 处写入 2 字节（大端）
b.writeUInt32LE(0xdeadbeef, 2); // 在偏移 2 处写入 4 字节（小端）
console.log(b);               // <Buffer 12 34 ef be ad de 00 00>

console.log(b.readUInt16BE(0).toString(16));  // 1234
console.log(b.readUInt32LE(2).toString(16));  // deadbeef

// 写入超出范围的值会抛出 ERR_OUT_OF_RANGE
try { b.writeUInt8(300, 0); } catch (e) { console.log(e.code); } // ERR_OUT_OF_RANGE

// 其他常用：readInt8/16/32、readFloatBE/LE、readDoubleBE/LE、readBigUInt64BE/LE ...
```

### 3.4 写字符串到指定位置

```js
const b = Buffer.alloc(10);
const n = b.write('Hi', 2);   // 从偏移 2 开始写，返回写入的字节数
console.log(n, b);            // 2 <Buffer 00 00 48 69 00 00 00 00 00 00>
```

### 3.5 切片：`subarray`（共享内存）与 `slice`

`subarray` 返回的新 Buffer **与原 Buffer 共享同一块内存**，改一个另一个也变。`Buffer.prototype.slice` 已被弃用，请使用 `subarray`。想要独立副本时用 `Buffer.from(buf)`。

```js
const origin = Buffer.from('abcdef');
const sub = origin.subarray(1, 4);   // 'bcd'
sub[0] = 0x58;                       // 'X'
console.log(origin.toString());      // aXcdef（原 Buffer 被影响）

const copy = Buffer.from(origin.subarray(1, 4)); // 独立副本
copy[0] = 0x59;
console.log(origin.toString());      // 仍是 aXcdef
```

### 3.6 拼接、比较、查找

```js
const a = Buffer.from('Hello, ');
const b = Buffer.from('Node');
const joined = Buffer.concat([a, b]);
console.log(joined.toString());       // Hello, Node

// 已知总长度时传入第二个参数，可避免额外遍历
const joined2 = Buffer.concat([a, b], a.length + b.length);

console.log(a.equals(Buffer.from('Hello, ')));        // true
console.log(Buffer.compare(a, b));                    // -1 / 0 / 1（按字节比较）
console.log(joined.indexOf('Node'));                  // 7
console.log(joined.includes('xyz'));                  // false

// 复制到另一个 Buffer
const target = Buffer.alloc(4);
joined.copy(target, 0, 7, 11);        // 从 joined[7..11) 复制到 target[0]
console.log(target.toString());       // Node

// 遍历
for (const byte of Buffer.from('AB')) console.log(byte); // 65, 66
```

---

## 4. 编码：UTF-8、Base64、Hex

`Buffer` 与字符串互转时通过**编码**指定规则。常用编码：`utf8`（默认）、`hex`、`base64`、`base64url`、`latin1`、`ascii`、`utf16le`。

```js
const buf = Buffer.from('Hello');

console.log(buf.toString('utf8'));      // Hello
console.log(buf.toString('hex'));       // 48656c6c6f
console.log(buf.toString('base64'));    // SGVsbG8=
console.log(buf.toString('base64url')); // SGVsbG8（URL 安全，无填充 '='）

// 反向解码
console.log(Buffer.from('SGVsbG8=', 'base64').toString()); // Hello
console.log(Buffer.from('48656c6c6f', 'hex').toString());   // Hello
```

### 4.1 Base64 的常见用途

```js
// 1) Basic Auth 头
const token = Buffer.from('user:pass').toString('base64');
console.log(`Authorization: Basic ${token}`);   // Authorization: Basic dXNlcjpwYXNz

// 2) 把二进制文件转成 data URL
import { readFileSync } from 'node:fs';
// const img = readFileSync('logo.png');
// const dataUrl = `data:image/png;base64,${img.toString('base64')}`;

// 3) JWT 的载荷部分使用 base64url
const payload = Buffer.from(JSON.stringify({ id: 1 })).toString('base64url');
console.log(JSON.parse(Buffer.from(payload, 'base64url').toString()));
```

### 4.2 非法 UTF-8 会被替换

```js
const bad = Buffer.from([0xe4, 0xbd]);   // "你" 的前两个字节，不完整
console.log(bad.toString());             // �（U+FFFD 替换字符）
```

### 4.3 `StringDecoder`：处理被切断的多字节字符

读取流时，数据块可能恰好把一个多字节字符切成两半。直接对每块 `toString()` 会产生乱码，`StringDecoder` 会缓存不完整的字节，等后续数据到来再补全。

```js
import { StringDecoder } from 'node:string_decoder';

const euro = Buffer.from('€');            // <Buffer e2 82 ac>，3 个字节
const part1 = euro.subarray(0, 1);        // e2
const part2 = euro.subarray(1);           // 82 ac

// ❌ 直接转换
console.log(part1.toString() + part2.toString()); // 乱码（出现 �）

// ✅ 使用 StringDecoder
const decoder = new StringDecoder('utf8');
let out = '';
out += decoder.write(part1);   // '' （缓存不完整字节）
out += decoder.write(part2);   // '€'
out += decoder.end();          // 输出剩余缓存（此处为空）
console.log(out);              // €
```

> 实际开发中，对 Readable 流调用 `stream.setEncoding('utf8')`，内部就是用 `StringDecoder` 处理的。

---

## 5. 综合例子：解析一个简单的二进制协议

约定一条消息的格式：

| 偏移 | 长度 | 含义 |
| --- | --- | --- |
| 0 | 2 | 魔数 `0xCAFE`（大端） |
| 2 | 1 | 版本号 |
| 3 | 4 | 消息体长度 N（大端无符号） |
| 7 | N | 消息体（UTF-8 文本） |

```js
function encode(text, version = 1) {
  const body = Buffer.from(text, 'utf8');
  const head = Buffer.alloc(7);
  head.writeUInt16BE(0xcafe, 0);
  head.writeUInt8(version, 2);
  head.writeUInt32BE(body.length, 3);
  return Buffer.concat([head, body]);
}

function decode(buf) {
  if (buf.length < 7) throw new Error('数据不足');
  const magic = buf.readUInt16BE(0);
  if (magic !== 0xcafe) throw new Error('魔数错误');
  const version = buf.readUInt8(2);
  const len = buf.readUInt32BE(3);
  if (buf.length < 7 + len) throw new Error('消息体不完整');
  const text = buf.toString('utf8', 7, 7 + len);
  return { version, text };
}

const packet = encode('你好, Node');
console.log(packet);
console.log(decode(packet));   // { version: 1, text: '你好, Node' }
```

---

## 6. 字节序（Endianness）

多字节整数在内存/网络中的排列顺序：

- **大端（Big-Endian，BE）**：高位字节在前。`0x12345678` → `12 34 56 78`。网络协议里常称"网络字节序"。
- **小端（Little-Endian，LE）**：低位字节在前。`0x12345678` → `78 56 34 12`。x86、ARM（常见配置）的主机序。

```js
import os from 'node:os';
console.log(os.endianness());   // 'LE' 或 'BE'（常见机器为 'LE'）

const be = Buffer.alloc(4);
const le = Buffer.alloc(4);
be.writeUInt32BE(0x12345678);
le.writeUInt32LE(0x12345678);
console.log(be.toString('hex')); // 12345678
console.log(le.toString('hex')); // 78563412
```

用 `DataView` 同样可以指定字节序：

```js
const dv = new DataView(new ArrayBuffer(4));
dv.setUint32(0, 0x12345678);          // 默认大端
console.log(dv.getUint8(0).toString(16)); // 12
dv.setUint32(0, 0x12345678, true);    // 第三个参数 true = 小端
console.log(dv.getUint8(0).toString(16)); // 78
```

**注意**：`TypedArray`（如 `Uint16Array`）使用**主机字节序**，不适合直接用来读写跨机器的协议数据；做协议时用 `Buffer.readXXXBE/LE` 或 `DataView` 明确指定。

---

## 小结

- `Buffer` 是 `Uint8Array` 的子类，用于处理字节。
- 创建默认用 `Buffer.alloc`；`allocUnsafe` 不清零，用前必须覆盖。
- `subarray` 共享内存，`Buffer.from(buf)` 才是复制。
- 字节数用 `Buffer.byteLength`，不要用字符串 `length`。
- 编码转换：`utf8` / `hex` / `base64` / `base64url`；多字节字符被切断时用 `StringDecoder`。
- 写协议时明确字节序：`BE` / `LE`。

## 练习

1. 实现 `hexDump(buf)`，把 Buffer 以每行 16 字节的十六进制形式打印出来。
2. 给上面的协议加一个 2 字节的 CRC 校验字段（可以自己定义简单校验和）。
3. 构造 `'你好'` 的 UTF-8 字节，分别在第 1、2、3、4 个字节处切成两段，用 `StringDecoder` 验证都能还原。
