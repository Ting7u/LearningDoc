# 第 15 章 生产实践与 CI/CD

> 说明：示例按常规写法编写，**未在本机实际运行**，上线前请先在测试环境验证。`<版本>`、`<...>` 是占位符。

核心思想：**一次构建，到处部署，配置在运行时注入。**

测试环境和生产环境用**同一个镜像**，只换配置：

```bash
docker run -e DB_HOST=test-db myapp:a1b2c3     # 测试
docker run -e DB_HOST=prod-db myapp:a1b2c3     # 生产
```

如果每个环境各构建一次，"测过的"和"上线的"就可能不是同一个东西。

## 15.1 从提交到上线

```
提交代码 ─▶ CI 构建 ─▶ 测试 ─▶ 扫描 ─▶ 推送仓库 ─▶ 部署 ─▶ 健康检查 ─▶ (失败回滚)
```

## 15.2 应用设计要求

下面用一个 Node.js 小服务串起来。

### ① 一个容器一件事，容器无状态

Web、数据库、缓存分开运行。容器随时可能被删掉重建，所以数据放卷或外部服务。

### ② 优雅停机

`docker stop` 先发 SIGTERM，超时（默认 10 秒）后发 SIGKILL。

```js
// server.js
const http = require('node:http');

const server = http.createServer((req, res) => {
  if (req.url === '/health') return res.end('ok');
  res.end(`env: ${process.env.APP_ENV ?? 'dev'}\n`);
});

server.listen(3000, '0.0.0.0');

process.on('SIGTERM', () => {
  console.log('收到 SIGTERM，停止接收新请求');
  server.close(() => process.exit(0));
});
```

```dockerfile
CMD ["node", "server.js"]   # exec 形式：信号直接发给 node
CMD node server.js          # shell 形式：中间多一层 sh，信号可能传不到
```

### ③ 配置与代码分离

数据库地址、开关、密钥从环境变量或 secrets 读取，不写死在代码里（十二要素应用的做法）。

### ④ 完整的 Dockerfile

```dockerfile
FROM node:24-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

FROM node:24-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=deps /app/node_modules ./node_modules
COPY . .
USER node
EXPOSE 3000
HEALTHCHECK --interval=10s --timeout=3s --retries=3 \
  CMD wget -qO- http://127.0.0.1:3000/health || exit 1
CMD ["node", "server.js"]
```

`.dockerignore`：

```
node_modules
.git
.env
secrets
```

### ⑤ 健康检查、重启、限制、日志（见 15.4 的 Compose）

注意：单机 Docker 的重启策略只在**进程退出**时起作用，容器变成 `unhealthy` **不会**自动重启。

## 15.3 持续集成

常见工具：GitHub Actions、GitLab CI、Jenkins。

GitHub Actions 示例，`.github/workflows/ci.yml`：

```yaml
name: ci
on:
  push:
    branches: [main]

permissions:
  contents: read
  packages: write

env:
  IMAGE: ghcr.io/${{ github.repository }}:${{ github.sha }}   # 仓库名须全小写

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - uses: docker/setup-buildx-action@v4

      - name: 构建（先加载到本地）
        uses: docker/build-push-action@v7
        with:
          context: .
          load: true
          tags: ${{ env.IMAGE }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: 冒烟测试
        run: |
          docker run -d --name t "$IMAGE"
          for i in $(seq 1 10); do
            docker exec t wget -qO- http://127.0.0.1:3000/health && exit 0
            sleep 2
          done
          docker logs t
          exit 1

      - name: 扫描
        uses: aquasecurity/trivy-action@<经核实的完整commit SHA>
        with:
          image-ref: ${{ env.IMAGE }}
          severity: HIGH,CRITICAL
          exit-code: '1'

      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: 推送
        run: docker push "$IMAGE"
```

要点：

- 测试和扫描**通过后**才推送。
- 用 commit SHA 当镜像标签，能准确知道线上是哪份代码。
- Action 版本号会更新，使用前到各自仓库确认。`trivy-action` 在 2026 年 3 月遭过供应链攻击（见第 13 章），务必用 commit SHA 固定。

### 在 CI 里用 Docker 的两种方式

| 方式 | 做法 | 风险 |
|---|---|---|
| Docker-in-Docker | 容器里再跑一个守护进程 | 通常需要 `--privileged` |
| 挂载 socket | 复用宿主机守护进程 | 任务实际上能控制宿主机 |

两种都只应运行可信代码。

## 15.4 部署、更新与回滚

单机：Compose + 反向代理（Nginx / Traefik / Caddy）。下面用 Caddy，配置最少。

`compose.yaml`：

```yaml
services:
  app:
    image: ghcr.io/<用户>/<仓库>:${TAG:?请指定 TAG}
    restart: unless-stopped
    environment:
      APP_ENV: production
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:3000/health"]
      interval: 10s
      timeout: 3s
      retries: 3
    deploy:
      resources:
        limits:
          cpus: "1"
          memory: 512M
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  proxy:
    image: caddy:<版本>
    restart: unless-stopped
    ports: ["80:80", "443:443"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
    depends_on:
      app:
        condition: service_healthy

volumes:
  caddy_data:
```

`Caddyfile`：

```
example.com {
    reverse_proxy app:3000
}
```

域名解析到服务器且 80/443 可从公网访问时，Caddy 会自动申请 HTTPS 证书。`app` 不需要对外映射端口。

### 带自动回滚的部署脚本

`deploy.sh`：

```bash
#!/usr/bin/env bash
set -euo pipefail

new="$1"
old="$(cat .current_tag 2>/dev/null || true)"

if TAG="$new" docker compose up -d --wait --wait-timeout 60; then
  echo "$new" > .current_tag
  echo "部署成功：$new"
else
  echo "部署失败"
  if [ -n "$old" ]; then
    echo "回滚到 $old"
    TAG="$old" docker compose up -d --wait
  fi
  exit 1
fi
```

```bash
chmod +x deploy.sh
./deploy.sh <commit-SHA>          # 部署某个版本
```

- `--wait` 会等服务进入运行或健康状态，失败时返回非零。
- 手动回滚就是用旧标签再部署一次。
- 这种单机替换方式会有**短暂中断**。要零停机，需要蓝绿部署或编排系统。
- 回滚镜像**不会回滚数据库结构**，数据库迁移要保持向后兼容。

## 15.5 开发与测试辅助

### Testcontainers

测试时临时启动真实依赖，测完销毁：

```bash
npm install -D testcontainers @testcontainers/postgresql pg
```

```js
// db.test.js
const { test } = require('node:test');
const assert = require('node:assert');
const { PostgreSqlContainer } = require('@testcontainers/postgresql');
const { Client } = require('pg');

test('数据库可查询', async () => {
  const pg = await new PostgreSqlContainer('postgres:17-alpine').start();
  const client = new Client({ connectionString: pg.getConnectionUri() });
  try {
    await client.connect();
    const r = await client.query('SELECT 1 + 1 AS n');
    assert.strictEqual(r.rows[0].n, 2);
  } finally {
    await client.end();
    await pg.stop();
  }
});
```

运行：`node --test`（本机需要可用的 Docker）。

### Dev Containers

把开发环境写进仓库，团队成员打开就一致。`.devcontainer/devcontainer.json`：

```json
{
  "name": "node-app",
  "image": "mcr.microsoft.com/devcontainers/javascript-node:<版本>",
  "forwardPorts": [3000],
  "postCreateCommand": "npm ci"
}
```

在 VS Code 中装 Dev Containers 扩展后，选择 "Reopen in Container"。

## 本章自测

1. 为什么不给测试和生产分别构建镜像？
2. 健康检查失败，`restart: unless-stopped` 会重启容器吗？
3. 为什么不建议用 `latest` 部署？

<details>
<summary>答案</summary>

1. 保证测过的和上线的是同一个产物。
2. 不会，重启策略看进程是否退出。
3. 无法确定线上版本，也难以回滚。

</details>
