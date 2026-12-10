# 第 6 章：CMD 流程控制

> 说明：流程控制多用于批处理文件。文中凡出现 `%%i` 的写法是**批处理文件**里的写法；直接在命令行窗口输入时，写成单个 `%i`。

## 6.1 条件判断：`if`

基本格式：

```bat
if 条件 命令
if 条件 (命令块) else (命令块)
if not 条件 命令
```

注意：`else` 必须和前面的 `)` 在**同一行**：

```bat
if exist a.txt (
    echo 存在
) else (
    echo 不存在
)
```

下面这样写是错的（`else` 单独成行）：

```bat
if exist a.txt (
    echo 存在
)
else (
    echo 不存在
)
```

## 6.2 字符串比较

用 `==`，两边通常加双引号，避免变量为空时语法出错。

```bat
set name=Tom
if "%name%"=="Tom" echo 是 Tom
if /i "%name%"=="tom" echo 忽略大小写也相等
if not "%name%"=="Jerry" echo 不是 Jerry
```

为什么要加引号：如果 `name` 为空，不加引号会变成 `if ==Tom ...`，触发语法错误。

**判断变量是否已定义 / 参数是否为空**

```bat
if defined name echo 变量 name 已定义
if not defined name echo 变量 name 未定义
if "%~1"=="" echo 没有传入第一个参数
```

## 6.3 数值比较

`==` 是**字符串**比较。要按数值比较，使用下面的运算符：

| 运算符 | 含义 |
|---|---|
| `equ` | 等于 |
| `neq` | 不等于 |
| `lss` | 小于 |
| `leq` | 小于等于 |
| `gtr` | 大于 |
| `geq` | 大于等于 |

```bat
set a=10
set b=9
if %a% gtr %b% echo 10 大于 9（按数值）
if "%a%" lss "%b%" echo 作为字符串，"10" 小于 "9"
```

第二行为什么会成立：当两边都带引号时，按字符串逐字符比较，`"1"` 在 `"9"` 之前。因此比较数字时**不要加引号**。

**退出码判断**

```bat
if errorlevel 1 echo 退出码 >= 1
if %errorlevel% equ 0 echo 成功
```

## 6.4 文件存在判断

```bat
if exist a.txt echo a.txt 存在
if not exist a.txt echo a.txt 不存在
if exist "C:\Program Files\x.txt" echo 路径有空格要加引号
if exist *.log echo 当前目录有 .log 文件（支持通配符）
```

## 6.5 目录存在判断

`exist` 对文件和目录都返回真，要专门判断目录，常见写法是在路径后加反斜杠：

```bat
if exist "C:\Windows\" echo 目录存在
if not exist "backup\" mkdir backup
```

⚠️ 网上还有 `if exist dir\nul` 的老写法，在不同系统版本下表现不一，我不确定它在新系统里是否可靠，建议用带反斜杠的写法，并在自己的机器上测一下。

## 6.6 循环：`for`

`for` 有五种形式：

| 形式 | 用途 |
|---|---|
| `for %%i in (集合) do` | 遍历文件名或一组值 |
| `for /d` | 遍历目录 |
| `for /r` | 递归遍历目录树 |
| `for /l` | 数值循环 |
| `for /f` | 逐行/逐字段解析文本或命令输出 |

### 循环变量

```bat
for %%i in (a b c) do echo %%i
```

- 循环变量名只能是**单个字母**（区分大小写：`%%i` 与 `%%I` 不同）
- 批处理里写 `%%i`，命令行里写 `%i`
- 变量可加修饰符，常用的有：

| 写法 | 含义 |
|---|---|
| `%%~fi` | 完整路径 |
| `%%~di` | 盘符 |
| `%%~pi` | 路径部分 |
| `%%~ni` | 文件名（无扩展名） |
| `%%~xi` | 扩展名 |
| `%%~nxi` | 文件名+扩展名 |
| `%%~zi` | 文件大小 |
| `%%~ti` | 修改时间 |

```bat
for %%i in (C:\Windows\notepad.exe) do (
    echo 完整路径: %%~fi
    echo 名称: %%~ni
    echo 扩展名: %%~xi
)
```

## 6.7 文件遍历

```bat
:: 遍历当前目录下所有 .txt 文件
for %%f in (*.txt) do echo 文件: %%f

:: 递归遍历（从当前目录开始，包含子目录）
for /r %%f in (*.log) do echo %%f

:: 指定起始目录
for /r C:\logs %%f in (*.log) do echo %%f
```

**逐行读取文件内容：`for /f`**

```bat
for /f "delims=" %%l in (a.txt) do echo 行: %%l
```

- `delims=` 表示不按分隔符拆分，整行读入（默认会按空格/Tab 拆分，只取第一段）
- 默认会跳过空行

**拆分字段**

```bat
:: data.csv 内容: Tom,20,Beijing
for /f "tokens=1,2,3 delims=," %%a in (data.csv) do (
    echo 姓名=%%a 年龄=%%b 城市=%%c
)
```

`tokens=1,2,3` 取第 1、2、3 段，依次放进 `%%a`、`%%b`、`%%c`（后面的字母自动按顺序递增）。

**跳过表头**

```bat
for /f "skip=1 tokens=1,2 delims=," %%a in (data.csv) do echo %%a %%b
```

**遍历命令的输出**（命令用单引号括起来）

```bat
for /f "delims=" %%i in ('dir /b /a-d *.jpg') do echo %%i
```

## 6.8 目录遍历

```bat
:: 当前目录下的所有子目录
for /d %%d in (*) do echo 目录: %%d

:: 递归遍历所有子目录
for /d /r %%d in (*) do echo %%d
```

## 6.9 数值循环

格式：`for /l %变量 in (起始,步长,结束) do 命令`

```bat
for /l %%i in (1,1,5) do echo %%i          :: 1 2 3 4 5
for /l %%i in (10,-2,0) do echo %%i        :: 10 8 6 4 2 0
for /l %%i in (1,1,3) do echo 第 %%i 次
```

在循环内计算需要延迟扩展（见第 5 章）：

```bat
@echo off
setlocal enabledelayedexpansion
set sum=0
for /l %%i in (1,1,10) do set /a sum+=%%i
echo 1 到 10 的和 = !sum!
```

## 6.10 `goto` 跳转与标签 `:label`

```bat
@echo off
set /p n=输入一个数字：
if %n% gtr 0 goto positive
echo 不是正数
goto end

:positive
echo 是正数

:end
echo 结束
```

要点：

- 标签以 `:` 开头，`goto 标签名` 跳过去（标签名不区分大小写）
- `goto :eof` 是内置的「跳到文件末尾」，不需要自己写标签
- 用 `goto` 也可以写循环：

```bat
@echo off
set i=1
:loop
if %i% gtr 5 goto :eof
echo i=%i%
set /a i+=1
goto loop
```

⚠️ 在 `for` 或括号块**里面**使用 `goto`，会中断该循环/块，写复杂逻辑时容易出乎意料，尽量把复杂逻辑放进子程序。

## 6.11 子程序：`call`

用 `call :标签` 调用同一文件里的子程序，子程序用 `exit /b` 或 `goto :eof` 返回。

```bat
@echo off
call :greet Tom
call :greet Jerry
call :add 3 5
echo 3+5 的结果是 %result%
goto :eof

:greet
echo 你好，%~1！
exit /b

:add
set /a result=%1+%2
exit /b 0
```

要点：

- 子程序里同样用 `%1`、`%2` 取参数
- 子程序**没有局部返回值**机制：常见做法是设置一个全局变量（如上例 `result`），或用 `exit /b 数字` 返回退出码
- 想让子程序里的变量不污染外面，用 `setlocal` / `endlocal` 包起来
- `call` 也能调用其他批处理文件：`call other.bat 参数`（执行完会回到当前脚本）

## 综合例子：统计目录下各类文件数量

```bat
@echo off
setlocal enabledelayedexpansion
set txt=0
set log=0
for %%f in (*.txt) do set /a txt+=1
for %%f in (*.log) do set /a log+=1
echo .txt 文件: !txt! 个
echo .log 文件: !log! 个
if !log! gtr 0 (echo 存在日志文件) else (echo 无日志文件)
```

## 本章小结

- `if`：字符串用 `==`（加引号、`/i` 忽略大小写），数值用 `equ/neq/lss/leq/gtr/geq`
- `exist` 判断文件；加反斜杠判断目录
- `for`：`in` 遍历文件、`/d` 目录、`/r` 递归、`/l` 数值、`/f` 按行/字段解析
- 循环变量单字母、区分大小写，可加 `~n`、`~x` 等修饰
- `goto` + 标签实现跳转；`call :label` 实现子程序

## 练习

1. 写脚本：输入文件名，存在则显示内容，不存在则提示
2. 用 `for /l` 输出九九乘法表的某一行
3. 用 `for /r` 统计当前目录树下 `.txt` 文件的个数
4. 写一个子程序 `:max`，传入两个数，通过变量返回较大者
