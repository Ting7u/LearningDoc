# 第 9 章 数据修改（DML）

> 说明：示例输出为按数据推算，建议自己跑一遍核对。标注"据我所知"的版本细节请以你所用版本的官方文档为准。

## 0. 示例数据

```sql
CREATE TABLE products (
    id         serial PRIMARY KEY,
    sku        text NOT NULL UNIQUE,
    name       text NOT NULL,
    price      numeric(10,2) NOT NULL,
    stock      int NOT NULL DEFAULT 0,
    updated_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE price_updates (       -- 外部系统传来的价格变更
    sku   text,
    price numeric(10,2)
);
```

---

## 1. `INSERT`

### 1.1 基本与批量

```sql
-- 单行，指定列
INSERT INTO products (sku, name, price, stock)
VALUES ('A-001', 'Keyboard', 199.00, 10);

-- 多行一条语句（批量）
INSERT INTO products (sku, name, price, stock) VALUES
  ('A-002', 'Mouse',   99.00, 20),
  ('A-003', 'Monitor', 999.00, 5),
  ('A-004', 'Cable',   19.90, 100);

-- 全部使用默认值
INSERT INTO some_table DEFAULT VALUES;
```

- 列清单**建议总是显式写出**，避免表结构变化后位置错乱。
- 没列出的列使用默认值（或 NULL）。
- 多行 `VALUES` 比多条单行 `INSERT` 快得多（减少了往返与解析开销）。每条语句行数不宜无限大，常见做法是几百到几千行一批（具体值要自己压测）。

### 1.2 `INSERT ... SELECT`

把查询结果插入表，适合表间搬运与派生数据：

```sql
CREATE TABLE products_backup (LIKE products INCLUDING ALL);

INSERT INTO products_backup
SELECT * FROM products WHERE stock = 0;
```

用 `SELECT *` 时要求两表列顺序与类型严格一致；稳妥起见写明列名：`INSERT INTO t (a, b) SELECT x, y FROM ...`。

### 1.3 `RETURNING`

`INSERT / UPDATE / DELETE`（以及 `MERGE`，见后文）都可以用 `RETURNING` 直接返回受影响的行，省去一次额外查询。

```sql
INSERT INTO products (sku, name, price)
VALUES ('B-001', 'Webcam', 349.00)
RETURNING id, sku, updated_at;
```

典型用途：拿到数据库生成的自增 ID / 默认值；配合 CTE 把新行 ID 用于后续插入：

```sql
WITH new_p AS (
    INSERT INTO products (sku, name, price) VALUES ('B-002', 'Headset', 259.00)
    RETURNING id
)
INSERT INTO some_log (product_id, note)
SELECT id, 'created' FROM new_p;
```

---

## 2. `UPDATE`

### 2.1 基本

```sql
UPDATE products
SET price = price * 0.9,
    updated_at = now()
WHERE sku = 'A-003'
RETURNING sku, price;
```

**没有 `WHERE` 会更新全表**。习惯做法：先用相同条件写 `SELECT` 确认，再改成 `UPDATE`；重要操作放在事务里，确认影响行数无误再 `COMMIT`。

可以一次更新多列的元组形式：`SET (price, stock) = (100, 5)`。

### 2.2 `UPDATE ... FROM`：用其他表的数据来更新

```sql
INSERT INTO price_updates VALUES ('A-001', 189.00), ('A-002', 89.00), ('X-999', 1.00);

UPDATE products p
SET price = u.price,
    updated_at = now()
FROM price_updates u
WHERE p.sku = u.sku
RETURNING p.sku, p.price;
```

结果：A-001、A-002 被更新；`X-999` 在 `products` 里不存在，被忽略。

重要注意：

- 如果 `FROM` 里**一个目标行匹配到多行**，只有其中一行会被用于更新，具体是哪一行**不可预测**。所以要保证连接是"多对一/一对一"（必要时先去重）。
- 目标表在 `UPDATE` 里**不要**在 `FROM` 里再写一遍（那会变成自连接，另一份别名）。

用 `VALUES` 做内联批量更新：

```sql
UPDATE products p
SET stock = v.stock
FROM (VALUES ('A-001', 8), ('A-004', 90)) AS v(sku, stock)
WHERE p.sku = v.sku;
```

---

## 3. `DELETE`

### 3.1 基本

```sql
DELETE FROM products WHERE stock = 0 RETURNING id, sku;
```

同样：没有 `WHERE` 就是删全表（逐行删除，慢，且产生大量死元组）。

### 3.2 `DELETE ... USING`：基于其他表的条件删除

```sql
DELETE FROM products p
USING price_updates u
WHERE p.sku = u.sku AND u.price = 0;
```

`USING` 在 `DELETE` 中的作用类似 `UPDATE` 中的 `FROM`。

### 3.3 去重删除：保留每组一行

```sql
DELETE FROM products
WHERE id IN (
    SELECT id FROM (
        SELECT id,
               row_number() OVER (PARTITION BY sku ORDER BY id) AS rn
        FROM products
    ) t
    WHERE rn > 1
);
```

（本例的 `sku` 有唯一约束不会出现重复，这是通用于无唯一约束的表的模板。）

### 3.4 大表分批删除

一次删除几百万行会长时间持锁、产生大量 WAL 和膨胀。可以循环分批：

```sql
DELETE FROM big_log
WHERE ctid IN (
    SELECT ctid FROM big_log
    WHERE created_at < now() - interval '90 days'
    LIMIT 10000
);
```

重复执行直到影响 0 行（在应用或脚本里循环，每批单独提交）。如果是按时间清理历史数据，**分区表 + 直接 `DROP/DETACH` 旧分区**通常比 `DELETE` 好得多。

---

## 4. `UPSERT`：`INSERT ... ON CONFLICT`

据我所知从 PostgreSQL 9.5 起支持。"存在则更新，不存在则插入"，并在并发下是原子安全的（基于唯一索引的冲突检测）。

### 4.1 `DO NOTHING`：冲突就跳过

```sql
INSERT INTO products (sku, name, price)
VALUES ('A-001', 'Keyboard V2', 209.00)
ON CONFLICT (sku) DO NOTHING;
```

`sku` 已存在 → 不插入也不报错。注意：被跳过的行**不会出现在 `RETURNING` 里**。

### 4.2 `DO UPDATE`：冲突就更新

```sql
INSERT INTO products (sku, name, price, stock)
VALUES ('A-001', 'Keyboard', 199.00, 5),
       ('A-009', 'Dock',     499.00, 7)
ON CONFLICT (sku) DO UPDATE
SET price      = EXCLUDED.price,
    stock      = products.stock + EXCLUDED.stock,   -- 累加库存
    updated_at = now()
RETURNING id, sku, stock;
```

- `EXCLUDED`：代表"本来要插入、但因冲突被拒绝的那一行"的值。
- `products.stock`：表中已有行的当前值。
- 冲突目标可以是 `(列)`、`ON CONSTRAINT 约束名`；`DO UPDATE` 必须指定冲突目标，`DO NOTHING` 可以省略。

### 4.3 带条件的更新

只有当新价格更低时才更新：

```sql
INSERT INTO products (sku, name, price)
VALUES ('A-001', 'Keyboard', 150.00)
ON CONFLICT (sku) DO UPDATE
SET price = EXCLUDED.price
WHERE EXCLUDED.price < products.price;
```

`WHERE` 不满足时该行不被更新，也不出现在 `RETURNING`。

### 4.4 常见坑

1. **同一条语句里对同一行冲突两次**会报错（`ON CONFLICT DO UPDATE command cannot affect row a second time`）。批量 upsert 前先对输入去重：

   ```sql
   INSERT INTO products (sku, name, price)
   SELECT DISTINCT ON (sku) sku, name, price
   FROM staging
   ORDER BY sku, loaded_at DESC          -- 同 sku 取最新
   ON CONFLICT (sku) DO UPDATE SET price = EXCLUDED.price;
   ```

2. **需要唯一索引/约束**作为冲突检测依据。
3. 即使最终走了 `DO UPDATE`，**插入阶段也会消耗序列值**（`serial` 会出现"跳号"），这是正常现象，不要依赖连续 ID。
4. 想区分"插入"还是"更新"：社区里常见 `RETURNING (xmax = 0) AS inserted` 的技巧，但这依赖内部实现细节，**不是官方文档保证的行为**，请谨慎使用。

---

## 5. `MERGE`（PostgreSQL 15+）

`MERGE` 是 SQL 标准的"按条件同时做插入/更新/删除"，比 `ON CONFLICT` 更灵活，因为匹配条件可以是任意 `ON` 表达式，且可以按条件分支。

```sql
MERGE INTO products AS t
USING price_updates AS s
   ON t.sku = s.sku
WHEN MATCHED AND s.price = 0 THEN
    DELETE
WHEN MATCHED THEN
    UPDATE SET price = s.price, updated_at = now()
WHEN NOT MATCHED THEN
    INSERT (sku, name, price)
    VALUES (s.sku, 'unknown', s.price);
```

逻辑：

- 匹配上且价格为 0 → 删除；
- 匹配上（其他情况）→ 更新价格；
- 源表有、目标表没有 → 插入。

要点：

- `WHEN` 子句**按书写顺序**判断，第一个满足的执行；所以带 `AND` 条件的分支要写在前面。
- 目标表的一行如果匹配到源表多行，会报错（要求每个目标行至多匹配一个源行，具体错误信息请以实际为准）。所以源数据要先去重。
- 版本差异（据我所知，请核对官方文档）：PostgreSQL 15 的 `MERGE` 不支持 `RETURNING`；`WHEN NOT MATCHED BY SOURCE`（处理"目标有、源没有"的行）以及 `RETURNING` / `merge_action()` 在 17 版本才加入。你用的版本如果低于 17，就不要依赖这些。
- 并发说明：我的理解是 `MERGE` 在高并发下并不提供与 `ON CONFLICT` 等同的"冲突即转为更新"的保证，并发插入同一个键时可能触发唯一约束冲突。需要强并发安全的 upsert，优先用 `INSERT ... ON CONFLICT`。这一点请以官方文档为准。

### `MERGE` 与 `ON CONFLICT` 怎么选

| 场景 | 推荐 |
|---|---|
| 简单的"有则更新、无则插入"，并发高 | `INSERT ... ON CONFLICT` |
| 需要按条件走不同动作（更新/删除/插入） | `MERGE` |
| 版本 < 15 | `ON CONFLICT` 或 CTE 组合 |

---

## 6. `TRUNCATE`

```sql
TRUNCATE TABLE products_backup;
TRUNCATE TABLE a, b RESTART IDENTITY CASCADE;
```

与 `DELETE FROM t`（无 WHERE）的区别：

| | `DELETE` | `TRUNCATE` |
|---|---|---|
| 速度 | 逐行，慢 | 直接清空，快 |
| 锁 | 行级锁为主 | `ACCESS EXCLUSIVE`，阻塞该表所有访问 |
| 行级触发器 | 触发 | 不触发（有语句级 `TRUNCATE` 触发器） |
| 自增序列 | 不重置 | 可 `RESTART IDENTITY` |
| 外键引用 | 受外键约束检查 | 被外键引用的表需 `CASCADE`（同时清空引用它的表）或一并列出 |
| 事务性 | 可回滚 | PostgreSQL 中也可回滚（在事务里执行） |

`CASCADE` 会连带清空引用它的表，**非常危险**，务必先确认依赖关系。

---

## 7. `COPY` 与 `\copy`：批量导入导出

### 7.1 `COPY`（服务器端）

```sql
-- 导出整表为 CSV（文件写在数据库服务器上）
COPY products TO '/var/lib/postgresql/products.csv' WITH (FORMAT csv, HEADER true);

-- 导出查询结果
COPY (SELECT sku, price FROM products WHERE stock > 0)
TO '/tmp/in_stock.csv' WITH (FORMAT csv, HEADER true);

-- 导入
COPY products (sku, name, price, stock)
FROM '/tmp/products.csv' WITH (FORMAT csv, HEADER true);
```

- 文件路径是**数据库服务器**上的路径，由运行 PostgreSQL 的操作系统用户读写。
- 读写服务器文件需要超级用户，或被授予 `pg_read_server_files` / `pg_write_server_files` 角色。
- 也可以用 `FROM STDIN` / `TO STDOUT`，由客户端程序（驱动）发送/接收数据流，无需服务器文件权限。

常用选项：

| 选项 | 含义 |
|---|---|
| `FORMAT text \| csv \| binary` | 数据格式，默认 text |
| `HEADER true` | CSV 含/输出表头行 |
| `DELIMITER ','` | 分隔符 |
| `NULL ''` | 用什么字符串表示 NULL（csv 默认空串，text 默认 `\N`） |
| `QUOTE`, `ESCAPE` | CSV 引号、转义字符 |
| `ENCODING 'UTF8'` | 文件编码 |
| `FORCE_NULL (col)` / `FORCE_NOT_NULL (col)` | CSV 中控制特定列对空值的解释 |
| `FREEZE` | 见下文（有严格前提） |

### 7.2 `\copy`（psql 客户端）

`\copy` 是 psql 的元命令，在**客户端机器**读写文件，底层实际是用 `COPY ... FROM STDIN / TO STDOUT` 传输，因此不需要服务器文件权限，是日常最方便的方式：

```
\copy products (sku, name, price, stock) FROM 'products.csv' WITH (FORMAT csv, HEADER true)
\copy (SELECT * FROM products) TO 'products_out.csv' WITH (FORMAT csv, HEADER true)
```

注意：`\copy` 是 psql 命令，**必须写在一行**内（不用结尾分号），不能在普通 SQL 客户端/驱动里直接使用；用驱动时请使用其提供的 COPY 流接口。

### 7.3 `COPY` 的行为要点

- `COPY FROM` 是**全有或全无**：任何一行出错，整个 `COPY` 失败回滚（据我所知，较新版本（17）新增了 `ON_ERROR` 选项可以在某些错误类型上跳过坏行，这点请你对照所用版本的文档确认）。
- 不支持 `WHERE` 过滤（据我所知较新版本 PG12 起，`COPY FROM` 支持 `WHERE` 子句；请对照你的版本确认）。更通用的做法是见下面的"暂存表"模式。
- `COPY` 不触发规则（rules），但会触发表上的触发器与检查约束。

---

## 8. 批量导入导出最佳实践

### 8.1 导入：优先级从高到低

1. **用 `COPY`，不要循环 `INSERT`**。`COPY` 比逐行 `INSERT` 通常快一个数量级以上（具体倍数取决于环境）。
2. 无法用 `COPY` 时，用**多行 `VALUES`** 批量插入，并把多批放在同一事务里减少提交次数。
3. **暂存表（staging）模式**：先导入原始数据，再清洗/校验/去重，最后合并进正式表：

   ```sql
   CREATE TEMP TABLE staging (LIKE products INCLUDING DEFAULTS);   -- 或 UNLOGGED 表
   \copy staging (sku, name, price, stock) FROM 'products.csv' WITH (FORMAT csv, HEADER true)

   INSERT INTO products (sku, name, price, stock)
   SELECT DISTINCT ON (sku) sku, name, price, stock
   FROM staging
   WHERE price > 0                           -- 清洗
   ORDER BY sku
   ON CONFLICT (sku) DO UPDATE
     SET price = EXCLUDED.price, stock = EXCLUDED.stock, updated_at = now();
   ```

4. **大批量初次装载**（目标表是空的）的常见加速手段：
   - 先导入数据，**再建索引和外键**（建索引一次性排序比逐行维护快）；
   - 暂时调大 `maintenance_work_mem`（建索引用），必要时适度调大 `max_wal_size`，减少检查点频率；
   - 如果数据可重新生成、可接受崩溃后丢失，可以用 `UNLOGGED` 表做中间表（不写 WAL，但崩溃后会被清空，且不会复制到备库）；
   - 同一事务内先 `TRUNCATE`（或建表）再 `COPY ... (FREEZE)` 可进一步减少后续 vacuum 工作，但前提苛刻，且与可见性有关，使用前请阅读官方文档；
   - 导入完成后执行 `ANALYZE`，让规划器拿到准确的统计信息。
5. **拆分文件、并行导入**：把大 CSV 切分成多份，用多个连接并行 `COPY` 到同一张表或不同分区。并行度需要自己压测。
6. 导入前**关闭不必要的触发器**要谨慎：绕过触发器可能破坏数据一致性（`ALTER TABLE ... DISABLE TRIGGER` 需要相应权限，且要记得重新启用）。

### 8.2 导出

- 整表导出用 `COPY ... TO` / `\copy ... TO`，指定 `FORMAT csv, HEADER true`。
- 只导出子集或做转换，用 `COPY (SELECT ...) TO`。
- 备份/迁移整个库、整张表（包含结构、索引、约束）优先使用 `pg_dump` / `pg_restore`，而不是自己 `COPY`。
- 导出给别人用时注意：编码（`ENCODING`）、NULL 的表示、换行和引号的转义，以及时间戳的时区。

### 8.3 修改数据的通用安全习惯

- 先 `SELECT` 验证条件，再改成 `UPDATE/DELETE`；
- 在事务中执行：`BEGIN; UPDATE ...; -- 检查影响行数 --; COMMIT;`（不对就 `ROLLBACK`）；
- 大批量修改分批提交，避免长事务带来的锁等待和膨胀；
- 大量更新/删除之后，让 autovacuum 跟上，必要时手动 `VACUUM (ANALYZE)`；
- 善用 `RETURNING` 审计"到底改了什么"。

---

## 9. 小结

| 需求 | 工具 |
|---|---|
| 新增数据 | `INSERT`（批量 `VALUES` / `INSERT ... SELECT`） |
| 拿到新生成的 ID / 被改的行 | `RETURNING` |
| 用另一张表的数据更新 / 删除 | `UPDATE ... FROM` / `DELETE ... USING` |
| 存在则更新，不存在则插入 | `INSERT ... ON CONFLICT` |
| 按条件做更新/删除/插入的组合同步 | `MERGE`（PG15+） |
| 清空整表 | `TRUNCATE` |
| 大批量导入导出 | `COPY` / `\copy`，配合暂存表 |

## 10. 练习

1. 用一条 `INSERT ... ON CONFLICT DO UPDATE` 完成"库存入库累加"，并用 `RETURNING` 返回最新库存。
2. 用暂存表模式导入一个含重复 `sku` 的 CSV：同 `sku` 保留最后一行。
3. 用 `MERGE`（PG15+）实现："价格为 0 则删除，价格变化则更新，新 sku 则插入"。
4. 写一个脚本，按 1 万行一批清理 90 天前的日志，并在每批后输出已删除行数。
