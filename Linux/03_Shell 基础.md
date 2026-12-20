# 第3章　Shell 基础

> 本章目标：理解 Shell 是什么、命令如何被解析和执行，掌握变量、引号、通配符、展开与退出码。这些是后面所有脚本和命令行操作的地基——**很多"奇怪的 bug"都来自对引号与展开顺序的误解**。

---

## 3.1 Shell 是什么

Shell 是一个**命令解释器**：读取你输入的一行文本，解析、展开，然后调用内核启动程序。

```
你 ──输入──▶ Shell ──fork+exec──▶ 程序 ──系统调用──▶ 内核
                ▲                       │
                └────── 退出码 ◀─────────┘
```

Shell 本身也是一个普通用户态程序，**不是内核的一部分**。

### 3.1.1 Shell 种类

| Shell | 特点 | 常见场景 |
|-------|------|----------|
| **sh** | POSIX 规范的最小 shell | 脚本可移植性的基准 |
| **bash** | 最普及，兼容 sh 并有扩展（数组、`[[ ]]` 等） | 多数发行版默认交互 shell |
| **dash** | 极轻量、快、只支持 POSIX | Debian/Ubuntu 的 `/bin/sh` 指向它 |
| **zsh** | 补全和主题强大（配合 Oh My Zsh） | macOS 默认，桌面用户 |
| **fish** | 开箱即用的自动建议与高亮，**语法不兼容 POSIX** | 交互体验优先 |

```bash
echo $SHELL            # 你的登录 shell（来自 /etc/passwd）
echo $0                # 当前正在运行的 shell
cat /etc/shells        # 系统允许的登录 shell 列表
ls -l /bin/sh          # Ubuntu 上通常 -> dash
chsh -s /bin/zsh       # 更改登录 shell
```

> **陷阱**：脚本第一行 `#!/bin/sh` 时，会用 dash 解释执行，此时 bash 特有的语法（如 `[[ ]]`、数组、`<<<`）会报错。需要 bash 特性就写 `#!/bin/bash`。

### 3.1.2 交互式 vs 非交互式、登录 vs 非登录

- **交互式**：读取键盘输入的终端
- **非交互式**：执行脚本
- **登录 shell**：登录时启动的（SSH 登录、`su -`、`bash -l`）
- **非登录 shell**：在已登录的桌面中再打开的终端、`bash` 直接启动

这些会影响读取**哪些启动文件**（见 3.4）。

---

## 3.2 命令结构

```
命令   [选项]   [参数]
ls     -l -a    /etc
```

### 3.2.1 选项的风格

| 风格 | 例子 | 说明 |
|------|------|------|
| 短选项 | `-l`、`-a` | 单字符，可合并：`-la` |
| 长选项 | `--all`、`--human-readable` | GNU 风格，可读性好 |
| 带值选项 | `-n 5`、`--lines=5` | |
| `--` | `rm -- -weird-file` | **选项结束标志**，之后全是参数 |

```bash
ls -l -a -h  ==  ls -lah        # 合并短选项
rm -- -file                      # 删除名字叫 "-file" 的文件（否则会被当选项）
```

### 3.2.2 命令的类型

```bash
type ll cd ls echo pwd
# ll is aliased to 'ls -alF'
# cd is a shell builtin
# ls is /usr/bin/ls
```

| 类型 | 说明 | 例子 |
|------|------|------|
| **别名** | 文本替换 | `ll` |
| **内建命令** | shell 自己执行，不创建新进程 | `cd`、`export`、`alias`、`source` |
| **函数** | shell 脚本里定义的 | 自己写的 |
| **外部命令** | 磁盘上的可执行文件，在 `PATH` 中查找 | `/usr/bin/ls` |

> 为什么 `cd` 必须是内建？因为"改变当前目录"是改变**当前进程**的状态。如果 `cd` 是外部程序，它在子进程里改完目录就退出了，对你的 shell 毫无影响。

### 3.2.3 一行多个命令

```bash
cmd1 ; cmd2        # 顺序执行，不管成败
cmd1 && cmd2       # cmd1 成功才执行 cmd2
cmd1 || cmd2       # cmd1 失败才执行 cmd2
cmd1 &             # 后台运行
cmd1 | cmd2        # 管道：cmd1 的输出作为 cmd2 的输入
( cmd1; cmd2 )     # 子 shell 中执行
{ cmd1; cmd2; }    # 当前 shell 中分组（注意空格和分号）
```

经典用法：

```bash
mkdir build && cd build && cmake ..      # 前一步失败就停
test -f config.ini || echo "缺少配置"     # 条件提示
```

---

## 3.3 补全、历史、快捷键、别名

### 3.3.1 Tab 补全

- 按一次 `Tab`：补全命令/路径
- 连按两次：列出所有候选
- 安装 `bash-completion` 后可补全选项、git 分支、`systemctl` 单元名等

```bash
sudo apt install bash-completion
```

### 3.3.2 命令历史

```bash
history              # 显示历史
history 20           # 最近 20 条
!!                   # 重复上一条命令
sudo !!              # 忘了加 sudo 时的救星
!123                 # 执行第 123 条
!grep                # 执行最近一条以 grep 开头的命令
!$                   # 上一条命令的最后一个参数
```

**例子**

```bash
$ mkdir /tmp/demo/project
mkdir: cannot create directory: No such file or directory
$ mkdir -p !$        # !$ 展开为 /tmp/demo/project
```

**Ctrl+R 反向搜索**：按 `Ctrl+R` 后输入片段，逐步匹配历史；`Ctrl+R` 再次按下找更早的一条；`Enter` 执行，`→` 编辑后执行，`Ctrl+G` 取消。

历史相关变量：

| 变量 | 含义 |
|------|------|
| `HISTSIZE` | 内存中保存条数 |
| `HISTFILESIZE` | `~/.bash_history` 文件保存条数 |
| `HISTCONTROL=ignoreboth` | 忽略重复命令与以空格开头的命令 |

> 小技巧：以**空格开头**的命令（配合 `HISTCONTROL=ignorespace`）不会进入历史，可以避免把含密码的命令记录下来。

### 3.3.3 常用快捷键（Readline，bash 默认 Emacs 模式）

| 快捷键 | 作用 |
|--------|------|
| `Ctrl+A` / `Ctrl+E` | 行首 / 行尾 |
| `Alt+B` / `Alt+F` | 向左/右移一个单词 |
| `Ctrl+U` | 删除光标前到行首的内容 |
| `Ctrl+K` | 删除光标到行尾的内容 |
| `Ctrl+W` | 删除光标前一个单词 |
| `Ctrl+Y` | 粘贴刚才删除的内容 |
| `Ctrl+L` | 清屏 |
| `Ctrl+C` | 终止当前前台程序（发送 SIGINT） |
| `Ctrl+D` | 输入 EOF；空行时退出 shell |
| `Ctrl+Z` | 挂起前台程序（SIGTSTP），之后可 `bg`/`fg` |
| `Ctrl+R` | 反向搜索历史 |
| `Alt+.` | 插入上一条命令的最后一个参数 |

### 3.3.4 别名

```bash
alias                          # 列出所有别名
alias ll='ls -alF'
alias grep='grep --color=auto'
alias gs='git status'
unalias ll                     # 取消
\ls                            # 反斜杠：本次绕过别名，执行原命令
```

别名只在**交互式 shell** 里有效，且仅做简单文本替换；复杂逻辑应使用**函数**：

```bash
mkcd() { mkdir -p "$1" && cd "$1"; }
mkcd /tmp/a/b/c
```

要永久生效，写入 `~/.bashrc`。

---

## 3.4 变量、环境变量、PATH、启动文件

### 3.4.1 Shell 变量

```bash
name="Alice"          # 赋值：等号两边不能有空格！
echo $name            # 引用
echo "${name}_01"     # 用花括号界定变量名边界
unset name            # 删除变量

readonly PI=3.14      # 只读变量
```

**常见错误**

```bash
name = "Alice"        # ✗ 会被理解为运行命令 name，参数是 = 和 Alice
name="Alice Smith"    # ✓ 含空格必须加引号
echo $nameX           # ✗ 引用了名为 nameX 的变量（可能为空）
echo ${name}X         # ✓
```

**特殊变量**

| 变量 | 含义 |
|------|------|
| `$0` | 脚本名 |
| `$1`…`$9`、`${10}` | 位置参数 |
| `$#` | 参数个数 |
| `$@` | 所有参数（加引号后每个参数各自独立） |
| `$*` | 所有参数（加引号后合并为一个字符串） |
| `$?` | 上一个命令的**退出码** |
| `$$` | 当前 shell 的 PID |
| `$!` | 最近一个后台进程的 PID |

**参数展开的常用形式**

```bash
${var:-default}     # var 未设置或为空 → 用 default（不改变 var）
${var:=default}     # 同上，但同时给 var 赋值
${var:?msg}         # 未设置就报错退出
${#var}             # 字符串长度
${var#prefix}       # 删除最短前缀匹配
${var##*/}          # 删除最长匹配 */ → 取文件名（类似 basename）
${var%suffix}       # 删除最短后缀匹配
${var%.*}           # 去扩展名
${var/old/new}      # 替换第一处
${var//old/new}     # 替换所有
```

**例子**

```bash
f="/home/alice/report.tar.gz"
echo ${f##*/}      # report.tar.gz
echo ${f%/*}       # /home/alice
echo ${f%%.*}      # /home/alice/report   (最长后缀匹配 .* )
echo ${f%.*}       # /home/alice/report.tar
```

### 3.4.2 环境变量 vs Shell 变量

- **Shell 变量**：只在当前 shell 内可见
- **环境变量**：通过 `export` 标记，会被**子进程继承**

```bash
x=1
bash -c 'echo "x=[$x]"'      # x=[]     子进程看不到
export x
bash -c 'echo "x=[$x]"'      # x=[1]    子进程能看到

# 只给某一条命令设置临时环境变量
LANG=C date                   # 仅对这条 date 生效
```

查看：

```bash
env                  # 列出所有环境变量
printenv HOME
export -p
set                  # 列出所有变量+函数（含非导出）
```

常见环境变量：

| 变量 | 含义 |
|------|------|
| `HOME` | 家目录 |
| `USER` | 用户名 |
| `PWD` / `OLDPWD` | 当前 / 上一个目录（`cd -` 使用） |
| `PATH` | 可执行文件搜索路径 |
| `SHELL` | 登录 shell |
| `LANG`、`LC_*` | 区域设置 |
| `EDITOR` / `VISUAL` | 默认编辑器 |
| `PS1` | 提示符格式 |
| `LD_LIBRARY_PATH` | 动态库额外搜索路径 |

**C 程序读取环境变量**

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    const char *home = getenv("HOME");
    printf("HOME = %s\n", home ? home : "(unset)");
    return 0;
}
```

### 3.4.3 PATH

`PATH` 是以冒号分隔的目录列表。输入不含 `/` 的命令名时，shell **按顺序**在这些目录里查找。

```bash
echo $PATH
# /usr/local/bin:/usr/bin:/bin:/usr/local/sbin:/usr/sbin

which python3         # 找出会被执行的是哪个
type -a python3       # 列出所有匹配
hash -r               # 清除 shell 的命令路径缓存
```

**为什么运行当前目录下的程序要写 `./`？**

```bash
$ ./a.out      # ✓ 含 /，直接按路径执行
$ a.out        # ✗ command not found —— 因为当前目录不在 PATH 里
```

出于安全，`PATH` 里**不应该包含 `.`**，否则别人在目录里放一个叫 `ls` 的恶意程序，你一执行就中招。

**添加目录到 PATH**

```bash
export PATH="$HOME/bin:$PATH"     # 放前面：优先使用
export PATH="$PATH:/opt/tools"    # 放后面：最低优先级
```

**例子：自建一个小工具**

```bash
mkdir -p ~/bin
cat > ~/bin/hello <<'EOF'
#!/bin/bash
echo "Hello, $1!"
EOF
chmod +x ~/bin/hello
export PATH="$HOME/bin:$PATH"
hello Linux        # Hello, Linux!
```

### 3.4.4 启动文件

| 文件 | 何时读取 | 典型用途 |
|------|----------|----------|
| `/etc/profile`、`/etc/profile.d/*.sh` | 登录 shell（全局） | 系统级环境变量 |
| `~/.profile`、`~/.bash_profile`、`~/.bash_login` | 登录 shell（用户） | 用户环境变量、PATH |
| `/etc/bash.bashrc`、`~/.bashrc` | 交互式非登录 shell | 别名、函数、提示符 |
| `~/.bash_logout` | 登录 shell 退出时 | 清理 |

bash 读取登录配置的顺序：`/etc/profile` → 依次找 `~/.bash_profile`、`~/.bash_login`、`~/.profile`，**只读第一个存在的**。

Debian/Ubuntu 的 `~/.profile` 末尾通常会这样加载 `.bashrc`：

```bash
if [ -n "$BASH_VERSION" ]; then
    [ -f "$HOME/.bashrc" ] && . "$HOME/.bashrc"
fi
```

**实用约定**：

- **环境变量 / PATH** → `~/.profile`
- **别名 / 函数 / 提示符 / 补全** → `~/.bashrc`
- 修改后无需重新登录：`source ~/.bashrc`（或 `. ~/.bashrc`）

> 提醒：图形桌面登录和 SSH 登录读取的文件可能不同；不同发行版也略有差异，遇到"环境变量没生效"时，先搞清楚你的 shell 属于登录/非登录、交互/非交互。

---

## 3.5 引号规则

这是 Shell 最重要的知识点之一。

| 引号 | 效果 |
|------|------|
| 无引号 | 会发生**单词拆分**和**通配符展开**；变量、命令替换都会被展开 |
| `"双引号"` | 抑制拆分和通配符；**仍展开** `$var`、`$(cmd)`、`` `cmd` ``、`\` |
| `'单引号'` | **一切原样**，不展开任何东西 |
| `\` 转义 | 对单个字符取消特殊含义 |

```bash
name="Alice Smith"
echo $name          # Alice Smith   (拆成两个参数)
echo "$name"        # Alice Smith   (一个参数)
echo '$name'        # $name         (字面量)
echo "Today: $(date +%F)"    # 展开
echo 'Today: $(date +%F)'    # 不展开
echo "She said \"hi\""       # 双引号里转义双引号
echo 'It'\''s fine'          # 单引号里写 '：结束引号、转义、再开引号
```

### 经典坑：含空格的文件名

```bash
touch "my file.txt"
f="my file.txt"
rm $f           # ✗ 实际执行 rm my file.txt → 找不到 my 与 file.txt
rm "$f"         # ✓
```

**铁律：引用变量时，几乎总是加双引号。** `"$var"`、`"$@"`、`"$(cmd)"`。

### `$@` 与 `$*` 的区别

```bash
set -- "a b" "c"       # 设置位置参数：两个参数
for x in "$@"; do echo "[$x]"; done
# [a b]
# [c]
for x in "$*"; do echo "[$x]"; done
# [a b c]
for x in $@; do echo "[$x]"; done      # 不加引号 → 被再次拆分
# [a]
# [b]
# [c]
```

### `$'...'`：支持转义序列的引号（bash 扩展）

```bash
echo $'line1\nline2\ttabbed'
```

---

## 3.6 通配符（glob）

通配符由 **shell** 展开（不是命令自己），展开发生在命令执行**之前**。

| 通配符 | 含义 |
|--------|------|
| `*` | 匹配任意长度（含空）的字符串（**不匹配开头的 `.`，不跨 `/`**） |
| `?` | 匹配恰好一个字符 |
| `[abc]` | 匹配括号内任一字符 |
| `[a-z]`、`[0-9]` | 范围 |
| `[!abc]` 或 `[^abc]` | 取反 |
| `[[:digit:]]`、`[[:alpha:]]`、`[[:upper:]]` | POSIX 字符类 |

```bash
ls *.c               # 所有 .c 文件
ls file?.txt         # file1.txt、fileA.txt …
ls [abc]*.log        # 以 a/b/c 开头的 log
ls data[0-9][0-9].csv
ls *[[:digit:]]*     # 名字含数字的文件
ls .*                # 隐藏文件（注意会匹配 . 和 ..）
```

**例子：看 shell 到底展开成了什么**

```bash
touch a.c b.c c.c
echo *.c             # a.c b.c c.c
```

`echo` 收到的是三个参数 `a.c b.c c.c`，它根本不知道你写过 `*`。

**没有匹配时**：默认保持字面量，`echo *.xyz` 输出 `*.xyz`。可通过 `shopt -s nullglob` 让它展开为空，或 `shopt -s failglob` 让它报错。

**扩展通配**（`shopt -s extglob`）：

```bash
ls !(*.txt)          # 除 .txt 外的所有文件
ls *.@(jpg|png)      # .jpg 或 .png
```

`**`（需 `shopt -s globstar`）可递归匹配目录：

```bash
shopt -s globstar
ls **/*.c            # 所有子目录下的 .c 文件
```

> glob ≠ 正则表达式。`*` 在 glob 里是"任意字符串"，在正则里是"前一项重复 0 次或多次"。

---

## 3.7 花括号展开

花括号展开**先于其他展开**，由 shell 生成字符串序列，不涉及文件是否存在。

```bash
echo {a,b,c}              # a b c
echo file{1..5}.txt       # file1.txt file2.txt ... file5.txt
echo {01..10}             # 01 02 ... 10 （保持宽度）
echo {a..e}               # a b c d e
echo {1..10..3}           # 1 4 7 10 （步长）
echo pre{A,B}post         # preApost preBpost
echo {a,b}{1,2}           # a1 a2 b1 b2 （笛卡尔积）
```

**实用例子**

```bash
mkdir -p project/{src,include,build,tests}
cp config.yaml{,.bak}                   # → cp config.yaml config.yaml.bak
mv report.{txt,md}                      # → mv report.txt report.md
touch log-2024-{01..12}.txt
```

**注意**：花括号展开与变量组合时有顺序问题：

```bash
n=3
echo {1..$n}       # ✗ 输出 {1..3}（花括号展开先于变量展开）
eval echo {1..$n}  # ✓ 但 eval 有风险；多数情况改用 seq 3 或 for ((i=1;i<=n;i++))
```

---

## 3.8 命令替换

把命令的**标准输出**当作文本代入。

```bash
today=$(date +%F)
echo "Backup-$today.tar.gz"

count=$(ls | wc -l)
echo "当前目录有 $count 个文件"

kernel=$(uname -r)
echo "Kernel: ${kernel}"
```

- 推荐 `$(...)`，可嵌套：`$(dirname $(readlink -f "$0"))`
- 旧写法 `` `...` `` 嵌套麻烦，尽量不用
- 末尾的换行会被去掉
- 需要加双引号避免拆分：`files="$(ls)"`

**进程替换**（bash 扩展）：把命令输出当"文件"：

```bash
diff <(sort a.txt) <(sort b.txt)
```

**算术展开**：

```bash
echo $((3 + 4 * 2))    # 11
x=5; echo $((x ** 2))  # 25
((x++))                # 变量自增（用作命令）
```

### 展开顺序（简化版）

```
1. 花括号展开      {a,b}
2. 波浪线展开      ~  → /home/user
3. 参数/变量展开   $var、$((...))、$(cmd)   （同级，从左到右）
4. 单词拆分        依据 IFS 拆分（仅对未加引号的结果）
5. 通配符展开      *  ?  []
6. 引号移除
```

理解这个顺序，就能解释大量现象（如上面 `{1..$n}` 为何不行）。

---

## 3.9 退出码

每个进程结束时都返回一个 0–255 的整数。

| 退出码 | 含义 |
|--------|------|
| `0` | **成功** |
| `1` | 一般性错误 |
| `2` | 用法错误（多数命令） |
| `126` | 命令存在但不可执行（权限） |
| `127` | 命令未找到 |
| `128+N` | 被信号 N 终止（如 `130` = Ctrl+C，SIGINT=2；`137` = SIGKILL=9） |

```bash
ls /etc/passwd;  echo $?     # 0
ls /nonexistent; echo $?     # 2
nosuchcmd;       echo $?     # 127
grep root /etc/passwd >/dev/null; echo $?   # 0 找到
grep zzzz /etc/passwd >/dev/null; echo $?   # 1 未找到
```

> `grep` 的约定：0=匹配到，1=没匹配，2=出错。别的命令的约定可能不同，要看各自 man 页的 **EXIT STATUS** 部分。

**用在控制流**

```bash
if grep -q "^alice:" /etc/passwd; then
    echo "用户存在"
else
    echo "用户不存在"
fi

cd /some/dir || { echo "目录不存在"; exit 1; }
```

**管道的退出码**：默认是**最后一个命令**的退出码。

```bash
false | true; echo $?          # 0   —— false 的失败被掩盖
set -o pipefail
false | true; echo $?          # 1
```

**脚本安全头（常见写法）**

```bash
set -euo pipefail
# -e  遇错退出   -u  使用未定义变量报错   pipefail  管道中任一失败则整体失败
```

**C 程序的退出码**

```c
#include <stdlib.h>
int main(void) {
    return EXIT_FAILURE;    // 或 exit(1)
}
```

```bash
./a.out; echo $?            # 1
```

`main` 的返回值 → 进程退出码 → shell 的 `$?`，这条链路贯穿整个 Unix。

---

## 3.10 综合例子：一个小脚本

把上面的知识串起来：备份指定目录，文件名带日期。

```bash
#!/bin/bash
set -euo pipefail

src="${1:?用法: $0 <源目录> [目标目录]}"
dest="${2:-$HOME/backup}"                  # 默认值
stamp=$(date +%Y%m%d-%H%M%S)               # 命令替换
name="$(basename "$src")-$stamp.tar.gz"    # 变量与引号

mkdir -p "$dest"
tar -czf "$dest/$name" -C "$(dirname "$src")" "$(basename "$src")"
echo "已备份到: $dest/$name"
```

```bash
chmod +x backup.sh
./backup.sh ~/project
echo $?          # 0 表示成功
```

---

## 本章小结

1. Shell 是用户态的命令解释器，Shell 种类很多，**脚本兼容性以 POSIX sh 为底线**。
2. 命令分四类：别名、内建、函数、外部命令；用 `type` 辨别。
3. 变量赋值**等号两侧不能有空格**；`export` 才会让子进程继承。
4. `PATH` 决定命令查找顺序，不应包含 `.`；启动文件区分登录/非登录、交互/非交互。
5. **引号规则**：双引号保留展开、抑制拆分；单引号完全原样；变量引用基本都应加双引号。
6. 展开顺序：花括号 → 波浪线 → 变量/命令/算术 → 单词拆分 → 通配符 → 去引号。通配符由 shell 展开，不是命令。
7. 退出码 `0` 成功，非 0 失败，`$?` 读取，`&&`、`||`、`if` 都依赖它。

## 练习

1. 解释为什么 `cd` 不能是外部命令。再用 `type` 验证 `cd`、`ls`、`echo` 各是什么类型。
2. `f="a b.txt"; touch "$f"`，然后分别执行 `ls $f` 与 `ls "$f"`，观察并解释差异。
3. 一条命令创建 `proj/{src,include,tests}` 目录，并在每个目录里创建 `README.md`。（提示：花括号展开 + `touch proj/{src,include,tests}/README.md`）
4. 把 `~/tools` 加入 `PATH`，让它在重新登录后依然生效，说明你修改了哪个文件、为什么。
5. 写出：`path=/var/log/nginx/access.log`，用参数展开分别得到 `access.log`、`/var/log/nginx`、`access`。
6. 执行 `false | true; echo $?`，再加上 `set -o pipefail` 重试，解释差异。
7. 写一个 C 程序，当命令行参数个数不足时以退出码 2 退出，并在 shell 里验证 `$?`。
