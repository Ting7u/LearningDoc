# 第 17 章 PL/pgSQL 与服务端编程

> **版本与验证说明**:示例按 PostgreSQL 16 编写并在 16.15 上执行过。标注“**未实测**”的内容(依赖其他版本或未安装的扩展)请自行验证。目前最新大版本是 PostgreSQL 19(2026-11-19 发布)。
> 建议新建一个练习库,按顺序执行本章代码。

## 17.0 为什么要在服务端编程

| 优点 | 代价 |
|---|---|
| 减少客户端与数据库的网络往返 | 版本管理、测试、调试比应用代码麻烦 |
| 规则靠近数据,所有客户端都遵守 | 占用数据库 CPU,数据库较难横向扩展 |
| 可以借助权限做封装 | 触发器等隐式逻辑容易让人意外 |

经验原则:能用约束(`CHECK`、外键、唯一、排他)解决的不写触发器;能用一条 SQL 解决的不写循环。

### 准备数据

```sql
CREATE TABLE account (
    id      int PRIMARY KEY,
    owner   text NOT NULL,
    balance numeric(12,2) NOT NULL CHECK (balance >= 0)
);
INSERT INTO account VALUES (1,'alice',1000), (2,'bob',500), (3,'carol',0);
```

## 17.1 函数 FUNCTION 与存储过程 PROCEDURE

### 函数

```sql
CREATE OR REPLACE FUNCTION add_tax(price numeric, rate numeric DEFAULT 0.13)
RETURNS numeric
LANGUAGE sql
IMMUTABLE
AS $$
    SELECT round(price * (1 + rate), 2);
$$;

SELECT add_tax(100);                 -- 113.00
SELECT add_tax(100, 0.06);           -- 106.00
SELECT add_tax(rate => 0.09, price => 100);  -- 命名参数:109.00
```

要点:

- `$$ ... $$` 是“美元引用”,函数体里的单引号不用转义;嵌套时可用 `$func$ ... $func$`。
- 简单逻辑优先用 `LANGUAGE sql`,满足条件时优化器可以把它**内联**到外层查询。
- 函数按“名称 + 输入参数类型”区分,支持重载。
- `CREATE OR REPLACE` 不能修改返回类型,需要先 `DROP FUNCTION`。

### 存储过程(PostgreSQL 11+)

| 对比项 | FUNCTION | PROCEDURE |
|---|---|---|
| 调用方式 | `SELECT f()`,可嵌在表达式里 | `CALL p()` |
| 返回值 | 有(可以是 `void`) | 无返回值,但可有 `OUT`/`INOUT` 参数 |
| 事务控制 | 不能 `COMMIT`/`ROLLBACK` | 可以(有限制) |

```sql
CREATE OR REPLACE PROCEDURE transfer(p_from int, p_to int, p_amt numeric)
LANGUAGE plpgsql
AS $$
BEGIN
    IF p_amt <= 0 THEN
        RAISE EXCEPTION '金额必须为正: %', p_amt;
    END IF;

    UPDATE account SET balance = balance - p_amt WHERE id = p_from;
    IF NOT FOUND THEN RAISE EXCEPTION '账户 % 不存在', p_from; END IF;

    UPDATE account SET balance = balance + p_amt WHERE id = p_to;
    IF NOT FOUND THEN RAISE EXCEPTION '账户 % 不存在', p_to; END IF;

    COMMIT;
END;
$$;

CALL transfer(1, 2, 100);
SELECT * FROM account ORDER BY id;   -- alice 900, bob 600
```

> 生产中的转账还要考虑死锁:并发的反向转账应按固定顺序(如 id 从小到大)先 `SELECT ... FOR UPDATE` 加锁。

### 事务控制的典型用途:分批处理

```sql
CREATE TABLE job_queue (id int PRIMARY KEY, done boolean NOT NULL DEFAULT false);
INSERT INTO job_queue SELECT g FROM generate_series(1, 10000) g;

CREATE OR REPLACE PROCEDURE process_in_batches(p_batch int)
LANGUAGE plpgsql
AS $$
DECLARE
    n bigint;
BEGIN
    LOOP
        UPDATE job_queue SET done = true
        WHERE id IN (SELECT id FROM job_queue WHERE NOT done
                     ORDER BY id LIMIT p_batch
                     FOR UPDATE SKIP LOCKED);
        GET DIAGNOSTICS n = ROW_COUNT;
        EXIT WHEN n = 0;
        COMMIT;                       -- 每批提交,缩短事务、尽早释放行锁
        RAISE NOTICE '已处理一批: % 行', n;
    END LOOP;
END;
$$;

CALL process_in_batches(4000);
```

事务控制的限制:

1. `CALL` 不能处于显式事务块中(`BEGIN; CALL ...;` 时过程里的 `COMMIT` 会报错)。
2. 带 `EXCEPTION` 子句的代码块内部不能 `COMMIT`/`ROLLBACK`。
3. 声明了 `SECURITY DEFINER` 或带 `SET` 子句的过程不能做事务控制。

## 17.2 PL/pgSQL 语言基础

### 基本结构与变量

```sql
DO $$                                   -- DO:执行匿名代码块
DECLARE
    v_count   int := 0;
    v_rate    constant numeric := 0.05;
    v_owner   account.owner%TYPE;       -- 跟随列类型
    v_row     account%ROWTYPE;          -- 整行类型
    v_rec     record;                   -- 结构在赋值时确定
BEGIN
    SELECT owner INTO v_owner FROM account WHERE id = 1;
    SELECT * INTO v_row FROM account WHERE id = 2;
    SELECT count(*), sum(balance) AS total INTO v_rec FROM account;
    v_count := v_rec.count;
    RAISE NOTICE 'owner=%, row.owner=%, count=%, total=%, rate=%',
        v_owner, v_row.owner, v_count, v_rec.total, v_rate;
END;
$$;
```

### SELECT INTO 与 STRICT

默认情况下:查不到行,变量变为 `NULL`;查到多行,只取第一行。**这两点常常掩盖 bug**。加 `STRICT` 后必须恰好一行:

```sql
DO $$
DECLARE v account%ROWTYPE;
BEGIN
    SELECT * INTO STRICT v FROM account WHERE id = 999;
EXCEPTION
    WHEN no_data_found THEN RAISE NOTICE '没有数据';
    WHEN too_many_rows THEN RAISE NOTICE '多于一行';
END;
$$;
```

- `FOUND`:上一条 `SELECT INTO`/`INSERT`/`UPDATE`/`DELETE` 等是否影响了行。
- `GET DIAGNOSTICS n = ROW_COUNT`:影响行数。
- `PERFORM 查询`:执行查询但丢弃结果(PL/pgSQL 里不能直接写没有去向的 `SELECT`)。
- 变量名与列名冲突会报歧义错误,常见约定是参数用 `p_`、变量用 `v_` 前缀。

### 控制结构

```sql
CREATE OR REPLACE FUNCTION demo_control(n int) RETURNS text
LANGUAGE plpgsql AS $$
DECLARE
    s      text := '';
    i      int  := 0;
    x      int;
    levels text;
BEGIN
    -- 条件
    IF n IS NULL THEN
        RETURN 'null';
    ELSIF n < 0 THEN
        RETURN 'negative';
    END IF;

    -- CASE 语句(没有匹配分支且无 ELSE 会报错)
    CASE
        WHEN n < 3 THEN levels := 'small';
        ELSE levels := 'big';
    END CASE;

    -- 整数 FOR(循环变量自动声明)
    FOR k IN 1..n LOOP
        CONTINUE WHEN k % 2 = 0;
        s := s || k::text || ',';
    END LOOP;

    -- WHILE
    WHILE i < n LOOP
        i := i + 1;
    END LOOP;

    -- 遍历数组
    FOREACH x IN ARRAY ARRAY[10,20] LOOP
        s := s || x::text || ';';
    END LOOP;

    RETURN format('%s | %s | i=%s', levels, s, i);
END;
$$;

SELECT demo_control(5);   -- big | 1,3,5,10;20; | i=5
```

遍历查询结果:

```sql
DO $$
DECLARE r record;
BEGIN
    FOR r IN SELECT id, owner FROM account ORDER BY id LOOP
        RAISE NOTICE '% -> %', r.id, r.owner;
    END LOOP;
END;
$$;
```

### 游标

`FOR r IN 查询` 内部已经使用游标分批取数。需要手动控制(或把游标交给调用者)时才显式声明:

```sql
DO $$
DECLARE
    c CURSOR (min_bal numeric) FOR
        SELECT * FROM account WHERE balance >= min_bal ORDER BY id;
    r account%ROWTYPE;
BEGIN
    OPEN c(100);
    LOOP
        FETCH c INTO r;
        EXIT WHEN NOT FOUND;
        RAISE NOTICE '%: %', r.owner, r.balance;
    END LOOP;
    CLOSE c;
END;
$$;
```

返回 `refcursor` 让客户端分批读取(必须在同一事务内):

```sql
CREATE OR REPLACE FUNCTION open_accounts(c refcursor) RETURNS refcursor
LANGUAGE plpgsql AS $$
BEGIN
    OPEN c FOR SELECT * FROM account ORDER BY id;
    RETURN c;
END;
$$;

BEGIN;
SELECT open_accounts('mycur');
FETCH 2 FROM mycur;
COMMIT;
```

还可以用 `UPDATE ... WHERE CURRENT OF c` 更新游标当前行(游标查询通常需带 `FOR UPDATE`)。

### 异常处理

```sql
CREATE OR REPLACE FUNCTION safe_insert(p_id int, p_owner text) RETURNS text
LANGUAGE plpgsql AS $$
DECLARE
    v_state text; v_msg text; v_detail text;
BEGIN
    INSERT INTO account VALUES (p_id, p_owner, 0);
    RETURN 'ok';
EXCEPTION
    WHEN unique_violation THEN
        RETURN '主键重复';
    WHEN OTHERS THEN
        GET STACKED DIAGNOSTICS
            v_state  = RETURNED_SQLSTATE,
            v_msg    = MESSAGE_TEXT,
            v_detail = PG_EXCEPTION_DETAIL;
        RAISE LOG 'safe_insert 失败: % % %', v_state, v_msg, v_detail;
        RAISE;                          -- 原样重新抛出
END;
$$;

SELECT safe_insert(1, 'dup');   -- 主键重复
```

主动抛出异常:

```sql
DO $$
BEGIN
    RAISE EXCEPTION '库存不足: sku=%', 'A001'
        USING ERRCODE = 'P0001', HINT = '请先补货';
EXCEPTION WHEN raise_exception THEN
    RAISE NOTICE '捕获: % (%)', SQLERRM, SQLSTATE;
END;
$$;
```

**重要机制**:带 `EXCEPTION` 的块在进入时建立一个**子事务**。出错时,块内对数据库的修改全部回滚,但 PL/pgSQL 局部变量保留出错时的值。子事务有开销,不要在百万次的循环里无谓地使用;能用 `INSERT ... ON CONFLICT` 就不要靠捕获 `unique_violation`。另外,`WHEN OTHERS` 不捕获 `query_canceled` 和 `assert_failure`。

### 动态 SQL:EXECUTE

表名、列名无法用参数占位,需要拼接 SQL。规则:

- **标识符**用 `format('%I', ...)`;
- **值**优先用 `USING` 传参(`$1`、`$2`);必须拼进文本时用 `%L`;
- `%s` 原样插入,**绝不能**用于外部输入。

```sql
CREATE OR REPLACE FUNCTION count_where(p_table regclass, p_col text, p_val text)
RETURNS bigint
LANGUAGE plpgsql AS $$
DECLARE n bigint;
BEGIN
    EXECUTE format('SELECT count(*) FROM %s WHERE %I = $1', p_table, p_col)
       INTO n
      USING p_val;
    RETURN n;
END;
$$;

SELECT count_where('account', 'owner', 'alice');                -- 1
SELECT count_where('account', 'owner', 'x'' OR ''1''=''1');     -- 0,注入无效
```

这里用 `%s` 是安全的,因为参数类型是 `regclass`:传入的必须是真实存在的表,输出时会按需自动加引号和模式名。注意 `EXECUTE` **不会**设置 `FOUND`,判断行数请用 `GET DIAGNOSTICS`。

## 17.3 函数属性

### 易变性:IMMUTABLE / STABLE / VOLATILE

| 属性 | 含义 | 例子 | 能否修改数据 |
|---|---|---|---|
| `IMMUTABLE` | 相同参数永远返回相同结果,不依赖数据库内容和会话设置 | 纯数学计算 | 否 |
| `STABLE` | 同一条语句内相同参数结果一致 | 查表、`now()` | 否 |
| `VOLATILE`(默认) | 每次调用都可能不同 | `random()`、`nextval()` | 是 |

影响:

- **表达式索引**只能使用 `IMMUTABLE` 函数。
- 索引条件里的比较值可以是 `STABLE` 函数,但不能是 `VOLATILE`(否则要逐行求值)。
- 声明是你对优化器的**承诺**。把查表函数标成 `IMMUTABLE` 可能得到过期结果。

```sql
CREATE OR REPLACE FUNCTION norm_name(t text) RETURNS text
LANGUAGE sql IMMUTABLE PARALLEL SAFE
AS $$ SELECT lower(btrim(t)) $$;

CREATE INDEX account_norm_owner_idx ON account (norm_name(owner));
```

> 如果之后修改了 `norm_name` 的逻辑,已有索引不会自动更新,需要 `REINDEX`。

相关属性:`STRICT`(任一参数为 NULL 直接返回 NULL,不执行函数体)、`COST`、`ROWS`(给优化器的估计值)、`LEAKPROOF`。

### PARALLEL

| 值 | 含义 |
|---|---|
| `UNSAFE`(默认) | 含该函数的查询不能并行 |
| `RESTRICTED` | 只能在并行组的 leader 进程执行(如访问临时表) |
| `SAFE` | 可在 worker 中执行 |

写数据、改事务状态等操作的函数应保持 `UNSAFE`。

### SECURITY DEFINER

默认是 `SECURITY INVOKER`(以调用者权限执行)。`SECURITY DEFINER` 以**函数所有者**权限执行,类似 Unix 的 setuid,用于“只开放特定操作,不开放整张表”。

```sql
CREATE SCHEMA api;
CREATE ROLE app_user NOLOGIN;      -- 角色是集群级对象,已存在时本句会报错

CREATE OR REPLACE FUNCTION api.get_balance(p_id int) RETURNS numeric
LANGUAGE sql STABLE
SECURITY DEFINER
SET search_path = public, pg_temp          -- 必须固定,pg_temp 放最后
AS $$ SELECT balance FROM public.account WHERE id = p_id $$;

REVOKE ALL ON FUNCTION api.get_balance(int) FROM PUBLIC;  -- 默认 PUBLIC 可执行
GRANT USAGE ON SCHEMA api TO app_user;
GRANT EXECUTE ON FUNCTION api.get_balance(int) TO app_user;

SET ROLE app_user;
SELECT api.get_balance(1);     -- 可以
-- SELECT * FROM account;      -- 会报 permission denied
RESET ROLE;
```

安全清单:固定 `search_path`;确保其中的模式不可被不可信用户创建对象;回收 `PUBLIC` 的执行权限(最好和建函数放在同一事务);所有者不要用超级用户;函数内部要自己做业务鉴权(上例任何 `app_user` 都能查任意账户)。

## 17.4 返回集合与 RETURNS TABLE

### RETURNS TABLE + RETURN QUERY

```sql
CREATE OR REPLACE FUNCTION rich_accounts(p_min numeric)
RETURNS TABLE (acc_id int, acc_owner text, acc_balance numeric)
LANGUAGE plpgsql STABLE AS $$
BEGIN
    RETURN QUERY
        SELECT a.id, a.owner, a.balance::numeric
        FROM account a
        WHERE a.balance >= p_min
        ORDER BY a.balance DESC;
END;
$$;

SELECT * FROM rich_accounts(500);
```

`RETURNS TABLE` 的列名在函数体内也是变量,所以起名要避免与表列冲突,并给表列加别名限定。查询列类型必须与声明一致(因此上面把 `numeric(12,2)` 转成 `numeric`)。

### SETOF + RETURN NEXT

```sql
CREATE OR REPLACE FUNCTION fib(n int) RETURNS SETOF bigint
LANGUAGE plpgsql IMMUTABLE AS $$
DECLARE a bigint := 0; b bigint := 1;
BEGIN
    FOR i IN 1..n LOOP
        RETURN NEXT a;
        SELECT b, a + b INTO a, b;
    END LOOP;
END;
$$;

SELECT * FROM fib(10);
```

PL/pgSQL 会先把整个结果集攒完(超过 `work_mem` 落盘)再返回,不是逐行流式输出。

### OUT 参数与 LATERAL

```sql
CREATE OR REPLACE FUNCTION acc_stats(OUT cnt bigint, OUT total numeric)
LANGUAGE sql STABLE AS $$ SELECT count(*), sum(balance) FROM account $$;

SELECT * FROM acc_stats();

-- 对左表每一行调用返回集合的函数
SELECT g.n, f.v
FROM (VALUES (2), (3)) AS g(n)
CROSS JOIN LATERAL fib(g.n) AS f(v);
```

## 17.5 触发器

触发器 = 一个返回 `trigger` 类型的函数 + 一条 `CREATE TRIGGER`。

### 分类

| 时机 \ 级别 | 行级 `FOR EACH ROW` | 语句级 `FOR EACH STATEMENT` |
|---|---|---|
| `BEFORE` | 表、外部表 | 表、视图、外部表 |
| `AFTER` | 表、外部表 | 表、视图、外部表 |
| `INSTEAD OF` | **只用于视图** | 不支持 |

`TRUNCATE` 触发器只能是语句级。语句级触发器即使影响 0 行也会执行。

常用内置变量:`NEW`、`OLD`、`TG_OP`、`TG_TABLE_NAME`、`TG_WHEN`、`TG_LEVEL`、`TG_ARGV`。

行级返回值:

- `BEFORE`:返回 `NEW`(可修改后返回);返回 `NULL` 表示**跳过该行**。`DELETE` 时返回 `OLD`。
- `AFTER`:返回值被忽略。
- `INSTEAD OF`:返回非 NULL 表示该行已处理。

### BEFORE 行级:自动维护字段

```sql
CREATE TABLE product (
    id         int PRIMARY KEY,
    name       text NOT NULL,
    price      numeric NOT NULL,
    updated_at timestamptz NOT NULL DEFAULT now()
);

CREATE OR REPLACE FUNCTION touch_updated_at() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    NEW.updated_at := now();
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_product_touch
BEFORE UPDATE ON product
FOR EACH ROW
WHEN (OLD.* IS DISTINCT FROM NEW.*)       -- 真正有变化才触发
EXECUTE FUNCTION touch_updated_at();
```

### AFTER 行级:审计日志

```sql
CREATE TABLE audit_log (
    id       bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tbl      text, op text,
    old_row  jsonb, new_row jsonb,
    by_user  text DEFAULT current_user,
    at       timestamptz DEFAULT clock_timestamp()
);

CREATE OR REPLACE FUNCTION audit_row() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO audit_log(tbl, op, old_row, new_row)
    VALUES (TG_TABLE_NAME, TG_OP,
            CASE WHEN TG_OP <> 'INSERT' THEN to_jsonb(OLD) END,
            CASE WHEN TG_OP <> 'DELETE' THEN to_jsonb(NEW) END);
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_product_audit
AFTER INSERT OR UPDATE OR DELETE ON product
FOR EACH ROW EXECUTE FUNCTION audit_row();

INSERT INTO product(id,name,price) VALUES (1,'键盘',199);
UPDATE product SET price = 179 WHERE id = 1;
SELECT op, old_row->>'price' AS old, new_row->>'price' AS new FROM audit_log ORDER BY id;
```

### 语句级 + 转换表(Transition Table)

一次更新 10 万行时,行级触发器执行 10 万次;语句级配合 `REFERENCING` 只执行一次,用集合操作处理。

```sql
CREATE TABLE price_change (product_id int, old_price numeric, new_price numeric);

CREATE OR REPLACE FUNCTION log_price_change() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO price_change
    SELECT n.id, o.price, n.price
    FROM old_rows o JOIN new_rows n USING (id)
    WHERE o.price <> n.price;
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_product_price
AFTER UPDATE ON product
REFERENCING OLD TABLE AS old_rows NEW TABLE AS new_rows
FOR EACH STATEMENT EXECUTE FUNCTION log_price_change();

UPDATE product SET price = price * 1.1;
SELECT * FROM price_change;
```

限制:转换表只用于 `AFTER` 触发器;使用转换表的触发器只能指定一种事件,且不能指定 `UPDATE OF 列` 列表。上例靠主键 `id` 配对新旧行,前提是语句没有修改主键。

### INSTEAD OF:让复杂视图可写

```sql
CREATE TABLE person (id int PRIMARY KEY, name text);
CREATE TABLE person_contact (person_id int PRIMARY KEY REFERENCES person, email text);

CREATE VIEW v_person AS
SELECT p.id, p.name, c.email
FROM person p LEFT JOIN person_contact c ON c.person_id = p.id;

CREATE OR REPLACE FUNCTION v_person_insert() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO person VALUES (NEW.id, NEW.name);
    INSERT INTO person_contact VALUES (NEW.id, NEW.email);
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_v_person_ins
INSTEAD OF INSERT ON v_person
FOR EACH ROW EXECUTE FUNCTION v_person_insert();

INSERT INTO v_person VALUES (1, '张三', 'z3@example.com');
SELECT * FROM v_person;
```

### 约束触发器(可延迟到提交时检查)

```sql
CREATE OR REPLACE FUNCTION check_total() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    IF (SELECT sum(balance) FROM account) > 1000000 THEN
        RAISE EXCEPTION '总余额超限';
    END IF;
    RETURN NULL;
END;
$$;

CREATE CONSTRAINT TRIGGER trg_total
AFTER INSERT OR UPDATE ON account
DEFERRABLE INITIALLY DEFERRED
FOR EACH ROW EXECUTE FUNCTION check_total();
```

> 在默认的 `READ COMMITTED` 隔离级别下,这类“跨行汇总检查”看不到其他未提交事务的修改,并发时可能被绕过。需要 `SERIALIZABLE` 或显式加锁。

### 容易踩的坑

1. 同一时机、同一级别的多个触发器按**名称字母序**执行。
2. 触发器里修改本表可能递归触发,可用 `pg_trigger_depth()` 判断。
3. `INSERT ... ON CONFLICT DO UPDATE` 时,即使最终走更新分支,`BEFORE INSERT` 行级触发器也已经执行过。
4. 分区表上 `UPDATE` 导致行跨分区移动时,行级触发器上表现为删除 + 插入。
5. PostgreSQL 18 起,`AFTER` 触发器以**事件入队时**的角色执行(此前是实际执行时的角色),升级时留意。(**未实测**)

## 17.6 事件触发器与规则系统

### 事件触发器:响应 DDL

事件:`ddl_command_start`、`ddl_command_end`、`sql_drop`、`table_rewrite`;PostgreSQL 17 起还有 `login`。创建事件触发器需要超级用户。

```sql
CREATE TABLE ddl_log (at timestamptz DEFAULT now(), tag text, obj text);

CREATE OR REPLACE FUNCTION log_ddl() RETURNS event_trigger
LANGUAGE plpgsql AS $$
DECLARE r record;
BEGIN
    FOR r IN SELECT * FROM pg_event_trigger_ddl_commands() LOOP
        INSERT INTO ddl_log(tag, obj) VALUES (r.command_tag, r.object_identity);
    END LOOP;
END;
$$;

CREATE EVENT TRIGGER evt_log_ddl ON ddl_command_end
EXECUTE FUNCTION log_ddl();

CREATE TABLE t_evt (id int);
SELECT tag, obj FROM ddl_log;
```

禁止删表:

```sql
CREATE OR REPLACE FUNCTION forbid_drop_table() RETURNS event_trigger
LANGUAGE plpgsql AS $$
DECLARE r record;
BEGIN
    FOR r IN SELECT * FROM pg_event_trigger_dropped_objects() LOOP
        IF r.object_type = 'table' AND NOT r.is_temporary THEN
            RAISE EXCEPTION '禁止删除表 %', r.object_identity;
        END IF;
    END LOOP;
END;
$$;

CREATE EVENT TRIGGER evt_no_drop ON sql_drop
EXECUTE FUNCTION forbid_drop_table();

DROP TABLE t_evt;                      -- 预期报错
DROP EVENT TRIGGER evt_no_drop;        -- 用完移除
DROP EVENT TRIGGER evt_log_ddl;
```

写错事件触发器(尤其 `login`)可能把自己锁在外面。PostgreSQL 17+ 可用参数 `event_triggers = off` 临时禁用;单用户模式也可用于抢救。

### 规则系统 RULE

规则在**查询重写阶段**改写语法树,而触发器在执行阶段运行。视图本身就是用 `ON SELECT` 规则实现的。

```sql
CREATE TABLE evt_data (id int, v text);
CREATE TABLE evt_data_log (id int, v text);

CREATE RULE r_copy AS ON INSERT TO evt_data
DO ALSO INSERT INTO evt_data_log VALUES (NEW.id, NEW.v);

INSERT INTO evt_data VALUES (1, 'a');
SELECT * FROM evt_data_log;
```

陷阱:`NEW.xxx` 是**表达式替换**,不是已经算好的值,易变函数会被再次求值:

```sql
CREATE TABLE r_t (v double precision);
CREATE TABLE r_log (v double precision);
CREATE RULE r_log_rule AS ON INSERT TO r_t
DO ALSO INSERT INTO r_log VALUES (NEW.v);

INSERT INTO r_t VALUES (random());
SELECT r_t.v AS in_table, r_log.v AS in_log FROM r_t, r_log;   -- 两个值不同
```

**结论**:除视图内部机制外,新代码优先用触发器、可更新视图或分区表,不要用 `RULE`。

## 17.7 其他过程语言(本节代码均未实测)

| 语言 | 扩展名 | 说明 |
|---|---|---|
| PL/pgSQL | `plpgsql` | 默认安装,可信 |
| PL/Python | `plpython3u` | **不可信**(`u` = untrusted),仅超级用户可建函数 |
| PL/Perl | `plperl` / `plperlu` | 可信与不可信两种 |
| PL/Tcl | `pltcl` / `pltclu` | 官方自带 |
| PL/v8 | `plv8` | 第三方 JavaScript;需单独安装。其当前维护状态我没有核实到,选型前请查看项目发布记录 |

“可信语言”限制访问文件系统、网络等;“不可信语言”能做数据库服务进程操作系统用户能做的事,风险很高。云数据库通常只开放部分语言。

<!-- notest -->
```sql
CREATE EXTENSION plpython3u;

CREATE OR REPLACE FUNCTION py_domain(email text) RETURNS text
LANGUAGE plpython3u IMMUTABLE STRICT AS $$
    return email.split('@', 1)[-1].lower()
$$;
```

<!-- notest -->
```sql
CREATE EXTENSION plperl;

CREATE OR REPLACE FUNCTION perl_digits(text) RETURNS text
LANGUAGE plperl IMMUTABLE STRICT AS $$
    my ($s) = @_;
    $s =~ s/\D//g;
    return $s;
$$;
```

<!-- notest -->
```sql
CREATE EXTENSION plv8;

CREATE OR REPLACE FUNCTION js_keys(doc jsonb) RETURNS text[]
LANGUAGE plv8 IMMUTABLE STRICT AS $$
    return Object.keys(doc);
$$;
```

PostgreSQL 19 起,事件触发器也可以用 PL/Python 编写。

## 17.8 自定义聚合、类型、运算符

### 自定义聚合

聚合 = 状态初值 + 状态转移函数 +(可选)最终函数。例:几何平均数。

```sql
CREATE OR REPLACE FUNCTION geo_trans(s double precision[], x double precision)
RETURNS double precision[] LANGUAGE sql IMMUTABLE STRICT PARALLEL SAFE
AS $$ SELECT ARRAY[s[1] + ln(x), s[2] + 1] $$;

CREATE OR REPLACE FUNCTION geo_combine(a double precision[], b double precision[])
RETURNS double precision[] LANGUAGE sql IMMUTABLE STRICT PARALLEL SAFE
AS $$ SELECT ARRAY[a[1] + b[1], a[2] + b[2]] $$;

CREATE OR REPLACE FUNCTION geo_final(s double precision[])
RETURNS double precision LANGUAGE sql IMMUTABLE STRICT PARALLEL SAFE
AS $$ SELECT CASE WHEN s[2] > 0 THEN exp(s[1] / s[2]) END $$;

CREATE AGGREGATE geo_mean(double precision) (
    SFUNC       = geo_trans,
    STYPE       = double precision[],
    INITCOND    = '{0,0}',
    FINALFUNC   = geo_final,
    COMBINEFUNC = geo_combine,      -- 支持部分聚合/并行
    PARALLEL    = SAFE
);

SELECT geo_mean(x) FROM (VALUES (2::float8), (8)) t(x);   -- 约 4
```

自定义聚合同样可以当窗口函数用:`geo_mean(x) OVER (...)`。

### 自定义类型与运算符

三种常用方式:

```sql
-- 枚举
CREATE TYPE order_status AS ENUM ('new', 'paid', 'shipped');
ALTER TYPE order_status ADD VALUE 'cancelled';

-- 域:带约束的基础类型
CREATE DOMAIN positive_int AS int CHECK (VALUE > 0);

-- 复合类型
CREATE TYPE money_amt AS (currency text, amount numeric);
```

为复合类型定义 `+`:

```sql
CREATE OR REPLACE FUNCTION money_add(a money_amt, b money_amt) RETURNS money_amt
LANGUAGE plpgsql IMMUTABLE STRICT AS $$
BEGIN
    IF a.currency <> b.currency THEN
        RAISE EXCEPTION '币种不同: % vs %', a.currency, b.currency;
    END IF;
    RETURN ROW(a.currency, a.amount + b.amount)::money_amt;
END;
$$;

CREATE OPERATOR + (
    LEFTARG = money_amt, RIGHTARG = money_amt,
    FUNCTION = money_add, COMMUTATOR = +
);

SELECT (ROW('CNY',10)::money_amt + ROW('CNY',5)::money_amt).amount;   -- 15
```

要让自定义运算符走索引,还需要定义**运算符类**(`CREATE OPERATOR CLASS`)。全新的基础类型(自定义存储格式)通常要用 C 编写输入输出函数。

## 17.9 LISTEN / NOTIFY

轻量级的发布订阅。

```sql
LISTEN order_events;                              -- 会话 A:订阅
NOTIFY order_events, 'hello';                     -- 会话 B:发送
SELECT pg_notify('order_events', '{"id":1}');     -- 函数形式,可动态拼频道名
```

结合触发器:

```sql
CREATE TABLE orders17 (id int PRIMARY KEY, status text);

CREATE OR REPLACE FUNCTION notify_order() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    PERFORM pg_notify('order_events',
        json_build_object('id', NEW.id, 'status', NEW.status)::text);
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_orders_notify
AFTER INSERT OR UPDATE ON orders17
FOR EACH ROW EXECUTE FUNCTION notify_order();

INSERT INTO orders17 VALUES (1, 'new');
```

特性:

- 通知在**事务提交后**才投递,回滚则不发送。
- 同一事务内同频道、同内容的重复通知会合并。
- payload 默认必须小于 8000 字节,大数据只传主键。
- **不持久化**:监听者离线期间的消息收不到。可靠投递应配合“发件箱表”,`NOTIFY` 只用于唤醒。
- 事务级连接池模式(如 PgBouncer transaction mode)下 `LISTEN` 无法正常使用。
- `psql` 在执行下一条命令后才显示收到的通知;应用端要用驱动提供的异步通知接口。

## 17.10 调试与最佳实践

```sql
SET plpgsql.extra_warnings = 'all';    -- 编译期额外检查(对之后创建的函数生效)
SET track_functions = 'pl';            -- 统计函数调用(需要相应权限)

DO $$
BEGIN
    ASSERT (SELECT count(*) FROM account) > 0, '账户表为空';
END;
$$;
```

- 查看定义:`psql` 中 `\df+ 名称`、`\sf 名称`。
- 查看函数内部 SQL 的执行计划:`auto_explain` 扩展开启 `log_nested_statements`。
- 函数定义纳入版本控制,用迁移脚本发布。

## 练习

1. 写一个过程,把 `job_queue` 中已完成的记录分批移到归档表,每批提交。
2. 把 17.5 的审计触发器改为语句级 + 转换表,比较更新 10 万行的耗时。
3. 写一个 `SECURITY DEFINER` 函数,让用户只能修改与 `session_user` 同名的账户。
