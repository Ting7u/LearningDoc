# 第 5 章 基础查询(DQL)

> 本章目标:熟练使用 `SELECT` 的各个子句,掌握排序、分页、去重(含 PG 特有的 `DISTINCT ON`)、模式匹配(`LIKE`、正则),以及 `IN / EXISTS / ANY / ALL / BETWEEN / IS DISTINCT FROM` 等条件表达式,并理解 SQL 的逻辑执行顺序。

---

## 5.0 准备示例数据

本章所有例子基于下面的员工/部门数据,请先执行:

```sql
CREATE SCHEMA IF NOT EXISTS demo;
SET search_path TO demo, public;

CREATE TABLE dept (
    id   int PRIMARY KEY,
    name text NOT NULL,
    city text
);

CREATE TABLE emp (
    id        int PRIMARY KEY,
    name      text NOT NULL,
    dept_id   int REFERENCES dept(id),
    job       text,
    salary    numeric(10,2),
    bonus     numeric(10,2),          -- 可为 NULL
    hire_date date,
    email     text
);

INSERT INTO dept VALUES
 (1, '研发部', '台北'),
 (2, '销售部', '高雄'),
 (3, '财务部', '台北'),
 (4, '市场部', NULL);                  -- 没有员工的部门

INSERT INTO emp VALUES
 (1,  'Alice',   1, 'engineer', 18000, 2000, '2020-03-15', 'alice@corp.com'),
 (2,  'Bob',     1, 'engineer', 16000, NULL, '2021-07-01', 'bob@corp.com'),
 (3,  'Carol',   1, 'manager',  25000, 5000, '2018-01-10', 'carol@corp.com'),
 (4,  'David',   2, 'sales',    12000, 3000, '2022-05-20', 'david@corp.com'),
 (5,  'Eve',     2, 'sales',    12000, NULL, '2023-02-01', 'eve@corp.com'),
 (6,  'Frank',   2, 'manager',  22000, 4000, '2017-11-11', 'frank@corp.com'),
 (7,  'Grace',   3, 'accountant', 14000, 1000, '2019-09-09', 'grace@corp.com'),
 (8,  'Heidi',   NULL, 'intern', 6000, NULL, '2024-06-01', NULL),
 (9,  'Ivan',    1, 'engineer', 16000, 1500, '2022-12-12', 'ivan@other.org'),
 (10, 'Judy',    3, 'accountant', 14000, NULL, '2020-10-10', 'judy@corp.com');
```

数据中刻意埋了几个"坑":`bonus` 有 NULL、`Heidi` 没有部门、`市场部` 没有员工、有两人工资相同——后面的例子都会用到。

---

## 5.1 SELECT 基本结构

完整语法骨架(先看全貌,本章讲前半部分,后半部分在后续章节展开):

```sql
SELECT [DISTINCT | DISTINCT ON (...)] 选择列表
FROM   表 / 子查询 / JOIN                  -- 第 7 章
WHERE  行过滤条件
GROUP BY 分组列                             -- 第 6 章
HAVING 分组过滤条件                         -- 第 6 章
ORDER BY 排序列 [ASC|DESC] [NULLS FIRST|LAST]
LIMIT n OFFSET m  /  FETCH FIRST n ROWS ONLY
```

### 5.1.1 选择列

```sql
SELECT * FROM emp;                              -- 所有列(生产代码避免 *)
SELECT id, name, salary FROM emp;
SELECT name AS 员工, salary * 12 AS 年薪 FROM emp;   -- 别名,AS 可省略
SELECT name, salary + COALESCE(bonus, 0) AS total FROM emp;
SELECT emp.name, e.salary FROM emp e;            -- ✗ 一旦起了别名,就必须用别名限定
SELECT e.name, e.salary FROM emp e;              -- ✓
```

- 列别名含空格、大写、中文以外的特殊字符时,需用双引号:`AS "Annual Salary"`。
- 别名**不能**在同一层的 `WHERE` 中使用(原因见 5.9 逻辑执行顺序),但可以在 `ORDER BY`、`GROUP BY` 中使用。
- `SELECT` 不带 `FROM` 可当计算器用:

```sql
SELECT 1 + 1, now(), current_user, version();
```

### 5.1.2 表达式、`CASE`

```sql
SELECT name, salary,
       CASE
           WHEN salary >= 20000 THEN '高'
           WHEN salary >= 14000 THEN '中'
           ELSE '低'
       END AS level
FROM emp;

-- 简单 CASE
SELECT name,
       CASE job WHEN 'manager' THEN '经理' WHEN 'engineer' THEN '工程师' ELSE '其他' END AS job_cn
FROM emp;
```

### 5.1.3 常量与字符串拼接

```sql
SELECT name || ' <' || email || '>' AS contact FROM emp;      -- 任一为 NULL 则结果 NULL
SELECT concat(name, ' <', email, '>') FROM emp;                -- concat 忽略 NULL
SELECT concat_ws(', ', name, job, email) FROM emp;             -- 带分隔符
```

---

## 5.2 `WHERE` 过滤

### 5.2.1 比较与逻辑运算

| 运算符 | 含义 |
|---|---|
| `= <> != < <= > >=` | 比较(`<>` 与 `!=` 等价) |
| `AND OR NOT` | 逻辑(优先级:`NOT` > `AND` > `OR`,**多条件务必加括号**) |
| `IS NULL / IS NOT NULL` | 判空 |
| `BETWEEN a AND b` | 区间(**含两端**) |
| `IN (...)` | 在列表中 |
| `LIKE / ILIKE` | 模式匹配 |

```sql
SELECT * FROM emp WHERE salary > 15000;
SELECT * FROM emp WHERE job = 'engineer' AND salary >= 16000;
SELECT * FROM emp WHERE dept_id = 1 OR dept_id = 2;
SELECT * FROM emp WHERE NOT (job = 'manager');

-- 优先级陷阱
SELECT * FROM emp WHERE job = 'sales' OR job = 'manager' AND salary > 20000;
-- 等价于:sales 全部 OR (manager 且 > 20000)
SELECT * FROM emp WHERE (job = 'sales' OR job = 'manager') AND salary > 20000;   -- 加括号才是想要的
```

### 5.2.2 `NULL` 判断(回顾第 2 章)

```sql
SELECT * FROM emp WHERE bonus = NULL;          -- ✗ 永远没有结果
SELECT * FROM emp WHERE bonus IS NULL;         -- ✓ Bob, Eve, Heidi, Judy
SELECT * FROM emp WHERE bonus <> 2000;         -- 注意:bonus 为 NULL 的行不会出现!
SELECT * FROM emp WHERE bonus IS DISTINCT FROM 2000;   -- 包含 NULL 的行
```

### 5.2.3 `BETWEEN`

```sql
SELECT * FROM emp WHERE salary BETWEEN 12000 AND 16000;   -- 12000 <= salary <= 16000
SELECT * FROM emp WHERE salary NOT BETWEEN 12000 AND 16000;
SELECT * FROM emp WHERE salary BETWEEN SYMMETRIC 16000 AND 12000;  -- 自动调整两端顺序

-- 日期区间:BETWEEN 含两端,对 timestamp 要小心
SELECT * FROM emp WHERE hire_date BETWEEN '2020-01-01' AND '2020-12-31';   -- date 类型没问题
-- 对 timestamp,推荐半开区间:
-- WHERE ts >= '2026-11-01' AND ts < '2026-12-01'
```

### 5.2.4 `IN`

```sql
SELECT * FROM emp WHERE dept_id IN (1, 3);
SELECT * FROM emp WHERE job NOT IN ('manager', 'intern');

-- 子查询
SELECT * FROM emp WHERE dept_id IN (SELECT id FROM dept WHERE city = '台北');

-- 多列 IN(行构造器)
SELECT * FROM emp WHERE (dept_id, job) IN ((1, 'engineer'), (2, 'sales'));
```

> `NOT IN` 的列表/子查询里只要有一个 `NULL`,整个结果就为空(见 5.7.1)。

---

## 5.3 `ORDER BY` 排序

```sql
SELECT name, salary FROM emp ORDER BY salary;                     -- 默认 ASC 升序
SELECT name, salary FROM emp ORDER BY salary DESC;
SELECT name, dept_id, salary FROM emp ORDER BY dept_id, salary DESC;   -- 多列
SELECT name, salary * 12 AS annual FROM emp ORDER BY annual DESC;      -- 可用别名
SELECT name, salary FROM emp ORDER BY 2 DESC;                          -- 按第 2 列(不推荐,可读性差)
SELECT name FROM emp ORDER BY length(name), name;                      -- 按表达式
```

### 5.3.1 NULL 的排序位置

- 升序(`ASC`)时,NULL 排在**最后**;降序(`DESC`)时,NULL 排在**最前**。(NULL 被视为"比任何值都大")
- 用 `NULLS FIRST / NULLS LAST` 显式指定:

```sql
SELECT name, bonus FROM emp ORDER BY bonus DESC NULLS LAST;
```

### 5.3.2 自定义排序

```sql
-- 按指定顺序:manager, engineer, 其余
SELECT name, job FROM emp
ORDER BY CASE job WHEN 'manager' THEN 1 WHEN 'engineer' THEN 2 ELSE 3 END, name;

-- 数组位置法
SELECT name, job FROM emp
ORDER BY array_position(ARRAY['manager','engineer','sales'], job) NULLS LAST;
```

### 5.3.3 排序的注意点

- **没有 `ORDER BY` 就没有顺序保证**,即使你"看到"的结果总是同一顺序。
- 分页必须配合**确定性排序**:排序列有重复值时,加一个唯一列(如 `id`)作为"决胜列",否则翻页可能重复/遗漏:

```sql
SELECT * FROM emp ORDER BY salary DESC, id;
```

- 排序可借助索引避免额外排序;内存不足时会落盘(`work_mem`,第 13 章)。
- 字符串排序受 collation 影响(第 3 章)。

---

## 5.4 `LIMIT / OFFSET / FETCH FIRST`

```sql
SELECT * FROM emp ORDER BY salary DESC LIMIT 3;                 -- 前 3 名
SELECT * FROM emp ORDER BY id LIMIT 3 OFFSET 3;                 -- 跳过 3 行,取 3 行(第 2 页,每页 3 条)
SELECT * FROM emp ORDER BY id OFFSET 8;                         -- 只跳过,不限制

-- SQL 标准写法(PG 同样支持)
SELECT * FROM emp ORDER BY salary DESC FETCH FIRST 3 ROWS ONLY;
SELECT * FROM emp ORDER BY id OFFSET 3 ROWS FETCH NEXT 3 ROWS ONLY;

-- 并列也一起取(WITH TIES,PG13+):工资前 3 名,并列者一并返回
SELECT name, salary FROM emp ORDER BY salary DESC FETCH FIRST 3 ROWS WITH TIES;
```

**分页公式**:第 `p` 页、每页 `n` 条 → `LIMIT n OFFSET (p-1)*n`。

**OFFSET 的性能问题**:`OFFSET 100000` 要先扫描并丢弃前 10 万行,越翻越慢。深分页改用**键集分页(keyset pagination)**,在第 8 章详述,这里先预览:

```sql
-- 上一页最后一行 id = 100
SELECT * FROM emp WHERE id > 100 ORDER BY id LIMIT 20;
```

`LIMIT` 另一个妙用:取一行示例数据:`SELECT * FROM big_table LIMIT 1;`。

---

## 5.5 去重:`DISTINCT` 与 `DISTINCT ON`

### 5.5.1 `DISTINCT`

```sql
SELECT DISTINCT job FROM emp;                       -- 去重职位
SELECT DISTINCT dept_id, job FROM emp;              -- 按"组合"去重
SELECT count(DISTINCT job) FROM emp;                -- 去重计数
```

- `DISTINCT` 把 NULL 视为相同(多个 NULL 只保留一个)。
- 去重需要排序或哈希,大表上代价不小;能用 `GROUP BY`/`EXISTS` 表达时再考虑。

### 5.5.2 `DISTINCT ON (...)`(PG 特色)

"按某列分组,**每组只取第一行**"——第一行由 `ORDER BY` 决定。

```sql
-- 每个部门里工资最高的人
SELECT DISTINCT ON (dept_id) dept_id, name, salary
FROM emp
WHERE dept_id IS NOT NULL
ORDER BY dept_id, salary DESC;
```

规则:
- `ORDER BY` 的**最左边列必须与 `DISTINCT ON` 的表达式一致**;
- 后面再写的排序列决定每组"谁排第一";
- 若无明确的排序,取到哪一行是不确定的。

```sql
-- 每个部门最早入职的员工
SELECT DISTINCT ON (dept_id) dept_id, name, hire_date
FROM emp
ORDER BY dept_id, hire_date, id;
```

> 这是"每组取 Top 1"的最简写法;若要"每组取 Top N",用窗口函数 `row_number()`(第 8 章)。

---

## 5.6 模式匹配

### 5.6.1 `LIKE` 与 `ILIKE`

| 通配符 | 含义 |
|---|---|
| `%` | 任意长度(含 0)的任意字符 |
| `_` | 恰好一个任意字符 |

```sql
SELECT name FROM emp WHERE name LIKE 'A%';          -- 以 A 开头
SELECT name FROM emp WHERE name LIKE '%e';          -- 以 e 结尾
SELECT name FROM emp WHERE name LIKE '%a%';         -- 包含 a(区分大小写)
SELECT name FROM emp WHERE name ILIKE '%A%';        -- 不区分大小写(PG 扩展)
SELECT name FROM emp WHERE name LIKE '_ob';         -- Bob
SELECT name FROM emp WHERE name NOT LIKE '%e%';
SELECT email FROM emp WHERE email LIKE '%@corp.com';

-- 匹配字面量 % 或 _:使用转义(默认反斜杠),或指定 ESCAPE
SELECT * FROM t WHERE code LIKE '100\%';
SELECT * FROM t WHERE code LIKE '100#%' ESCAPE '#';

-- 简写运算符
SELECT name FROM emp WHERE name ~~ 'A%';            -- LIKE
SELECT name FROM emp WHERE name ~~* 'a%';           -- ILIKE
```

**LIKE 与索引**(第 12 章详述):
- 普通 B-tree 索引能加速**前缀匹配** `LIKE 'abc%'`,但要求索引使用 `C` collation,或创建时指定 `text_pattern_ops`:

```sql
CREATE INDEX idx_emp_name_prefix ON emp (name text_pattern_ops);
```

- **前导通配符** `LIKE '%abc'`、`'%abc%'` 无法使用 B-tree;用 `pg_trgm` 扩展建 GIN/GiST 索引解决:

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_emp_name_trgm ON emp USING gin (name gin_trgm_ops);
-- 之后 LIKE '%ali%'、ILIKE '%ALI%' 都能走索引
```

### 5.6.2 `SIMILAR TO`

介于 `LIKE` 与正则之间,SQL 标准,使用较少:

```sql
SELECT name FROM emp WHERE name SIMILAR TO '(A|B)%';        -- A 或 B 开头
SELECT name FROM emp WHERE name SIMILAR TO '[A-D]%';
```

> 建议直接用 `LIKE` 或 POSIX 正则,不推荐 `SIMILAR TO`。

### 5.6.3 POSIX 正则运算符

| 运算符 | 含义 |
|---|---|
| `~` | 匹配,区分大小写 |
| `~*` | 匹配,不区分大小写 |
| `!~` | 不匹配,区分大小写 |
| `!~*` | 不匹配,不区分大小写 |

```sql
SELECT name FROM emp WHERE name ~ '^[A-C]';                  -- A~C 开头
SELECT name FROM emp WHERE name ~* 'a.*e$';                  -- 含 a,且以 e 结尾(不分大小写)
SELECT email FROM emp WHERE email ~ '^[a-z]+@corp\.com$';    -- 规范的公司邮箱
SELECT name FROM emp WHERE name !~ '[aeiou]';                -- 不含小写元音

-- 提取与替换(第 10 章详述)
SELECT regexp_replace(email, '@.*$', '') AS username FROM emp;
SELECT substring(email FROM '@(.+)$') AS domain FROM emp;
SELECT (regexp_match(email, '^(\w+)@(\w+)\.(\w+)$'))[2] FROM emp;
```

要点:
- 正则中 `.` 需转义成 `\.`;PG 默认 `standard_conforming_strings = on`,字符串里反斜杠不是转义符,直接写 `\.` 即可。
- 正则匹配是"**包含即匹配**",要整串匹配需写 `^ ... $`。
- 正则通常无法用普通索引,需 `pg_trgm`(第 14 章)。

---

## 5.7 `IN / EXISTS / ANY / ALL`

### 5.7.1 `IN` 与 `NOT IN` 的 NULL 陷阱

```sql
SELECT name FROM emp WHERE dept_id IN (SELECT id FROM dept);        -- 有部门的员工
SELECT name FROM emp WHERE dept_id NOT IN (SELECT id FROM dept WHERE city = '台北');
-- 看似"不在台北部门的员工",但 Heidi 的 dept_id 为 NULL,会被丢掉(NULL NOT IN (...) 是 NULL)

-- 更危险:子查询结果里含 NULL
SELECT name FROM dept WHERE id NOT IN (SELECT dept_id FROM emp);
-- emp.dept_id 里有 NULL(Heidi),结果为空!想找"没有员工的部门"却什么也找不到
```

**正确写法:用 `NOT EXISTS`**

```sql
SELECT d.name
FROM dept d
WHERE NOT EXISTS (SELECT 1 FROM emp e WHERE e.dept_id = d.id);      -- 市场部
```

### 5.7.2 `EXISTS`

判断子查询是否**至少返回一行**,不关心返回内容(`SELECT 1` 即可)。通常是**相关子查询**。

```sql
-- 有员工的部门
SELECT d.name FROM dept d
WHERE EXISTS (SELECT 1 FROM emp e WHERE e.dept_id = d.id);

-- 有至少一个高薪(>=20000)员工的部门
SELECT d.name FROM dept d
WHERE EXISTS (SELECT 1 FROM emp e WHERE e.dept_id = d.id AND e.salary >= 20000);
```

`IN` vs `EXISTS`:
- 语义上 `IN` 和 `EXISTS` 在大多数情况下等价,优化器通常会改写成同一种半连接(semi join),**不必迷信"哪个更快"**,以 `EXPLAIN` 为准;
- `NOT IN` 与 `NOT EXISTS` **语义不同**(NULL 问题),优先 `NOT EXISTS`;
- `EXISTS` 的另一个好处:不会因为子查询的重复值而产生重复行。

### 5.7.3 `ANY / SOME` 与 `ALL`

对一组值逐个比较,`ANY` 表示"有一个满足即真",`ALL` 表示"全部满足才真"。

```sql
-- 比任意一个销售员(job = 'sales')工资高 → 等价于高于最低销售工资
SELECT name, salary FROM emp
WHERE salary > ANY (SELECT salary FROM emp WHERE job = 'sales');

-- 比所有销售员工资都高 → 等价于高于最高销售工资
SELECT name, salary FROM emp
WHERE salary > ALL (SELECT salary FROM emp WHERE job = 'sales');

-- = ANY 等价于 IN
SELECT name FROM emp WHERE dept_id = ANY (ARRAY[1, 3]);
SELECT name FROM emp WHERE dept_id = ANY ('{1,3}');

-- <> ALL 等价于 NOT IN(同样有 NULL 陷阱)
SELECT name FROM emp WHERE dept_id <> ALL (ARRAY[1, 3]);

-- 配合数组与 LIKE:匹配任一前缀
SELECT name FROM emp WHERE name LIKE ANY (ARRAY['A%', 'B%']);
```

**实用提示**:应用层传"一组 id"时,用 `= ANY($1)` 配合数组参数,比拼接 `IN (...)` 更好(参数个数固定,可复用预编译语句):

```sql
SELECT * FROM emp WHERE id = ANY ($1::int[]);
```

> 注意 `ALL` 在空集合上恒为真,`ANY` 在空集合上恒为假。

---

## 5.8 `IS DISTINCT FROM` 与 NULL 安全比较

```sql
SELECT 1 IS DISTINCT FROM NULL;         -- true
SELECT NULL IS DISTINCT FROM NULL;      -- false
SELECT NULL IS NOT DISTINCT FROM NULL;  -- true

-- 查找 bonus 与某值不同(包括 NULL)的行
SELECT name, bonus FROM emp WHERE bonus IS DISTINCT FROM 2000;

-- "两列是否发生变化"(自动处理 NULL):常用于触发器、数据对比
SELECT * FROM emp_old o JOIN emp_new n USING (id)
WHERE o.salary IS DISTINCT FROM n.salary;

-- 布尔判断
SELECT * FROM t WHERE flag IS TRUE;
SELECT * FROM t WHERE flag IS NOT TRUE;     -- false 与 NULL 都算
SELECT * FROM t WHERE flag IS UNKNOWN;
```

---

## 5.9 SQL 逻辑执行顺序

SQL 的**书写顺序**与**逻辑执行顺序**不同。理解后,许多"报错/结果不对"的问题就迎刃而解:

```text
书写顺序:SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT
逻辑执行:FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT/OFFSET
```

```sql
-- ✗ WHERE 在 SELECT 之前执行,别名还不存在
SELECT salary * 12 AS annual FROM emp WHERE annual > 200000;
-- ERROR: column "annual" does not exist

-- ✓ 方法 1:重复表达式
SELECT salary * 12 AS annual FROM emp WHERE salary * 12 > 200000;
-- ✓ 方法 2:子查询 / CTE
SELECT * FROM (SELECT name, salary * 12 AS annual FROM emp) t WHERE annual > 200000;

-- ✓ ORDER BY 在 SELECT 之后执行,可以用别名
SELECT salary * 12 AS annual FROM emp ORDER BY annual DESC;

-- ✗ WHERE 里不能直接用聚合函数(聚合发生在 GROUP BY 之后)
SELECT dept_id FROM emp WHERE count(*) > 1 GROUP BY dept_id;
-- ✓ 用 HAVING(第 6 章)
SELECT dept_id FROM emp GROUP BY dept_id HAVING count(*) > 1;
```

> 这是**逻辑**顺序;物理执行时优化器会重排、下推、合并,只要结果等价即可(第 13 章)。

---

## 5.10 综合案例

以下问题均基于 5.0 的数据,建议先自己写,再对照答案。

**案例 1:工资排行榜,取前 3 名(含并列),显示姓名、工资、年薪**

```sql
SELECT name, salary, salary * 12 AS annual
FROM emp
ORDER BY salary DESC, id
FETCH FIRST 3 ROWS WITH TIES;
```

**案例 2:未发放奖金(NULL)的工程师或销售员,按入职时间从早到晚**

```sql
SELECT name, job, hire_date
FROM emp
WHERE bonus IS NULL AND job IN ('engineer', 'sales')
ORDER BY hire_date;
```

**案例 3:总收入(工资 + 奖金,奖金缺失按 0)超过 20000 的员工,按总收入降序**

```sql
SELECT name, salary + COALESCE(bonus, 0) AS total
FROM emp
WHERE salary + COALESCE(bonus, 0) > 20000
ORDER BY total DESC;
```

**案例 4:邮箱域名不是 `corp.com` 的员工(包括没有邮箱的)**

```sql
-- 注意:email NOT LIKE ... 遇到 NULL 结果为 NULL,所以必须单独处理 NULL
SELECT name, email
FROM emp
WHERE email IS NULL OR email NOT LIKE '%@corp.com';
```

**案例 5:每个职位里入职最早的员工**

```sql
SELECT DISTINCT ON (job) job, name, hire_date
FROM emp
ORDER BY job, hire_date, id;
```

**案例 6:没有员工的部门(用 `NOT EXISTS`,避开 NOT IN 陷阱)**

```sql
SELECT d.id, d.name
FROM dept d
WHERE NOT EXISTS (SELECT 1 FROM emp e WHERE e.dept_id = d.id);
```

**案例 7:工资高于任意一位销售员但不是经理的员工**

```sql
SELECT name, job, salary
FROM emp
WHERE salary > ANY (SELECT salary FROM emp WHERE job = 'sales')
  AND job <> 'manager'
ORDER BY salary DESC;
```

**案例 8:分页——每页 3 条,查第 2 页(按工资降序,id 作决胜列)**

```sql
SELECT id, name, salary
FROM emp
ORDER BY salary DESC, id
LIMIT 3 OFFSET 3;
```

**案例 9:姓名以 A~D 开头(不区分大小写),并且工资为 4 位以上数**

```sql
SELECT name, salary
FROM emp
WHERE name ~* '^[a-d]' AND salary >= 10000;
```

---

## 5.11 常见错误与排查

| 错误现象 | 原因 | 解决 |
|---|---|---|
| `column "xxx" does not exist` | 别名在 `WHERE` 中使用;或大小写/双引号问题 | 用子查询/CTE;不使用双引号建列 |
| `bonus = NULL` 无结果 | NULL 用 `=` 比较永远为 NULL | 用 `IS NULL` / `IS NOT DISTINCT FROM` |
| `NOT IN` 返回空 | 列表/子查询含 NULL | 改用 `NOT EXISTS` |
| 分页结果重复/遗漏 | 排序列有重复值,没有唯一决胜列 | `ORDER BY` 末尾追加 `id` |
| `OR` 与 `AND` 混用结果不对 | 优先级:`AND` 高于 `OR` | 加括号 |
| `column must appear in GROUP BY` | 选择了非聚合且未分组的列 | 见第 6 章 |
| `LIKE '%abc%'` 很慢 | 前导通配符无法用 B-tree | `pg_trgm` + GIN |
| `DISTINCT ON` 结果不稳定 | `ORDER BY` 未明确"谁排第一" | 在 `ORDER BY` 追加排序依据 |
| `WHERE date_col = '2026-11-29'` 对 timestamp 取不到数据 | timestamp 含时间部分 | 使用半开区间 `>= 当天 AND < 次日` |

---

## 5.12 本章练习

基于 5.0 的数据:

1. 查询所有工程师(`engineer`)的姓名与年薪(月薪 × 12),按年薪降序。
2. 查询 2020 年及以后入职、且部门为 1 或 2 的员工。
3. 查询没有奖金记录(`bonus IS NULL`)的员工人数。(提示:`count(*)`)
4. 查询姓名第二个字母是 `r` 的员工;查询邮箱以 `a` 或 `b` 开头的员工(用 `LIKE ANY` 与正则两种写法)。
5. 查询工资第 2 高的员工(注意并列)。(提示:`OFFSET`、`DISTINCT`,也可先思考 `dense_rank`)
6. 查询每个部门入职最晚的员工(`DISTINCT ON`),不包含无部门员工。
7. 查询所在城市为"台北"的部门的员工(用 `IN`、`EXISTS` 各写一遍,并对比执行计划:`EXPLAIN`)。
8. 查询工资高于 `engineer` 中**所有人**的员工(`> ALL`)。
9. 分别用 `NOT IN` 与 `NOT EXISTS` 查询"没有员工的部门",解释结果差异。
10. 向 `emp` 增加一个 `bonus` 为 NULL 且 `dept_id` 为 NULL 的员工,重新跑第 9 题,观察变化。

**参考答案提示**

```sql
-- 5(工资第二高,考虑并列)
SELECT DISTINCT salary FROM emp ORDER BY salary DESC OFFSET 1 LIMIT 1;
-- 完整员工信息:
SELECT * FROM emp
WHERE salary = (SELECT DISTINCT salary FROM emp ORDER BY salary DESC OFFSET 1 LIMIT 1);

-- 6
SELECT DISTINCT ON (dept_id) dept_id, name, hire_date
FROM emp WHERE dept_id IS NOT NULL
ORDER BY dept_id, hire_date DESC, id;

-- 8
SELECT name, salary FROM emp
WHERE salary > ALL (SELECT salary FROM emp WHERE job = 'engineer');
```

---

## 5.13 本章小结

- `SELECT` 的**逻辑执行顺序**是 `FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT`,所以别名不能用在 `WHERE`,聚合不能写在 `WHERE`。
- `WHERE` 只保留结果为 `TRUE` 的行;NULL 判断用 `IS NULL` / `IS DISTINCT FROM`;`AND` 优先级高于 `OR`,多条件加括号。
- 没有 `ORDER BY` 就没有顺序;分页必须有确定性排序,深分页用键集分页代替 `OFFSET`。
- `NULLS FIRST/LAST` 控制 NULL 排序位置;`FETCH FIRST ... WITH TIES` 处理并列。
- `DISTINCT` 去重,`DISTINCT ON` 实现"每组取第一行"(PG 特色)。
- 模式匹配:`LIKE/ILIKE`(前缀可走索引,`%` 开头需 `pg_trgm`)、POSIX 正则 `~ ~* !~ !~*`;`SIMILAR TO` 少用。
- `IN / EXISTS / ANY / ALL` 是子查询条件的基础;**涉及否定时优先 `NOT EXISTS`**,避开 `NOT IN` 的 NULL 陷阱;应用传一组参数用 `= ANY(array)`。

**下一章预告**:聚合与分组——`count/sum/avg/string_agg/array_agg/jsonb_agg`、`GROUP BY / HAVING / FILTER`、`GROUPING SETS / CUBE / ROLLUP` 与有序集聚合。
