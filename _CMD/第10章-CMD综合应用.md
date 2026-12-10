# 第 10 章：CMD 综合应用

> 本章把前面学的内容串起来。所有脚本均为示例，**没有在真实 Windows 环境中运行验证**，请先在练习目录里试验。涉及重命名、删除、复制的脚本，建议先用 `echo` 预演，确认无误再真正执行。

## 10.1 文件批量处理

### 例 1：把所有 `.txt` 文件复制到备份目录

```bat
@echo off
if not exist backup mkdir backup
for %%f in (*.txt) do (
    copy "%%f" "backup\" > nul && echo 已复制 %%f
)
```

### 例 2：递归删除所有临时文件（先预览）

```bat
@echo off
rem 第一步：预览会删除什么
for /r %%f in (*.tmp) do echo 将删除: %%f

rem 第二步：确认后，把下面这行的 echo 去掉才真正删除
rem for /r %%f in (*.tmp) do del /q "%%f"
```

### 例 3：统计各扩展名的文件数量（只统计当前目录）

```bat
@echo off
setlocal enabledelayedexpansion
for %%f in (*.*) do (
    set "ext=%%~xf"
    if defined ext (
        set /a "cnt_!ext:~1!+=1" 2>nul
    )
)
set cnt_
```

这个例子比较“取巧”：用变量名前缀 `cnt_` 保存计数，最后用 `set cnt_` 列出。对于扩展名里含特殊字符的文件，它可能出错，仅作演示。

### 例 4：把文件按扩展名归类到子目录

```bat
@echo off
for /f "delims=" %%f in ('dir /b /a-d') do (
    if /i not "%%~xf"==".cmd" if /i not "%%~xf"==".bat" (
        if not "%%~xf"=="" (
            if not exist "%%~xf_dir\" mkdir "%%~xf_dir"
            move "%%f" "%%~xf_dir\" > nul
        )
    )
)
```

先在测试目录试验，并预先用 `echo move ...` 预览。

## 10.2 批量重命名

### 例 1：改扩展名

```bat
ren *.txt *.bak
```

### 例 2：给所有 `.jpg` 加前缀

```bat
@echo off
for /f "delims=" %%f in ('dir /b /a-d *.jpg') do (
    ren "%%f" "photo_%%f"
)
```

为什么用 `for /f ... ('dir /b ...')` 而不是 `for %%f in (*.jpg)`：`dir` 的结果会**先一次性取完**再处理；而直接遍历通配符，在循环中改名可能让已改名的文件被再次遍历到，导致重复改名。

### 例 3：按序号重命名为 `img_001.jpg`、`img_002.jpg`……

```bat
@echo off
setlocal enabledelayedexpansion
set n=0
for /f "delims=" %%f in ('dir /b /a-d *.jpg') do (
    set /a n+=1
    set "num=000!n!"
    echo ren "%%f" "img_!num:~-3!.jpg"
)
```

这个脚本只会**打印**将要执行的改名命令（前面有 `echo`）。确认无误，把 `echo ` 去掉再运行。

注意：

- 如果已经存在 `img_001.jpg` 这样的文件，改名会冲突失败，先处理掉
- 序号补零的写法：`"000!n!"` 取最后 3 位，最多支持到 999

## 10.3 自动备份

### 方案 A：`xcopy`

```bat
xcopy "C:\data" "D:\backup\data" /e /i /y /d
```

`/e` 含子目录，`/i` 目标视为目录，`/y` 不询问覆盖，`/d` 只复制较新的文件。

### 方案 B：`robocopy`（更适合备份）

`backup.cmd`：

```bat
@echo off
setlocal

set "SRC=%~1"
set "DST=%~2"
if "%SRC%"=="" goto usage
if "%DST%"=="" goto usage
if not exist "%SRC%\" (
    echo 源目录不存在: %SRC%
    exit /b 1
)
if not exist "%DST%\" mkdir "%DST%"

for /f %%i in ('powershell -nologo -noprofile -command "Get-Date -Format yyyyMMdd_HHmmss"') do set "TS=%%i"

robocopy "%SRC%" "%DST%\%TS%" /e /r:1 /w:1 /log:"%DST%\backup_%TS%.log"

rem robocopy 的退出码：0~7 表示成功（含“有文件被复制”等情形），8 及以上表示有失败
if errorlevel 8 (
    echo 备份出现错误，请查看日志
    exit /b 2
)
echo 备份完成: %DST%\%TS%
exit /b 0

:usage
echo 用法: %~nx0 源目录 目标目录
exit /b 1
```

用法：

```bat
backup.cmd "C:\data" "D:\backup"
```

要点：

- 参数路径**不要以反斜杠结尾**（如 `"C:\data\"`），否则 `\"` 会被当作转义，传给 robocopy 时出错
- `robocopy` 的退出码和一般命令不同：**不能用「非 0 即失败」判断**，要判断是否 `>= 8`
- 定时运行：配合第 8 章的 `schtasks` 创建计划任务

```bat
schtasks /create /tn "DailyBackup" /tr "\"C:\scripts\backup.cmd\" \"C:\data\" \"D:\backup\"" /sc daily /st 02:00
```

（嵌套引号很容易写错，创建后请用 `/run` 试跑。）

## 10.4 程序启动器

### 菜单式启动器（`choice`）

```bat
@echo off
title 程序启动器
:menu
cls
echo ==============================
echo        程序启动器
echo ==============================
echo  1. 记事本
echo  2. 计算器
echo  3. 打开我的文档
echo  4. 退出
echo ==============================
choice /c 1234 /n /m "请选择 [1-4]: "

rem choice 按选项顺序返回 1、2、3、4，必须从大到小判断
if errorlevel 4 goto :eof
if errorlevel 3 goto docs
if errorlevel 2 goto calc
if errorlevel 1 goto notepad

:notepad
start "" notepad.exe
goto menu

:calc
start "" calc.exe
goto menu

:docs
start "" "%USERPROFILE%\Documents"
goto menu
```

要点：

- `choice /c 1234`：可选按键；`/n` 不显示选项提示；`/m` 自定义提示文字
- 退出码规则：`if errorlevel N` 表示「>= N」，所以要**从大到小**判断
- `start "" 程序`：第一个 `""` 是窗口标题占位，避免带引号的路径被误当成标题

## 10.5 环境初始化脚本

给开发环境准备一个“一键进入”的脚本 `env.cmd`：

```bat
@echo off
rem 设置项目环境
set "PROJECT_HOME=D:\work\myproject"
set "PATH=%PROJECT_HOME%\tools;%PATH%"
set "MY_ENV=dev"

rem 方便的命令别名（只对当前窗口有效）
doskey ll=dir /a $*
doskey cdp=cd /d "%PROJECT_HOME%"

title 项目环境 [%MY_ENV%]
cd /d "%PROJECT_HOME%"
echo 环境已初始化: %MY_ENV%
```

使用方式：

```bat
cmd /k D:\work\env.cmd
```

或者在已经打开的 CMD 里 `call D:\work\env.cmd`（变量对当前窗口生效）。

注意：如果直接用 `cmd /c`，脚本结束后进程退出，设置也就不存在了。`doskey` 的 `$*` 表示别名后面的全部参数。

## 10.6 系统信息收集

```bat
@echo off
setlocal
set "OUT=%~dp0sysinfo_%COMPUTERNAME%.txt"

(
    echo ===== 基本信息 =====
    echo 主机名: %COMPUTERNAME%
    echo 用户: %USERNAME%
    ver
    echo.
    echo ===== 系统详情 =====
    systeminfo
    echo.
    echo ===== 网络配置 =====
    ipconfig /all
    echo.
    echo ===== 进程 =====
    tasklist
    echo.
    echo ===== 服务 =====
    sc query
    echo.
    echo ===== 磁盘 =====
    vol C:
    fsutil volume diskfree C:
) > "%OUT%" 2>&1

echo 已生成: %OUT%
```

说明：

- 用 `( ... ) > 文件` 一次性把整块输出重定向
- `fsutil` 需要管理员权限，非管理员会在报告里留下错误信息
- 报告里可能包含机器名、IP、进程列表等敏感信息，分享给他人前请先检查

## 10.7 网络诊断脚本

```bat
@echo off
setlocal
set "LOG=%~dp0net_diag.txt"
set "TARGET=example.com"
if not "%~1"=="" set "TARGET=%~1"

(
    echo ===== 网络诊断 目标: %TARGET% =====
    echo 时间: %date% %time%
    echo.

    echo ----- ipconfig -----
    ipconfig /all
    echo.

    echo ----- ping 127.0.0.1 -----
    ping -n 2 127.0.0.1
    echo.

    echo ----- ping 8.8.8.8 -----
    ping -n 4 8.8.8.8
    echo.

    echo ----- nslookup %TARGET% -----
    nslookup %TARGET%
    echo.

    echo ----- ping %TARGET% -----
    ping -n 4 %TARGET%
    echo.

    echo ----- tracert %TARGET% -----
    tracert -d -h 20 %TARGET%
    echo.

    echo ----- 监听端口 -----
    netstat -ano | findstr LISTENING
) > "%LOG%" 2>&1

echo 诊断完成，结果见 %LOG%
```

用法：`net_diag.cmd` 或 `net_diag.cmd baidu.com`。

## 10.8 CMD 与其他程序协作

### 管道和重定向

CMD 最大的优势就是把各种程序**用管道串起来**：

```bat
tasklist | findstr /i chrome
type log.txt | findstr "ERROR" > errors.txt
```

### 调用 PowerShell

```bat
powershell -NoProfile -Command "Get-Date -Format yyyy-MM-dd"
powershell -NoProfile -ExecutionPolicy Bypass -File "C:\scripts\task.ps1"
```

- `-Command` 执行一句命令
- `-File` 执行脚本。`-ExecutionPolicy Bypass` 仅对本次调用临时放宽执行策略，不要随意在不信任的脚本上使用

用 CMD 捕获 PowerShell 的输出：

```bat
for /f %%i in ('powershell -nologo -noprofile -command "(Get-Date).DayOfWeek"') do set "dow=%%i"
echo 今天是 %dow%
```

### 调用 Python、Git 等

```bat
python script.py arg1 arg2
if errorlevel 1 echo Python 脚本失败

git status
git pull && echo 更新成功 || echo 更新失败
```

### 传递退出码

被调用程序的退出码可用 `%errorlevel%` 获取；你自己的脚本也用 `exit /b 数字` 把结果传给上层（比如任务计划、CI）。

### 使用 curl 做简单的网络调用

```bat
curl -s -o result.json https://example.com/api
```

⚠️ 依赖系统是否自带 `curl`，请先 `where curl` 确认。

## 10.9 CMD 的局限性与替代方案

### 局限性

- **算术**：`set /a` 只支持 32 位整数，没有浮点数
- **字符串处理**：只有简单的截取和替换，没有正则、分割、格式化等
- **数据结构**：没有数组、字典、对象，只能用「变量名前缀」之类的技巧模拟
- **特殊字符**：`%`、`!`、`^`、`&`、`|`、引号的转义规则复杂，容易出现意料之外的行为
- **块和延迟扩展**：括号块里变量展开时机反直觉（第 5 章）
- **编码**：中文、UTF-8、代码页的处理麻烦
- **错误处理**：只有退出码，没有异常机制；个别命令的退出码约定不统一（如 `robocopy`、`ping`）
- **可读性与维护性**：脚本稍复杂就难读、难调试
- **跨平台**：只适用于 Windows

### 替代方案（按使用场景）

| 需求 | 更合适的工具 |
|---|---|
| Windows 系统管理、需要对象化输出 | **PowerShell** |
| 复杂逻辑、跨平台、数据处理 | **Python** 等通用脚本语言 |
| 想用 Linux 风格的命令和工具 | **WSL**（Windows 子系统 Linux）、Git Bash |
| 大量文件同步备份 | `robocopy`，或专门的备份软件 |
| 定时任务 | 任务计划程序（`schtasks`） |
| 复杂的自动化流程 | CI 工具或专门的构建工具 |

给初学者的取舍建议（这是我的个人判断，不是定论）：

- **日常小任务**（批量改名、备份、一键启动、收集信息）：CMD 批处理足够，写起来快，几乎所有 Windows 都能运行
- **一旦发现脚本里在拼字符串、做复杂判断、解析 JSON/CSV**：就该考虑 PowerShell 或 Python 了

## 综合练习

1. 写一个 `organize.cmd`：把当前目录的文件按扩展名归类，先只打印要执行的 `move` 命令（预演模式）
2. 改写 10.3 的备份脚本：只保留最近 7 天的备份目录（提示：可以借助 `forfiles /d -7`，请先自行 `forfiles /?` 查看用法）
3. 做一个启动器，菜单中包含「打开项目目录」「启动开发环境」「运行备份」
4. 写一个诊断脚本，把 ping 失败的目标列出到单独的文件

## 全书回顾

| 章 | 主题 | 核心 |
|---|---|---|
| 1 | 基础与环境 | cmd.exe、内部/外部命令、PATH |
| 2 | 文件与目录 | dir、copy、move、del、attrib、通配符 |
| 3 | 输入输出 | `>`、`>>`、`2>&1`、`|`、find/findstr |
| 4 | 命令组合 | `&`、`&&`、`||`、`^`、ERRORLEVEL |
| 5 | 变量 | set、`set /a`、`set /p`、延迟扩展 |
| 6 | 流程控制 | if、for、goto、call |
| 7 | 批处理 | 参数、`%~dp0`、错误处理、调试 |
| 8 | 系统管理 | tasklist、taskkill、sc、schtasks |
| 9 | 网络 | ipconfig、ping、netstat、nslookup |
| 10 | 综合 | 批量处理、备份、诊断、与其他工具协作 |
