# 第 7 章：批处理脚本（Batch）

## 7.1 `.bat` 与 `.cmd`

两者都是文本文件，用 `cmd.exe` 解释执行，绝大多数情况下**写法和效果一样**。

据我所知的区别：对少数命令（如 `set`、`path`、`assoc`、`ftype`、`prompt` 等），`.bat` 只在出错时才设置 `ERRORLEVEL`，而 `.cmd` 无论成败都会设置。这点细节我没有在你的系统上验证过，实际写脚本时统一选一种即可，新写的脚本建议用 `.cmd`，兼容旧习惯用 `.bat`，两种都很常见。

**运行方式**

- 双击（执行完窗口会立刻关闭，看不到输出）
- 在 CMD 窗口里输入脚本名：`myscript.bat`（推荐，输出会留在窗口里）
- 脚本末尾加 `pause`，让窗口等待按键

## 7.2 批处理文件结构

一个典型的脚本结构：

```bat
@echo off
setlocal enabledelayedexpansion
title 我的脚本

rem ===== 1. 参数检查 =====
if "%~1"=="" goto usage

rem ===== 2. 变量定义 =====
set "TARGET=%~1"

rem ===== 3. 主逻辑 =====
echo 正在处理 %TARGET% ...
call :process "%TARGET%"
if errorlevel 1 goto fail

rem ===== 4. 正常结束 =====
echo 完成
exit /b 0

:usage
echo 用法: %~nx0 目录路径
exit /b 1

:fail
echo 处理失败
exit /b 2

:process
rem 子程序放在文件后部，主逻辑要在它之前 exit/goto，避免“顺序掉进去”
if not exist "%~1\" exit /b 1
dir /b "%~1"
exit /b 0
```

要点：

- 主流程和子程序之间必须用 `exit /b` 或 `goto :eof` 隔开，否则主流程会顺序执行进子程序
- `endlocal` 在脚本结束时会自动执行，可以省略

## 7.3 脚本参数：`%1`、`%2`

```bat
@echo off
echo 第 1 个参数: %1
echo 第 2 个参数: %2
echo 脚本名: %0
```

运行 `args.bat apple "big banana"`：

```
第 1 个参数: apple
第 2 个参数: "big banana"
脚本名: args.bat
```

- `%1`～`%9` 最多直接取 9 个
- 去掉引号用 `%~1`
- 常用修饰：`%~n1`（文件名）、`%~x1`（扩展名）、`%~f1`（完整路径）

**检查参数是否缺失**

```bat
if "%~1"=="" (
    echo 缺少参数
    exit /b 1
)
```

## 7.4 参数集合：`%*`

`%*` 代表**所有参数**（原样，包括引号）。

```bat
@echo off
echo 全部参数: %*
```

常用于「转发参数」：

```bat
@echo off
python tool.py %*
```

## 7.5 参数移位：`shift`

`shift` 把参数向左移一位：`%2` 变成 `%1`，原 `%1` 被丢弃。常用于处理任意个数的参数。

```bat
@echo off
:next
if "%~1"=="" goto done
echo 处理: %~1
shift
goto next
:done
echo 全部处理完毕
```

运行 `loop.bat a b c`：

```
处理: a
处理: b
处理: c
全部处理完毕
```

⚠️ `shift` 之后 `%*` **不会**随之改变（它仍然包含最初的全部参数），混用时要小心。

## 7.6 脚本自身路径：`%~dp0`

`%~dp0` = 脚本所在的**盘符 + 目录**，以 `\` 结尾。

```bat
@echo off
echo 脚本位置: %~dp0
echo 脚本文件: %~f0
echo 脚本名称: %~nx0
```

用途：不管从哪个目录运行脚本，都能引用与脚本同目录的文件。

```bat
@echo off
cd /d "%~dp0"
type config.txt
copy "%~dp0data.txt" "%TEMP%\"
```

## 7.7 注释：`rem`

```bat
rem 这是注释
:: 这也是注释（本质是一个无效标签，速度略快）
```

⚠️ `::` 不要写在 `( ... )` 括号块或 `for` 循环体内，容易出现语法错误；块内用 `rem`。

## 7.8 `echo off`

```bat
@echo off
```

- `echo off`：之后的命令不再显示命令本身，只显示输出
- 开头的 `@`：让 `echo off` 这一行自己也不显示
- 想暂时打开回显用于调试：`echo on`

只隐藏某一行：

```bat
@dir /b
```

## 7.9 脚本调用

```bat
call other.bat arg1       :: 执行完回到当前脚本，继续往下
other.bat arg1            :: 不加 call：控制权交给 other.bat，当前脚本后面的内容不再执行（除非是在 cmd /c 中）
start "" other.bat        :: 新窗口异步运行，当前脚本继续
start /wait "" other.bat  :: 新窗口运行，并等待结束
cmd /c other.bat          :: 在新的 cmd 进程中运行，结束后回来
```

要点：

- 调用另一个批处理，**一般用 `call`**
- 被调用脚本里的 `set`，在 `call` 时会影响当前环境（同一个 cmd 进程）
- 用 `cmd /c` 则变量互不影响（子进程）

## 7.10 错误处理

```bat
@echo off
setlocal

rem 1. 检查前提
if not exist "%~1" (
    echo 错误: 文件不存在 "%~1" 1>&2
    exit /b 1
)

rem 2. 检查命令结果
copy "%~1" "%TEMP%\" > nul
if errorlevel 1 (
    echo 错误: 复制失败 1>&2
    exit /b 2
)

rem 3. && / || 简写
del "%TEMP%\%~nx1" > nul && echo 清理完成 || echo 清理失败

exit /b 0
```

要点：

- 用 `exit /b 数字` 返回退出码，调用方用 `%errorlevel%` 取得
- `1>&2` 把信息输出到标准错误，便于和正常输出分流
- 每个关键命令之后立刻检查，因为 `ERRORLEVEL` 会被后续命令覆盖
- 对可能出现的情况预先 `if exist`、`if defined` 检查，比事后处理更清晰

## 7.11 脚本调试

| 方法 | 做法 |
|---|---|
| 显示每条命令 | 去掉 `@echo off`，或临时改成 `echo on` |
| 打印变量 | 在关键位置 `echo [DEBUG] x=%x%` |
| 暂停查看 | 使用 `pause` |
| 保留窗口看报错 | 先打开 CMD，再在里面运行脚本，不要双击 |
| 保存运行记录 | `script.bat > run.log 2>&1` |
| 保持窗口 | `cmd /k script.bat` |
| 看全部变量 | 在脚本中加一行 `set` |

分段调试技巧：把后面部分先注释掉，在中间 `exit /b` 逐段验证。

**中文乱码问题**

⚠️ 我对不同系统版本的细节没有逐一验证，常见情况是：中文 Windows 的 CMD 默认代码页多为 GBK（936）。脚本若保存为 UTF-8，直接运行可能出现乱码。可选做法：

- 把脚本保存为「ANSI」编码（在中文系统上即 GBK）
- 或在脚本开头加 `chcp 65001 > nul`，并将文件保存为不带 BOM 的 UTF-8（BOM 可能导致第一行出现异常，具体行为请自己测试）

## 7.12 批处理实践

### 实践 1：带参数检查的文件备份

`bak.cmd`：

```bat
@echo off
setlocal
if "%~1"=="" (
    echo 用法: %~nx0 文件路径
    exit /b 1
)
if not exist "%~1" (
    echo 文件不存在: %~1
    exit /b 2
)
if not exist "%~dp0backup\" mkdir "%~dp0backup"
copy /y "%~1" "%~dp0backup\%~nx1.bak" > nul && echo 已备份 || (echo 备份失败 & exit /b 3)
```

### 实践 2：处理任意个数参数

`showall.cmd`：

```bat
@echo off
set n=0
:loop
if "%~1"=="" goto end
set /a n+=1
echo 参数 %n%: %~1
shift
goto loop
:end
echo 共 %n% 个参数
```

### 实践 3：简易日志函数

```bat
@echo off
set "LOG=%~dp0run.log"
call :log 开始运行
call :log 正在处理
call :log 运行结束
goto :eof

:log
echo [%date% %time%] %* >> "%LOG%"
exit /b
```

## 本章小结

- `.bat` 与 `.cmd` 基本通用，用 `@echo off` 开头
- `%1`…`%9`、`%*`、`shift` 处理参数；`%~dp0` 定位脚本自身
- `rem` 注释最稳妥；块内避免 `::`
- 调用其他脚本用 `call`
- 错误处理：参数检查 + `errorlevel` + `exit /b`
- 调试：去掉 `@echo off`、打印变量、重定向日志

## 练习

1. 写 `hello.cmd`：有参数时问候该名字，没有参数时提示用法
2. 写脚本：用 `shift` 把所有参数连成一行输出
3. 写脚本：无论从哪个目录运行，都读取与脚本同目录的 `config.txt`
4. 故意写一个有错误的脚本，用 `echo on` 和日志重定向找出问题
