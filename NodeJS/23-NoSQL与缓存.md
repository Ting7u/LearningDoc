# 第 23 章 NoSQL 与缓存

> 第三方库（Mongoose、node-redis 等）版本变化较快，**具体 API 以你安装版本的官方文档为准**，我不确定的细节会在文中标注。
>
> 本地练习环境（需要 Docker）：
> ```bash
> docker run --name mongo -p 27017:27017 -d mongo
> docker run --name redis -p 6379:6379 -d redis
> ```

---

## 23.1 MongoDB 与 Mongoose

### 23.1.1 MongoDB 基本概念

MongoDB 是**文档型数据库**：数据以类 JSON 的文档（BSON）存储，无需预先定义严格的表结构。

| 关系型 | MongoDB |
|---|---|
| 数据库 database | 数据库 database |
| 表 table | 集合 collection |
| 行 row | 文档 document |
| 列 column | 字段 field |
| 主键 | `_id`（默认 `ObjectId`） |
| JOIN | `$lookup` 聚合 / 内嵌文档 / 应用层关联 |

**内嵌 vs 引用**是建模的核心取舍：

```js
// 内嵌：一起读取、一起更新、数据量有限（如文章的地址、少量标签）
{ _id: 1, name: 'Alice', addresses: [{ city: '上海' }, { city: '北京' }] }

// 引用：数据大、会被多处共享、需要独立更新（如文章与评论、用户与订单）
{ _id: 10, title: 'Hello', authorId: 1 }
```

经验：**按照查询方式建模**；“一对少”用内嵌，“一对海量”用引用；单个文档有大小上限（16MB），不要无限往数组里追加。

### 23.1.2 Mongoose：ODM

Mongoose 给 MongoDB 增加了**Schema 定义、校验、中间件、关联填充**等能力。

```bash
npm i mongoose
```

```js
// mongoose-demo.js
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema(
  {
    email: { type: String, required: true, unique: true, lowercase: true, trim: true },
    name:  { type: String, required: true, maxlength: 50 },
    role:  { type: String, enum: ['user', 'admin'], default: 'user' },
    age:   { type: Number, min: 0, max: 150 },
  },
  { timestamps: true }          // 自动维护 createdAt / updatedAt
);

const postSchema = new mongoose.Schema({
  title:  { type: String, required: true },
  body:   String,
  author: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  tags:   [String],
  status: { type: String, enum: ['draft', 'published'], default: 'draft' },
}, { timestamps: true });

postSchema.index({ author: 1, createdAt: -1 });   // 索引

const User = mongoose.model('User', userSchema);
const Post = mongoose.model('Post', postSchema);

async function main() {
  await mongoose.connect('mongodb://127.0.0.1:27017/demo');   // 内部带连接池

  // 增
  const alice = await User.create({ email: 'ALICE@x.com', name: 'Alice' });  // email 会被转成小写

  try {
    await User.create({ email: 'alice@x.com', name: 'Dup' });
  } catch (e) {
    if (e.code === 11000) console.log('唯一索引冲突');         // 重复键错误码
  }

  const post = await Post.create({ title: '第一篇', author: alice._id, tags: ['node', 'mongo'] });

  // 查
  const one = await User.findById(alice._id);
  const list = await Post.find({ status: 'draft', tags: 'node' })
    .sort({ createdAt: -1 })
    .skip(0).limit(10)
    .select('title author')            // 只取需要的字段
    .populate('author', 'name email')  // 关联填充（类似 JOIN，内部是额外的查询）
    .lean();                           // 返回普通对象而非 Mongoose 文档，更快更省内存（只读场景）
  console.log(list);

  // 改
  await User.updateOne({ _id: alice._id }, { $set: { name: 'Alice2' }, $inc: { age: 1 } });
  const updated = await User.findByIdAndUpdate(alice._id, { name: 'A3' }, { new: true, runValidators: true });

  // 删
  await Post.deleteMany({ author: alice._id });

  // 聚合
  const stats = await Post.aggregate([
    { $match: { status: 'draft' } },
    { $group: { _id: '$author', count: { $sum: 1 } } },
    { $sort: { count: -1 } },
  ]);

  await mongoose.disconnect();
}
main().catch(console.error);
```

要点：

1. **Mongoose 的 `unique` 本质是创建唯一索引，不是校验器**，冲突要靠捕获错误码处理。索引在生产环境是否自动创建（`autoIndex`）需要谨慎配置。
2. 更新时默认**不会运行校验器**，需要加 `runValidators: true`（具体默认行为随版本略有差异，请查文档）。
3. `populate` 是应用层的多次查询，滥用同样会有性能问题（类似 N+1），数据量大时优先考虑内嵌或聚合。
4. 只读展示用 `.lean()`；需要使用模型方法、虚拟字段、`save()` 时才用完整文档。
5. 多文档**事务**需要副本集（单机 Docker 默认不是副本集），示例：

```js
const session = await mongoose.startSession();
try {
  await session.withTransaction(async () => {
    await Account.updateOne({ _id: a }, { $inc: { balance: -100 } }, { session });
    await Account.updateOne({ _id: b }, { $inc: { balance: 100 } }, { session });
  });
} finally {
  await session.endSession();
}
```

### 23.1.3 安全：NoSQL 注入

MongoDB 的查询条件是对象，如果直接把请求体塞进去，攻击者可以传入操作符：

```js
// ❌ 危险：请求体 { "email": "a@x.com", "password": { "$ne": null } }
const user = await User.findOne({ email: req.body.email, password: req.body.password });
// password 条件变成 “不等于 null”，几乎恒为真 → 登录绕过
```

防护：

- **校验输入类型**：要求 `email`、`password` 必须是字符串（配合第 19 章的 Zod/Joi）。
- 强制转换：`String(req.body.password)`。
- 开启 Mongoose 的 `sanitizeFilter` 选项或使用 `mongo-sanitize` 一类库（具体用法请查文档）。
- 密码绝不能明文比较，应按第 20 章使用哈希校验。

### 23.1.4 什么时候选 MongoDB

| 适合 | 不太适合 |
|---|---|
| 数据结构多变、文档形态自然（内容、日志、配置、商品属性差异大） | 强事务、复杂多表关联、严格一致性（金融账务） |
| 读写以“整个文档”为单位 | 大量跨集合 JOIN 分析 |
| 需要水平扩展（分片） | 团队更熟悉关系型且需求规范稳定 |

---

## 23.2 Redis：数据结构、过期、客户端使用

### 23.2.1 Redis 是什么

内存型键值数据库，也可持久化。特点：**快**（内存、单线程命令执行模型）、数据结构丰富，常用于缓存、会话、计数、排行榜、限流、分布式锁、消息队列/发布订阅等。

> 内存有限、持久化与高可用需要额外配置；它不是“万能数据库”，**重要数据要有可靠的主存储**。

### 23.2.2 核心数据结构

| 类型 | 说明 | 常用命令 | 典型场景 |
|---|---|---|---|
| String | 字符串/数字/二进制 | `SET GET INCR DECR MSET` | 缓存对象 JSON、计数器、分布式锁 |
| Hash | 字段-值映射 | `HSET HGET HGETALL HINCRBY` | 存对象的多个字段（用户资料） |
| List | 有序列表（可从两端操作） | `LPUSH RPUSH LPOP BRPOP LRANGE` | 简单队列、最新消息 |
| Set | 无序去重集合 | `SADD SREM SISMEMBER SINTER` | 标签、共同好友、去重 |
| Sorted Set | 带分数、按分数排序的集合 | `ZADD ZRANGE ZREVRANGE ZINCRBY` | 排行榜、延迟队列 |
| 其他 | Bitmap、HyperLogLog、Geo、Stream | — | 签到统计、UV 近似统计、附近的人、消息流 |

### 23.2.3 过期与淘汰

```
SET key value EX 60          # 60 秒后过期
SET key value PX 60000       # 毫秒
EXPIRE key 60                # 对已有 key 设置过期
TTL key                      # 剩余秒数；-1 永不过期；-2 不存在
PERSIST key                  # 取消过期
SET key value NX             # 仅当 key 不存在才设置（锁、防重）
```

两个容易混淆的机制：

- **过期删除**：Redis 采用惰性删除（访问时发现过期才删）加定期抽样删除，所以过期 key 不一定立刻释放内存。
- **内存淘汰**：当内存达到 `maxmemory` 上限时，按 `maxmemory-policy` 淘汰数据，例如 `allkeys-lru`、`volatile-lru`、`noeviction` 等。做缓存时常配合 `allkeys-lru`；具体策略清单与默认值请查阅 Redis 文档。

### 23.2.4 Node.js 客户端：node-redis

```bash
npm i redis
```

> 主流客户端有官方的 `redis`（node-redis）和社区的 `ioredis`。下面使用 node-redis v4 风格；**v5 在部分 API 上有变化，请核对你安装版本的文档**。

```js
// redis-demo.js
const { createClient } = require('redis');

async function main() {
  const client = createClient({ url: 'redis://127.0.0.1:6379' });
  client.on('error', (err) => console.error('Redis 错误', err));   // 必须监听，否则错误可能使进程崩溃
  await client.connect();

  // String + 过期
  await client.set('greeting', 'hello', { EX: 60 });
  console.log(await client.get('greeting'));

  // 计数器（原子操作）
  await client.incr('page:views');

  // Hash：存用户资料
  await client.hSet('user:1', { name: 'Alice', age: '30' });        // 值要是字符串或数字
  console.log(await client.hGetAll('user:1'));

  // List：简单队列
  await client.lPush('queue:jobs', JSON.stringify({ id: 1 }));
  const job = await client.rPop('queue:jobs');

  // Set：去重
  await client.sAdd('tags:post:1', ['node', 'redis', 'node']);
  console.log(await client.sMembers('tags:post:1'));                // 只会有两个元素

  // Sorted Set：排行榜
  await client.zAdd('rank', [{ score: 100, value: 'alice' }, { score: 250, value: 'bob' }]);
  await client.zIncrBy('rank', 80, 'alice');
  console.log(await client.zRangeWithScores('rank', 0, 2, { REV: true }));   // 前三名（REV 选项写法随版本略有差异，请查文档）

  await client.quit();
}
main().catch(console.error);
```

### 23.2.5 典型场景示例

**1）缓存对象（Cache-Aside，最常用）**

```js
async function getUser(id) {
  const key = `user:${id}`;
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);            // 命中

  const user = await db.findUser(id);               // 未命中：查数据库
  if (user) await redis.set(key, JSON.stringify(user), { EX: 300 });   // 回填并设置过期
  return user;
}
```

**2）接口限流（固定窗口）**

```js
async function allow(ip, limit = 100, windowSec = 60) {
  const key = `rl:${ip}:${Math.floor(Date.now() / 1000 / windowSec)}`;
  const n = await redis.incr(key);
  if (n === 1) await redis.expire(key, windowSec);  // 第一次访问时设置过期
  return n <= limit;
}
```

> 严格来说 `INCR` 与 `EXPIRE` 是两条命令，进程在中间崩溃可能留下永不过期的 key；对严谨性要求高的场景可用 Lua 脚本或事务把它们合并为原子操作。

**3）排行榜**：`ZINCRBY` 加分，`ZREVRANGE` 取前 N，`ZREVRANK` 查名次，见上例。

**4）Pub/Sub**（第 21 章的多实例广播）。注意其不持久化、不保证投递。

---

## 23.3 缓存穿透、击穿、雪崩

三者都是“请求大量落到数据库”，但成因不同。

| | 穿透 | 击穿 | 雪崩 |
|---|---|---|---|
| 成因 | 查询**根本不存在**的数据，缓存与库都没有，每次都打到库 | **某个热点 key 过期**的瞬间，大量并发同时回源 | **大量 key 同时过期**或 Redis 宕机 |
| 规模 | 恶意或错误请求 | 单个热点 | 大面积 |

### 23.3.1 缓存穿透

**对策：**

1. **缓存空值**：库里查不到也缓存一个“空标记”，设置**较短的过期时间**。
2. **参数校验**：非法 ID（负数、格式错误）直接拒绝，不进入缓存和数据库。
3. **布隆过滤器（Bloom Filter）**：预先把所有存在的 key 放入过滤器，不在过滤器中的一定不存在，直接拦截（有极小误判率，只会把“不存在”误判为“可能存在”）。可以使用 Redis 的 Bloom 模块或应用内实现，具体方案请自行评估。
4. 对异常高频的来源做限流/封禁。

```js
const NULL_MARK = '__NULL__';

async function getUserSafe(id) {
  if (!Number.isInteger(id) || id <= 0) return null;     // 1. 参数校验

  const key = `user:${id}`;
  const cached = await redis.get(key);
  if (cached === NULL_MARK) return null;                 // 2. 命中空值缓存
  if (cached) return JSON.parse(cached);

  const user = await db.findUser(id);
  if (!user) {
    await redis.set(key, NULL_MARK, { EX: 60 });         // 缓存空值，短 TTL
    return null;
  }
  await redis.set(key, JSON.stringify(user), { EX: 300 });
  return user;
}
```

### 23.3.2 缓存击穿

**对策：**

1. **互斥重建**：同一个 key 只允许一个请求回源重建缓存，其他请求等待或使用旧值。
2. **热点数据逻辑过期**：缓存里存数据 + 逻辑过期时间，过期后由一个线程异步重建，其他请求先返回旧数据（牺牲一点实时性，换取稳定）。
3. 热点 key 不设置过期，由后台任务主动刷新。

**进程内合并请求（single-flight）**：同一进程里并发请求同一个 key 时，只发一次回源：

```js
const inflight = new Map();   // key -> Promise

function singleFlight(key, loader) {
  if (inflight.has(key)) return inflight.get(key);
  const p = loader().finally(() => inflight.delete(key));
  inflight.set(key, p);
  return p;
}

async function getHot(key, loadFromDb, ttl = 300) {
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);
  return singleFlight(key, async () => {
    const data = await loadFromDb();
    await redis.set(key, JSON.stringify(data), { EX: ttl });
    return data;
  });
}
```

它只对**单个 Node 进程**有效；多实例时，如果要保证全局只有一个回源，需要用分布式锁（见 23.4.3）。

### 23.3.3 缓存雪崩

**对策：**

1. **过期时间加随机抖动**，避免同时过期：

```js
const ttlWithJitter = (base) => base + Math.floor(Math.random() * base * 0.2);  // 基础值上浮 0~20%
await redis.set(key, value, { EX: ttlWithJitter(300) });
```

2. **多级缓存**：进程内缓存（如 `lru-cache`）+ Redis，进一步减少对 Redis 和库的冲击。
3. **高可用**：Redis 主从 + 哨兵或集群，避免单点宕机。
4. **限流、降级、熔断**：缓存失效时保护数据库，必要时返回兜底数据或友好提示。
5. **缓存预热**：上线或重启后，提前加载热点数据。

---

## 23.4 缓存与数据库一致性、分布式锁

### 23.4.1 先说结论

**缓存与数据库的强一致，在不引入分布式事务/强锁的前提下很难做到**；工程上追求的是**最终一致 + 尽量缩短不一致窗口**，并用**过期时间兜底**。是否能接受短暂不一致，取决于业务（商品浏览可以，账户余额通常不行，余额应以数据库为准，不依赖缓存）。

### 23.4.2 Cache-Aside（旁路缓存）策略

```
读：先读缓存 → 命中返回；未命中读库 → 写入缓存 → 返回
写：先更新数据库 → 再删除缓存（而不是更新缓存）
```

**为什么“删除”而不是“更新”缓存？**

- 并发写时，“更新缓存”可能因为顺序错乱把旧值写回；
- 缓存值可能是由多个字段计算而来，更新代价大；删除后下次读时再惰性重建更简单。

**为什么是“先更新库，再删缓存”？**

对比“先删缓存，再更新库”：在两者之间若有读请求，会读到旧库数据并**把旧值回填进缓存**，导致缓存长期是脏的。而“先更新库再删缓存”出问题的概率更小，不过理论上仍存在极端并发场景：

```
读线程：缓存未命中 → 读到库里旧值 …(耗时)…
写线程：更新库 → 删除缓存
读线程：…把旧值写回缓存（脏数据）
```

这种情况需要读请求恰好卡住比写请求更久，概率较低，所以通常配合下面的兜底方案。

```js
async function updateUser(id, patch) {
  await db.updateUser(id, patch);          // 1. 先更新数据库
  await redis.del(`user:${id}`);           // 2. 再删除缓存
}
```

**进一步降低不一致的手段：**

| 手段 | 说明 |
|---|---|
| 过期时间兜底 | 即使出现脏数据，TTL 到期后自动修复 |
| 删除失败重试 | 删除缓存失败要重试（可放入消息队列异步重试） |
| 延迟双删 | 更新库 → 删缓存 → 等待一小段时间（如几百毫秒）→ 再删一次，清掉并发读回填的旧值；延迟时间需结合业务读耗时评估 |
| 订阅数据库变更日志 | 通过 binlog/CDC（如 Canal、Debezium，使用前请查阅文档）监听变更，异步删除或更新缓存，解耦业务代码 |
| 强一致场景不用缓存 | 或读写都走数据库/加锁 |

### 23.4.3 分布式锁

**需求：** 多个实例/进程需要对同一资源互斥访问（如防止重复下单、缓存击穿时只让一个实例回源、定时任务只在一个实例执行）。进程内的锁（互斥变量）在多实例下无效。

**基于 Redis 的基本实现：**

加锁：`SET lock:key <唯一token> NX PX 30000`

- `NX`：key 不存在才设置，保证只有一个客户端成功；
- `PX`：设置过期时间，防止持有者崩溃后锁永远不释放；
- **value 必须是唯一随机 token**，解锁时用来确认“这是我自己加的锁”。

解锁：必须**先比较 token 再删除**，且要**原子执行**，所以用 Lua 脚本：

```js
// redis-lock.js
const crypto = require('node:crypto');

const UNLOCK_SCRIPT = `
if redis.call('get', KEYS[1]) == ARGV[1] then
  return redis.call('del', KEYS[1])
else
  return 0
end`;

async function acquireLock(redis, name, ttlMs = 30_000) {
  const token = crypto.randomUUID();
  const ok = await redis.set(`lock:${name}`, token, { NX: true, PX: ttlMs });
  return ok === 'OK' ? token : null;
}

async function releaseLock(redis, name, token) {
  // node-redis v4 的 eval 写法；v5 或 ioredis 的参数形式不同，请查文档
  return redis.eval(UNLOCK_SCRIPT, { keys: [`lock:${name}`], arguments: [token] });
}

async function withLock(redis, name, fn, { ttlMs = 30_000, retries = 10, retryDelayMs = 100 } = {}) {
  let token = null;
  for (let i = 0; i < retries && !token; i++) {
    token = await acquireLock(redis, name, ttlMs);
    if (!token) await new Promise((r) => setTimeout(r, retryDelayMs + Math.random() * 50));
  }
  if (!token) throw new Error(`获取锁失败: ${name}`);
  try {
    return await fn();
  } finally {
    await releaseLock(redis, name, token);
  }
}
```

使用：

```js
// 用锁来保护缓存重建，避免多实例同时回源（击穿）
async function getHotWithLock(key, loadFromDb) {
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);

  return withLock(redis, `rebuild:${key}`, async () => {
    const again = await redis.get(key);                 // 拿到锁后再检查一次（双重检查）
    if (again) return JSON.parse(again);
    const data = await loadFromDb();
    await redis.set(key, JSON.stringify(data), { EX: 300 });
    return data;
  });
}
```

**这套简单实现的已知问题：**

| 问题 | 说明与缓解 |
|---|---|
| 锁过期但业务还没做完 | 另一个客户端会拿到锁，造成并发执行。缓解：合理设置超时；实现“续期（看门狗）”；业务本身要做到幂等 |
| 误删别人的锁 | 所以解锁必须校验 token（上面用 Lua 解决） |
| 主从切换时锁丢失 | Redis 主从复制是异步的，主节点在锁未同步到从节点时宕机，新主上没有这把锁，可能出现两个客户端同时持锁 |
| 时钟、GC 停顿 | 持锁进程长时间停顿，锁到期后它恢复继续执行，与新持锁者冲突 |

关于更强保证：Redis 作者提出了 **Redlock** 算法（多个独立 Redis 节点取多数）；业界对它的安全性存在公开争论（我了解到的争论焦点之一是时钟与进程停顿下的正确性，具体细节我不在此下定论，请自行查阅双方文章）。一个被广泛提及的建议是：**如果锁用于保证“正确性”（而非仅仅“效率优化”），应使用带 fencing token（单调递增令牌）的方案，并在被保护的资源端校验**；或者使用 ZooKeeper / etcd 等一致性更强的协调服务；也可以直接用**数据库唯一约束、乐观锁（版本号）**解决，往往更简单可靠。

**选型建议：**

- 仅为“减少重复计算/缓存回源”这类**效率型**用途：Redis 简单锁 + 过期时间通常够用。
- 涉及金钱、库存等**正确性**要求：不要只依赖 Redis 锁，最终以数据库约束/事务/乐观锁兜底。
- 生产中可以考虑成熟库（如 Node 生态里的 Redlock 实现），使用前请核对其维护状态和文档。

---

## 本章小结

1. MongoDB 按“查询方式”建模，内嵌与引用各有适用场景；Mongoose 提供 Schema、校验与关联，注意 `unique` 只是索引、更新时校验要显式开启；**输入要校验类型以防 NoSQL 注入**。
2. Redis 的价值在于丰富的数据结构 + 过期机制：String/Hash/List/Set/ZSet 各有典型场景；要区分“过期删除”和“内存淘汰”。
3. 穿透（查不存在的）用空值缓存/布隆过滤器/参数校验；击穿（热点过期）用互斥重建/逻辑过期；雪崩（大面积失效）用 TTL 抖动/多级缓存/高可用/限流降级。
4. 缓存一致性：**先更新库、再删缓存**，用 TTL、重试、延迟双删或 CDC 兜底；追求最终一致，强一致业务不要依赖缓存。
5. 分布式锁：`SET NX PX` + 唯一 token + Lua 原子解锁；知道其局限，**正确性要求高时靠数据库约束或 fencing token**。

## 练习

1. 用 Mongoose 实现用户与文章，分别用“内嵌”和“引用”两种方式建模“评论”，对比查询与更新代价。
2. 故意写一个存在 NoSQL 注入的登录接口并成功绕过；再用 Zod 校验类型修复。
3. 为第 22 章的用户查询接口加 Redis 缓存，并实现：空值缓存、TTL 抖动、进程内 single-flight；用并发压测脚本验证数据库只被查询一次。
4. 实现 `withLock`，启动两个 Node 进程同时执行“定时任务”，验证同一时刻只有一个在执行。
5. 写一个测试复现“先更新库再删缓存”的并发脏数据场景，再用延迟双删修复，并讨论它仍然存在的局限。
