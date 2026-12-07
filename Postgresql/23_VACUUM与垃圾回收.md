# 第 23 章 VACUUM 与垃圾回收

> 标注"实测"的输出来自 PostgreSQL 16.15 临时实例。你机器上的数值会不同。版本差异单独注明。

## 23.1 为什么需要 VACUUM：MVCC 留下的"旧版本"

PostgreSQL 的 `UPDATE` 不原地覆盖，而是**插入新版本，把旧版本标记为过期**；`DELETE` 只打标记。

```text
INSERT  (xmin=100)              [id=1, n=0 | xmin=100 xmax=0  ]
UPDATE  (事务 200)              [id=1, n=0 | xmin=100 xmax=200]  ← 旧版本
                                [id=1, n=1 | xmin=200 xmax=0  ]  ← 新版本
当没有任何快照还需要旧版本时 → 它成为"死元组"，VACUUM 才能回收
```

不清理的后果：表和索引膨胀、扫描变慢、事务 ID 无法推进（见 23.4）。

## 23.2 VACUUM / VACUUM FULL / ANALYZE

| 命令 | 做什么 | 锁 | 空间是否还给操作系统 |
|---|---|---|---|
| `VACUUM` | 回收死元组供本表复用，更新可见性映射(VM)和空闲空间映射(FSM) | `SHARE UPDATE EXCLUSIVE`，不挡读写 | 一般不还（仅表尾部整页为空时可能截断） |
| `VACUUM FULL` | 重写整张表和索引 | `ACCESS EXCLUSIVE`，读写全挡 | 还 |
| `ANALYZE` | 抽样收集统计信息给规划器 | `SHARE UPDATE EXCLUSIVE` | 不涉及 |

`VACUUM FULL` 还需要额外磁盘空间放新副本。

### 动手实验

```sql
CREATE EXTENSION pgstattuple;
CREATE TABLE t(id int PRIMARY KEY, v text, n int) WITH (autovacuum_enabled = off);
INSERT INTO t SELECT g, repeat('x',100), 0 FROM generate_series(1,100000) g;
SELECT pg_size_pretty(pg_table_size('t'));      -- 实测 14 MB

UPDATE t SET n = 1;                              -- 全表更新一次
SELECT pg_size_pretty(pg_table_size('t'));      -- 实测 27 MB
SELECT dead_tuple_count, dead_tuple_percent FROM pgstattuple('t');
-- 实测 100000 | 48.13

VACUUM (VERBOSE) t;
SELECT pg_size_pretty(pg_table_size('t'));      -- 实测仍是 27 MB

VACUUM FULL t;
SELECT pg_size_pretty(pg_table_size('t'));      -- 实测 13 MB
```

`VACUUM VERBOSE` 的关键行（实测节选）：

```text
tuples: 100000 removed, 100000 remain, 0 are dead but not yet removable
index scan needed: 1725 pages from table (50.01% of total) had 100000 dead item identifiers removed
```

- `removed`：本次清掉的死元组。
- `dead but not yet removable`：死了但还有快照可能要看，**排查膨胀时最重要的数字**。

实验做完记得 `ALTER TABLE t RESET (autovacuum_enabled);`。生产环境不要关闭 autovacuum。

### 常用写法

```sql
VACUUM (ANALYZE, VERBOSE) t;
VACUUM (PARALLEL 4) t;        -- 并行处理索引（PG13+），不能与 FULL 同用
ANALYZE t (n);                -- 只分析某列
SELECT attname, n_distinct, correlation FROM pg_stats WHERE tablename = 't';
```

大批量导入或删除之后，建议手动 `ANALYZE`，不必等 autovacuum。分区表的**父表**不会被 autovacuum 自动分析，需要自己定期 `ANALYZE`。

### 进度监控

```sql
SELECT * FROM pg_stat_progress_vacuum;      -- 普通 VACUUM
SELECT * FROM pg_stat_progress_cluster;     -- VACUUM FULL / CLUSTER
```

### HOT 更新与 fillfactor

如果更新的列都不在索引里，并且原页面有空位，就能走 **HOT 更新**：不新增索引项，旧版本还能在页内提前清理。

```sql
ALTER TABLE t SET (fillfactor = 90);   -- 页面预留 10%，只影响之后写入的页
SELECT n_tup_upd, n_tup_hot_upd FROM pg_stat_user_tables WHERE relname='t';
```

## 23.3 autovacuum 参数与调优

autovacuum launcher 定期（`autovacuum_naptime`，默认 1 分钟）派 worker 检查各库。

### 触发公式

```text
清理触发： 死元组数 > autovacuum_vacuum_threshold + autovacuum_vacuum_scale_factor × reltuples
分析触发： 变更行数 > autovacuum_analyze_threshold + autovacuum_analyze_scale_factor × reltuples
插入触发（PG13+）：由 autovacuum_vacuum_insert_threshold / _scale_factor 控制
```

PG18 起清理阈值还有上限 `autovacuum_vacuum_max_threshold`（默认 1 亿）。

例：1 亿行的表，默认值下要攒到 `50 + 0.2 × 1亿 ≈ 2000 万`死元组才清理。这通常太晚。

### 主要参数（默认值为 PG16 实测）

| 参数 | 默认 | 含义 |
|---|---|---|
| `autovacuum_max_workers` | 3 | 同时工作的 worker 数 |
| `autovacuum_naptime` | 60s | 检查间隔 |
| `autovacuum_vacuum_threshold` / `scale_factor` | 50 / 0.2 | 清理触发 |
| `autovacuum_analyze_threshold` / `scale_factor` | 50 / 0.1 | 分析触发 |
| `autovacuum_vacuum_cost_delay` | 2ms | 限速休眠时间 |
| `autovacuum_vacuum_cost_limit` | -1（用 `vacuum_cost_limit`=200） | 每轮代价额度 |
| `autovacuum_work_mem` | -1（用 `maintenance_work_mem`） | 记录死元组的内存 |
| `autovacuum_freeze_max_age` | 2 亿 | 强制防回卷清理 |

### 限速机制

清理每处理一页累加"代价"（命中缓存 1、读盘 2、弄脏 20），达到 `cost_limit` 就睡 `cost_delay`。清理跟不上时：**提高 cost_limit 或降低 delay**。只加 worker 通常没用，因为 cost_limit 是所有 worker 分摊的。

### 调优建议

下面的数值是常见经验起点，不是官方标准，需按监控结果调整。

```sql
-- 大表单独设置（最有效、影响面最小）
ALTER TABLE orders SET (
  autovacuum_vacuum_scale_factor  = 0.02,
  autovacuum_analyze_scale_factor = 0.01
);
-- 全局提速
ALTER SYSTEM SET autovacuum_vacuum_cost_limit = 2000;
ALTER SYSTEM SET log_autovacuum_min_duration = '1s';
SELECT pg_reload_conf();
```

### 监控

```sql
SELECT relname, n_live_tup, n_dead_tup,
       round(100.0*n_dead_tup/nullif(n_live_tup+n_dead_tup,0),1) AS dead_pct,
       last_autovacuum, last_autoanalyze, autovacuum_count
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC LIMIT 10;
```

`n_dead_tup` 是估计值；要精确结果用 `pgstattuple`（会读全表）。

**PG19 变化**：autovacuum 可并行处理索引（`autovacuum_max_parallel_workers`）；按打分决定表的处理顺序，可查 `pg_stat_autovacuum_scores`。

## 23.4 事务 ID 回卷（wraparound）与 freeze

事务 ID（XID）是 32 位，按**环形**比较：任一时刻，向前约 21 亿算"过去"，向后约 21 亿算"未来"。

```text
        过去(≈21亿) ◄──── 当前 XID ────► 未来(≈21亿)
```

一行很老的数据如果不处理，XID 绕圈后会被判断成"未来的事务插入的"，从而看不见。**freeze（冻结）** 就是给足够老的元组打上"对所有人可见"的标记。

### 相关参数

| 参数 | 默认 | 作用 |
|---|---|---|
| `vacuum_freeze_min_age` | 5000 万 | 超过此年龄的元组，清理时顺手冻结 |
| `vacuum_freeze_table_age` | 1.5 亿 | 超过则做激进(aggressive)扫描 |
| `autovacuum_freeze_max_age` | 2 亿 | 超过则强制 autovacuum（即使 autovacuum=off） |
| `vacuum_failsafe_age` | 16 亿 | PG14+ 保护模式：跳过限速和索引清理，全力冻结 |

接近极限时服务器先发警告，最后拒绝分配新 XID（PG14 起约剩 300 万时），写入停止。PG19 把开始警告的距离从 4000 万提前到 1 亿。

### 监控（务必配告警）

```sql
-- 库级
SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY 2 DESC;
-- 表级
SELECT oid::regclass, age(relfrozenxid), pg_size_pretty(pg_table_size(oid))
FROM pg_class WHERE relkind IN ('r','m','t') ORDER BY 2 DESC LIMIT 10;
-- MultiXact 也会回卷
SELECT datname, mxid_age(datminmxid) FROM pg_database;
```

实测：`VACUUM (FREEZE, VERBOSE) t;` 之后 `age(relfrozenxid)` 从 2 变为 0。

### 出现回卷告警时的处理顺序

1. 找出并结束长事务（23.5）。
2. 处理残留的两阶段事务：`SELECT * FROM pg_prepared_xacts;` → `ROLLBACK PREPARED 'gid';`
3. 删除废弃的复制槽。
4. 对年龄最大的库/表执行普通的 `VACUUM 表名;`。官方文档建议此时不要加 `FREEZE`，因为它会做超出恢复所需的额外工作。
5. **不要**用 `VACUUM FULL` 应急，它需要消耗 XID 且更慢。

## 23.5 长事务、复制槽对清理的影响

VACUUM 只能删除**比所有仍在使用的最老快照还老**的死版本。任何一个"钉住"旧快照的东西都会让全库清理失效。

### 实验（实测）

会话 A：

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT count(*) FROM t;      -- 建立快照，然后不提交
```

会话 B：

```sql
DELETE FROM t WHERE id <= 1000;
VACUUM (VERBOSE) t;
-- tuples: 0 removed, 101000 remain, 1000 are dead but not yet removable
```

会话 A 提交后再执行：

```sql
VACUUM (VERBOSE) t;
-- tuples: 1000 removed, 100000 remain, 0 are dead but not yet removable
```

### 四类常见"钉子"

```sql
-- 1) 长事务 / idle in transaction
SELECT pid, usename, state, now()-xact_start AS dur, age(backend_xmin), left(query,60)
FROM pg_stat_activity
WHERE backend_xmin IS NOT NULL OR backend_xid IS NOT NULL
ORDER BY greatest(age(backend_xmin), age(backend_xid)) DESC;

-- 2) 复制槽
SELECT slot_name, slot_type, active, xmin, catalog_xmin, wal_status,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained_wal
FROM pg_replication_slots;

-- 3) 两阶段事务
SELECT gid, prepared, age(transaction) FROM pg_prepared_xacts;

-- 4) 开了 hot_standby_feedback 的备库
SELECT application_name, backend_xmin FROM pg_stat_replication;
```

复制槽有两种危害：`xmin/catalog_xmin` 阻止清理；`restart_lsn` 让 WAL 无法删除、撑满磁盘。

### 防护参数

```sql
ALTER SYSTEM SET idle_in_transaction_session_timeout = '10min';
ALTER SYSTEM SET max_slot_wal_keep_size = '50GB';   -- PG13+，超限后槽会失效
-- PG17+ 还有 transaction_timeout，限制整个事务时长
SELECT pg_reload_conf();

SELECT pg_terminate_backend(12345);          -- 12345 换成实际 pid
SELECT pg_drop_replication_slot('s1');       -- 确认下游确实不再需要
```

## 23.6 pg_repack 在线整理

`pg_repack` 是第三方扩展，能在业务读写的同时重写膨胀表。

原理：建日志表和触发器记录增量 → 复制数据到新表 → 建索引 → 回放增量 → 短暂加排他锁交换文件。

```bash
# 以下命令本次未实测（环境没有安装 pg_repack）
psql -d demo -c "CREATE EXTENSION pg_repack;"
pg_repack -d demo -t public.orders --dry-run
pg_repack -d demo -t public.orders --no-order     # 相当于在线版 VACUUM FULL
pg_repack -d demo -t public.orders -o created_at  # 在线版 CLUSTER
pg_repack -d demo -t public.orders --only-indexes
```

注意事项：

- 表必须有主键，或非空列上的唯一索引。
- 需要约"表 + 索引"大小以上的空闲磁盘。
- 开始和结束仍要短暂的排他锁，长事务会让它等待。
- 客户端与扩展版本要一致；升级大版本前确认是否支持。

只有索引膨胀时，用内置的 `REINDEX INDEX CONCURRENTLY idx;`（PG12+）即可。

### PG19：内置 REPACK

```sql
REPACK orders;                    -- 类似 VACUUM FULL，全程排他锁
REPACK (CONCURRENTLY) orders;     -- 大部分时间不挡读写，最后交换时短暂排他锁
```

`CONCURRENTLY` 的主要限制：需要主键或基于索引的 replica identity；不支持分区表、unlogged 表、系统表；不能放在事务块里；它不是 MVCC 安全的（重写前就持有快照的事务，之后可能看到空表）。使用前请读官方文档。

## 本章小结

1. 普通 `VACUUM` 让空间可复用；`VACUUM FULL` 才缩小文件但锁表。
2. 大表调低 `scale_factor`；清理慢就放宽限速。
3. 监控 `age(datfrozenxid)`。
4. 膨胀先查长事务、复制槽、两阶段事务、备库反馈。

## 练习

1. 500 万行的表，默认参数下多少死元组触发 autovacuum？（答：50 + 0.2×500万 = 1000050）
2. 为什么 `VACUUM` 后表大小没变？（答：空间留给本表复用，没有归还操作系统）

## 参考

- https://www.postgresql.org/docs/current/routine-vacuuming.html
- https://www.postgresql.org/docs/19/sql-repack.html
