# 第一章：PowerShell 基础与运行环境

> 目标：搞清楚 PowerShell 是什么、有哪几个版本、在哪里运行、一条命令是怎么被执行的，以及第一次遇到"脚本无法运行"该怎么办。

---

## 1.1 PowerShell 的概念与发展

**PowerShell = 命令行 Shell + 脚本语言 + 自动化框架。**

和传统 `cmd` 最大的区别：

| 对比项 | cmd | PowerShell |
|---|---|---|
| 命令之间传递的数据 | 纯文本 | **对象**（带属性和方法） |
| 命令风格 | 各自为政（`dir`、`copy`、`ipconfig`） | 统一的 `动词-名词`（`Get-ChildItem`） |
| 脚本能力 | 批处理，较弱 | 完整的脚本语言（变量、函数、类、异常处理） |
| 可访问的能力 | 外部程序为主 | 直接调用 .NET 类库、COM、WMI/CIM 等 |

发展脉络（概要）：

```
2006 前后       PowerShell 1.0（最初代号 Monad）
   │
Windows PowerShell 5.1   ← Windows 自带，基于 .NET Framework，只支持 Windows
   │
PowerShell 6 / 7+        ← 开源、跨平台（Windows / Linux / macOS），基于 .NET（Core）
```

> 说明：具体的发布年份、最新小版本号我不在这里写死，请以官方文档为准。

---

## 1.2 Windows PowerShell 与 PowerShell 7+

这是初学者最容易混淆的地方。**它们是两个不同的程序，可以同时安装。**

| 项目 | Windows PowerShell 5.1 | PowerShell 7+ |
|---|---|---|
| 可执行文件 | `powershell.exe` | `pwsh.exe` |
| 运行时 | .NET Framework | .NET（跨平台） |
| 平台 | 仅 Windows | Windows / Linux / macOS |
| 是否随 Windows 自带 | 是 | 否，需要自己安装 |
| 是否继续加新功能 | 否（仅维护） | 是 |
| 内置 ISE | 有 | 没有 |

### 如何确认自己当前是哪个版本

```powershell
$PSVersionTable
```

示例输出（因机器而异，仅示意）：

```
Name                           Value
----                           -----
PSVersion                      7.x.x
PSEdition                      Core
OS                             Microsoft Windows 10.0.xxxxx
...
```

- `PSEdition` 为 `Desktop` → Windows PowerShell 5.1
- `PSEdition` 为 `Core` → PowerShell 7+

只看主版本号：

```powershell
$PSVersionTable.PSVersion.Major
```

**建议**：新学习以 PowerShell 7+ 为主，同时知道 5.1 的存在，因为很多老服务器、老脚本仍然跑在 5.1 上。

---

## 1.3 PowerShell 控制台

控制台就是那个蓝色（5.1 默认）或黑色的窗口，里面有提示符：

```
PS C:\Users\Alice>
```

- `PS`：表示 PowerShell
- `C:\Users\Alice`：当前所在位置
- `>`：等待输入

常用小技巧：

| 操作 | 方法 |
|---|---|
| 查看历史命令 | 上 / 下方向键 |
| 搜索历史 | `Ctrl + R`（PSReadLine 提供，默认可用） |
| 自动补全 | `Tab` |
| 取消当前正在运行的命令 | `Ctrl + C` |
| 清屏 | `Clear-Host`（别名 `cls`、`clear`） |

---

## 1.4 PowerShell ISE

ISE（Integrated Scripting Environment）是 Windows PowerShell 5.1 自带的图形化脚本编辑器。

- 只存在于 Windows PowerShell 5.1，**PowerShell 7 不使用它**
- 官方已不再为它添加新功能
- 现在更推荐：**Visual Studio Code + PowerShell 扩展**，支持 PowerShell 7、调试、智能提示

> 如果你在老教程里看到"打开 ISE 编写脚本"，现在可以用 VS Code 代替。

---

## 1.5 PowerShell 终端与 Windows Terminal

容易混淆的三个概念，用图理清：

```
┌─────────────────────────────────────────────┐
│  终端程序（外壳窗口）                         │
│  例如：Windows Terminal / 传统控制台窗口      │
│  ┌───────────────────────────────────────┐  │
│  │  Shell（命令解释器）                   │  │
│  │  例如：PowerShell 7 / PowerShell 5.1   │  │
│  │        / cmd / bash                    │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

- **终端**：负责显示文字、标签页、字体、配色
- **Shell**：真正理解和执行你输入的命令
- **Windows Terminal**：一个现代终端，可以在不同标签页里分别运行 PowerShell 7、Windows PowerShell、cmd 等

所以"换终端"不会改变命令的行为，"换 Shell"才会。

---

## 1.6 PowerShell 的启动与退出

### 启动

| 方式 | 说明 |
|---|---|
| `Win + R`，输入 `powershell` | 启动 Windows PowerShell 5.1 |
| `Win + R`，输入 `pwsh` | 启动 PowerShell 7+（前提是已安装） |
| 开始菜单搜索 PowerShell | 可选"以管理员身份运行" |
| Windows Terminal 新建标签页 | 选择对应的 Profile |
| 在其他 Shell 中输入 `pwsh` | 在当前窗口里嵌套启动 |

### 以管理员身份运行

修改系统设置、管理服务等操作需要管理员权限。普通窗口执行时会得到"拒绝访问"一类的错误。

### 带参数启动（以后写自动化会用到）

```powershell
# 不加载个人配置文件，执行一条命令后退出
pwsh -NoProfile -Command "Get-Date"

# 执行一个脚本文件
pwsh -File .\hello.ps1
```

### 退出

```powershell
exit
```

在嵌套启动的 PowerShell 中，`exit` 只会退出当前这一层，回到外层 Shell。

---

## 1.7 命令执行机制

当你按下回车，PowerShell 大致做了这些事：

```
你输入：  Get-Process | Sort-Object CPU
              │
              ▼
        ┌───────────┐
        │  解析器    │  拆分成：命令、参数、管道符
        └─────┬─────┘
              ▼
        ┌───────────────┐
        │ 命令查找       │  按优先级找到要执行的是什么
        └─────┬─────────┘
              ▼
        ┌───────────┐
        │  执行      │  产生对象（或外部程序的文本输出）
        └─────┬─────┘
              ▼
        ┌───────────┐
        │ 格式化输出 │  把对象显示成表格/列表给你看
        └───────────┘
```

### 命令查找优先级

同名时，PowerShell 按以下顺序选择：

```
1. 别名（Alias）
2. 函数（Function）
3. Cmdlet
4. 外部程序（.exe、外部脚本等）
```

用 `Get-Command` 可以看到某个名字到底指向什么：

```powershell
Get-Command ls
Get-Command Get-Process
Get-Command ping
```

示例输出（示意）：

```
CommandType     Name          Version    Source
-----------     ----          -------    ------
Alias           ls -> Get-ChildItem
Cmdlet          Get-Process   7.x.x.x    Microsoft.PowerShell.Management
Application     PING.EXE      10.0.x.x   C:\Windows\system32\PING.EXE
```

---

## 1.8 内部命令与外部程序

| 类型 | 例子 | 输出的是什么 |
|---|---|---|
| Cmdlet（内部命令） | `Get-Process`、`Get-Service` | **对象** |
| 函数 | `mkdir`（在 Windows PowerShell 中实现为函数）、自己写的函数 | 对象 |
| 外部程序 | `ping`、`ipconfig`、`git`、`node` | **文本**（字符串） |

对比一下：

```powershell
# Cmdlet：输出对象，可以直接按属性排序
Get-Process | Sort-Object CPU -Descending | Select-Object -First 3

# 外部程序：输出是文本行，PowerShell 只能把它当字符串处理
ping 127.0.0.1
```

要点：

- 外部程序执行后，退出码保存在 `$LASTEXITCODE` 中
- 路径里有空格时，要用调用运算符 `&`：

```powershell
& "C:\Program Files\MyTool\tool.exe" --help
```

- 当前目录下的程序必须写 `.\`，PowerShell 不会默认到当前目录找命令：

```powershell
.\hello.ps1     # 正确
hello.ps1       # 通常会找不到
```

---

## 1.9 命令帮助系统

PowerShell 的帮助系统是它最重要的学习工具，**以后遇到不认识的命令先用它**。

```powershell
Get-Help Get-Process              # 基本帮助
Get-Help Get-Process -Examples    # 只看示例（最常用）
Get-Help Get-Process -Detailed    # 详细
Get-Help Get-Process -Full        # 完整
Get-Help Get-Process -Online      # 打开在线文档
Get-Help about_*                  # 列出概念性主题文章
Get-Help about_Operators          # 阅读某个主题
```

> 帮助内容默认可能只有精简版，需要下载完整版：
> ```powershell
> Update-Help        # 需要管理员权限，且需要联网
> ```

查找命令：

```powershell
Get-Command *service*              # 名字包含 service 的命令
Get-Command -Verb Get -Noun Process
Get-Command -Module Microsoft.PowerShell.Management
```

---

## 1.10 执行策略基础

### 现象

第一次运行脚本时，可能看到：

```
无法加载文件 xxx.ps1，因为在此系统上禁止运行脚本。
```

这是**执行策略（Execution Policy）**在起作用。

### 常见策略

| 策略 | 含义 |
|---|---|
| `Restricted` | 不允许运行脚本文件，只能交互输入命令 |
| `AllSigned` | 所有脚本都必须有受信任的签名 |
| `RemoteSigned` | 本地脚本可运行，从网络下载的脚本需要签名 |
| `Unrestricted` | 都能运行，来自网络的会提示确认 |
| `Bypass` | 不阻止、不警告 |
| `Undefined` | 当前作用域未设置 |

### 查看与设置

```powershell
Get-ExecutionPolicy            # 当前生效的策略
Get-ExecutionPolicy -List      # 各作用域的策略

# 只对当前用户设置（不需要管理员）
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

# 只对当前这个 PowerShell 进程生效，关闭窗口就恢复
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

> 关于默认值：不同版本、不同 Windows 版本（客户端 / 服务器）的默认策略不完全一样，我不确定你机器上的具体默认值，请用 `Get-ExecutionPolicy -List` 自己确认。

### 一个重要认知

执行策略主要是**防止误运行脚本的安全带，不是安全边界**。它拦不住有意绕过的人，也不能替代权限控制。在 Linux / macOS 上，执行策略不起作用。

---

## 本章小结

1. PowerShell 是 Shell + 脚本语言；核心特点是**命令输出对象**。
2. `powershell.exe` 是 5.1（Windows 自带），`pwsh.exe` 是 7+（跨平台、需安装），用 `$PSVersionTable` 区分。
3. 终端和 Shell 是两回事。
4. 命令查找优先级：别名 → 函数 → Cmdlet → 外部程序。
5. 学习的三件套：`Get-Command`、`Get-Help`、`Get-Member`（第三章）。
6. 脚本运行不了时，先看 `Get-ExecutionPolicy -List`。

## 练习

1. 运行 `$PSVersionTable`，说出你当前是 5.1 还是 7+。
2. 用 `Get-Command` 查看 `ls`、`ping`、`Get-Date` 分别是什么类型。
3. 用 `Get-Help Get-Date -Examples` 找出一个你看得懂的示例并运行。
4. 新建 `hello.ps1`，内容为 `Write-Host "Hello"`，尝试用 `.\hello.ps1` 运行；若被拦截，用 `Process` 作用域临时放开后再试。
