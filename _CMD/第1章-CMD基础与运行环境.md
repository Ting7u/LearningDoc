# 第 1 章：CMD 基础与运行环境

> 说明：本文例子均为 Windows 下的 CMD 写法。个别行为随 Windows 版本、系统语言不同而有差异，会用「⚠️」标出。

## 1.1 CMD 的概念与作用

**CMD**（命令提示符，Command Prompt）是 Windows 自带的**命令行解释器**，程序文件是 `cmd.exe`。你输入文字命令，它解释并执行，再把结果显示出来。

主要作用：

- 用命令操作文件、目录、网络、进程等，不用点鼠标
- 把一串命令写进 `.bat` / `.cmd` 文件，实现**批处理自动化**
- 排查问题（如 `ipconfig`、`ping`、`tasklist`）
- 配合其他程序（编译器、Git、Python 等）使用

## 1.2 cmd.exe 的工作原理

你按下回车后，cmd.exe 大致做这几步：

1. **读取**一行输入
2. **解析**：处理引号、`^` 转义、重定向（`>`）、管道（`|`）、`%变量%` 展开等
3. **判断**这是内部命令还是外部程序
   - 内部命令：cmd.exe 自己直接执行
   - 外部程序：按搜索规则找到可执行文件，创建新进程运行
4. 等命令结束，记录**退出码**（`ERRORLEVEL`）
5. 回到提示符，等待下一条

**外部程序的搜索顺序**（简化）：先查当前目录，再按 `PATH` 里的目录依次查找；没写扩展名时，按 `PATHEXT` 里的扩展名（如 `.COM;.EXE;.BAT;.CMD`）依次尝试。

```bat
echo %PATHEXT%
```

## 1.3 CMD 的启动与退出

**启动方式**

- `Win + R` → 输入 `cmd` → 回车
- 开始菜单搜索「命令提示符」，右键可选「以管理员身份运行」
- 在资源管理器地址栏输入 `cmd` 回车，会在当前文件夹打开

**在 CMD 里启动另一个 CMD**

```bat
cmd /c echo hello    :: 执行完命令就退出
cmd /k echo hello    :: 执行完命令后保持窗口
start cmd            :: 新开一个窗口
```

**退出**

```bat
exit        :: 关闭当前 cmd（若是嵌套的，回到上一层）
exit /b     :: 只在批处理中使用：结束当前批处理脚本，不关窗口
```

## 1.4 命令提示符结构

默认提示符形如：

```
C:\Users\Tom>
```

- `C:` 是当前驱动器
- `\Users\Tom` 是当前目录
- `>` 是提示符结尾，后面输入命令

可以用 `prompt` 命令改样式（仅对当前窗口有效）：

```bat
prompt $P$G        :: 默认样式：路径 + >
prompt $P$_$G      :: 路径换一行，再显示 >
prompt $T$G        :: 显示时间 + >
prompt             :: 不带参数，恢复默认
```

## 1.5 内部命令与外部命令

| | 内部命令 | 外部命令 |
|---|---|---|
| 位置 | 内置在 cmd.exe 里，没有独立 exe | 独立的可执行文件 |
| 例子 | `dir` `cd` `copy` `del` `echo` `set` `type` `ren` `cls` | `ping` `ipconfig` `findstr` `attrib` `where` `tasklist` |

用 `where` 可以快速区分：

```bat
where ping     :: 能找到 C:\Windows\System32\PING.EXE，是外部命令
where dir      :: 找不到，因为 dir 是内部命令
```

⚠️ 找不到时的提示文字因系统语言而异。

## 1.6 命令帮助与参数

**查看帮助**

```bat
help               :: 列出常用命令
help dir           :: 查看 dir 的帮助
dir /?             :: 同上，几乎所有命令都支持 /?
ping /?
```

**参数的常见形式**

```bat
dir /b /s          :: /b 和 /s 是开关（switch）
ping -n 2 baidu.com    :: ping 用 - 开头的选项，-n 后跟次数
copy a.txt b.txt   :: a.txt、b.txt 是位置参数
```

注意：

- 命令名和参数之间用**空格**分隔
- 参数里有空格时要加**双引号**：`cd "C:\Program Files"`
- 不同命令的选项写法不统一（有的用 `/x`，有的用 `-x`），遇到不确定的先看 `命令 /?`
- 命令名**不区分大小写**：`DIR`、`dir` 效果相同

## 1.7 当前工作目录

每个 CMD 进程都有「当前工作目录」，相对路径都从这里算起。

```bat
cd                 :: 不带参数：显示当前目录
echo %CD%          :: 也能得到当前目录
D:                 :: 切换到 D 盘（只切驱动器，不用 cd）
cd /d D:\work      :: 同时切换驱动器和目录
```

要点：**每个驱动器各自记着自己的当前目录**。直接 `cd D:\work` 不会切到 D 盘，只是改了 D 盘记住的目录，需要再输入 `D:` 才切过去，所以跨盘用 `cd /d` 最省事。

## 1.8 环境变量与 PATH

**环境变量**是系统和程序共享的「名字=值」配置。

```bat
set                      :: 列出所有环境变量
echo %USERPROFILE%       :: 用户目录，如 C:\Users\Tom
echo %TEMP%              :: 临时目录
echo %USERNAME%          :: 当前用户名
echo %PATH%              :: 可执行文件搜索路径列表，用 ; 分隔
```

**PATH 的作用**：输入 `ping` 而不用写 `C:\Windows\System32\ping.exe`，就是因为 System32 在 PATH 里。

**临时给 PATH 增加目录**（只对当前窗口有效，关掉就没了）：

```bat
set PATH=%PATH%;C:\tools
mytool                   :: 如果 C:\tools 里有 mytool.exe，就能直接运行了
```

想永久修改，一般通过「系统属性 → 环境变量」界面，或用 `setx`。`setx` 只影响**之后新打开**的窗口，当前窗口不变（详见第 5 章）。

## 本章小结

- CMD 是命令解释器，`cmd.exe` 先解析再执行
- 内部命令在 cmd.exe 里，外部命令是独立程序，可用 `where` 区分
- 不会用的命令先 `命令 /?`
- 跨盘切换用 `cd /d`
- PATH 决定了「不写完整路径也能运行」的范围

## 练习

1. 打开 CMD，输入 `echo %CD%`，再输入 `cd /d C:\Windows`，再看一次 `%CD%`
2. 用 `where` 分别查 `notepad` 和 `echo`，对比结果
3. 用 `prompt $T$G` 改提示符，再用 `prompt` 恢复
