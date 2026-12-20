# 第1章　Linux 概述

> 本章目标：搞清楚 Linux 是什么、从哪来、由哪些部分组成，以及为什么它的设计长成现在这个样子。读完应能回答："我说的 Linux，到底指内核还是整套系统？"

---

## 1.1 Unix 历史

### 1.1.1 起点：贝尔实验室

| 年份 | 事件 |
|------|------|
| 1964 | MIT、GE、贝尔实验室合作开发 **Multics**（多用户分时系统），目标宏大、过于复杂 |
| 1969 | 贝尔实验室退出 Multics。**Ken Thompson**、**Dennis Ritchie** 等在一台闲置的 PDP-7 上写出最早的 Unix（汇编） |
| 1973 | Unix 内核用 **C 语言**重写——这是 C 与 Unix 深度绑定的开始，也使 Unix 具备可移植性 |
| 1970s | AT&T 因反垄断协议不能做计算机业务，Unix 以低价授权给大学，催生 **BSD**（加州大学伯克利分校） |
| 1980s | Unix 商业化，分裂为 System V（AT&T 系）与 BSD 两大分支，以及 Solaris、AIX、HP-UX 等商业版本 |
| 1991 | Linus Torvalds 发布 Linux 内核 0.01 |

> 对 C 学习者的意义：你学的 C 语言和 Unix 是"共生"的。Linux 的系统调用接口（`open`、`read`、`fork`……）本质就是一组 C 函数。

### 1.1.2 POSIX 标准

Unix 分裂后，各家系统接口不一致，程序难以移植。IEEE 制定了 **POSIX**（Portable Operating System Interface）标准，规定：

- 系统调用与 C 库接口（如 `open()`、`fork()`）
- Shell 与常用工具的行为（如 `ls`、`grep` 的选项）

Linux 严格说**不是** Unix（没有 Unix 商标认证，也不含 AT&T 代码），但它**遵循 POSIX**，行为上是"类 Unix（Unix-like）"系统。

---

## 1.2 GNU 项目

### 1.2.1 起因

1983 年，**Richard Stallman** 发起 GNU 项目（GNU's Not Unix，递归缩写），目标：**写一套完全自由的类 Unix 系统**。1985 年成立自由软件基金会（FSF）。

### 1.2.2 GNU 已经完成的部分

到 1990 年前后，GNU 几乎做完了除内核外的所有关键组件：

| 组件 | 说明 |
|------|------|
| `gcc` | C 编译器（GNU Compiler Collection） |
| `glibc` | C 标准库，几乎所有程序都依赖它 |
| `bash` | Shell |
| `binutils` | 汇编器 `as`、链接器 `ld`、`objdump` 等 |
| `coreutils` | `ls`、`cp`、`mv`、`cat`、`rm` 等基础命令 |
| `make`、`gdb`、`emacs`、`grep`、`sed`、`awk`…… | 开发与文本处理工具 |

缺的只有内核：GNU 自己的内核 **Hurd** 进展缓慢。

### 1.2.3 四项自由（Free Software 的定义）

- 自由 0：为任何目的运行程序
- 自由 1：研究并修改源码
- 自由 2：再发布副本
- 自由 3：发布修改后的版本

> 注意：free 指"自由（freedom）"，不是"免费（gratis）"。

---

## 1.3 Linux 内核的诞生

1991 年 8 月，芬兰赫尔辛基大学学生 **Linus Torvalds** 在 comp.os.minix 新闻组发帖，说自己在做一个"只是兴趣、不会像 GNU 那么大、很专业"的免费操作系统。同年 9 月发布 0.01 版。

关键事实：

1. Linux 最初只是一个**内核**（kernel）。
2. 1992 年起采用 **GPLv2** 协议，使其能与 GNU 工具结合。
3. **GNU 工具 + Linux 内核 = 完整可用的系统**。因此 FSF 主张称作 "GNU/Linux"。
4. 开发模式：邮件列表 + Git（Git 也是 Linus 在 2005 年为管理内核而写的）。

### 内核做什么？

```
        用户程序 (bash, nginx, python...)
              │   系统调用 (syscall)
  ┌───────────▼────────────┐
  │        Linux 内核        │
  │ 进程调度 │ 内存管理      │
  │ 文件系统 │ 网络协议栈     │
  │ 设备驱动 │ 安全/权限      │
  └───────────┬────────────┘
              │
           硬件 (CPU / 内存 / 磁盘 / 网卡)
```

### 动手看看

```bash
uname -r          # 当前内核版本，如 6.8.0-45-generic
uname -a          # 内核名、主机名、版本、架构等完整信息
cat /proc/version # 内核版本与编译信息
```

内核版本号形如 `6.8.0`：主版本.次版本.修订号。现代内核采用"滚动式"版本，没有以前"奇数=开发版、偶数=稳定版"的约定。另外，每年指定若干 **LTS（长期支持）** 内核，供发行版选用。

---

## 1.4 内核 vs 发行版

### 1.4.1 概念区分

| | 内核（Kernel） | 发行版（Distribution） |
|---|---|---|
| 是什么 | 一个程序，管理硬件与资源 | 内核 + 用户空间软件 + 包管理器 + 安装器 + 默认配置 |
| 谁开发 | Linus 与全球贡献者，统一的上游 | Ubuntu、Red Hat、Debian 等各自组织 |
| 数量 | 一个（kernel.org） | 数百个 |

**类比**：内核是汽车发动机；发行版是整辆汽车（加上底盘、车身、内饰、售后）。

### 1.4.2 一个发行版包含什么

1. Linux 内核（通常加了发行版自己的补丁/配置）
2. C 库（glibc 或 musl）
3. 基础工具（coreutils、bash 等）
4. init 系统（多数用 systemd）
5. 包管理器（apt、dnf、pacman、apk……）
6. 软件仓库（几万个预编译软件包）
7. 桌面环境（可选：GNOME、KDE……）
8. 安装程序、默认配置、发布与安全更新策略

### 1.4.3 动手：看你的系统是哪个发行版

```bash
cat /etc/os-release
# NAME="Ubuntu"
# VERSION="22.04.4 LTS (Jammy Jellyfish)"
# ID=ubuntu
# ID_LIKE=debian

lsb_release -a     # 部分系统需要额外安装
hostnamectl        # 同时显示发行版、内核、虚拟化类型
```

`ID_LIKE` 字段很有用：它告诉你"这个发行版源自谁"，比如 Ubuntu 的 `ID_LIKE=debian`，Rocky 的 `ID_LIKE="rhel centos fedora"`。

---

## 1.5 主流发行版谱系

```
Debian ─┬─ Ubuntu ─┬─ Linux Mint
        │          └─ Pop!_OS、elementary OS ...
        └─ Kali、Raspberry Pi OS ...

Red Hat ─┬─ Fedora（上游，新特性先在这里）
         ├─ RHEL（商业版）
         └─ Rocky / AlmaLinux / CentOS Stream（RHEL 兼容）

Arch ──── Manjaro、EndeavourOS ...

SUSE ──── openSUSE (Leap / Tumbleweed)、SLES

独立 ──── Alpine、Gentoo、Slackware、NixOS、Void
```

| 系统 | 包格式 / 包管理器 | 特点 | 典型场景 |
|------|-------------------|------|----------|
| **Debian 系**（Debian、Ubuntu） | `.deb` / `apt`、`dpkg` | 稳定、软件多、文档丰富 | 服务器、桌面、新手首选 |
| **Red Hat 系**（RHEL、Fedora、Rocky、Alma） | `.rpm` / `dnf`、`yum`、`rpm` | 企业级、长期支持、SELinux 默认启用 | 企业服务器 |
| **Arch 系**（Arch、Manjaro） | `pacman`（`.pkg.tar.zst`） | 滚动更新、极简、Wiki 极好 | 想深入理解系统的用户 |
| **SUSE 系**（openSUSE、SLES） | `.rpm` / `zypper` | YaST 管理工具、欧洲企业多 | 企业、SAP 环境 |
| **Alpine** | `apk` | 体积极小（镜像约 5 MB），用 **musl libc** 和 **BusyBox** | 容器基础镜像 |

### 例子：同一件事——安装 `curl`

```bash
# Debian / Ubuntu
sudo apt update && sudo apt install curl

# RHEL / Fedora / Rocky
sudo dnf install curl

# Arch
sudo pacman -S curl

# openSUSE
sudo zypper install curl

# Alpine
apk add curl
```

### 怎么选？

- 学习、通用：**Ubuntu / Debian**（资料最多）
- 想练企业环境：**Rocky / Alma**
- 容器镜像：**Alpine**（注意 musl 与 glibc 有兼容差异，C 程序可能行为不同）
- 想了解底层：**Arch**

> 本教程的命令默认以 Debian/Ubuntu 为例，必要处会标注其他发行版差异。

---

## 1.6 Unix 哲学

由 Doug McIlroy（管道的发明者）、Ken Thompson 等总结，核心几条：

1. **一个程序只做一件事，并把它做好。**
2. **程序之间能协同工作**：一个程序的输出是另一个程序的输入。
3. **使用文本流作为通用接口**，因为这是最通用的。
4. 小即是美；组合优于庞大。
5. 尽早建立原型，宁可用工具而不是人工去完成繁重工作。

### 例子：统计日志中访问量最高的 5 个 IP

没有"统计 IP 排行"的专用命令，但可以用小工具拼出来：

```bash
cat access.log \
  | awk '{print $1}' \   # 取第一列（IP）
  | sort \               # 排序，让相同 IP 相邻
  | uniq -c \            # 去重并计数
  | sort -rn \           # 按计数倒序
  | head -5              # 取前 5
```

每个命令各司其职，通过 `|`（管道）连接。这就是"组合"的威力。

---

## 1.7 "一切皆文件"

Linux（继承自 Unix）把许多不同的资源抽象成**文件**，用统一的 `open / read / write / close` 操作：

| 资源 | 在文件系统中的表现 |
|------|-------------------|
| 普通数据 | `/home/me/a.txt` |
| 目录 | 一种特殊文件，内容是"名字→inode"的表 |
| 硬件设备 | `/dev/sda`（磁盘）、`/dev/tty`（终端）、`/dev/null`（黑洞） |
| 内核状态 | `/proc/cpuinfo`、`/proc/meminfo`、`/sys/...` |
| 进程间通信 | 管道、socket 文件 |
| 标准输入输出 | 文件描述符 0、1、2 |

> 严格说"一切皆文件"是一种**设计理念**，并非绝对（例如网卡没有 `/dev/eth0` 这样的设备文件，网络接口通过 socket API 访问）。更准确的说法是"一切皆文件描述符/一切可用文件式接口访问"。

### 动手体验

```bash
# 1. 读取"CPU信息文件"——其实是内核实时生成的
head -n 5 /proc/cpuinfo

# 2. 向黑洞设备写数据，被丢弃
echo "hello" > /dev/null

# 3. 从随机数设备读 8 字节并十六进制显示
head -c 8 /dev/urandom | xxd

# 4. 把一个文件当成设备读（读磁盘前 512 字节，需 root；仅读取，安全）
sudo head -c 512 /dev/sda | xxd | head

# 5. 看当前 shell 打开了哪些"文件"
ls -l /proc/$$/fd
# 0 -> /dev/pts/0   (stdin)
# 1 -> /dev/pts/0   (stdout)
# 2 -> /dev/pts/0   (stderr)
```

C 程序视角：读键盘和读文件，调用的是同一个 `read()`：

```c
#include <unistd.h>
#include <fcntl.h>

int main(void) {
    char buf[64];
    ssize_t n = read(0, buf, sizeof buf);      // 0 = 标准输入（键盘/管道/文件皆可）
    write(1, buf, n);                          // 1 = 标准输出
    return 0;
}
```

```bash
./a.out                   # 从键盘读
./a.out < /etc/hostname   # 从文件读，程序一行不用改
echo hi | ./a.out         # 从管道读
```

---

## 1.8 开源协议

### 1.8.1 常见协议对比

| 协议 | 类型 | 要点 | 代表项目 |
|------|------|------|----------|
| **GPLv2** | 强 Copyleft | 分发衍生作品必须同样以 GPL 开源 | Linux 内核（仅 v2） |
| **GPLv3** | 强 Copyleft | 增加专利条款、反"Tivo 化"（禁止用硬件锁阻止用户运行修改版） | GCC、Bash |
| **LGPL** | 弱 Copyleft | 动态链接库时，使用者的程序可以闭源，但对库本身的修改须开源 | glibc |
| **AGPL** | 网络 Copyleft | 通过网络提供服务也算"分发"，需公开源码 | MongoDB（旧版）等 |
| **MIT** | 宽松 | 几乎无限制，保留版权声明即可 | Node.js、React |
| **BSD（2/3 条款）** | 宽松 | 类似 MIT | FreeBSD |
| **Apache 2.0** | 宽松 | 含明确专利授权 | Kubernetes、Android 的大部分 |

### 1.8.2 Copyleft 是什么

"Copyleft"是对 Copyright 的反向利用：用版权法保证**自由会被传递下去**。你可以随便用 GPL 代码，但你分发的衍生品也必须是 GPL。

### 1.8.3 例子

- 你写了一个**静态链接**了 GPL 库的程序并对外发布 → 你的程序须以 GPL 发布。
- 你写了一个**动态链接** glibc（LGPL）的闭源程序 → 允许，这就是为什么商业软件能在 Linux 上运行。
- 内核模块是否必须 GPL？有争议；内核用 `EXPORT_SYMBOL_GPL` 限制部分接口只给 GPL 模块使用。

> ⚠ 以上仅为技术学习层面的概述，不构成法律意见。实际商业使用请咨询专业律师并阅读协议原文。

### 动手：查看软件的许可证

```bash
# Debian/Ubuntu：每个包都带版权文件
less /usr/share/doc/bash/copyright

# 查看内核模块许可证
modinfo ext4 | grep -i license
# license:        GPL
```

---

## 本章小结

1. Unix 诞生于贝尔实验室，与 C 语言共同成长；POSIX 是它的"标准化接口"。
2. GNU 提供了几乎全部用户态工具，Linux 提供了内核；两者结合才是常说的"Linux 系统"。
3. **内核 ≠ 发行版**：发行版 = 内核 + 工具 + 包管理 + 默认配置。
4. 发行版主要有 Debian、Red Hat、Arch、SUSE、Alpine 几条脉络，最大区别在**包管理器和发布策略**。
5. Unix 哲学：小工具 + 文本流 + 组合；"一切皆文件"让统一接口成为可能。
6. 开源协议决定你**能怎么用、怎么分发**：GPL 传染，LGPL 折中，MIT/BSD/Apache 宽松。

## 练习

1. 运行 `uname -r` 和 `cat /etc/os-release`，分别写出你的内核版本和发行版名称，并说明二者为什么不同。
2. 用管道统计 `/etc/passwd` 中每种登录 shell（最后一列）各有多少用户。（提示：`cut -d: -f7 | sort | uniq -c`）
3. 执行 `ls -l /proc/self/fd`，解释每一行的含义。
4. 查一查：为什么 Alpine 镜像小，但某些 C 程序在 Alpine 上会出现与 Ubuntu 不同的行为？（提示：musl vs glibc）
5. 用 `modinfo` 查看三个内核模块的许可证，思考：内核为什么需要 `GPL` 标注？
