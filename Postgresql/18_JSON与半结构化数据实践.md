# 第 18 章 JSON / 半结构化数据实践

> **版本与验证说明**:示例在 PostgreSQL 16.15 上执行过,**例外**:18.3.4 与 18.3.5(PostgreSQL 17 的 SQL/JSON 函数与 `JSON_TABLE`)以及其他标注“未实测”的代码。

## 18.1 json 与 jsonb

| 对比 | `json` | `jsonb` |
|---|---|---|
| 存储 | 原始文本 | 解析后的二进制 |
| 写入 | 快(只校验) | 稍慢(要解析转换) |
| 查询 | 每次重新解析 | 快 |
| 空格、键顺序 | 保留 | 不保留 |
| 重复键 | 保留 | 只留最后一个 |
| GIN 索引 | 不直接支持 | 支持 |

```sql
SELECT '{"b":1, "a":2,  "a":3}'::json  AS j,
       '{"b":1, "a":2,  "a":3}'::jsonb AS jb;
-- j  : 原样
-- jb : {"a": 3, "b": 1}
```

一般选 `jsonb`;只有需要原样保存报文(如验签留痕)时才考虑 `json` 或 `text`。

## 18.2 jsonb 的读写与索引

### 18.2.1 准备数据

```sql
CREATE TABLE product (
    id    int PRIMARY KEY,
    name  text NOT NULL,
    attrs jsonb NOT NULL DEFAULT '{}'
        CHECK (jsonb_typeof(attrs) = 'object')
);

INSERT INTO product VALUES
(1,'手机',  '{"brand":"A","price":2999,"tags":["5g","new"],"spec":{"ram":8,"colors":["black","white"]}}'),
(2,'笔记本','{"brand":"B","price":6999,"tags":["office"],"spec":{"ram":16,"colors":["silver"]}}'),
(3,'耳机',  '{"brand":"A","price":399,"tags":["new","sale"],"spec":{"colors":[]},"discount":null}');
```

### 18.2.2 取值操作符

| 操作符 | 返回 | 含义 |
|---|---|---|
| `->` | jsonb | 按键或下标取值 |
| `->>` | text | 同上,转文本 |
| `#>` | jsonb | 按路径取 |
| `#>>` | text | 按路径取文本 |

```sql
SELECT name,
       attrs -> 'brand'            AS brand_jsonb,   -- "A"(带引号)
       attrs ->> 'brand'           AS brand_text,    -- A
       attrs #>> '{spec,ram}'      AS ram,
       attrs -> 'tags' ->> 0       AS first_tag,     -- 数组下标从 0 开始
       attrs['spec']['colors']     AS colors         -- 下标语法,PG14+
FROM product ORDER BY id;

-- 做数值比较要显式转换
SELECT name FROM product WHERE (attrs ->> 'price')::numeric > 1000 ORDER BY id;
```

### 18.2.3 包含与存在

```sql
-- @> 左边包含右边
SELECT name FROM product WHERE attrs @> '{"brand":"A"}';
SELECT name FROM product WHERE attrs @> '{"tags":["new"]}';      -- 数组元素包含
SELECT name FROM product WHERE attrs @> '{"spec":{"ram":16}}';

-- ? 顶层键是否存在;?| 任一;?& 全部
SELECT name FROM product WHERE attrs ? 'discount';
SELECT name FROM product WHERE attrs -> 'tags' ?| array['sale','office'];
SELECT name FROM product WHERE attrs -> 'tags' ?& array['new','sale'];
```

### 18.2.4 三种“空”要分清

```sql
SELECT name,
       attrs ? 'discount'                      AS has_key,
       attrs ->  'discount'                    AS as_jsonb,   -- JSON null 或 SQL NULL
       attrs ->> 'discount' IS NULL            AS text_is_null,
       jsonb_typeof(attrs -> 'discount')       AS type
FROM product WHERE id IN (1,3) ORDER BY id;
```

| 情况 | `->` 结果 | `->>` 结果 |
|---|---|---|
| 键不存在 | SQL NULL | SQL NULL |
| 键值为 JSON `null` | jsonb `null`(**不是** SQL NULL) | SQL NULL |
| 键值为字符串 `"null"` | `"null"` | 文本 `null` |

### 18.2.5 修改

```sql
BEGIN;
-- 合并(浅合并:同名顶层键整体覆盖)
UPDATE product SET attrs = attrs || '{"stock":100}' WHERE id = 1;
-- 修改嵌套值
UPDATE product SET attrs = jsonb_set(attrs, '{spec,ram}', '12') WHERE id = 1;
-- 下标赋值(PG14+)
UPDATE product SET attrs['spec']['weight'] = '180' WHERE id = 1;
-- 数组插入 / 追加
UPDATE product SET attrs = jsonb_insert(attrs, '{tags,0}', '"hot"') WHERE id = 1;
UPDATE product SET attrs = jsonb_set(attrs, '{tags}', (attrs->'tags') || '"gift"') WHERE id = 1;
-- 删除键 / 路径
UPDATE product SET attrs = attrs - 'stock' WHERE id = 1;
UPDATE product SET attrs = attrs #- '{spec,weight}' WHERE id = 1;
SELECT jsonb_pretty(attrs) FROM product WHERE id = 1;
ROLLBACK;
```

**经典陷阱**:`jsonb_set` 的新值是 SQL NULL 时,整个结果变成 NULL。

```sql
SELECT jsonb_set('{"a":1,"b":2}', '{a}', NULL) AS oops;                 -- NULL
SELECT jsonb_set_lax('{"a":1,"b":2}', '{a}', NULL) AS ok;               -- {"a": null, "b": 2}
SELECT jsonb_set('{"a":1,"b":2}', '{a}', to_jsonb(NULL::int) ) AS also_null;
SELECT jsonb_set('{"a":1,"b":2}', '{a}', 'null'::jsonb) AS json_null;   -- {"a": null, "b": 2}
```

另一点:即使只改一个键,PostgreSQL 也会写出整行新版本和整个新的 `jsonb` 值。**大文档 + 高频局部更新**是性能反模式。

### 18.2.6 展开与聚合

```sql
-- 数组展开
SELECT p.name, t.tag, t.ord
FROM product p,
     jsonb_array_elements_text(p.attrs -> 'tags') WITH ORDINALITY AS t(tag, ord)
ORDER BY p.id, t.ord;

-- 键值对展开
SELECT e.key, e.value FROM product, jsonb_each(attrs) e WHERE id = 1;

-- 转为带类型的记录
SELECT p.name, r.*
FROM product p, jsonb_to_record(p.attrs) AS r(brand text, price numeric)
ORDER BY p.id;

-- 反向:行 → JSON(接口常用)
SELECT jsonb_agg(jsonb_build_object('id', id, 'name', name) ORDER BY id) FROM product;
SELECT jsonb_object_agg(name, attrs -> 'price') FROM product;
```

### 18.2.7 GIN 索引:jsonb_ops 与 jsonb_path_ops

```sql
-- 默认操作符类 jsonb_ops
CREATE INDEX product_attrs_gin ON product USING gin (attrs);

-- jsonb_path_ops
CREATE INDEX product_attrs_path_gin ON product USING gin (attrs jsonb_path_ops);
```

| 对比 | `jsonb_ops`(默认) | `jsonb_path_ops` |
|---|---|---|
| 支持操作符 | `?` `?|` `?&` `@>` `@?` `@@` | `@>` `@?` `@@` |
| 索引项 | 键和值分别建项 | 对“路径 + 值”做哈希 |
| 体积 | 较大 | 通常明显更小 |
| `@>` 查询 | 好 | 通常更好、更精准 |
| 局限 | — | 不支持键存在判断;对 `{"a":{}}` 这类不含值的结构效率差 |

二者一般**只需建一个**。上面同时建只是为了演示。

**能不能走索引,取决于写法:**

```sql
-- 造一些数据让优化器愿意用索引
CREATE TABLE event (id bigserial PRIMARY KEY, data jsonb);
INSERT INTO event(data)
SELECT jsonb_build_object('uid', g % 10000, 'type', (ARRAY['view','click','buy'])[1 + g % 3])
FROM generate_series(1, 200000) g;
CREATE INDEX event_data_gin ON event USING gin (data jsonb_path_ops);
ANALYZE event;

EXPLAIN SELECT * FROM event WHERE data @> '{"uid":42}';          -- 用 GIN
EXPLAIN SELECT * FROM event WHERE data ->> 'uid' = '42';         -- 不用上面的 GIN
```

对固定字段的等值、范围、排序查询,用 **B-tree 表达式索引**:

```sql
CREATE INDEX event_uid_idx ON event (((data ->> 'uid')::int));
ANALYZE event;
EXPLAIN SELECT * FROM event WHERE (data ->> 'uid')::int BETWEEN 40 AND 45;
```

查询里的表达式必须与索引表达式一致。其他技巧:

- 只索引子结构:`USING gin ((attrs -> 'tags'))`,查询写 `attrs -> 'tags' ? 'new'`。
- 部分索引:`... WHERE data ->> 'type' = 'buy'`。
- 写多的表注意 GIN 的维护开销(`fastupdate`、`gin_pending_list_limit`)。

**统计信息问题**:优化器对 `jsonb` 内部字段了解很少,行数估计可能偏差大。可以建扩展统计(PG14+ 支持表达式),或把热点字段提成列。

```sql
CREATE STATISTICS event_type_stat ON ((data ->> 'type')) FROM event;
ANALYZE event;
```

## 18.3 jsonpath 与 SQL/JSON

### 18.3.1 语法速览

| 写法 | 含义 |
|---|---|
| `$` | 根 |
| `.key`、`[*]`、`[0]`、`[last]` | 访问成员 |
| `? (条件)` | 过滤 |
| `@` | 过滤中的当前元素 |
| `==` `!=` `<` `&&` `||` `!` | 比较与逻辑 |
| `like_regex`、`starts with` | 字符串匹配 |
| `.size()` `.type()` `.double()` | 方法 |
| `.**` | 递归任意层 |

### 18.3.2 函数与操作符

```sql
-- @? : 路径是否匹配到任何元素
SELECT name FROM product WHERE attrs @? '$.tags[*] ? (@ == "new")';
-- @@ : 路径谓词的布尔结果
SELECT name FROM product WHERE attrs @@ '$.price > 1000';

-- 返回匹配项(多行)
SELECT name, jsonb_path_query(attrs, '$.spec.colors[*]') AS color FROM product;
-- 收集为数组 / 取第一个
SELECT name,
       jsonb_path_query_array(attrs, '$.tags[*] ? (@ starts with "n")') AS n_tags,
       jsonb_path_query_first(attrs, '$.spec.colors[0]')                AS first_color
FROM product ORDER BY id;

-- 传变量(避免拼字符串)
SELECT name FROM product
WHERE jsonb_path_exists(attrs, '$.price ? (@ >= $lo && @ <= $hi)',
                        '{"lo":300,"hi":3000}');

-- 正则与递归
SELECT name FROM product WHERE attrs @? '$.brand ? (@ like_regex "^a$" flag "i")';
SELECT jsonb_path_query(attrs, '$.**.ram') FROM product WHERE id = 2;
```

> `.**` 在默认的 lax 模式下可能返回重复结果,需要精确时用 `strict` 模式。

GIN 索引能加速 jsonpath 中的**等值**条件(如 `==`);`>`、`like_regex` 之类通常无法靠 GIN 缩小范围。

### 18.3.3 lax 与 strict

```sql
-- lax(默认):自动解包数组,忽略结构错误
SELECT jsonb_path_query('{"a":[{"b":1},{"b":2}]}', 'lax $.a.b');

-- strict:结构不符就报错;需要自己写 [*]
SELECT jsonb_path_query('{"a":[{"b":1},{"b":2}]}', 'strict $.a[*].b');
SELECT jsonb_path_exists('{"a":1}', 'strict $.x', silent => true);   -- NULL(错误被抑制)
```

### 18.3.4 SQL/JSON 查询函数(PostgreSQL 17+,未实测)

- `JSON_EXISTS(doc, path)`:是否匹配,返回 boolean。
- `JSON_VALUE(doc, path RETURNING 类型)`:取**一个标量**。
- `JSON_QUERY(doc, path)`:取 JSON 对象/数组。

<!-- notest -->
```sql
SELECT name,
       JSON_VALUE(attrs, '$.price' RETURNING numeric)               AS price,
       JSON_VALUE(attrs, '$.spec.ram' RETURNING int
                  DEFAULT 0 ON EMPTY)                               AS ram,
       JSON_QUERY(attrs, '$.tags[*]' WITH WRAPPER)                  AS tags
FROM product
WHERE JSON_EXISTS(attrs, '$.tags[*] ? (@ == "new")');
```

注意:`JSON_VALUE` 出错时默认返回 NULL,可能掩盖脏数据;需要严格时写 `ERROR ON ERROR`。

### 18.3.5 JSON_TABLE(PostgreSQL 17+,未实测)

`JSON_TABLE` 把 JSON 直接映射为关系表,放在 `FROM` 子句中。

<!-- notest -->
```sql
CREATE TABLE raw_order (id int, doc jsonb);
INSERT INTO raw_order VALUES
(1, '{"customer":{"name":"张三"},
      "items":[{"sku":"P1","qty":2,"price":10.5},
               {"sku":"P2","qty":1,"price":99}]}');

SELECT o.id, jt.*
FROM raw_order o,
     JSON_TABLE(o.doc, '$'
        COLUMNS (
            customer text PATH '$.customer.name',
            NESTED PATH '$.items[*]' COLUMNS (
                line_no FOR ORDINALITY,
                sku     text    PATH '$.sku',
                qty     int     PATH '$.qty',
                price   numeric PATH '$.price',
                has_gift boolean EXISTS PATH '$.gift'
            )
        )
     ) AS jt;
```

按定义,预期得到两行(每个明细一行),父级的 `customer` 在两行中重复。

PostgreSQL 16 及以前的等价写法(**已实测**):

```sql
CREATE TABLE raw_order16 (id int, doc jsonb);
INSERT INTO raw_order16 VALUES
(1, '{"customer":{"name":"张三"},
      "items":[{"sku":"P1","qty":2,"price":10.5},
               {"sku":"P2","qty":1,"price":99}]}');

SELECT o.id,
       o.doc #>> '{customer,name}' AS customer,
       i.line_no, i.item ->> 'sku' AS sku,
       (i.item ->> 'qty')::int AS qty,
       (i.item ->> 'price')::numeric AS price,
       i.item ? 'gift' AS has_gift
FROM raw_order16 o
LEFT JOIN LATERAL jsonb_array_elements(o.doc -> 'items')
     WITH ORDINALITY AS i(item, line_no) ON true;
```

### 18.3.6 其他版本差异

- PG16 增加了 `JSON_ARRAY`、`JSON_OBJECT`、`IS JSON` 等 SQL 标准构造器与谓词。
- PG18:jsonb 的 `null` 转换为标量类型时得到 SQL NULL(此前报错)。
- PG19:`COPY TO` 支持 JSON 输出;jsonpath 新增 `lower()`、`upper()`、`replace()`、`split_part()` 等字符串方法;`JSON_ARRAY(子查询)` 在无行时返回 `[]` 而不是 NULL(**不兼容变化**)。

## 18.4 关系 + 文档混合建模

### 什么放列,什么放 jsonb

| 放普通列 | 放 jsonb |
|---|---|
| 几乎每行都有、经常过滤/连接/排序 | 字段稀疏、随品类变化 |
| 需要外键、唯一、非空约束 | 第三方原始报文、扩展属性 |
| 频繁单独更新(计数、状态) | 整体读写、很少局部更新 |

### 示例:订单系统

```sql
CREATE TABLE orders (
    id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id     bigint NOT NULL,
    status      text   NOT NULL CHECK (status IN ('new','paid','shipped')),
    amount      numeric(12,2) NOT NULL,
    created_at  timestamptz NOT NULL DEFAULT now(),
    addr_snapshot jsonb NOT NULL,          -- 下单时的地址快照
    ext         jsonb  NOT NULL DEFAULT '{}',
    CONSTRAINT addr_valid CHECK (
        jsonb_typeof(addr_snapshot) = 'object'
        AND addr_snapshot ?& array['city','detail']
    ),
    -- 生成列:从 JSON 派生出可索引、有类型的列
    city text GENERATED ALWAYS AS (addr_snapshot ->> 'city') STORED
);
CREATE INDEX ON orders (city, created_at);

INSERT INTO orders(user_id, status, amount, addr_snapshot, ext)
VALUES (1, 'new', 99, '{"city":"上海","detail":"某路 1 号"}', '{"coupon":"C10"}');
SELECT id, city, ext ->> 'coupon' AS coupon FROM orders;

-- JSON 内字段唯一:表达式唯一索引(缺少该键的行不受限制)
CREATE UNIQUE INDEX orders_ext_trade_no ON orders ((ext ->> 'trade_no'));
```

> PG18 起生成列默认是 `VIRTUAL`(读时计算)。要建索引的场景请显式写 `STORED`,写法在新旧版本上一致。

### 反模式

- 整张表只有 `id` + `data jsonb`,约束和类型全部丢失。
- 用 JSON 数组存关联 ID 代替关联表:无法建外键。
- 数字存成字符串,导致比较结果错误(`'100' < '99'`)。
- 单个文档无限增长(如把所有评论塞进一个数组)。

## 18.5 hstore

`hstore` 是扩展提供的**扁平**键值类型,键和值都是文本。

```sql
CREATE EXTENSION IF NOT EXISTS hstore;

CREATE TABLE device (id int PRIMARY KEY, labels hstore);
INSERT INTO device VALUES
(1, 'env=>prod, region=>cn'),
(2, 'env=>test, owner=>qa');

SELECT id, labels -> 'env' AS env FROM device ORDER BY id;
SELECT id FROM device WHERE labels @> 'env=>prod';
SELECT id FROM device WHERE labels ? 'owner';

UPDATE device SET labels = labels || 'tier=>gold' WHERE id = 1;
UPDATE device SET labels = delete(labels, 'region') WHERE id = 1;

SELECT d.id, e.key, e.value FROM device d, each(d.labels) e ORDER BY 1, 2;
SELECT hstore_to_jsonb(labels) FROM device ORDER BY id;

CREATE INDEX ON device USING gin (labels);
```

| | hstore | jsonb |
|---|---|---|
| 嵌套 | 否 | 是 |
| 值类型 | 仅文本 | 数字、布尔、null、对象、数组 |
| 适用 | 简单标签、老系统 | 新项目通常首选 |

## 18.6 数组的应用场景

适合:标签、少量同类值、顺序有意义且整体读写的列表。

```sql
CREATE TABLE article (id int PRIMARY KEY, title text, tags text[] NOT NULL DEFAULT '{}');
INSERT INTO article VALUES
(1,'PG 入门', ARRAY['pg','db']),
(2,'Redis 实战', '{redis,db}'),
(3,'随笔', '{}');

SELECT tags[1] FROM article WHERE id = 1;              -- 下标从 1 开始
SELECT title FROM article WHERE tags @> ARRAY['db'];   -- 包含全部
SELECT title FROM article WHERE tags && ARRAY['pg','redis'];  -- 有交集
SELECT title FROM article WHERE 'pg' = ANY (tags);     -- 语义同 @>,但不走 GIN
SELECT title, cardinality(tags) FROM article;

UPDATE article SET tags = array_append(tags, 'tutorial') WHERE id = 1;
UPDATE article SET tags = array_remove(tags, 'db') WHERE id = 1;

-- 标签统计
SELECT tag, count(*) FROM article, unnest(tags) AS tag GROUP BY tag ORDER BY 2 DESC, 1;

CREATE INDEX ON article USING gin (tags);
```

批量插入技巧:应用端传几个数组参数,用 `unnest` 展开,一条语句插入多行。

```sql
INSERT INTO article(id, title)
SELECT * FROM unnest(ARRAY[10,11], ARRAY['a','b']);
```

注意:数组元素**无法建外键**;`array_length(空数组, 1)` 返回 NULL(`cardinality` 返回 0)。需要对元素做约束或附加属性时,应拆成子表。

## 18.7 选型总结

| 需求 | 建议 |
|---|---|
| 结构固定 | 普通列 |
| 动态、可嵌套属性 | `jsonb` |
| 扁平字符串标签 | `jsonb`(已有系统可用 `hstore`) |
| 同类型简单列表 | 数组 |
| 多对多且需约束 | 关联表 |

## 练习

1. 给 `event` 表分别建两种 GIN 索引,用 `pg_relation_size` 比较大小。
2. 查出所有带 `new` 标签且价格低于 1000 的商品,分别用 `@>` + 转换、jsonpath 两种写法。
3. 为 `product.attrs` 增加约束:若存在 `price`,必须是数字且大于 0。
