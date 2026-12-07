# 第 1 章 PostgreSQL 概述与安装

> 本章目标:知道 PostgreSQL 是什么、怎么装、装完后磁盘上有什么、怎么用 `psql` 连上去,并理解"集群 → 数据库 → Schema → 表"这套对象层级。

---
## 1.1 PostgreSQL 是什么
PostgreSQL(简称 PG,读作 "post-gres-Q-L")是一个开源的**对象-关系型数据库管理系统(ORDBMS)**,以稳定、标准兼容度高、扩展性强著称。
### 1.1.1 发展简史

| 时间      | 事件                                                                           |
| ------- | ---------------------------------------------------------------------------- |
| 1986    | 加州大学伯克利分校,Michael Stonebraker 教授启动 **POSTGRES** 项目(Ingres 的后继,"Post-Ingres") |
| 1995    | Andrew Yu、Jolly Chen 为其加入 SQL 解释器,发布 **Postgres95**                          |
| 1996    | 项目更名 **PostgreSQL**,版本号从 6.0 起步,社区接手开发                                       |
| 2005    | 8.0 发布,原生支持 Windows、PITR、表空间                                                 |
| 2010    | 9.0 发布,内置流复制与 Hot Standby                                                    |
| 2017    | 10 发布,版本号规则变化;引入声明式分区、逻辑复制                                                   |
| 2018 之后 | 每年一个大版本:并行查询、JIT、`MERGE`(15)、`JSON_TABLE`(17)等陆续加入                           |

许可证为 **PostgreSQL License**(类 BSD/MIT),可免费商用、修改、闭源再分发。没有单一商业公司"拥有"它,由全球社区(PGDG)维护。
### 1.1.2 核心特性
- ACID 事务与基于 MVCC 的并发控制(读不阻塞写,写不阻塞读)
- 事务性 DDL:`CREATE/ALTER/DROP TABLE` 也可以回滚(MySQL、Oracle 不行)
- 丰富的数据类型:`jsonb`、数组、范围、几何、网络地址、全文检索……
- 多种索引:B-tree、Hash、GiST、SP-GiST、GIN、BRIN
- 强大的 SQL:CTE、递归查询、窗口函数、`LATERAL`、`MERGE`
- 可扩展:自定义类型、函数、运算符、索引方法、过程语言、扩展(PostGIS、pgvector、TimescaleDB 等)
- 复制与高可用:流复制、逻辑复制
- 分区表、外部数据包装器(FDW)、行级安全(RLS)
### 1.1.3 与 MySQL / Oracle 对比

| 维度      | PostgreSQL                | MySQL(InnoDB)          | Oracle        |
| ------- | ------------------------- | ---------------------- | ------------- |
| 许可      | BSD 类,完全开源                | GPL / 商业双许可(Oracle 持有) | 商业闭源          |
| 标准兼容    | 高                         | 中                      | 高(有较多私有语法)    |
| 复杂查询/分析 | 强(窗口函数、CTE、多种 Join)       | 近年来增强                  | 很强            |
| 数据类型    | 极丰富                       | 相对少                    | 丰富            |
| JSON    | `jsonb` + GIN,功能强         | `JSON` 类型              | 有 JSON 支持     |
| 事务性 DDL | 支持                        | 不支持(隐式提交)              | 不支持           |
| 扩展能力    | 极强(扩展生态)                  | 插件式存储引擎                | 有限            |
| 并发模型    | 多进程,MVCC(旧版本存表内,需 VACUUM) | 多线程,undo log 实现 MVCC   | 多进程/线程,undo 段 |
| 运维门槛    | 中(要理解 VACUUM、WAL)         | 低                      | 高             |

> 选型直觉:
> **复杂业务、数据分析、地理/向量/时序扩展、对标准与数据正确性要求高** → PG;
> **简单高并发读写、团队生态偏 MySQL** → MySQL;
> **已有 Oracle 体系** → 评估迁移到 PG 的成本。
### 1.1.4 版本策略
- 自 PG 10 起版本号为 `主版本.小版本`,如 `16.3`:16 是大版本(Major),3 是小版本(Minor)。PG 10 之前是三段式,如 `9.6.24`,大版本是前两段 `9.6`。
- 大版本:每年一次(通常 9~10 月),带新功能,数据目录格式不兼容,升级需 `pg_upgrade` 或逻辑复制。
- 小版本:约每季度一次(2、5、8、11 月),只含 bug 与安全修复,同大版本内数据目录兼容,停机替换二进制并重启即可。
- 支持周期:每个大版本获得约 5 年社区支持,到期即 EOL。
- 生产建议:选用受支持的最新大版本中较稳的版本,并始终保持最新小版本。具体支持表以官网 [versioning policy](https://www.postgresql.org/support/versioning/) 为准。

查看当前版本:
```sql
SELECT version();
SHOW server_version;
SHOW server_version_num;   -- 例如 170002,便于程序判断
```

---
## 1.2 安装方式
### 1.2.1 Linux 包管理器(推荐用于生产)
使用官方 PGDG 仓库,可获得最新版本。

**Ubuntu / Debian(apt)**
```bash
# 官方一键脚本添加 PGDG 仓库
sudo apt install -y postgresql-common
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh

sudo apt install -y postgresql-17
# Debian 系安装后会自动 initdb 并启动集群 main
pg_lsclusters
```

**RHEL / Rocky / CentOS(dnf)**

```bash
# 先按官网 https://www.postgresql.org/download/linux/redhat/ 安装 pgdg 仓库 rpm
sudo dnf -qy module disable postgresql
sudo dnf install -y postgresql17-server postgresql17-contrib

# RHEL 系需要手动初始化
sudo /usr/pgsql-17/bin/postgresql-17-setup initdb
sudo systemctl enable --now postgresql-17
```
### 1.2.2 Docker(学习首选,最快)
```bash
docker run -d --name pg17 \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=demo \
  -p 5432:5432 \
  -v pgdata:/var/lib/postgresql/data \
  postgres:17

# 进入 psql
docker exec -it pg17 psql -U postgres -d demo
```

> 注意:不同大版本的官方镜像对数据卷挂载路径的约定可能不同,换版本时请阅读镜像文档。
### 1.2.3 macOS / Windows
```bash
# macOS(Homebrew)
brew install postgresql@17
brew services start postgresql@17
```

Windows:从官网下载 EDB 图形安装包,一路向导即可(会设置超级用户 `postgres` 的密码、端口 5432,并安装 pgAdmin)。
### 1.2.4 源码编译(了解)
适合需要定制编译选项、做内核开发的场景。

```bash
tar xf postgresql-17.x.tar.bz2 && cd postgresql-17.x
./configure --prefix=/opt/pg17 --with-openssl --with-icu
make -j8 world
sudo make install-world
```

---
## 1.3 初始化与启停
### 1.3 (补充)
#### 1. 先理解 PostgreSQL 到底是什么结构
你可以把 PostgreSQL 想象成一个管理数据库的服务器程序。

它并不是一个数据库对应一个文件，而是：
- 一个 PostgreSQL 实例（服务器进程）
- 管理一个数据库集群（Cluster）
- 集群里面可以有多个数据库（Database）
- 每个数据库里面有很多表（Table）
- 表的数据最终存储在磁盘文件中
![[Pasted image 20261206185409.png]]
#### 2. 从客户端发命令到结束的完整过程

```
┌──────────┐
│ 客户端    │  psql / 你的 Express 程序
└────┬─────┘
     │ ① TCP 连接 5432，发送 SQL 文本
     ▼
┌─────────────────────────────────────────────┐
│ postmaster（主进程）                          │
│  收到连接 → fork 出一个"后端进程"专门服务你     │  ← 一个连接一个进程
└────┬────────────────────────────────────────┘
     ▼
┌─────────────────────────────────────────────┐
│ 后端进程                                      │
│                                              │
│ ② 解析：SQL 文本 → 语法树                      │
│ ③ 分析：查系统表，把 users 翻译成表文件号，       │
│         检查列名、类型对不对                     │
│ ④ 计划：决定怎么执行（INSERT 很简单；            │
│         SELECT 则要选索引还是全表扫描）          │
│ ⑤ 执行：                                      │
│    a. 向"缓冲区管理器"要目标页                   │
│       内存缓存里有？→ 直接用                     │
│       没有？→ 从磁盘文件读那 8KB 进 shared_buffers│
│    b. 在页里写入新行，更新页头/行指针              │
│       （此时只改了内存里的页，它变成"脏页"）       │
│    c. 同时把"这次修改"追加到 WAL 日志缓冲区        │
│    d. 有索引的话，同样方式修改索引页                │
└────┬────────────────────────────────────────┘
     ▼
┌─────────────────────────────────────────────┐
│ ⑥ COMMIT：把 WAL 写到磁盘并 fsync               │
│    这一刻起，事务就算持久了                       │
│    （脏页还没写回表文件也没关系）                  │
└────┬────────────────────────────────────────┘
     │ ⑦ 返回 "INSERT 0 1" 给客户端
     ▼
┌──────────┐
│ 客户端    │
└──────────┘

之后，在后台：
  后台写进程 / 检查点 ──▶ 把脏页批量写回表文件和索引文件
```

![[Pasted image 20261206190507.png]]![[Pasted image 20261206190524.png]]
![[Pasted image 20261206190557.png]]![[Pasted image 20261206190616.png]]![[Pasted image 20261206185754.png]]
这张图最关键的是图里的实线和虚线。
- **实线**是 `COMMIT` 时必须同步完成的：日志（WAL）先落盘，落盘后就可以给客户端返回成功，所以 ⑥ 完成后才有 ⑦。
- **虚线**是后台异步完成的：内存里被改过的数据页（脏页）不用立刻写回表文件，由检查点（⑧）稍后批量写回。
所以"数据已经提交成功"和"表文件里已经改好"是两个不同时刻，中间这段时间靠 WAL 保证不丢。
#### 3. INSERT 时，实际上发生了什么？
```sql
INSERT INTO users (name) VALUES ('Tom');
```

![[Pasted image 20261206191321.png]]
#### 4. 那么 WAL 日志到底有什么用？
假设发生了一个意外：
- Tom 已经插入到内存中的数据页。
- WAL 已经成功写入磁盘。
- 但是数据页还没来得及写入表文件。
- 突然服务器断电了。

重新启动 PostgreSQL 时：
1. 发现上次数据库没有正常关闭。
2. 检查 WAL 日志。
3. 根据 WAL 中记录的信息，恢复尚未写入数据文件的修改。
4. 已经提交的 Tom 就能够恢复出来。

这就是 WAL 的核心价值：先保证日志安全，再允许数据页稍后写盘。

#### 5. WAL 和表文件的区别
| 对比   | WAL 文件             | 表文件       |
| ---- | ------------------ | --------- |
| 存储内容 | 数据修改记录             | 实际的数据页    |
| 写入时机 | 事务提交前必须持久化（正常同步提交） | 可以延后      |
| 主要作用 | 崩溃恢复               | 保存数据库实际数据 |
| 写入方式 | 主要顺序追加             | 按数据页写入    |
#### 6. 最重要的一句话
修改内存中的数据页 → 记录 WAL → WAL 持久化 → 返回客户端 → 后台把脏页写回表文件。
#### 7. postgres数据结构
先说结论：**PostgreSQL 的主存储结构只有一种，也就是前面讲的"页 + 行"（堆表）。多种数据结构体现在两处：一行内部怎么编码各种类型的值，以及在表之外额外加的索引结构。**

Redis 是你为每个 key 选一种结构，PostgreSQL 是数据统一放在堆里，再按需要叠加不同的辅助结构。

### 1.3 崩溃恢复 (补充)
#### 1. 先模拟断电前的状态
假设原来 `users` 表中有两条记录：

| id  | name  |
| --- | ----- |
| 1   | Alice |
| 2   | Bob   |
现在执行：
```sql
INSERT INTO users (id, name)
VALUES (3, 'Tom');

COMMIT;
```

执行完成后，出现了两种不同的状态：
![[Pasted image 20261206191809.png]]
#### 2. PostgreSQL 重新启动时，怎么恢复？
当你重新启动 PostgreSQL，主进程会发现数据库上次不是正常关闭的，于是进入崩溃恢复流程。
可以把它理解成：拿着 WAL 日志，把磁盘上落后的数据页重新补齐。

具体分为几个步骤。
**第一步：找到上次检查点（Checkpoint）**
PostgreSQL 会定期执行检查点。
检查点会确保某个时间点之前需要写回的数据页得到处理，并记录恢复所需的位置。
![[Pasted image 20261206191946.png]]
#### 3. 第二步：读取 WAL 日志，重新执行修改（Redo）
PostgreSQL 从恢复起点开始读取 WAL。
假设 WAL 中有这样的逻辑内容（仅为示意，并非真实 WAL 格式）：
```text
WAL 记录：

事务 T100：
    在 users 表中插入一条记录
    id   = 3
    name = Tom

事务 T100：
    COMMIT
```
PostgreSQL 根据 WAL 中的记录，重新执行相应的数据页修改。
原来磁盘上的表文件：
```text
id | name
---|------
1  | Alice
2  | Bob
```

恢复后：
```text
id | name
---|------
1  | Alice
2  | Bob
3  | Tom
```

这样，Tom 就回来了。

**第三步：检查事务是否提交**
这里还有一个非常重要的细节。
WAL 不仅记录数据修改，还记录事务提交等信息。

例如：
- 事务 A：修改了数据，但没有 COMMIT。
- 事务 B：修改了数据，并且已经 COMMIT。

崩溃恢复时，PostgreSQL 会结合事务状态处理这些修改。

| 事务  | 是否提交 | 恢复后的可见性         |
| --- | ---- | --------------- |
| A   | 没有   | 修改不能作为已提交数据对外可见 |
| B   | 已提交  | 修改应当保留          |
注意：PostgreSQL 会重做必要的 WAL 修改，包括未提交事务产生的修改记录；未提交事务的结果不会因此变成已提交数据。PostgreSQL 使用 MVCC 和事务状态来保证这一点，而不是采用传统数据库那种逐条 Undo 日志回滚方式。
#### 4. 如果某些数据页已经写入磁盘了呢？
这又引出一个问题：
假设断电之前，后台已经把部分脏页写回了表文件。
那么恢复时，难道还要重新插入一次吗？
不会简单地重复插入。
PostgreSQL 使用 LSN（Log Sequence Number，日志序列号） 来判断数据页的修改进度。
每个数据页都有一个 Page LSN，记录该页面最近应用到的 WAL 位置。
![[Pasted image 20261206192304.png]]这使得 PostgreSQL 能够在崩溃恢复时判断哪些修改需要重做。
### 5. 建立 PostgreSQL 的整体结构（补充）
假设我们有一张非常简单的用户表：
```sql
CREATE TABLE users (
    id BIGINT,
    name TEXT,
    age INTEGER
);

INSERT INTO users VALUES
(1, 'Alice', 20),
(2, 'Bob', 25),
(3, 'Tom', 30);
```

你可以把 PostgreSQL 想象成下面这个结构：
![[Pasted image 20261206203736.png]]
先记住：
表 → 页 → 行 → 列的值。
这就是 PostgreSQL 最基础的存储模型。
#### 1. 为什么 PostgreSQL 还有这么多结构？
因为上面讲的只是数据本身怎么存。
但数据库还有另外一个问题：
怎么快速找到数据？

假设 users 表有 100 万条记录。
现在执行：
```sql
SELECT * FROM users
WHERE id = 999999;
```

如果没有索引，数据库可能需要一页一页地检查。
这时候就需要索引。
#### 2. 索引不是表本身
我们给 users 表的 id 创建一个 B-tree 索引：
```sql
CREATE INDEX idx_users_id
ON users (id);
```

现在结构变成这样：
![[Pasted image 20261206204145.png]]
注意一个关键点：
索引里面通常不保存完整的 users 行，而是保存索引键和指向堆表元组的 TID（物理位置标识）。

所以：
- 堆表负责保存实际数据。
- B-tree 负责帮助查找数据。
这两者是独立的存储结构。
#### 3. 为什么有那么多索引类型？
因为不同的数据，查找方式不一样。
举个例子：

|需求|使用的索引|
|---|---|
|根据用户 ID 查找|B-tree|
|根据 JSONB 内容查找|GIN|
|根据数组元素查找|GIN|
|根据地理位置查找|GiST|
|超大且按时间顺序追加的表|BRIN|

你暂时不需要学习这些索引内部怎么实现。
现在只需要知道：**索引是附加在表之外的辅助结构，不会改变堆表的基本存储模型。**
#### 4. Redis 和 PostgreSQL 最根本的区别
![[Pasted image 20261206204422.png]]
#### 5. 知识地图
![[Pasted image 20261206204521.png]]![[Pasted image 20261206204539.png]]
### 1.3.1 `initdb`:创建"数据库集群"
>`initdb` 是一个初始化工具。

它的工作就是：
创建一个空的数据目录，并在里面生成 PostgreSQL 正常运行所需要的初始文件和系统数据库。

`initdb` 会创建一个数据目录(`PGDATA`),并生成 `template0`、`template1`、`postgres` 三个初始数据库。
```bash
# 以 postgres 操作系统用户执行
initdb -D /data/pg17 \
       -E UTF8 \
       --locale=C.UTF-8 \
       --data-checksums \
       -U postgres --pwprompt
```

`initdb` 默认创建三个数据库：

| 数据库         | 作用              |
| ----------- | --------------- |
| `template0` | 原始模板，通常不直接修改    |
| `template1` | 创建新数据库时默认使用的模板  |
| `postgres`  | 默认管理数据库，方便管理员连接 |

例如 `initdb -D /data/pg17`
执行之后，可以把结果理解为：
![[Pasted image 20261206211849.png]]注意：初始化完成后，PostgreSQL 还没有启动。

**这里最容易误解的是 template1**
假设你执行：`CREATE DATABASE minishop;`
PostgreSQL 默认会以 `template1` 为模板创建新数据库。

可以理解成：
```text
template1（模板数据库）
       │
       │ 复制作为创建基础
       ▼
minishop（新数据库）
```
这三个数据库不是三个 PostgreSQL 服务，而是同一个集群里面的三个数据库。
#### 1. initdb 的参数
我们逐个理解：

| 参数                 | 作用        | 通俗理解           |
| ------------------ | --------- | -------------- |
| `-D`               | 指定数据目录    | 文件放在哪里         |
| `-E UTF8`          | 指定编码      | 使用什么字符编码       |
| `--locale`         | 指定区域规则    | 字符如何分类、比较、排序   |
| `--data-checksums` | 开启数据页校验和  | 检测数据页损坏        |
| `-U postgres`      | 指定数据库超级用户 | 初始化时创建哪个数据库管理员 |
| `--pwprompt`       | 提示输入密码    | 交互式设置密码        |

> `PGDATA` 目录权限必须是 `0700`,且属于运行 PG 的用户,否则启动会报错。

### 1.3.2 `pg_ctl`: 启动和停止 PostgreSQL
现在已经有了数据目录。
但是 PostgreSQL 还没有运行。
这就需要启动服务器。
`pg_ctl` 是 PostgreSQL 自带的服务管理工具。

例如：`pg_ctl -D /data/pg17 -l /data/pg17/logfile start`

```text
pg_ctl
  │
  ├── 找到 /data/pg17
  │
  ├── 读取 PostgreSQL 配置
  │
  ├── 启动 PostgreSQL 服务进程
  │
  └── 将日志写入 logfile
```

拆开理解：

| 部分              | 含义            |
| --------------- | ------------- |
| `pg_ctl`        | 服务管理工具        |
| `-D /data/pg17` | 指定使用哪个数据目录    |
| `-l logfile`    | 把启动日志写到指定文件   |
| `start`         | 启动 PostgreSQL |
其他命令：
```bash
# 查看是否正在运行。
pg_ctl -D /data/pg17 status

# 重新读取配置文件，不需要关闭服务。
pg_ctl -D /data/pg17 reload

# 重启 PostgreSQL。
pg_ctl -D /data/pg17 restart -m fast

# 停止 PostgreSQL。
pg_ctl -D /data/pg17 stop -m fast
```

三种停止模式:

| 模式 | 行为 |
|---|---|
| `smart` | 等所有客户端自己断开后再关闭 |
| `fast`(默认) | 回滚活动事务、断开客户端、正常关闭(有检查点) |
| `immediate` | 直接中止进程,不做检查点,下次启动需崩溃恢复 |
#### 1. 三种停止模式有什么区别？
这个地方需要理解的是：PostgreSQL 关闭时，如何处理正在运行的客户端和事务。
![[Pasted image 20261206212848.png]]这里有一个关键知识：
**immediate 不代表数据库文件一定损坏。**
PostgreSQL 有 WAL（预写日志）机制，下次启动时可以利用 WAL 进行崩溃恢复。
### 1.3.3 systemd 管理
这一节其实是在讲另一种启动方式。
前面用的是：`pg_ctl`

现在用的是：`systemctl`

```bash
sudo systemctl start postgresql-17 # 启动服务
sudo systemctl status postgresql-17 # 查看状态
sudo systemctl reload postgresql-17 # 重新加载配置
sudo systemctl enable postgresql-17     # 开机自启
```

它们有什么区别？

`pg_ctl` 是 PostgreSQL 自己提供的管理工具。
`systemctl` 是 Linux systemd 的服务管理工具。
![[Pasted image 20261206213305.png]]
可以这样理解：
### 1.3.4 首次连接与基础配置
![[Pasted image 20261206230817.png]]
默认只监听 `localhost`,要允许远程访问需要两步:
#### 1. 第一关：postgresql.conf
```
listen_addresses = '*'
port = 5432
```
`listen_addresses` 决定 PostgreSQL 在哪些网络地址上监听。

| 配置          | 含义             |
| ----------- | -------------- |
| `localhost` | 只监听本机          |
| `127.0.0.1` | 监听 IPv4 本地回环地址 |
| `*`         | 监听所有可用网络接口     |
`port` 就是监听端口。
默认通常是 5432。
#### 2. 第二关：pg_hba.conf
```
host    all    all    192.168.1.0/24    scram-sha-256
```
这个配置看起来复杂，其实就是一条访问规则。

拆开：

| 字段       | 含义          | 当前值            |
| -------- | ----------- | -------------- |
| TYPE     | 连接类型        | host           |
| DATABASE | 允许访问的数据库    | all            |
| USER     | 允许使用的数据库用户  | all            |
| ADDRESS  | 允许连接的客户端 IP | 192.168.1.0/24 |
| METHOD   | 使用什么认证方式    | scram-sha-256  |
例如：
```conf
host    minishop    minishop    192.168.178.1/32    scram-sha-256
```
意思是：
允许来自 `192.168.178.1` 的客户端，使用数据库用户 `minishop`，通过密码认证连接 `minishop` 数据库。

这里的 `/32` 表示只匹配一个 IPv4 地址。

注意：`pg_hba.conf` 只控制 PostgreSQL 的客户端认证，不代替 Ubuntu 防火墙规则。

```bash
# 修改 listen_addresses 需要 restart;修改 pg_hba.conf 只需 reload
sudo systemctl restart postgresql-17
```

你现在使用 Ubuntu，可以通过下面的命令查看实际集群：`pg_lsclusters`
#### 3. 为什么一个要 restart，一个只需要 reload？
因为两项配置的生效方式不同。

| 文件                                      | 修改后需要   | 原因         |
| --------------------------------------- | ------- | ---------- |
| `postgresql.conf` 中的 `listen_addresses` | restart | 需要重新创建网络监听 |
| `postgresql.conf` 中的 `port`             | restart | 需要重新监听端口   |
| `pg_hba.conf`                           | reload  | 重新读取认证规则即可 |

---
## 1.4 目录结构
前面说了：
`initdb` 会创建一个数据目录

例如：`/data/pg17/`

这个目录就是 PostgreSQL 的核心数据存储区域。
它里面不仅有数据库表的数据，还有配置、日志、事务状态等。
我们分成几类理解。
#### 1. 配置和运行状态文件
| 文件                     | 用途                   |
| ---------------------- | -------------------- |
| `PG_VERSION`           | 记录 PostgreSQL 大版本    |
| `postgresql.conf`      | 主配置文件                |
| `postgresql.auto.conf` | `ALTER SYSTEM` 写入的配置 |
| `pg_hba.conf`          | 客户端认证规则              |
| `pg_ident.conf`        | 操作系统用户映射规则           |
| `postmaster.pid`       | 记录主进程 PID 等运行信息      |

这里有一个值得注意的：`postgresql.auto.conf`

例如：`ALTER SYSTEM SET work_mem = '16MB';`
PostgreSQL 会把这个设置写入 `postgresql.auto.conf`

因此它可以理解为：
- `postgresql.conf`：手动维护的主要配置。
- `postgresql.auto.conf`：通过 `ALTER SYSTEM` 自动写入的配置。

对于同一个参数，`postgresql.auto.conf` 的设置优先级高于 `postgresql.conf`。
#### 2. base：真正存放数据库表数据的地方
这是最重要的目录之一。
```
PGDATA/
└── base/
    ├── 5/
    ├── 16384/
    └── ...
```
你可能会问：这些数字是什么？
它们是数据库的 `OID`（对象标识符）。
每个数据库都有自己的 `OID`。

例如：
```sql
SELECT oid, datname
FROM pg_database;
```

假设结果是：

| oid   | datname       |
| ----- | ------------- |
| 5     | postgres      |
| 16384 | minishop      |
| 16385 | minishop_test |
那么：
```
base/
├── 5/       → postgres 数据库
├── 16384/   → minishop 数据库
└── 16385/   → minishop_test 数据库
```
以上 OID 仅为示意，不代表你服务器上的真实 OID。

接下来，数据库里面还有表。

例如：
```sql
CREATE TABLE users (
    id BIGINT,
    email TEXT
);
```

PostgreSQL 会为表分配一个内部关系文件标识。

你可以查询：
```sql
SELECT pg_relation_filepath('users');
```

假设结果：`base/16384/16397`

意思就是：
```
PGDATA/
└── base/
    └── 16384/          ← minishop 数据库
        └── 16397       ← users 表对应的主数据文件
```

这就是为什么 PostgreSQL 可以通过 OID 和文件编号，把数据库对象与磁盘文件联系起来。
![[Pasted image 20261206230745.png]]
#### 3. global：整个集群共享的数据
刚才说过：一个数据库集群里面可以有很多数据库。
那么有些信息不属于某一个数据库，而是整个集群共同使用的。

例如：
- 数据库列表
- 数据库用户
- 用户权限信息

这些信息就存放在 `global/` 中的系统数据文件里。

例如：
```sql
SELECT * FROM pg_database;
```
查询整个集群的数据库列表。

```sql
SELECT * FROM pg_roles;
```
查询集群中的角色。

这两个系统视图让你看到集群级别的信息。
注意，`global/` 中还包含重要的控制文件 `pg_control`，用于记录集群状态等关键信息。
#### 4. pg_wal：事务日志
这是 PostgreSQL 非常重要的一个目录。
先理解一个问题：
假设你执行：
```sql
UPDATE users
SET email = 'new@example.com'
WHERE id = 1;
```

PostgreSQL 需要修改磁盘上的数据。
但它不会简单地只修改表文件，然后就结束。
它还需要记录这次修改对应的日志。
这就是 WAL（Write-Ahead Logging，预写日志）。

简单理解：
**先记录修改日志，再把实际的数据页写入磁盘。**
![[Pasted image 20261206231307.png]]**为什么要这样做？**

假设突然断电：
- 数据页可能还没有全部写入磁盘。
- 但已经持久化的 WAL 可以帮助 PostgreSQL 恢复数据。
这也是 immediate 关闭后能够进行崩溃恢复的重要原因。

所以 pg_wal 绝对不能随便删除。
#### 5. 其他几个目录
先不需要深入，只需要知道它们大概负责什么。

|目录|作用|可以怎么理解|
|---|---|---|
|`pg_xact/`|事务提交状态|记录事务是否提交、回滚|
|`pg_multixact/`|多事务状态|处理多个事务共享行锁等情况|
|`pg_stat/`|持久化统计信息|数据库运行统计|
|`pg_stat_tmp/`|临时统计信息|临时统计数据|
|`pg_tblspc/`|表空间链接|指向其他磁盘位置|
|`pg_replslot/`|复制槽|管理复制所需的 WAL 保留|
|`pg_logical/`|逻辑复制相关状态|逻辑解码相关信息|
|`pg_commit_ts/`|提交时间戳|事务提交时间信息|

这些目录以后学习事务、复制、备份、性能优化时会逐渐用到。
#### 6. 表文件为什么会有多个？
先看一个例子：
假设有一张非常大的表：
```
users
```

它的主数据文件可能是：
```
16397
16397.1
16397.2
```
这不是三张表。
而是同一张表的数据被分成了多个文件段（Segment）。
PostgreSQL 默认每个关系文件段最大约 1GB（具体取决于编译时设置）。

另外还有：
```
16397_fsm
16397_vm
```

这两个文件是什么？

| 文件     | 全称             | 作用            |
| ------ | -------------- | ------------- |
| `_fsm` | Free Space Map | 记录数据页中可用空间的信息 |
| `_vm`  | Visibility Map | 记录数据页的可见性信息   |
先简单记忆：
- `_fsm`：帮助 PostgreSQL 找到还有空闲空间的页面。
- `_vm`：帮助 PostgreSQL 判断哪些页面的元组对所有事务都可见，从而辅助优化查询和维护操作。

这两个暂时不用深入。

---

数据目录 `PGDATA`(Debian 系默认 `/var/lib/postgresql/17/main`)的主要内容:

```text
PGDATA/
├── PG_VERSION            # 大版本号文件
├── postgresql.conf       # 主配置文件
├── postgresql.auto.conf  # ALTER SYSTEM 写入的配置(优先级更高)
├── pg_hba.conf           # 客户端认证规则
├── pg_ident.conf         # 操作系统用户 ↔ 数据库用户映射
├── postmaster.pid        # 主进程 PID 与锁文件
├── base/                 # 各数据库的数据文件(每个库一个以 OID 命名的子目录)
├── global/               # 集群共享的系统表(如 pg_database、pg_authid)和 pg_control
├── pg_wal/               # 预写日志 WAL 文件
├── pg_xact/              # 事务提交状态(旧称 pg_clog)
├── pg_multixact/         # 多事务(行锁共享)状态
├── pg_stat/ pg_stat_tmp/ # 统计信息
├── pg_tblspc/            # 表空间的符号链接
├── pg_replslot/          # 复制槽信息
├── pg_logical/           # 逻辑复制/解码相关
└── pg_commit_ts/ pg_subtrans/ pg_snapshots/ pg_twophase/ ...
```

**把它们和实际对象对应起来(动手试)**

```sql
-- 数据目录位置
SHOW data_directory;

-- 某个库的 OID(对应 base/ 下的目录名)
SELECT oid, datname FROM pg_database;

-- 某张表对应的磁盘文件路径(相对 PGDATA)
CREATE TABLE t_demo (id int);
SELECT pg_relation_filepath('t_demo');
-- 结果类似: base/16384/16397
```

要点:
- **一张表(或索引)在磁盘上至少对应一个文件**,单文件超过 1GB 会切成 `.1`、`.2` ……
- 同目录下还有 `_fsm`(空闲空间图)、`_vm`(可见性图)后缀的附属文件(第 21 章详述)。
- **`pg_wal` 与 `base` 绝不能手工删除文件**;磁盘满了请先查复制槽/归档,而不是 `rm`。

---

## 1.5 客户端工具

### 1.5.1 psql(必须熟练)

```bash
psql -h 127.0.0.1 -p 5432 -U postgres -d demo
# 或使用连接串
psql "postgresql://postgres:secret@127.0.0.1:5432/demo?sslmode=prefer"
```

常用环境变量:`PGHOST`、`PGPORT`、`PGUSER`、`PGDATABASE`、`PGPASSWORD`;密码也可放在 `~/.pgpass`(权限 `0600`)。

**常用元命令(以反斜杠开头,是 psql 自带命令,不是 SQL)**

| 命令 | 作用 |
|---|---|
| `\?` / `\h CREATE TABLE` | 元命令帮助 / SQL 语法帮助 |
| `\l` | 列出数据库 |
| `\c dbname` | 切换数据库 |
| `\dn` | 列出 Schema |
| `\dt` / `\dt+` | 列出表(`+` 显示大小等详情) |
| `\d tablename` | 查看表结构、索引、约束 |
| `\di` `\dv` `\ds` `\df` | 索引 / 视图 / 序列 / 函数 |
| `\du` | 角色(用户) |
| `\dx` | 已安装扩展 |
| `\db` | 表空间 |
| `\x` | 切换"纵向显示"(宽表很好用),`\x auto` 自动 |
| `\timing` | 显示每条语句耗时 |
| `\e` | 用外部编辑器编辑上一条 SQL |
| `\i file.sql` | 执行 SQL 文件 |
| `\o file` | 输出结果重定向到文件 |
| `\copy` | 客户端侧的 COPY(第 2、9 章) |
| `\set` / `\echo` | 变量与输出 |
| `\watch 2` | 每 2 秒重复执行上一条语句 |
| `\conninfo` | 当前连接信息 |
| `\q` | 退出 |

**一段完整的体验流程**

```sql
postgres=# \l
postgres=# CREATE DATABASE demo;
postgres=# \c demo
demo=# CREATE TABLE users (id serial PRIMARY KEY, name text, age int);
demo=# INSERT INTO users(name, age) VALUES ('Alice', 30), ('Bob', 25);
demo=# \d users
demo=# \x
demo=# SELECT * FROM users;
demo=# \timing on
demo=# SELECT count(*) FROM users;
```

小技巧:`~/.psqlrc` 可放默认设置,例如

```text
\set QUIET 1
\timing on
\x auto
\pset null '(null)'
\set HISTSIZE 5000
\set QUIET 0
```

`\pset null '(null)'` 能让 `NULL` 与空字符串在显示上区分开,学习阶段非常有用。

### 1.5.2 图形工具

- **pgAdmin**:官方图形管理工具,功能全面
- **DBeaver**:通用数据库客户端,开发人员常用
- **DataGrip / Navicat** 等:商业工具

---

## 1.6 逻辑对象层级

```text
Cluster(集群 = 一个 PGDATA = 一个 postmaster 实例,监听一个端口)
 └── Database(数据库)           ← 连接时必须指定其一,不能跨库查询
      └── Schema(模式 / 命名空间)
           ├── Table / View / Materialized View
           ├── Index / Sequence
           └── Function / Type / Domain / ...
```

要点:
1. 一个**集群**里有多个**数据库**,它们**相互隔离**:一个连接只能访问一个库,不能直接 `SELECT * FROM otherdb.public.t`(需要 FDW 或 dblink)。
2. 一个数据库里有多个 **Schema**,新建库默认带 `public`。
3. **角色(用户)和表空间是集群级**对象,所有数据库共享。
4. 完整表名:`database.schema.table`,但 SQL 中通常只写 `schema.table`。

### 1.6.1 `search_path`

当你写 `SELECT * FROM users` 而不带 schema 时,PG 按 `search_path` 顺序依次查找。

```sql
SHOW search_path;
-- "$user", public

CREATE SCHEMA app;
CREATE TABLE app.orders (id int);

SELECT * FROM orders;           -- ERROR: relation "orders" does not exist
SET search_path TO app, public;
SELECT * FROM orders;           -- OK,在 app 里找到

-- 持久化设置
ALTER DATABASE demo SET search_path = app, public;
ALTER ROLE alice SET search_path = app, public;
```

> 安全提示:不要把不可信用户可写的 schema 放在 `search_path` 前面,否则存在"同名对象劫持"风险。PG 15 起,普通用户默认无权在 `public` 中创建对象。

---

## 1.7 系统目录

系统目录(system catalogs)是 PG 存放**元数据**的普通表,学会查它们就能"自省"整个数据库。

### 1.7.1 `pg_catalog`(PG 专有,最全)

| 系统表/视图 | 内容 |
|---|---|
| `pg_database` | 数据库列表 |
| `pg_namespace` | Schema 列表 |
| `pg_class` | 表、索引、视图、序列等(统称 relation) |
| `pg_attribute` | 列信息 |
| `pg_index` | 索引信息 |
| `pg_constraint` | 约束 |
| `pg_type` | 数据类型 |
| `pg_proc` | 函数、存储过程 |
| `pg_roles` / `pg_authid` | 角色 |
| `pg_settings` | 所有配置参数当前值 |
| `pg_stat_activity` | 当前会话(监控常用) |

```sql
-- 列出 public 下所有普通表
SELECT c.relname, c.relkind, pg_size_pretty(pg_total_relation_size(c.oid)) AS size
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname = 'public' AND c.relkind = 'r'
ORDER BY pg_total_relation_size(c.oid) DESC;

-- 查某个参数的值、来源、是否需重启
SELECT name, setting, unit, context, source
FROM pg_settings
WHERE name IN ('shared_buffers', 'work_mem', 'max_connections');
```

`relkind` 常见取值:`r` 表、`i` 索引、`v` 视图、`m` 物化视图、`S` 序列、`p` 分区表、`f` 外部表。

### 1.7.2 `information_schema`(SQL 标准)

可移植性好,但信息比 `pg_catalog` 少:

```sql
SELECT table_schema, table_name
FROM information_schema.tables
WHERE table_schema NOT IN ('pg_catalog', 'information_schema');

SELECT column_name, data_type, is_nullable
FROM information_schema.columns
WHERE table_name = 'users';
```

> 经验:写跨数据库兼容的工具用 `information_schema`;做 PG 专属的运维、巡检用 `pg_catalog`。

---

## 1.8 本章实践练习

1. 用 Docker 启动 PostgreSQL 17,并用 `psql` 连接。
2. 执行 `SELECT version();`,记录大版本和小版本。
3. 创建数据库 `shop`,切换进去,创建表 `customers(id serial primary key, name text)` 并插入 3 行。
4. 用 `pg_relation_filepath('customers')` 找到表文件,进入容器 `ls -l` 查看其大小;再多插入 1 万行(`generate_series`)后观察文件变化。
5. 创建 schema `sales`,在其中建表 `orders`,通过修改 `search_path` 做到不带前缀也能查询。
6. 查询 `pg_settings` 中 `shared_buffers`、`max_connections` 的值,并说明修改它们是否需要重启(看 `context` 列)。
7. 在 `~/.psqlrc` 中加入 `\pset null '(null)'` 与 `\timing on`,重新进入 psql 验证效果。

**参考答案提示(第 4 题)**

```sql
INSERT INTO customers(name) SELECT 'user_' || g FROM generate_series(1, 10000) g;
SELECT pg_relation_filepath('customers'), pg_size_pretty(pg_relation_size('customers'));
```

---

## 1.9 本章小结

- PG 是开源、标准兼容度高、扩展性强的对象-关系型数据库,支持**事务性 DDL**。
- 版本:`大版本.小版本`;大版本年更、5 年支持;小版本只修 bug,务必保持最新。
- 安装:学习用 Docker,生产用 PGDG 包;`initdb` 创建集群,建议开启 `--data-checksums`。
- 启停:`pg_ctl` / systemd;改配置分 `reload` 与 `restart` 两类。
- 目录:`base` 放数据,`pg_wal` 放日志,`global` 放共享系统表;不要手工动文件。
- 层级:**集群 → 数据库 → Schema → 对象**;角色是集群级;`search_path` 决定无前缀名称的解析。
- 元数据靠 `pg_catalog` 与 `information_schema`;熟练使用 `psql` 元命令能大幅提升效率。

**下一章预告**:SQL 基础与 DDL——动手创建数据库、Schema、表与序列,并彻底搞懂 `NULL`。
