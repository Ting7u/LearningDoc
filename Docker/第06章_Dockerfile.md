# 第 6 章 Dockerfile

> 本章一句话：**Dockerfile 是构建镜像的脚本；指令顺序直接影响缓存命中。**
>
> 说明：示例没有在实际环境中运行过，如有报错请把完整输出贴出来排查。

## 0. 第一个 Dockerfile

```c
// main.c
#include <stdio.h>
int main(void) {
    puts("hello docker");
    return 0;
}
```

```dockerfile
# 文件名：Dockerfile
FROM gcc:14
WORKDIR /src
COPY main.c .
RUN gcc -O2 -o app main.c
CMD ["./app"]
```

```bash
docker build -t hello:1.0 .     # 末尾的 . 是“构建上下文”
docker run --rm hello:1.0       # 输出 hello docker
```

**构建上下文**是发给构建器的目录，`COPY` 只能从这里（或其他阶段、指定的来源）取文件。

---

## 层与缓存

改变文件系统的指令（`RUN`、`COPY`、`ADD`）会产生新层；`CMD`、`ENV` 等主要记录元数据。

缓存规则：某一步发生变化（指令变了，或 `COPY` 的文件内容变了），**它和它后面的步骤都要重做**。

所以要把**不常变的放前面，常变的放后面**：

```dockerfile
# 不好：改一行源码，依赖也要重装
COPY . .
RUN apt-get update && apt-get install -y libcurl4-openssl-dev
RUN make

# 好
RUN apt-get update && apt-get install -y libcurl4-openssl-dev
COPY . .
RUN make
```

---

## 6.1 基础构建指令

### FROM

```dockerfile
FROM debian:bookworm-slim
FROM gcc:14 AS build        # 给阶段起名，后面可引用
```

### WORKDIR

设置后续指令和容器启动时的目录，不存在会自动创建。

```dockerfile
RUN cd /src           # 无效：下一条指令不会留在 /src
WORKDIR /src          # 正确
```

每条 `RUN` 都在新的 shell 里执行，所以 `cd` 带不到下一条。

### COPY

```dockerfile
COPY main.c util.c ./                        # 多个源时，目标以 / 结尾
COPY --from=build /src/app /usr/local/bin/   # 从另一个阶段复制
COPY --chown=1000:1000 config.ini /etc/app/  # 设置属主
COPY --chmod=755 start.sh /start.sh          # 设置权限（需要 BuildKit）
```

### ADD

```dockerfile
ADD rootfs.tar.gz /                     # 本地压缩包会自动解压
ADD https://example.com/file.tar.gz /tmp/   # 从 URL 下载，默认不解压
```

一般用 `COPY`，行为更可预期。确实需要解压或下载时才用 `ADD`。

### RUN

```dockerfile
# 不好：缓存文件已经留在前面的层里，后面删除不减体积
RUN apt-get update
RUN apt-get install -y gcc
RUN rm -rf /var/lib/apt/lists/*

# 好：安装与清理在同一层
RUN apt-get update \
    && apt-get install -y --no-install-recommends gcc libc6-dev \
    && rm -rf /var/lib/apt/lists/*
```

`apt-get update` 和 `install` 写在一起还有一个原因：避免缓存住旧的软件列表。

---

## 6.2 启动指令：CMD 与 ENTRYPOINT

- `ENTRYPOINT`：固定执行哪个程序。
- `CMD`：默认参数（或默认命令），容易被覆盖。

```dockerfile
FROM alpine
ENTRYPOINT ["ping", "-c", "3"]
CMD ["localhost"]
```

```bash
docker run --rm myping              # ping -c 3 localhost
docker run --rm myping 127.0.0.1    # ping -c 3 127.0.0.1（CMD 被替换）
docker run --rm -it --entrypoint sh myping   # 替换 ENTRYPOINT
```

多条 `CMD` 或多条 `ENTRYPOINT`，只有最后一条生效。

---

## 6.3 exec 形式与 shell 形式

```dockerfile
CMD ["./app"]      # exec 形式：app 直接是 1 号进程
CMD ./app          # shell 形式：实际为 /bin/sh -c "./app"
```

```
exec 形式：   PID 1 = app           ← stop 的 SIGTERM 直接到达
shell 形式：  PID 1 = sh → app      ← 信号到了 sh，不一定转给 app
```

有些 shell 在只执行一条简单命令时会直接用该命令替换自己，但不要依赖这一点。

exec 形式要注意：

- 必须用**双引号**（它是 JSON 数组）。
- 不会展开变量：`CMD ["echo", "$HOME"]` 打印的就是 `$HOME`。
- 需要展开变量时，显式调用 shell，并用 `exec` 接管 1 号进程：

```dockerfile
CMD ["sh", "-c", "exec ./app --port \"$PORT\""]
```

另外，shell 形式的 `ENTRYPOINT` 会忽略 `CMD` 和 `docker run` 尾部参数。

---

## 6.4 配置与运行指令

### ENV 与 ARG

```dockerfile
ARG GCC_VERSION=14              # FROM 之前的 ARG 只能直接用在 FROM 里
FROM gcc:${GCC_VERSION}
ARG OPT=-O2                     # 只在构建期有效
ENV APP_MODE=production         # 构建期和运行期都有
WORKDIR /src
COPY main.c .
RUN gcc ${OPT} -o app main.c
```

```bash
docker build --build-arg OPT=-O0 -t hello:debug .
```

**两者都不能放密钥**：它们可能通过 `docker history` 或 `docker inspect` 被看到。构建时需要密钥，用 secret 挂载：

```dockerfile
RUN --mount=type=secret,id=token \
    sh -c 'test -s /run/secrets/token && echo ok'
```

```bash
docker build --secret id=token,src=./token.txt .
```

### EXPOSE

```dockerfile
EXPOSE 8080
```

只是说明“程序监听 8080”。要访问仍需 `-p 8080:8080`（或用 `-P` 把声明的端口映射到随机宿主端口）。

### VOLUME

```dockerfile
RUN mkdir /data && echo init > /data/a.txt    # 保留
VOLUME /data
RUN echo more > /data/b.txt                   # 可能被丢弃
```

传统构建器会丢弃声明之后对该目录的改动，BuildKit 会保留。为了避免差异，**先准备好内容，最后再声明 VOLUME**。

### USER

```dockerfile
RUN useradd -r -u 1000 appuser
USER appuser
```

之后的 `RUN` 和容器启动都用该用户。需要 root 的安装步骤要放在它前面。

### HEALTHCHECK

```dockerfile
FROM nginx:1.27
RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD curl -f http://localhost/ || exit 1
```

状态从 `starting` 变为 `healthy` 或 `unhealthy`，在 `docker ps` 中可见。单纯的 Docker 不会因为 unhealthy 自动重启容器。检查命令必须在镜像里存在。

---

## 6.5 其他指令

```dockerfile
LABEL org.opencontainers.image.version="1.0"     # 元数据
SHELL ["/bin/bash", "-o", "pipefail", "-c"]      # 更换 RUN 用的 shell
STOPSIGNAL SIGINT                                # docker stop 改发 SIGINT
ONBUILD COPY . /app/src                          # 别人 FROM 本镜像时才执行
```

`SHELL` 例子的用途：默认情况下 `false | true` 算成功，开启 `pipefail` 后管道中任一步失败都会让构建失败。前提是镜像里有 bash。

`MAINTAINER` 已弃用，改用 `LABEL`。

---

## 6.6 配套文件与工具

### .dockerignore

放在构建上下文根目录：

```
.git
node_modules
*.o
app
.env
*.pem
```

作用：上下文更小、构建更快，也避免 `COPY . .` 把密钥打进镜像。

### 语法声明与 heredoc

```dockerfile
# syntax=docker/dockerfile:1
FROM debian:bookworm-slim
RUN <<EOF
set -e
apt-get update
apt-get install -y --no-install-recommends ca-certificates
rm -rf /var/lib/apt/lists/*
EOF
```

`# syntax=` 必须放在文件最前面。heredoc 里建议写 `set -e`，否则中间命令失败可能被忽略。

### docker init

```bash
docker init
```

交互式生成 `Dockerfile`、`.dockerignore`、Compose 文件等。可用性和支持的语言模板取决于你的 Docker 版本与安装方式（我不确定各版本的具体情况，请以官方文档为准）。

---

## 6.7 完整示例：多阶段构建

```dockerfile
# syntax=docker/dockerfile:1
FROM gcc:14 AS build
WORKDIR /src
COPY main.c .
RUN gcc -O2 -static -o app main.c

FROM scratch
COPY --from=build /src/app /app
USER 1000
ENTRYPOINT ["/app"]
```

逐行解释：

| 行 | 作用 |
|---|---|
| `# syntax=...` | 指定 Dockerfile 语法版本 |
| `FROM gcc:14 AS build` | 第一阶段，带完整编译工具 |
| `WORKDIR /src` | 切到源码目录 |
| `COPY main.c .` | 复制源码 |
| `RUN gcc ... -static` | 静态链接，运行时不依赖 `.so` |
| `FROM scratch` | 第二阶段，从空白开始 |
| `COPY --from=build` | 只拿走编译结果 |
| `USER 1000` | 非 root 运行；scratch 里没有用户表，所以写数字 |
| `ENTRYPOINT ["/app"]` | 必须用 exec 形式，因为没有 `/bin/sh` |

最终镜像只包含最后一个阶段，编译器和源码都不在里面。

```bash
docker build -t hello:small .
docker run --rm hello:small
docker image ls hello        # 对比 1.0 和 small 的大小
```

限制：

- scratch 里没有 shell，无法 `docker exec ... sh`。
- glibc 静态链接下，域名解析、用户查询等函数（如 `getaddrinfo`）仍可能需要运行时的 glibc 共享库，链接时会有警告。
- 需要 HTTPS 时，还要把 CA 证书复制进去。

---

## 自测

1. 为什么 `RUN cd /src` 之后的指令不在 `/src`？
2. `ENTRYPOINT ["echo"]` 加 `CMD ["a"]`，执行 `docker run 镜像 b` 输出什么？
3. `EXPOSE 80` 后能直接从宿主机端口访问吗？

<details><summary>答案</summary>

1. 每条 `RUN` 是独立的 shell 进程，应使用 `WORKDIR`。
2. `b`。
3. 不会发布端口，需要 `-p` 或 `-P`。

</details>
