# 阶段 1：基础 SQL

> **本章目标**：能独立完成一张表的建表和增删改查。

下面所有示例都围绕同一张 `students` 表展开，建议边读边在 `sqlite3` 里敲一遍。先准备环境：

```
sqlite> .open school.db
sqlite> .headers on
sqlite> .mode column
```

---

## 1. 创建、删除、修改表

### 1.1 CREATE TABLE

```sql
CREATE TABLE students (
    id      INTEGER PRIMARY KEY,
    name    TEXT    NOT NULL,
    age     INTEGER,
    city    TEXT    DEFAULT 'Unknown',
    score   REAL
);
```

逐项解释：

| 片段 | 含义 |
|---|---|
| `id INTEGER PRIMARY KEY` | 主键。在 SQLite 里，声明为 `INTEGER PRIMARY KEY` 的列是内部行号 `rowid` 的别名，插入时不给值会**自动分配**递增整数 |
| `NOT NULL` | 该列不允许为空 |
| `DEFAULT 'Unknown'` | 插入时没给值就用默认值 |
| `REAL` | 浮点数 |

常用的防重复写法：

```sql
CREATE TABLE IF NOT EXISTS students ( ... );
```
表已存在时不报错，直接跳过。

### 1.2 DROP TABLE

```sql
DROP TABLE students;             -- 表不存在会报错
DROP TABLE IF EXISTS students;   -- 表不存在则跳过
```
**删除后数据无法恢复**，操作前请确认。

### 1.3 ALTER TABLE

SQLite 的 `ALTER TABLE` 支持的操作比较有限，四种常用操作如下：

```sql
-- 改表名
ALTER TABLE students RENAME TO pupils;

-- 加列
ALTER TABLE students ADD COLUMN email TEXT;

-- 改列名
ALTER TABLE students RENAME COLUMN city TO hometown;

-- 删列
ALTER TABLE students DROP COLUMN email;
```

版本要求（据我所知）：

| 操作 | 最低版本 |
|---|---|
| `RENAME TO`、`ADD COLUMN` | 很早就支持 |
| `RENAME COLUMN` | 3.25.0 |
| `DROP COLUMN` | 3.35.0 |

> 我对这两个版本号有把握，但如果你的版本较旧遇到语法报错，请先用 `sqlite3 --version` 确认，并以官方文档为准。

`DROP COLUMN` 有限制，比如不能删除主键列、被索引引用的列等，遇到报错时按提示处理。

**更复杂的表结构变更**（比如修改列类型、加约束）SQLite 不能直接 `ALTER`，通用做法是：建新表 → 拷贝数据 → 删旧表 → 改名。

---

## 2. 增删改查：INSERT / SELECT / UPDATE / DELETE

### 2.1 INSERT：插入数据

```sql
-- 指定列名（推荐）
INSERT INTO students (name, age, city, score)
VALUES ('Alice', 20, 'Beijing', 88.5);

-- 一次插入多行
INSERT INTO students (name, age, city, score) VALUES
    ('Bob',   21, 'Shanghai', 76.0),
    ('Carol', 19, 'Beijing',  92.5),
    ('Dave',  22, NULL,       NULL),
    ('Eve',   20, 'Shenzhen', 81.0);
```

要点：
- **推荐写出列名**。不写列名时必须按表定义顺序给全所有列，表结构一变就容易出错
- 没列出的列使用默认值；没有默认值则为 `NULL`
- `id` 没写，自动分配 1、2、3……
- `NOT NULL` 的列（如 `name`）若不给值会报错

### 2.2 SELECT：查询

```sql
SELECT * FROM students;                  -- 所有列
SELECT name, score FROM students;        -- 指定列
```

示意输出：
```
name   score
-----  -----
Alice  88.5
Bob    76.0
Carol  92.5
Dave         
Eve    81.0
```
（`Dave` 的 score 是 NULL，显示为空。）

> 实际开发中尽量少用 `SELECT *`，明确写出需要的列更清晰、更稳。

### 2.3 UPDATE：修改

```sql
UPDATE students
SET score = 90.0, city = 'Hangzhou'
WHERE name = 'Eve';
```

### 2.4 DELETE：删除

```sql
DELETE FROM students WHERE name = 'Dave';
```

> ⚠️ **最重要的安全习惯**：`UPDATE` 和 `DELETE` **一定要带 `WHERE`**。
> `DELETE FROM students;` 会删光整张表的数据；`UPDATE students SET score = 0;` 会把所有人的分数改成 0。
> 安全做法：先用同样的 `WHERE` 写一遍 `SELECT`，确认选中的行是你想要的，再改成 `UPDATE` / `DELETE`。

---

## 3. 查询子句

### 3.1 WHERE：过滤

```sql
SELECT name, age FROM students WHERE age >= 20;
SELECT name FROM students WHERE city = 'Beijing' AND score > 90;
```

### 3.2 ORDER BY：排序

```sql
SELECT name, score FROM students ORDER BY score DESC;   -- 降序
SELECT name, age   FROM students ORDER BY age ASC;      -- 升序（默认）
SELECT name, age, score FROM students ORDER BY age ASC, score DESC;  -- 多列：先按 age，再按 score
```

关于 NULL 的排序位置：在 SQLite 中 NULL 被认为比任何值都小，所以升序时排最前、降序时排最后。如需控制，可以写 `NULLS FIRST` / `NULLS LAST`（较新版本支持，我记得是 3.30.0 起，如不确定请核对官方文档）。

### 3.3 LIMIT / OFFSET：分页

```sql
SELECT name, score FROM students ORDER BY score DESC LIMIT 3;            -- 前 3 名
SELECT name, score FROM students ORDER BY score DESC LIMIT 3 OFFSET 3;  -- 跳过 3 行，再取 3 行
```

- `LIMIT n`：最多返回 n 行
- `OFFSET m`：跳过前 m 行
- 分页公式：第 `p` 页、每页 `n` 条 → `LIMIT n OFFSET (p-1)*n`
- **分页务必配合 `ORDER BY`**，否则"哪几行算前几行"没有保证
- 简写：`LIMIT 3, 3` 等价于 `LIMIT 3 OFFSET 3`，注意逗号写法是 **"偏移量, 条数"**，容易记反，建议用 `OFFSET` 写法

### 3.4 DISTINCT：去重

```sql
SELECT DISTINCT city FROM students;
```
结果里每个城市只出现一次（`NULL` 也会作为一个值保留一行）。

### 3.5 别名 AS

```sql
SELECT name AS 姓名, score AS 分数 FROM students;

SELECT name, score * 1.1 AS adjusted_score FROM students;
```
`AS` 给列或表起别名，让结果列名更友好，也让计算列有名字。`AS` 可省略，但写上更清楚。

---

## 4. 运算符

### 4.1 比较与逻辑

| 运算符 | 含义 |
|---|---|
| `=`（也可写 `==`） | 等于 |
| `!=` 或 `<>` | 不等于 |
| `<` `<=` `>` `>=` | 大小比较 |
| `AND` `OR` `NOT` | 逻辑运算 |

```sql
SELECT * FROM students WHERE age > 19 AND (city = 'Beijing' OR city = 'Shanghai');
```
**`AND` 优先级高于 `OR`**，混用时用括号，避免意料之外的结果。

### 4.2 IN

```sql
SELECT name FROM students WHERE city IN ('Beijing', 'Shenzhen');
-- 等价于 city = 'Beijing' OR city = 'Shenzhen'
SELECT name FROM students WHERE city NOT IN ('Beijing', 'Shenzhen');
```

### 4.3 BETWEEN（两端都包含）

```sql
SELECT name, age FROM students WHERE age BETWEEN 20 AND 21;
-- 等价于 age >= 20 AND age <= 21
```

### 4.4 LIKE：模式匹配

| 通配符 | 含义 |
|---|---|
| `%` | 任意个（含 0 个）字符 |
| `_` | 恰好 1 个字符 |

```sql
SELECT name FROM students WHERE name LIKE 'A%';     -- 以 A 开头
SELECT name FROM students WHERE name LIKE '%e';     -- 以 e 结尾
SELECT name FROM students WHERE name LIKE '%a%';    -- 包含 a
SELECT name FROM students WHERE name LIKE '_ob';    -- 三个字符，后两位 ob（匹配 Bob）
```

注意：SQLite 的 `LIKE` 对 **ASCII 字母默认不区分大小写**，所以 `'a%'` 也能匹配 `Alice`。对非 ASCII 字符（比如中文、带重音的字母）默认的大小写处理不会做同样的折叠，具体细节我不展开，如果你要处理多语言大小写，请查阅官方文档。

要匹配字面的 `%` 或 `_`，用 `ESCAPE`：
```sql
SELECT * FROM t WHERE code LIKE '100\%' ESCAPE '\';
```

### 4.5 GLOB：Unix 风格匹配

| 通配符 | 含义 |
|---|---|
| `*` | 任意个字符 |
| `?` | 恰好 1 个字符 |
| `[abc]` / `[a-z]` | 字符集合 / 范围 |

```sql
SELECT name FROM students WHERE name GLOB 'A*';       -- 以大写 A 开头
SELECT name FROM students WHERE name GLOB '[A-C]*';   -- 以 A、B 或 C 开头
```

**与 LIKE 的关键区别：`GLOB` 区分大小写**，所以 `GLOB 'a*'` 匹配不到 `Alice`。

---

## 5. NULL 的语义（初学者最易错的部分）

**NULL 表示"未知 / 不存在"，不是 0，也不是空字符串。**

### 5.1 用 IS NULL，不要用 = NULL

```sql
SELECT name FROM students WHERE city = NULL;     -- ❌ 永远查不到任何行
SELECT name FROM students WHERE city IS NULL;    -- ✅
SELECT name FROM students WHERE city IS NOT NULL;
```

原因：`NULL = NULL` 的结果不是 TRUE，而是 NULL（未知），而 `WHERE` 只保留结果为真的行。

### 5.2 三值逻辑

SQL 的逻辑结果有三种：**真（TRUE）、假（FALSE）、未知（NULL）**。

| 表达式 | 结果 |
|---|---|
| `NULL = NULL` | NULL |
| `NULL = 1` | NULL |
| `NULL + 5` | NULL |
| `NULL AND TRUE` | NULL |
| `NULL AND FALSE` | FALSE（因为无论未知值是什么，结果都是假） |
| `NULL OR TRUE` | TRUE |
| `NULL OR FALSE` | NULL |
| `NOT NULL` | NULL |

`WHERE` 只保留结果为 TRUE 的行，**结果是 FALSE 或 NULL 的行都会被丢掉**。

**典型陷阱**：

```sql
SELECT name FROM students WHERE city != 'Beijing';
```
你可能以为会返回所有非北京的学生，但 `city` 为 NULL 的 `Dave`（若还在表里）**不会出现**，因为 `NULL != 'Beijing'` 是 NULL 而不是 TRUE。要包含他得这样写：
```sql
SELECT name FROM students WHERE city != 'Beijing' OR city IS NULL;
```

`NOT IN` 遇到 NULL 同样危险：如果 `IN` 的列表里包含 NULL，`x NOT IN (1, NULL)` 对不在列表里的值也得不到 TRUE。写 `NOT IN` 的子查询时要留意这点。

### 5.3 处理 NULL 的函数

**`COALESCE(a, b, c, ...)`**：返回第一个**非 NULL** 的参数。

```sql
SELECT name, COALESCE(city, '未填写') AS city FROM students;
```

**`IFNULL(a, b)`**：只有两个参数的版本，a 不是 NULL 返回 a，否则返回 b。（SQLite 特有写法，功能上是 `COALESCE` 的二参数版本。）

```sql
SELECT name, IFNULL(score, 0) AS score FROM students;
```

**`NULLIF(a, b)`**：a 等于 b 时返回 NULL，否则返回 a。常用来**避免除零**或把"哨兵值"转回 NULL。

```sql
-- 如果 total 为 0，NULLIF 返回 NULL，整个除法结果为 NULL 而不是报错
SELECT score / NULLIF(total, 0) FROM exams;

-- 把空字符串当成 NULL
SELECT NULLIF(city, '') FROM students;
```
（SQLite 中整数除以 0 的结果是 NULL，所以这里主要用来演示 `NULLIF` 的用法；在其他数据库里除零会报错，这个写法更有价值。）

### 5.4 NULL 与聚合（预告）

`COUNT(*)` 统计所有行，`COUNT(city)` 只统计 `city` 非 NULL 的行；`AVG`、`SUM` 会忽略 NULL。聚合函数会在后面的阶段详细展开。

---

## 6. SQLite 的数据类型体系（最大特色）

这是 SQLite 与 MySQL / PostgreSQL 差异最大的地方。

### 6.1 五种存储类（storage class）

一个**值**在 SQLite 里实际以下面五种之一存储：

| 存储类 | 说明 |
|---|---|
| `NULL` | 空值 |
| `INTEGER` | 有符号整数，按大小用 1、2、3、4、6 或 8 字节存储 |
| `REAL` | 8 字节浮点数 |
| `TEXT` | 文本字符串 |
| `BLOB` | 二进制数据，原样存储 |

用 `typeof()` 可以查看某个值**实际**的存储类：

```sql
SELECT typeof(1), typeof(1.5), typeof('hi'), typeof(NULL), typeof(x'FF');
```
```
integer  real  text  null  blob
```

### 6.2 动态类型（弱类型）与类型亲和性

**在 SQLite 中，类型是跟着"值"走的，而不是严格跟着"列"走。** 列的声明类型只是一种"亲和性（affinity）"——**偏好**，不是强制约束。

这和 MySQL / PostgreSQL 完全不同：在它们那里往 `INT` 列里插入 `'abc'` 会直接报错。

**亲和性的判定规则**（根据列声明的类型名中包含的字符串，按顺序判断）：

| 声明类型名里包含 | 亲和性 | 例子 |
|---|---|---|
| `INT` | INTEGER | `INT`、`INTEGER`、`BIGINT` |
| `CHAR`、`CLOB`、`TEXT` | TEXT | `VARCHAR(50)`、`TEXT` |
| `BLOB`，或没写类型 | BLOB（也叫 NONE） | `BLOB` |
| `REAL`、`FLOA`、`DOUB` | REAL | `FLOAT`、`DOUBLE` |
| 以上都不是 | NUMERIC | `DECIMAL(10,2)`、`NUMERIC`、`BOOLEAN`、`DATE` |

> 这是按"名字里包含什么"来判断的字符串规则，不是查一张类型表。比如 `VARCHAR(50)` 里有 `CHAR` 所以是 TEXT 亲和性，括号里的 `50` 对长度**不构成限制**。

**实验：观察亲和性怎么转换值**

```sql
CREATE TABLE demo (a INTEGER, b TEXT, c REAL);

INSERT INTO demo VALUES ('123', 456, 7);
SELECT a, typeof(a), b, typeof(b), c, typeof(c) FROM demo;
```
结果大致为：
```
a    typeof(a)  b    typeof(b)  c    typeof(c)
---  ---------  ---  ---------  ---  ---------
123  integer    456  text       7.0  real
```

解读：
- `'123'`（文本）放进 INTEGER 亲和性的列 → 能无损转成整数，所以**存成了整数 123**
- `456`（整数）放进 TEXT 亲和性的列 → **转成文本 '456'**
- `7`（整数）放进 REAL 亲和性的列 → **转成浮点 7.0**

再看"转不了"的情况：

```sql
INSERT INTO demo (a) VALUES ('abc');
SELECT a, typeof(a) FROM demo WHERE a = 'abc';
```
```
a    typeof(a)
---  ---------
abc  text
```
`'abc'` 无法转成整数，SQLite **不报错，直接把它作为文本存进了 INTEGER 列**。这就是"弱类型"。

> 这既是灵活之处，也是隐患：写错数据类型时数据库不会替你拦住。要想拦住，用后面的 `STRICT` 表。

### 6.3 STRICT 表（严格类型）

`STRICT` 表让类型约束变成强制的，更接近 MySQL / PostgreSQL 的行为。

```sql
CREATE TABLE products (
    id    INTEGER PRIMARY KEY,
    name  TEXT NOT NULL,
    price REAL
) STRICT;
```

- **版本要求：SQLite 3.37.0 及以上。** 旧版本不认识 `STRICT` 关键字，会报语法错误
- `STRICT` 表中的列类型**必须**是这几种之一：`INT`、`INTEGER`、`REAL`、`TEXT`、`BLOB`、`ANY`（`ANY` 表示任意类型都可以存）
- 往 `INTEGER` 列插入无法转换的文本，会**报错**而不是默默存进去：

```sql
INSERT INTO products (name, price) VALUES ('pen', 'cheap');
-- 报错：类型不匹配（具体报错措辞因版本而异）
```

> `STRICT` 表里仍会做**可无损的转换**，比如往 `REAL` 列放整数 `7` 会存成 `7.0`；只是"明显不对"的类型才被拒绝。

**用哪个？** 新项目、数据质量要求高、团队有 MySQL/PostgreSQL 背景 → 建议用 `STRICT`（前提是版本够新）；要兼容旧版 SQLite 或需要极大灵活性 → 用传统表。

### 6.4 没有专门的布尔、日期类型

**布尔**：用整数 `0` / `1` 表示。

```sql
CREATE TABLE tasks (id INTEGER PRIMARY KEY, title TEXT, done INTEGER DEFAULT 0);
INSERT INTO tasks (title, done) VALUES ('学 SQL', 1);
SELECT title FROM tasks WHERE done = 1;
```
较新版本也识别 `TRUE` / `FALSE` 关键字（它们就是 1 和 0 的别名，据我所知从 3.23.0 起）。

**日期时间**：SQLite 官方文档推荐三种存法，任选其一并保持统一：

| 方式 | 存储类 | 示例 |
|---|---|---|
| ISO-8601 字符串 | TEXT | `'2026-12-02 16:22:00'` |
| 儒略日数 | REAL | `2461377.2` |
| Unix 时间戳（秒） | INTEGER | `1796199720` |

**最常用的是 ISO-8601 文本**，因为可读，且按字符串排序恰好等于按时间排序。

SQLite 内置日期函数：
```sql
SELECT date('now');                    -- 当前日期（UTC）
SELECT datetime('now', 'localtime');   -- 本地时间
SELECT strftime('%Y-%m', '2026-12-02');-- 格式化 → 2026-12
SELECT date('2026-12-02', '+7 days');  -- 日期运算 → 2026-12-09
```
> 注意 `'now'` 默认是 **UTC** 时间，要本地时间需要加 `'localtime'` 修饰符。

### 6.5 两个相关的行为提醒

**整数除法**：两个整数相除结果是整数（截断小数）。
```sql
SELECT 7 / 2;     -- 3
SELECT 7 / 2.0;   -- 3.5
```

**不同类型混合排序**：同一列里如果混了不同类型，排序顺序是 NULL < 数值（INTEGER/REAL）< TEXT < BLOB。这也是弱类型带来的副作用。

---

## 7. 综合实战：一张表的完整流程

```sql
-- 1. 建表（带安全习惯）
DROP TABLE IF EXISTS books;
CREATE TABLE books (
    id        INTEGER PRIMARY KEY,
    title     TEXT    NOT NULL,
    author    TEXT,
    price     REAL,
    in_stock  INTEGER DEFAULT 1,      -- 布尔：1 有货 0 无货
    added_at  TEXT    DEFAULT CURRENT_TIMESTAMP
);

-- 2. 插入
INSERT INTO books (title, author, price) VALUES
    ('SQL Basics',   'Alice', 39.9),
    ('Learn SQLite', 'Bob',   59.0),
    ('Data Notes',   NULL,    25.5),
    ('SQLite Deep',  'Alice', 88.0);

-- 3. 查询：作者是 Alice，按价格降序
SELECT title, price FROM books WHERE author = 'Alice' ORDER BY price DESC;

-- 4. 模糊查询：标题含 SQLite
SELECT title FROM books WHERE title LIKE '%sqlite%';

-- 5. 处理 NULL：作者缺失显示"佚名"
SELECT title, COALESCE(author, '佚名') AS author FROM books;

-- 6. 分页：每页 2 条，看第 2 页
SELECT title FROM books ORDER BY id LIMIT 2 OFFSET 2;

-- 7. 更新：给 Alice 的书打 9 折
UPDATE books SET price = price * 0.9 WHERE author = 'Alice';

-- 8. 删除：下架没有作者信息的书
DELETE FROM books WHERE author IS NULL;

-- 9. 验证
SELECT * FROM books;
```

`CURRENT_TIMESTAMP` 是 SQLite 内置的默认值关键字，生成 UTC 时间的 `'YYYY-MM-DD HH:MM:SS'` 格式文本。

---

## 8. 常见错误速查

| 错误写法 | 问题 | 正确写法 |
|---|---|---|
| `WHERE x = NULL` | 永远不为真 | `WHERE x IS NULL` |
| `DELETE FROM t;`（忘了 WHERE） | 清空整表 | 先 `SELECT` 验证，再带 `WHERE` 删除 |
| `LIKE 'a%'` 以为区分大小写 | ASCII 下不区分 | 需要区分用 `GLOB 'a*'` |
| `LIMIT` 不加 `ORDER BY` | 返回哪几行不确定 | 分页必加 `ORDER BY` |
| `LIMIT 3, 5` 以为是"前 3 条后 5 条" | 实际是"跳 3 行取 5 行" | 用 `LIMIT 5 OFFSET 3` |
| `x != 'a'` 期望包含 NULL 行 | NULL 行被丢掉 | 加 `OR x IS NULL` |
| 往 INTEGER 列存 `'abc'` 没报错 | 弱类型，会存成文本 | 使用 `STRICT` 表（3.37.0+） |
| 7 / 2 期望 3.5 | 整数除法得 3 | 写成 `7 / 2.0` |

---

## 9. 本章练习

**准备**：用第 2 节的 `students` 表（插入 Alice/Bob/Carol/Dave/Eve 五行）。

1. 查询所有年龄大于等于 20 的学生姓名和年龄，按年龄升序、同龄按分数降序。
2. 查询去重后的城市列表，并且把 NULL 显示成"未填写"。
3. 查询姓名以 `A` 或 `B` 开头的学生，分别用 `LIKE` 和 `GLOB` 各写一遍，并说明在什么情况下两者结果会不同。
4. 把分数为 NULL 的学生的分数更新为 0（注意应该用 `IS NULL`）。
5. 查询分数最高的 3 名学生（用 `ORDER BY` + `LIMIT`）。
6. 给 `students` 加一列 `email TEXT`，再把它重命名为 `mail`。
7. 观察弱类型：创建表 `t(x INTEGER)`，分别插入 `'42'`、`'4.0'`、`'abc'`，用 `typeof(x)` 查看各自类型，并解释为什么。（提示：`'4.0'` 能无损转成整数 4，你可以自己跑一下验证。）
8. 创建一张 `STRICT` 表，尝试插入不合法类型的数据，观察报错（需要 SQLite ≥ 3.37.0）。

---

## 本章小结

- **建表改表**：`CREATE TABLE` / `DROP TABLE` / `ALTER TABLE`（改名、加列、改列名、删列，后两者有版本要求）
- **增删改查**：`INSERT` / `SELECT` / `UPDATE` / `DELETE`，`UPDATE` 和 `DELETE` 必带 `WHERE`
- **查询子句**：`WHERE`、`ORDER BY`、`LIMIT/OFFSET`、`DISTINCT`、`AS`
- **运算符**：比较、逻辑、`IN`、`BETWEEN`、`LIKE`（不区分 ASCII 大小写）、`GLOB`（区分大小写）
- **NULL**：用 `IS NULL` 判断；三值逻辑；`COALESCE` / `IFNULL` / `NULLIF` 处理
- **类型体系**：五种存储类、动态类型与类型亲和性、`STRICT` 表（3.37.0+）、布尔与日期用整数/文本约定表示
