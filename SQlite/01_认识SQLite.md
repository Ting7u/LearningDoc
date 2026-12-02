# 阶段 0：认识 SQLite

> **本章目标**：装好 `sqlite3`，创建并打开一个 `.db` 文件，会用常用点命令。

---

## 1. SQLite 是什么

SQLite 是一个**嵌入式、无服务器（serverless）、零配置、单文件**的关系型数据库引擎。

| 关键词 | 含义 |
|---|---|
| 嵌入式 | 它是一个**库**，直接链接进你的程序（Python、C、手机 App 等），不是一个独立运行的软件 |
| 无服务器 | 没有后台数据库进程，程序直接读写磁盘上的数据库文件 |
| 零配置 | 不用安装服务、不用建用户、不用改配置文件，开箱即用 |
| 单文件 | 整个数据库（表、索引、数据）都在**一个文件**里，复制这个文件就等于备份 |
| 公有领域 | SQLite 官方将其置于公有领域（public domain），可自由使用 |

**一个直观的比喻**：MySQL 像一家**餐厅**，你要去前台（服务进程）点菜，由厨房（服务进程）做好端给你；SQLite 像一本**账本**，你自己拿起来直接翻、直接记。

---

## 2. 与 MySQL / PostgreSQL 的架构差异

```
MySQL / PostgreSQL（客户端-服务器架构）：

  你的程序 ──网络/Socket──▶ 数据库服务进程 ──▶ 数据文件
                            (独立运行、管理连接、权限、并发)

SQLite（嵌入式架构）：

  你的程序（内含 SQLite 库）──直接读写──▶ xxx.db 文件
```

具体差异：

| 对比项 | MySQL / PostgreSQL | SQLite |
|---|---|---|
| 是否需要服务进程 | 需要 | 不需要 |
| 访问方式 | 通过网络连接 | 直接读写本地文件 |
| 用户与权限 | 有 `GRANT` 等细粒度权限 | 没有用户体系（权限靠操作系统文件权限） |
| 部署 | 需要安装、配置、维护 | 一个库或一个可执行文件 |
| 数据位置 | 服务器管理的数据目录 | 你指定的单个文件 |

---

## 3. 适用与不适用场景

### 适用

- **移动端和桌面应用的本地存储**：App 里存用户设置、缓存、离线数据
- **浏览器和嵌入式设备**：资源有限，不能跑一个完整数据库服务
- **小中型网站**：访问量不大、写入不频繁的站点
- **测试**：单元测试里用一个临时 `.db` 或内存数据库，快且不需要搭环境
- **数据分析中转**：把 CSV 导入 SQLite，用 SQL 快速筛选、汇总
- **文件格式替代**：用一个 `.db` 文件代替一堆零散的 JSON/CSV 作为应用的数据文件

### 不适用

- **高并发写入**：SQLite 同一时刻只允许一个写事务（读可以并发）。写多的场景会排队
- **多机网络访问**：多台机器同时通过网络访问同一个文件，不是它的设计目标，网络文件系统上的文件锁也不可靠
- **需要细粒度用户权限**：它没有用户、角色、`GRANT`

> 说明：以上场景划分是业界通行的使用建议。「小中型网站」具体能扛多大流量，取决于读写比例和硬件，没有一个统一的数字，需要你按实际情况测试。

---

## 4. 安装 sqlite3 命令行 shell

`sqlite3` 是官方提供的命令行工具，用来交互式执行 SQL。

**macOS**：系统一般自带。

**Linux（Debian/Ubuntu）**：
```bash
sudo apt install sqlite3
```

**Windows**：到 SQLite 官网下载页（sqlite.org/download.html）下载 `sqlite-tools` 压缩包，解压后把 `sqlite3.exe` 所在目录加入系统 `PATH`。

**验证安装**：
```bash
sqlite3 --version
```
能打印出版本号就成功了。版本号后面会很有用（比如 `STRICT` 表要求 3.37.0+，见阶段 1）。

---

## 5. 创建并打开数据库文件

### 5.1 命令行直接指定文件

```bash
sqlite3 school.db
```

- 如果 `school.db` **不存在**，SQLite 会准备创建它（通常在你第一次真正写入内容时才落盘生成文件）
- 如果**已存在**，就直接打开
- 进入后会看到提示符 `sqlite>`

不带文件名运行 `sqlite3`，则打开一个**临时内存数据库**，退出后数据丢失。这时可以用 `.open` 切换到文件。

### 5.2 在 shell 里用 `.open`

```
sqlite> .open school.db
```

### 5.3 第一次写入，确认文件生成

```sql
sqlite> CREATE TABLE hello(id INTEGER, msg TEXT);
sqlite> INSERT INTO hello VALUES (1, 'hi sqlite');
sqlite> SELECT * FROM hello;
1|hi sqlite
sqlite> .quit
```

退出后在当前目录 `ls`，就能看到 `school.db`。**这个文件就是你的整个数据库。**

---

## 6. 点命令（dot commands）详解

点命令是 `sqlite3` shell **自己的命令**，不是 SQL。两个关键区别：

1. 以 `.` 开头
2. **不需要分号结尾**（SQL 语句才需要 `;`）

`.help` 可以列出全部点命令。下面是常用的：

### `.open 文件名`：打开/创建数据库

```
sqlite> .open school.db
```

### `.tables`：列出所有表

```
sqlite> .tables
hello
```

### `.schema [表名]`：查看建表语句

```
sqlite> .schema hello
CREATE TABLE hello(id INTEGER, msg TEXT);
```

不带表名则显示所有表的建表语句。这是**查看表结构**最常用的方式。

### `.headers on`：查询结果显示列名

默认查询结果不显示列名，开启后更易读。

```
sqlite> .headers on
sqlite> SELECT * FROM hello;
id|msg
1|hi sqlite
```

### `.mode 模式`：设置输出格式

常见模式（具体支持列表以 `.help` 为准，不同版本可能略有差异）：

| 模式 | 效果 |
|---|---|
| `list` | 默认，用 `|` 分隔 |
| `csv` | 逗号分隔 |
| `column` | 对齐成列 |
| `table` | 带边框的表格 |
| `markdown` | Markdown 表格 |
| `json` | JSON 数组 |

示例：
```
sqlite> .headers on
sqlite> .mode column
sqlite> SELECT * FROM hello;
id  msg      
--  ---------
1   hi sqlite
```
（以上为示意，具体对齐宽度因版本而异。）

> 日常推荐组合：`.headers on` + `.mode column`（或 `.mode table`）。

### `.import 文件 表名`：导入 CSV

假设有 `students.csv`：
```
id,name,age
1,Alice,20
2,Bob,21
```

```
sqlite> .mode csv
sqlite> .import students.csv students
sqlite> SELECT * FROM students;
```

注意两个行为：
- 如果 `students` 表**不存在**：SQLite 会自动创建，并**把第一行当作列名**，列类型默认为 TEXT
- 如果表**已存在**：第一行也会被当作数据插入。此时应跳过表头：
  ```
  .import --skip 1 students.csv students
  ```

> `.import` 的选项在不同版本中可能有差别，遇到报错请以 `.help import` 的输出为准。

### `.dump`：导出为 SQL 文本

把整个数据库导出为一系列 SQL 语句（建表 + 插入），常用于备份和迁移。

```
sqlite> .dump
PRAGMA foreign_keys=OFF;
BEGIN TRANSACTION;
CREATE TABLE hello(id INTEGER, msg TEXT);
INSERT INTO hello VALUES(1,'hi sqlite');
COMMIT;
```

导出到文件：
```
sqlite> .output backup.sql
sqlite> .dump
sqlite> .output stdout
```
（`.output stdout` 用于把输出切换回屏幕。）

用备份恢复：
```bash
sqlite3 new.db < backup.sql
```

### `.quit`：退出

也可以用 `.exit`，或在类 Unix 系统按 `Ctrl+D`。

---

## 7. 常见小坑

| 现象 | 原因 / 解决 |
|---|---|
| 提示符变成 `...>` 不执行 | SQL 语句缺少结尾的 `;`，补上分号回车即可 |
| 点命令后面加了分号报怪错 | 点命令不需要分号 |
| 查询结果没有列名 | 先执行 `.headers on` |
| 改了设置下次进来又没了 | `.headers`、`.mode` 是会话级设置，退出即失效；想永久生效需要写进配置文件（`~/.sqliterc`），细节可自行查阅官方文档 |

---

## 8. 本章练习

1. 运行 `sqlite3 --version`，记下版本号。
2. 执行 `sqlite3 practice.db`，建一张表 `notes(id INTEGER, content TEXT)`，插入两行数据。
3. 用 `.tables` 和 `.schema notes` 查看结果。
4. 开启 `.headers on` 和 `.mode column`，再查询 `notes`。
5. 用 `.output` + `.dump` 导出成 `notes_backup.sql`，然后退出，用 `sqlite3 restored.db < notes_backup.sql` 恢复，验证数据一致。

---

## 本章小结

- SQLite = 嵌入式 + 无服务器 + 零配置 + 单文件
- 它适合本地存储、小型应用、测试和分析；不适合高并发写入、多机网络访问、细粒度权限
- 工具是 `sqlite3` shell，点命令不加分号：`.open` `.tables` `.schema` `.headers on` `.mode` `.import` `.dump` `.quit`
- 你已经可以创建、打开 `.db` 文件，进入下一阶段学习 SQL 本身
