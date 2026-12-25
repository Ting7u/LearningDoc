# 第 10 章 Docker Compose

> 示例未在真实环境中实际运行过，若报错请以本机输出和官方文档为准。

## 10.1 Compose 是什么

不用 Compose 时，跑“网站 + 数据库”要手敲一串命令：

```bash
docker network create mynet
docker volume create dbdata
docker run -d --name db --network mynet -e POSTGRES_PASSWORD=secret \
  -v dbdata:/var/lib/postgresql/data postgres:17
docker build -t myweb .
docker run -d --name web --network mynet -p 8080:3000 -e DB_HOST=db myweb
```

Compose 把这些写进一个 `compose.yaml`，之后只需 `docker compose up -d` 和 `docker compose down`。

- 命令是 `docker compose`（中间是空格）。`docker-compose` 是旧写法。
- 当前受支持的是 v2 和 v5，文件开头不用写 `version:`。

## 10.2 第一个 compose.yaml（完整可练习版）

目录结构：

```text
demo/
├── compose.yaml
├── Dockerfile
├── server.js
└── .env
```

`server.js`（不装任何依赖，只测试能否连上数据库端口）：

```js
const http = require('node:http');
const net = require('node:net');

http.createServer((req, res) => {
  const sock = net.connect(5432, process.env.DB_HOST);
  sock.on('connect', () => { res.end('db reachable\n'); sock.end(); });
  sock.on('error', (e) => { res.statusCode = 500; res.end(e.message + '\n'); });
}).listen(3000);
```

`Dockerfile`：

```dockerfile
FROM node:24-alpine
WORKDIR /app
COPY server.js .
CMD ["node", "--watch", "server.js"]
```

`.env`（不要提交到 Git）：

```ini
DB_PASSWORD=change-me
```

`compose.yaml`：

```yaml
services:
  web:
    build: .                      # 用当前目录的 Dockerfile 构建
    ports: ["8080:3000"]          # 宿主机端口:容器端口
    environment:
      DB_HOST: db                 # 服务名就是主机名
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - dbdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 10

volumes:
  dbdata:
```

运行：

```bash
docker compose up -d --build
docker compose ps
curl http://localhost:8080      # 预期：db reachable
docker compose down
```

三个要点：

1. Compose 会自动建一个默认网络，同一项目的服务可用**服务名**互相访问。
2. `db` 没有写 `ports`，宿主机访问不到它，但 `web` 可以。
3. 命名卷 `dbdata` 在 `down` 之后仍保留。

### Postgres 18 的区别

18 起镜像的 `PGDATA` 变为 `/var/lib/postgresql/18/docker`，卷应挂到上一级：

```yaml
  db:
    image: postgres:18
    volumes:
      - dbdata18:/var/lib/postgresql   # 不再是 .../data
```

（同时要在顶层 `volumes:` 里声明 `dbdata18`。）17 的旧数据不能直接给 18 用，需要做大版本升级（`pg_upgrade` 或导出再导入）。

## 10.3 文件结构

顶层元素：

| 元素 | 作用 |
|---|---|
| `name` | 项目名 |
| `services` | 各个服务（容器） |
| `networks` | 网络 |
| `volumes` | 命名卷 |
| `configs` | 配置文件 |
| `secrets` | 敏感数据 |

服务常用键：

| 键 | 含义 |
|---|---|
| `image` / `build` | 用现成镜像 / 自己构建 |
| `command` / `entrypoint` | 覆盖镜像的 CMD / ENTRYPOINT |
| `env_file` | 从文件注入环境变量 |
| `ports` / `volumes` / `networks` | 端口、挂载、网络 |
| `restart` | 重启策略，如 `unless-stopped` |
| `healthcheck` / `depends_on` | 健康检查、依赖 |
| `deploy.resources` | 资源限制（见第 12 章） |

网络隔离与 secrets 的例子（片段）：

```yaml
services:
  nginx:
    image: nginx
    networks: [front]
  web:
    build: .
    networks: [front, back]
  db:
    image: postgres:17
    networks: [back]              # nginx 访问不到 db
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_password]

networks:
  front:
  back:

secrets:
  db_password:
    file: ./db_password.txt
```

## 10.4 变量与环境

| | `.env` | `env_file` |
|---|---|---|
| 用途 | 替换 compose.yaml 里的 `${...}` | 把变量放进容器 |
| 是否自动进容器 | 否 | 是 |

```ini
# .env
TAG=17
```

```ini
# app.env
LOG_LEVEL=debug
```

```yaml
services:
  db:
    image: postgres:${TAG}     # 来自 .env
  web:
    build: .
    env_file: app.env          # 容器里能读到 LOG_LEVEL
```

常用插值写法：

- `${TAG:-17}`：未设置或为空时用 17。
- `${DB_PASSWORD:?请设置密码}`：未设置或为空时直接报错。
- `$$`：表示一个字面量 `$`。

Shell 里已 `export` 的同名变量优先于 `.env`。

## 10.5 常用命令

```bash
docker compose up -d              # 后台启动
docker compose up -d --build      # 先重新构建
docker compose ps                 # 查看状态
docker compose logs -f web        # 跟踪日志
docker compose exec db psql -U postgres   # 进入运行中的容器执行
docker compose run --rm web node -v       # 起一个一次性新容器
docker compose build
docker compose pull
docker compose config             # 查看插值、合并后的最终配置
docker compose down               # 删除容器和网络，保留命名卷
docker compose down -v            # 连卷一起删，数据库数据会丢失
```

注意：`config` 的输出会包含插值后的密码，不要随手贴出去。

## 10.6 启动顺序与就绪

“容器启动了”不等于“数据库能接受连接了”。

| `condition` | 含义 |
|---|---|
| `service_started` | 只要已启动（短写法的默认行为） |
| `service_healthy` | 健康检查通过 |
| `service_completed_successfully` | 依赖任务成功退出，适合数据库迁移 |

```yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U postgres"]
      interval: 5s
      retries: 10
  migrate:
    image: postgres:17
    command: psql -h db -U postgres -c "CREATE TABLE IF NOT EXISTS t(id int)"
    environment:
      PGPASSWORD: ${DB_PASSWORD}
    depends_on:
      db: { condition: service_healthy }
  web:
    build: .
    depends_on:
      migrate: { condition: service_completed_successfully }
```

`-h 127.0.0.1` 的原因：首次初始化时镜像会先起一个只监听本地套接字的临时服务器，走 TCP 检查可避免过早判为健康。

`depends_on` 主要管启动阶段，应用自身仍应有断线重连。

## 10.7 进阶用法

### 多文件合并

`compose.override.yaml` 会被自动合并到 `compose.yaml` 上，适合放开发配置：

```yaml
services:
  web:
    environment:
      LOG_LEVEL: debug
```

指定其他文件（后者覆盖前者）：

```bash
docker compose -f compose.yaml -f compose.prod.yaml up -d
```

### profiles：按需启动

```yaml
services:
  adminer:
    image: adminer
    ports: ["8081:8080"]
    profiles: ["debug"]
```

```bash
docker compose --profile debug up -d
```

### extends：复用服务定义

```yaml
services:
  worker:
    extends:
      file: common.yaml
      service: base
    command: node worker.js
```

### include：引入另一个 compose 文件

```yaml
include:
  - ./monitoring/compose.yaml
```

### 项目名

默认取目录名，用于给容器、网络、卷加前缀。可用 `-p` 指定，从而在一台机器上跑两套：

```bash
docker compose -p test up -d
```

（两套的宿主机端口不能冲突。）

### 扩缩

固定写 `"8080:3000"` 时，多个副本会抢同一端口。改为只写容器端口：

```yaml
    ports: ["3000"]      # 宿主机端口随机分配
```

```bash
docker compose up -d --scale web=3
docker compose ps        # 查看各自分到的端口
```

### watch：开发热更新

```yaml
services:
  web:
    build: .
    develop:
      watch:
        - action: sync            # 把改动同步进容器
          path: ./server.js
          target: /app/server.js
        - action: rebuild         # 重新构建镜像
          path: ./Dockerfile
```

```bash
docker compose watch
```

## 练习

1. 写入一张表，执行 `down` 再 `up`，确认数据还在；换成 `down -v` 再试。
2. 删掉 `healthcheck` 和 `condition`，观察启动过程有何不同。
3. 用 `docker compose config` 查看 `.env` 是否生效。
