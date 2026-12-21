# 第20章 Bash 脚本编程

> 环境：以 Bash 5.x 为准。标有 `file:` 的示例是完整脚本，可保存后运行。

## 20.0 第一个脚本

```bash
#!/usr/bin/env bash
# file: hello.sh
name=${1:-world}
echo "Hello, $name"
```

```bash
chmod +x hello.sh
./hello.sh Linux      # Hello, Linux
bash hello.sh         # 不需要执行权限
source hello.sh       # 在当前 Shell 中执行，变量会保留下来
```

- 第一行 `#!`（shebang）决定用哪个解释器。
- `./x.sh` 和 `bash x.sh` 在**子进程**中执行；`source x.sh`（或 `. x.sh`）在**当前进程**执行。所以改环境变量、`cd` 的脚本必须用 `source`。

---

## 20.1 变量

```bash
name="Tom"            # 等号两边不能有空格
readonly PI=3.14      # 只读
unset name            # 删除
export LANG=C         # 导出为环境变量，子进程可见
count=$((3 + 4 * 2))  # 整数运算，结果 11
now=$(date +%F)       # 命令替换
```

### 引号是最重要的一课

| 写法 | 变量展开 | 分词、通配 |
|---|---|---|
| `'$x'` 单引号 | 否 | 否 |
| `"$x"` 双引号 | 是 | 否 |
| `$x` 不加引号 | 是 | **是** |

```bash
f="my file.txt"
touch $f      # 错：创建了 my 和 file.txt 两个文件
touch "$f"    # 对
```

**原则：变量一律加双引号，除非你明确需要分词。**

### 作用域

函数内默认是全局变量，用 `local` 限定：

```bash
x=1
f() { local x=2; echo "$x"; }
f          # 2
echo "$x"  # 1
```

### 常用特殊变量

| 变量 | 含义 |
|---|---|
| `$0` | 脚本名 |
| `$1`…`${10}` | 位置参数（两位数要加花括号） |
| `$#` | 参数个数 |
| `$?` | 上一条命令退出码（0 为成功） |
| `$$` | 当前 Shell 的 PID |
| `$!` | 最近一个后台进程 PID |

---

## 20.2 数组与关联数组

### 索引数组

```bash
#!/usr/bin/env bash
# file: array.sh
arr=(apple "banana split" cherry)
arr+=(date)                  # 追加
echo "${arr[0]}"             # apple
echo "${arr[-1]}"            # date
echo "${#arr[@]}"            # 4，元素个数
echo "${!arr[@]}"            # 0 1 2 3，所有下标
echo "${arr[@]:1:2}"         # 切片：banana split cherry

for item in "${arr[@]}"; do  # 必须加引号
  echo "- $item"
done

unset 'arr[1]'               # 删除后下标不会重排
echo "${!arr[@]}"            # 0 2 3
```

把文件按行读进数组：

```bash
mapfile -t lines < /etc/passwd
echo "${#lines[@]}"
```

### 关联数组（需 Bash 4+）

```bash
#!/usr/bin/env bash
# file: assoc.sh
declare -A port            # 必须先声明
port=([ssh]=22 [http]=80)
port[https]=443

for k in "${!port[@]}"; do
  echo "$k => ${port[$k]}"
done                       # 遍历顺序不保证

[[ -v port[ssh] ]] && echo "有 ssh"
```

经典用途：统计词频。

```bash
#!/usr/bin/env bash
# file: count.sh
declare -A cnt
while IFS=: read -r _ _ _ _ _ _ shell; do
  key=${shell:-none}
  cnt[$key]=$(( ${cnt[$key]:-0} + 1 ))
done < /etc/passwd
for s in "${!cnt[@]}"; do echo "${cnt[$s]} $s"; done | sort -rn
```

---

## 20.3 参数展开

设 `path=/var/log/nginx/access.log.gz`

| 语法 | 作用 | 结果 |
|---|---|---|
| `${#path}` | 长度 | 28 |
| `${path#*/}` | 从头删最短匹配 | `var/log/nginx/access.log.gz` |
| `${path##*/}` | 从头删最长匹配 | `access.log.gz` |
| `${path%/*}` | 从尾删最短匹配 | `/var/log/nginx` |
| `${path%%.*}` | 从尾删最长匹配 | `/var/log/nginx/access` |
| `${path/log/LOG}` | 替换第一个 | `/var/LOG/nginx/access.log.gz` |
| `${path//log/LOG}` | 替换全部 | `/var/LOG/nginx/access.LOG.gz` |
| `${path:5:3}` | 从下标 5 取 3 个字符 | `log` |

记忆：键盘上 `#` 在 `$` 左边（删开头），`%` 在右边（删结尾）。

### 默认值与必填检查

| 语法 | 变量未设置或为空时 |
|---|---|
| `${v:-默认}` | 使用默认值，不赋值 |
| `${v:=默认}` | 使用默认值并赋给 v |
| `${v:?错误信息}` | 报错，非交互脚本退出 |
| `${v:+替代}` | 反过来：v **非空**时才用替代值 |

去掉冒号（如 `${v-默认}`）表示只判断“未设置”，空串算已设置。

```bash
s="Hello"
echo "${s^^}"   # HELLO（Bash 4+）
echo "${s,,}"   # hello
```

批量改扩展名：

```bash
for f in *.jpeg; do
  [[ -e $f ]] || continue     # 没有匹配时跳过
  mv -- "$f" "${f%.jpeg}.jpg"
done
```

---

## 20.4 条件判断

`if` 判断的是**命令的退出码**，0 为真。

```bash
if grep -q '^root:' /etc/passwd; then echo "有 root"; fi
```

### `test`、`[ ]`、`[[ ]]`

- `test expr` 和 `[ expr ]` 等价，是命令，所以方括号内侧必须有空格。
- `[[ ]]` 是 Bash 关键字：不分词、支持模式和正则、可用 `&&` `||`。写 Bash 脚本优先用它。

| 类型 | 运算符 |
|---|---|
| 文件 | `-e` 存在，`-f` 普通文件，`-d` 目录，`-r -w -x` 权限，`-s` 非空，`-L` 软链接 |
| 字符串 | `-z` 空，`-n` 非空，`=` `!=` |
| 整数 | `-eq -ne -lt -le -gt -ge` |

```bash
# file: cond.sh
#!/usr/bin/env bash
file="report-2026.csv"
if [[ $file == *.csv ]]; then echo "CSV 文件"; fi    # 右侧不加引号 = 通配模式
if [[ $file =~ ^report-([0-9]{4})\.csv$ ]]; then
  echo "年份：${BASH_REMATCH[1]}"
fi
n=10
if (( n > 5 && n % 2 == 0 )); then echo "大于5的偶数"; fi
```

易错点：

```bash
[ $x = abc ]        # x 为空时语法错误，应写 [ "$x" = abc ]
[[ 10 < 9 ]]        # 为真！< 是字符串比较
(( 10 < 9 ))        # 为假，数值比较用 (( ))
```

`cmd1 && cmd2 || cmd3` **不等于** if/else：cmd2 失败时也会执行 cmd3。

---

## 20.5 循环

```bash
for i in {1..3}; do echo "$i"; done
for ((i=0; i<3; i++)); do echo "$i"; done
for f in /etc/*.conf; do echo "$f"; done

n=3
while (( n > 0 )); do echo "$n"; (( n-- )); done

until ping -c1 -W1 127.0.0.1 >/dev/null 2>&1; do sleep 1; done
```

`break 2` 跳出两层循环，`continue` 进入下一轮。

### 正确地逐行读文件

```bash
while IFS= read -r line; do
  printf '%s\n' "$line"
done < input.txt
```

- `IFS=` 保留首尾空白；`-r` 不处理反斜杠。
- 不要用 `for line in $(cat file)`，它按空白分词而不是按行。

**管道陷阱**：

```bash
n=0
printf 'a\nb\n' | while read -r _; do ((n+=1)); done
echo "$n"    # 0，因为 while 在子 Shell 中

n=0
while read -r _; do ((n+=1)); done < <(printf 'a\nb\n')   # 进程替换
echo "$n"    # 2
```

处理任意文件名（含空格、换行）：

```bash
find . -name '*.log' -print0 | while IFS= read -r -d '' f; do
  echo "$f"
done
```

---

## 20.6 case

```bash
# file: svc.sh
#!/usr/bin/env bash
case "${1:-}" in
  start|run)   echo "启动" ;;
  stop)        echo "停止" ;;
  [0-9]*)      echo "数字开头" ;;
  *)           echo "用法: $0 {start|stop}" >&2; exit 1 ;;
esac
```

模式是通配符而非正则。`;;` 结束；`;&` 直接执行下一分支；`;;&` 继续匹配后续模式。

---

## 20.7 函数

```bash
# file: func.sh
#!/usr/bin/env bash
is_even() { (( $1 % 2 == 0 )); }   # 用退出码表示真假

add() { echo $(( $1 + $2 )); }     # 用标准输出返回数据

log() { printf '[%s] %s\n' "$(date +%T)" "$*" >&2; }  # 日志走 stderr

if is_even 4; then log "4 是偶数"; fi
sum=$(add 2 3)
log "sum=$sum"
```

- `return` 只能返回 0–255 的状态码。
- 函数内 `$1 $@` 是函数自己的参数。
- `local v=$(cmd)` 会丢失 `cmd` 的退出码（得到的是 `local` 的），应分两行：`local v; v=$(cmd)`。

---

## 20.8 参数处理

### `$@` 与 `$*`

假设参数是 `a` 和 `b c`：

| 写法 | 展开结果 |
|---|---|
| `"$@"` | `a`、`b c`（2 个，**通常要用这个**） |
| `"$*"` | `a b c`（1 个，用 IFS 首字符连接） |
| `$@` / `$*` 不加引号 | `a`、`b`、`c`（3 个） |

### shift

```bash
while (( $# > 0 )); do
  echo "处理 $1"
  shift          # 丢掉 $1，后面的前移
done
```

### getopts（内置，只支持短选项）

```bash
# file: opts.sh
#!/usr/bin/env bash
verbose=0 out=out.txt
usage() { echo "用法: $0 [-v] [-o 文件] 输入..." >&2; exit 2; }

while getopts ':vo:h' opt; do
  case $opt in
    v) verbose=1 ;;
    o) out=$OPTARG ;;
    h) usage ;;
    :) echo "-$OPTARG 缺少参数" >&2; usage ;;
    \?) echo "未知选项 -$OPTARG" >&2; usage ;;
  esac
done
shift $((OPTIND - 1))          # 去掉已解析的选项

(( $# >= 1 )) || usage
echo "verbose=$verbose out=$out inputs=$*"
```

```bash
./opts.sh -v -o r.log a b     # verbose=1 out=r.log inputs=a b
```

选项串里 `o:` 表示带参数；开头的 `:` 表示自己处理错误。长选项可用 `case` + `shift` 手写，或用 util-linux 的 `getopt`。

---

## 20.9 健壮性与调试

### trap

```bash
# file: trap.sh
#!/usr/bin/env bash
tmp=$(mktemp -d)
cleanup() { rm -rf -- "$tmp"; }
trap cleanup EXIT                 # 无论怎样退出都清理
trap 'echo 被中断 >&2; exit 130' INT
trap 'echo "第 $LINENO 行出错" >&2' ERR

echo data > "$tmp/a"
echo "工作目录 $tmp"
```

`SIGKILL`（kill -9）无法捕获。

### set -euo pipefail

| 选项 | 作用 |
|---|---|
| `-e` | 命令失败即退出 |
| `-u` | 使用未定义变量报错 |
| `-o pipefail` | 管道中任一命令失败，整个管道算失败 |

`-e` 有不少例外，不能替代错误处理：

- `if`、`while` 条件中，`&&`/`||` 左侧的失败不会退出；被这样调用的**函数内部**也不会。
- `((i++))` 在 i 为 0 时返回非 0，会导致退出；改用 `((i+=1))`。
- `grep` 没匹配返回 1，可写 `grep x f || true`。
- `cmd | head -1` 配合 `pipefail` 时，上游可能因 SIGPIPE 报失败。

### 调试

```bash
bash -n script.sh     # 只检查语法
bash -x script.sh     # 打印每条实际执行的命令
PS4='+ ${BASH_SOURCE}:${LINENO}: ' bash -x script.sh
```

脚本内局部开启：`set -x ... set +x`。

### shellcheck

静态检查工具，强烈推荐：

```bash
sudo apt install shellcheck     # Debian/Ubuntu
shellcheck script.sh
```

常见告警：`SC2086`（变量没加引号）、`SC2155`（`local x=$(...)` 掩盖退出码）、`SC2164`（`cd` 未检查失败）。

---

## 20.10 POSIX sh 可移植性

Debian/Ubuntu 的 `/bin/sh` 是 `dash`，不支持很多 Bash 语法。

| Bash | POSIX 写法 |
|---|---|
| `[[ $a == b* ]]` | `case $a in b*) ... esac` |
| `arr=(1 2)` | 无数组，可用 `set -- 1 2` |
| `source f` | `. f` |
| `function f {` | `f() {` |
| `$'\n'`、`<<<`、`<(cmd)` | 不可用（用 here-doc、命名管道） |
| `echo -e` | `printf` |
| `{1..5}` | `$(seq 1 5)`（seq 并非 POSIX 规定） |
| `==` | `=` |

`local` 不是 POSIX 标准，但 dash 支持。`pipefail` 在 POSIX.1-2024 中才被纳入，旧版 dash 不支持。

检查方法：`shellcheck -s sh x.sh`，或直接 `dash x.sh`。

---

## 20.11 脚本规范与实战

建议：shebang 明确；开头写用途；变量加引号；错误写 stderr 并返回非 0；用 `mktemp` 建临时文件；危险操作前校验变量（`rm -rf "${dir:?}/"*`）；逻辑放进 `main`。

### 实战1：目录备份并轮转

```bash
# file: backup.sh
#!/usr/bin/env bash
# 用法: backup.sh 源目录 备份目录 [保留份数]
set -euo pipefail

die() { echo "错误: $*" >&2; exit 1; }

main() {
  (( $# >= 2 )) || die "用法: $0 源目录 备份目录 [保留份数]"
  local src=$1 dst=$2 keep=${3:-7}
  [[ -d $src ]] || die "源目录不存在: $src"
  [[ $keep =~ ^[1-9][0-9]*$ ]] || die "保留份数必须是正整数"
  mkdir -p -- "$dst"

  local name out
  name=$(basename -- "$(realpath -- "$src")")
  out="$dst/$name-$(date +%Y%m%d-%H%M%S).tar.gz"
  tar -czf "$out" -C "$(dirname -- "$(realpath -- "$src")")" "$name"
  echo "已备份到 $out"

  # 文件名含时间戳，通配结果按字典序即时间序
  local files=("$dst/$name"-????????-??????.tar.gz)
  local extra=$(( ${#files[@]} - keep ))
  if (( extra > 0 )); then
    rm -- "${files[@]:0:extra}"
  fi
}
main "$@"
```

### 实战2：分析访问日志

```bash
# file: toplog.sh
#!/usr/bin/env bash
set -euo pipefail
log=${1:?用法: toplog.sh access.log}
echo "请求最多的 IP："
awk '{print $1}' "$log" | sort | uniq -c | sort -rn | awk 'NR<=5'
echo "状态码分布（combined 格式第 9 列）："
awk '{c[$9]++} END {for (k in c) print k, c[k]}' "$log" | sort
```

### 实战3：带上限的并发

```bash
# file: parallel.sh
#!/usr/bin/env bash
set -euo pipefail
max=3
for i in {1..8}; do
  while (( $(jobs -rp | wc -l) >= max )); do wait -n; done   # wait -n 需 Bash 4.3+
  ( sleep 0.2; echo "任务 $i 完成" ) &
done
wait
```

简化版本不会汇总子任务的失败状态，生产中需逐个 `wait "$pid"`。

---

## 练习

1. 写脚本接收目录参数，用关联数组统计各扩展名的文件数。
2. 给 `backup.sh` 用 `getopts` 增加 `-n`（只打印不执行）。
3. 用 `shellcheck` 检查自己写过的脚本，逐条修掉告警。
