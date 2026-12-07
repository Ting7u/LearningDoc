# 第 22 章 WAL 与检查点

> **版本与验证说明**:SQL 示例在 PostgreSQL 16.15 上执行过。操作系统命令、归档与恢复配置、PG17+ 视图标注为**未实测**。`pg_walinspect` 等需要超级用户或相应权限。

## 22.1 WAL 机制

**WAL(Write-Ahead Logging)原则**:数据页落盘之前,描述该修改的日志记录必须先落盘。

```text
UPDATE:
  1. 在 shared_buffers 中改页(变脏)
  2. 生成 WAL 记录写入 WAL buffers
COMMIT:
  3. 把 WAL 刷到磁盘(fsync)  ← 此刻事务才算持久
之后:
  4. 脏页由 checkpointer / bgwriter 等异步写回数据文件
```

好处:提交只需顺序写日志,不用随机写数据页;WAL 还支撑崩溃恢复、流复制、时间点恢复(PITR)和逻辑解码。

## 22.2 LSN

LSN(Log Sequence Number)是 WAL 流中的字节位置,显示为 `高32位/低32位`(十六进制)。

```sql
SELECT pg_current_wal_lsn()        AS written,
       pg_current_wal_insert_lsn() AS inserted,
       pg_current_wal_flush_lsn()  AS flushed,
       pg_walfile_name(pg_current_wal_lsn()) AS wal_file;
```

**测量一段操作产生多少 WAL**(`\gset` 是 psql 命令):

```sql
CREATE TABLE w_demo (id int PRIMARY KEY, v text);

SELECT pg_current_wal_lsn() AS start_lsn \gset
INSERT INTO w_demo SELECT g, repeat('x', 100) FROM generate_series(1, 10000) g;
SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), :'start_lsn')) AS wal_generated;
```

单条语句:

```sql
EXPLAIN (ANALYZE, WAL, COSTS OFF) UPDATE w_demo SET v = 'y' WHERE id <= 1000;
-- WAL: records=... fpi=... bytes=...
```

### WAL 段文件

- 默认每个 16MB(`initdb --wal-segsize` 可改)。
- 文件名 24 位十六进制:前 8 位是**时间线**,后 16 位是段位置。

```sql
SELECT name, size, modification FROM pg_ls_waldir() ORDER BY name LIMIT 5;
```

### 查看 WAL 内容(pg_walinspect,PG15+)

```sql
CREATE EXTENSION IF NOT EXISTS pg_walinspect;

SELECT pg_current_wal_lsn() AS s \gset
INSERT INTO w_demo VALUES (20001, 'inspect me');
SELECT pg_current_wal_lsn() AS e \gset

SELECT start_lsn, resource_manager, record_type, record_length, fpi_length
FROM pg_get_wal_records_info(:'s', :'e');
```

通常能看到 `Heap INSERT`、`Btree INSERT_LEAF`、`Transaction COMMIT`。命令行工具是 `pg_waldump`。

## 22.3 full_page_writes

问题:数据页 8KB,而磁盘/文件系统的原子写单位常常更小。写到一半掉电会产生**部分写**(torn page),增量日志无法在损坏的页上重放。

解决:**每次检查点之后,某页第一次被修改时,把整页镜像(FPI)写进 WAL**。恢复时先用镜像覆盖,再重放后续记录。

观察效果:

```sql
CHECKPOINT;
EXPLAIN (ANALYZE, WAL, COSTS OFF) UPDATE w_demo SET v = 'a' WHERE id = 5000;  -- fpi 通常 > 0
EXPLAIN (ANALYZE, WAL, COSTS OFF) UPDATE w_demo SET v = 'b' WHERE id = 5000;  -- fpi 通常为 0 或更少
```

要点:

- 检查点越频繁,FPI 越多,WAL 越大。
- `wal_compression` 可压缩 FPI(PG15+ 可选 `pglz`、`lz4`、`zstd`,取决于编译选项),用 CPU 换 I/O。
- **不要关闭** `full_page_writes`,除非你能确认存储栈保证页级原子写。

```sql
SELECT wal_records, wal_fpi, pg_size_pretty(wal_bytes) AS wal_bytes, wal_buffers_full
FROM pg_stat_wal;
```

`wal_buffers_full` 持续快速增长,说明 `wal_buffers` 可能偏小。

## 22.4 Checkpoint 与 bgwriter

### 22.4.1 检查点做什么

1. 记录 **redo 点**(恢复将从这里开始);
2. 把此刻所有脏页写盘并 `fsync`;
3. 写检查点记录,更新 `global/pg_control`;
4. 回收或删除不再需要的旧 WAL。

### 22.4.2 触发条件

- 时间:`checkpoint_timeout`(默认 5 分钟);
- WAL 量:接近 `max_wal_size`(默认 1GB);
- 手动 `CHECKPOINT`、关闭实例、基础备份开始等。

`checkpoint_completion_target`(默认 0.9)把写盘摊到检查点间隔的大部分时间里,避免 I/O 尖峰。

| 检查点间隔 | 崩溃恢复 | FPI/写放大 |
|---|---|---|
| 短 | 快 | 多 |
| 长 | 慢 | 少 |

目标通常是:**绝大多数检查点由时间触发**,而不是因为 WAL 写满。

### 22.4.3 监控

PostgreSQL 16 及以前:

```sql
SELECT checkpoints_timed, checkpoints_req,
       buffers_checkpoint, buffers_clean, buffers_backend
FROM pg_stat_bgwriter;
```

PostgreSQL 17 起,检查点统计移到了 `pg_stat_checkpointer`(未实测):

<!-- notest -->
```sql
SELECT num_timed, num_requested, write_time, sync_time, buffers_written
FROM pg_stat_checkpointer;
```

`checkpoints_req`(17+ 为 `num_requested`)占比高 → 考虑增大 `max_wal_size`。注意手动 `CHECKPOINT` 也计入此项。日志中打开 `log_checkpoints`(PG15 起默认开)可看每次耗时。

### 22.4.4 bgwriter

| | checkpointer | bgwriter |
|---|---|---|
| 目的 | 建立恢复起点 | 让 backend 容易找到干净缓冲 |
| 写哪些页 | 检查点开始时的全部脏页 | 即将被淘汰的少量脏页 |
| 节奏 | 周期性大批量 | 持续小批量 |

参数:`bgwriter_delay`(200ms)、`bgwriter_lru_maxpages`(100)、`bgwriter_lru_multiplier`(2.0)。

PG16+ 可用 `pg_stat_io` 看是谁在写:

```sql
SELECT backend_type, object, context, writes, fsyncs
FROM pg_stat_io
WHERE writes > 0
ORDER BY writes DESC;
```

## 22.5 synchronous_commit、fsync 与持久性

### 22.5.1 synchronous_commit

决定 `COMMIT` 返回前要等到什么程度。

| 值 | 等待内容(配置了同步备库时) |
|---|---|
| `off` | 不等本地 WAL 刷盘 |
| `local` | 本地刷盘 |
| `remote_write` | 本地刷盘 + 备库已写到其操作系统 |
| `on`(默认) | 本地刷盘 + 备库已刷盘 |
| `remote_apply` | 本地刷盘 + 备库已回放(读备库可见) |

没有配置 `synchronous_standby_names` 时,除 `off` 外效果都是本地刷盘。

`off` 的风险:崩溃时可能**丢失最近提交的事务**(窗口约为 `wal_writer_delay` 的 3 倍),但**不会损坏数据库**。可按事务设置:

```sql
BEGIN;
SET LOCAL synchronous_commit = off;     -- 适合可丢的日志、点击流
INSERT INTO w_demo VALUES (30001, 'low value log');
COMMIT;
```

对比耗时(各插 2000 次单行事务):

```sql
CREATE TABLE w_bench (id int);

CREATE OR REPLACE PROCEDURE bench_commit(n int)
LANGUAGE plpgsql AS $$
BEGIN
    FOR i IN 1..n LOOP
        INSERT INTO w_bench VALUES (i);
        COMMIT;
    END LOOP;
END;
$$;

\timing on
SET synchronous_commit = on;
CALL bench_commit(2000);
SET synchronous_commit = off;
CALL bench_commit(2000);
RESET synchronous_commit;
\timing off
```

> 编写本章时在测试环境的一次运行中,`on` 约 314ms,`off` 约 16ms。差距高度依赖存储的刷盘速度,这个数字不能推广;要得到可靠结论请用 `pgbench` 在目标硬件上测。

高并发下的**组提交**:一次 `fsync` 可以让多个事务一起完成(`commit_delay`、`commit_siblings` 可微调)。

### 22.5.2 fsync

`fsync = off` 时不保证数据真正到盘,操作系统崩溃或掉电可能导致**整个实例损坏且无法恢复**。只可用于可以随时重建的临时环境。

| 设置 | 掉电后果 |
|---|---|
| `synchronous_commit = off` | 丢最近一小段事务,数据一致 |
| `fsync = off` | 可能损坏 |

存储也要诚实:有易失写缓存且无掉电保护的磁盘会让 `fsync` 形同虚设。可用 `pg_test_fsync` 比较刷盘性能(未实测)。

### 22.5.3 unlogged 表

```sql
CREATE UNLOGGED TABLE w_cache (k text PRIMARY KEY, v text);
```

不写 WAL,更快;但崩溃后会被**清空**,也不会复制到备库。

## 22.6 崩溃恢复流程

1. postmaster 启动,读 `pg_control`,发现上次不是正常关闭;
2. startup 进程找到最后一个检查点的 **redo 点**;
3. 从 redo 点向后**重放** WAL(页的 LSN 已经够新则无需再应用;FPI 直接覆盖);
4. 到达 WAL 末尾,恢复完成,开始接受连接;
5. 未提交的事务无需单独 undo:其元组版本因事务未提交而不可见,之后由 `VACUUM` 清理。

```sql
SELECT checkpoint_lsn, redo_lsn, redo_wal_file, checkpoint_time
FROM pg_control_checkpoint();
```

命令行(未实测):`pg_controldata $PGDATA`。

关闭模式:

| 命令 | 行为 | 下次启动 |
|---|---|---|
| `pg_ctl stop -m smart` | 等客户端自己断开 | 正常 |
| `-m fast`(默认) | 中断会话、回滚、做检查点 | 正常 |
| `-m immediate` | 直接退出,不做检查点 | 需要恢复 |

**动手实验**(只在练习环境,未实测):插入数据后执行 `pg_ctl stop -m immediate`,再启动,日志中可看到 redo 开始和结束的记录,已提交的数据仍在。

## 22.7 WAL 归档、保留与 max_wal_size

### 22.7.1 max_wal_size 是软上限

`max_wal_size` / `min_wal_size` 控制检查点触发和段文件回收。以下情况 `pg_wal` 可以**远超** `max_wal_size`:

| 原因 | 检查方法 |
|---|---|
| 归档失败或太慢 | `pg_stat_archiver` |
| 不活跃的复制槽 | `pg_replication_slots` |
| `wal_keep_size` 设得大 | `SHOW wal_keep_size` |
| 写入量突增、检查点跟不上 | 日志、统计视图 |

```sql
SELECT archived_count, last_archived_wal, failed_count, last_failed_wal
FROM pg_stat_archiver;

SELECT slot_name, active, wal_status,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained
FROM pg_replication_slots;

SELECT count(*) AS segments, pg_size_pretty(sum(size)) AS total FROM pg_ls_waldir();
```

复制槽保护措施:`max_slot_wal_keep_size`(PG13+,默认 -1 不限)。超限后槽会失效,备库可能需要重建。废弃的槽及时删除:`SELECT pg_drop_replication_slot('名字');`

### 22.7.2 WAL 归档(未实测)

```ini
# postgresql.conf
wal_level = replica
archive_mode = on                 # 修改需重启
archive_command = 'test ! -f /backup/wal/%f && cp %p /backup/wal/%f'
archive_timeout = 300             # 低写入量时也定期切段
```

- `%p` 源文件路径,`%f` 文件名。
- 命令**只有真正成功时才返回 0**;失败会一直重试,WAL 持续堆积。
- 上面的 `cp` 只是教学示例,它不保证目标文件已持久化。生产环境建议用成熟工具(如 pgBackRest、Barman、WAL-G)。
- PG15+ 还可用 `archive_library`。

手动切段验证归档:

```sql
SELECT pg_switch_wal();
```

### 22.7.3 时间点恢复 PITR(PG12+,未实测)

基础备份 + 连续的归档 WAL = 可以恢复到任意时间点。

```bash
pg_basebackup -D /backup/base -X stream -P
```

恢复步骤:

1. 停实例,保留损坏的数据目录以备查;
2. 把基础备份复制为新的数据目录,权限正确;
3. 配置恢复参数:

```ini
restore_command = 'cp /backup/wal/%f %p'
recovery_target_time = '2026-12-05 10:00:00+08'
recovery_target_action = 'pause'     # 先暂停,核对数据
```

4. 在数据目录创建空文件 `recovery.signal`,启动;
5. 核对无误后执行 `SELECT pg_wal_replay_resume();`。

目标时间必须晚于基础备份完成时间。**没做过恢复演练的备份不能算备份。**

## 22.8 参数参考(起点,需按负载验证)

| 参数 | 默认 | 常见思路 |
|---|---|---|
| `max_wal_size` | 1GB | 写入大时增大,使检查点多由时间触发 |
| `checkpoint_timeout` | 5min | 可增至 15~30min,接受更长恢复时间 |
| `checkpoint_completion_target` | 0.9 | 一般保持 |
| `wal_compression` | off | I/O 紧张、CPU 富余时开启 |
| `synchronous_commit` | on | 按业务分事务设置 |
| `fsync`、`full_page_writes` | on | 保持开启 |

```ini
max_wal_size = 8GB
checkpoint_timeout = 15min
```

## 22.9 新版本变化(未实测)

- PG18:`pg_stat_wal` 删除了 `wal_write`、`wal_sync` 及对应耗时列,改看 `pg_stat_io`;旧监控脚本需要调整。
- PG19:`wal_compression = on` 改为使用可用的最佳压缩算法;`wal_level = replica` 时可按需自动启用逻辑复制,无需重启;`pg_stat_wal` 增加整页镜像写入字节数。

## 练习

1. 比较 `CHECKPOINT` 前后更新同样 1000 行产生的 WAL 量。
2. 分别对普通表和 unlogged 表批量插入,比较 LSN 增量和耗时。
3. 配置归档,完成一次“误删表后恢复到删除前”的演练。
