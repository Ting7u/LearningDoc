# 第二章：PowerShell 命令体系

> 目标：理解 Cmdlet 的命名规律和参数规则，学会自己"发现"命令、"读懂"帮助，做到不背命令也能用。

---

## 2.1 Cmdlet 的概念

**Cmdlet**（读作 command-let）是 PowerShell 的原生命令，本质上是一个 .NET 类，输入和输出的都是**对象**。

```
          参数
            │
            ▼
   ┌──────────────────┐
   │     Cmdlet       │
   │   Get-Process    │
   └────────┬─────────┘
            ▼
      输出：对象流
```

PowerShell 里"可以被调用的东西"一共有几类：

| 类型 | 说明 | 例子 |
|---|---|---|
| Cmdlet | 编译好的原生命令 | `Get-Process` |
| Function | 用 PowerShell 写的命令 | 自己写的函数 |
| Alias | 别名，指向另一个命令 | `ls` → `Get-ChildItem` |
| Script | `.ps1` 文件 | `.\deploy.ps1` |
| Application | 外部可执行程序 | `git.exe` |

---

## 2.2 Verb-Noun 命名规范

格式：**动词-名词**，名词通常用单数。

```
Get-Process
 │     │
 │     └── 名词：操作的对象（进程）
 └──────── 动词：做什么（获取）
```

好处是：**知道名词，就能猜出命令。**

```powershell
Get-Service      # 获取服务
Start-Service    # 启动服务
Stop-Service     # 停止服务
Restart-Service  # 重启服务
```

查看官方认可的全部动词：

```powershell
Get-Verb
```

---

## 2.3 常见动词

| 动词 | 含义 | 例子 |
|---|---|---|
| `Get` | 获取（只读，不改变状态） | `Get-ChildItem`、`Get-Content` |
| `Set` | 设置、修改已存在的内容 | `Set-Location`、`Set-Content` |
| `New` | 创建新的 | `New-Item`、`New-Object` |
| `Remove` | 删除 | `Remove-Item` |
| `Add` | 追加 | `Add-Content` |
| `Clear` | 清空内容（保留容器） | `Clear-Content` |
| `Copy` / `Move` / `Rename` | 复制 / 移动 / 重命名 | `Copy-Item` |
| `Start` / `Stop` | 启动 / 停止 | `Start-Process` |
| `Test` | 测试、验证，通常返回布尔值 | `Test-Path`、`Test-Connection` |
| `Out` | 输出到某处 | `Out-File`、`Out-String` |
| `Import` / `Export` | 导入 / 导出 | `Export-Csv` |

### 示例：文件操作的完整循环

```powershell
# 创建
New-Item -Path .\demo -ItemType Directory
New-Item -Path .\demo\a.txt -ItemType File

# 写入、追加、读取
Set-Content -Path .\demo\a.txt -Value "第一行"
Add-Content -Path .\demo\a.txt -Value "第二行"
Get-Content -Path .\demo\a.txt

# 判断是否存在
Test-Path .\demo\a.txt          # True

# 复制、改名
Copy-Item .\demo\a.txt .\demo\b.txt
Rename-Item .\demo\b.txt c.txt

# 删除（-Recurse 删除目录及其内容）
Remove-Item .\demo -Recurse
```

---

## 2.4 命令别名

别名是命令的简称，用来**在交互中少打字**。

```powershell
Get-Alias              # 列出所有别名
Get-Alias ls           # ls 指向什么
Get-Alias -Definition Get-ChildItem   # 反查：谁指向 Get-ChildItem
```

常见别名（Windows 上）：

| 别名 | 真实命令 |
|---|---|
| `ls`、`dir`、`gci` | `Get-ChildItem` |
| `cd`、`sl` | `Set-Location` |
| `cat`、`gc`、`type` | `Get-Content` |
| `cp`、`copy` | `Copy-Item` |
| `mv`、`move` | `Move-Item` |
| `rm`、`del` | `Remove-Item` |
| `pwd` | `Get-Location` |
| `cls`、`clear` | `Clear-Host` |
| `?` | `Where-Object` |
| `%` | `ForEach-Object` |

### 关于别名的建议

- **交互时**随便用，省事。
- **写脚本时**尽量写全名：别名在不同系统/版本上可能不同（例如在 Linux 上 `ls` 通常调用系统的 `ls` 程序，而不是别名；Windows PowerShell 5.1 里的 `curl`、`wget` 是 `Invoke-WebRequest` 的别名，PowerShell 7 中已去掉，这一点请以你机器上 `Get-Alias` 的结果为准）。

### 自定义别名

```powershell
Set-Alias -Name np -Value notepad
np                      # 打开记事本
```

只对当前会话有效。想永久保存，要写进配置文件（`$PROFILE`），以后章节再讲。

---

## 2.5 命令参数

参数的基本写法：`-参数名 值`

```powershell
Get-ChildItem -Path C:\Windows -Filter *.exe
```

```
Get-ChildItem  -Path C:\Windows  -Filter *.exe
    命令         参数名   参数值     参数名   参数值
```

### 开关参数（Switch）

没有值，写上就表示"开启"：

```powershell
Get-ChildItem -Recurse        # 递归子目录
Remove-Item .\demo -Recurse   # 递归删除
```

### 通用参数（几乎所有 Cmdlet 都支持）

| 参数 | 作用 |
|---|---|
| `-Verbose` | 显示详细过程信息 |
| `-Debug` | 显示调试信息 |
| `-ErrorAction` | 出错时怎么办（`Stop`、`Continue`、`SilentlyContinue` 等） |
| `-WhatIf` | **只演示，不真正执行**（支持的命令才有效） |
| `-Confirm` | 执行前逐项确认 |

`-WhatIf` 是危险操作前的好习惯：

```powershell
Remove-Item .\demo -Recurse -WhatIf
```

示例输出（示意）：

```
What if: Performing the operation "Remove Directory" on target "C:\...\demo".
```

---

## 2.6 必选参数与可选参数

在帮助中的"语法"部分，可以从括号形式判断：

```powershell
Get-Help Get-Content
```

语法片段（示意）：

```
Get-Content [-Path] <string[]> [-TotalCount <long>] [-Tail <int>] ...
```

读法规则：

| 写法 | 含义 |
|---|---|
| `-Name <类型>` | 参数名必须写，值必填 |
| `[-Name <类型>]` | 整个参数**可选** |
| `[-Name] <类型>` | 参数名可省略（位置参数），但该参数是否必填看有无外层 `[ ]` |
| `<string[]>` | 值的类型，`[]` 表示可以传多个 |

要确认某个参数是否必填，最可靠的方法是：

```powershell
Get-Help Get-Content -Parameter Path
```

输出里会有 `Required?`、`Position?`、`Accept pipeline input?` 等字段。

---

## 2.7 位置参数与命名参数

**命名参数**：写出参数名，顺序随意。

```powershell
Copy-Item -Path .\a.txt -Destination .\b.txt
Copy-Item -Destination .\b.txt -Path .\a.txt     # 顺序换了，结果一样
```

**位置参数**：省略参数名，**按位置**对应。

```powershell
Copy-Item .\a.txt .\b.txt       # 第 1 个值给 Path，第 2 个给 Destination
```

```
Copy-Item   .\a.txt    .\b.txt
              │           │
          位置 0→Path  位置 1→Destination
```

规则与建议：

- 位置参数是否存在、位置编号是多少，由每个命令自己定义，看帮助里的 `Position?`
- 交互时可以省略，**脚本里推荐写全参数名**，可读性好，也不怕将来命令改动
- 参数名只要**不产生歧义**，可以只写前几个字母（如 `-Rec` 代表 `-Recurse`），但仅限交互使用

---

## 2.8 参数补全

PowerShell 的补全非常强大，**用好它能少记一半命令**。

| 按键 | 效果 |
|---|---|
| `Tab` | 补全命令名、参数名、路径、参数值 |
| `Shift + Tab` | 反向切换候选 |
| `Ctrl + 空格` | 显示所有候选菜单（PSReadLine 默认的 MenuComplete） |

例：

```powershell
Get-Pro<Tab>              →  Get-Process
Get-Process -Na<Tab>      →  Get-Process -Name
Set-Location C:\Pro<Tab>  →  Set-Location C:\Program Files
Get-Service -Status <Tab> →  依次出现 Running、Stopped 等可选值（支持枚举的参数）
```

通配符也可以直接使用：

```powershell
Get-Process -Name chr*        # 名字以 chr 开头的进程
Get-ChildItem *.txt
```

---

## 2.9 命令发现：Get-Command

```powershell
Get-Command                               # 所有可用命令（很多）
Get-Command *process*                     # 名字含 process
Get-Command -Verb Get                     # 所有 Get-* 命令
Get-Command -Noun Service                 # 所有 *-Service 命令
Get-Command -CommandType Cmdlet           # 只看 Cmdlet
Get-Command -Module Microsoft.PowerShell.Management
```

### 经典的发现流程

假设你想"管理服务"，却不知道命令：

```powershell
# 第 1 步：用名词关键词找
Get-Command *service*

# 第 2 步：对感兴趣的命令查示例
Get-Help Stop-Service -Examples

# 第 3 步：先 -WhatIf 试
Stop-Service -Name Spooler -WhatIf
```

---

## 2.10 命令帮助：Get-Help

```powershell
Get-Help Get-Service                  # 概要
Get-Help Get-Service -Examples        # 示例
Get-Help Get-Service -Parameter Name  # 只看某个参数
Get-Help Get-Service -Full            # 全部
Get-Help Get-Service -Online          # 在线版本
help Get-Service                      # help 是分页显示的函数
Get-Service -?                        # 简写
```

如何读 `-Examples` 的输出：

```
-------------------------- Example 1 --------------------------
Get-Service                       ← 要运行的命令
                                  ← 空行
This command gets all of the ...  ← 对命令的解释
```

---

## 2.11 命令示例与在线帮助

### 把示例变成自己的

学习新命令的"标准动作"：

1. `Get-Help 命令 -Examples`，挑最简单的一条
2. 在不破坏数据的前提下运行，观察输出
3. 把输出管道给 `Get-Member`（第三章），看它有哪些属性
4. 改参数，试出不同结果

### 实战：查找占用内存最多的 3 个进程

```powershell
Get-Process | Sort-Object WorkingSet -Descending | Select-Object -First 3 Name, Id, WorkingSet
```

读法：获取所有进程 → 按工作集（内存）降序 → 取前 3 个，只显示 Name、Id、WorkingSet 三列。

### 在线帮助

```powershell
Get-Help Get-Process -Online
```

在线文档通常比本地帮助更新。部分命令没有在线页面，或者本地没有下载帮助，这时请先 `Update-Help`。

---

## 本章小结

1. Cmdlet 命名是 **动词-名词**，知道名词就能猜命令。
2. `Get` 只读，`Set` 修改，`New` 创建，`Remove` 删除，`Test` 返回布尔。
3. 别名适合交互，脚本里写全名。
4. 参数分命名参数、位置参数、开关参数；脚本里推荐写全参数名。
5. 危险操作先加 `-WhatIf`。
6. 学新命令的三步：`Get-Command` 找 → `Get-Help -Examples` 看 → 小范围试。

## 练习

1. 用 `Get-Command -Noun Item` 列出所有对 Item 操作的命令，指出哪个是复制、哪个是重命名。
2. 用 `Get-Alias -Definition Get-ChildItem` 找出它的所有别名。
3. 用 `Get-Help Get-ChildItem -Parameter Filter` 说出该参数的类型、位置、是否必填。
4. 创建一个测试文件夹，写入 3 行文字，用 `Get-Content -Tail 1` 读取最后一行，最后用 `Remove-Item -WhatIf` 预览删除，再真正删除。
