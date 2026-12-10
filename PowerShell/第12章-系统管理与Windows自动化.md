# 第十二章：系统管理与 Windows 自动化

> 本章目标：用 PowerShell 管理 Windows 的进程、服务、账户、注册表、日志、计划任务、磁盘，并理解 CIM/WMI。
>
> **前提**：本章大部分命令只适用于 **Windows**，许多操作需要**管理员权限**（右键“以管理员身份运行”）。示例未在本环境实际运行，涉及修改系统的命令请先在虚拟机/测试机上验证。
>
> **版本差异先看这里**：
>
> | 功能 | Windows PowerShell 5.1 | PowerShell 7.x |
> |---|---|---|
> | `Get-EventLog` / `Write-EventLog` / `New-EventLog` | 有 | 没有（用 `Get-WinEvent`） |
> | `Get-WmiObject` 等 WMI cmdlet | 有 | 没有（用 `Get-CimInstance`） |
> | `Get-LocalUser` 等本地账户 cmdlet | 有 | 见 12.3 说明 |

---

## 12.1 进程管理

```powershell
Get-Process                           # 所有进程
Get-Process -Name chrome              # 按名称（不带 .exe）
Get-Process -Id 1234
Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 5
```

内存占用 Top 5，并把字节换成 MB：

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 5 Name, Id,
        @{ n = 'MemMB'; e = { [math]::Round($_.WorkingSet64 / 1MB, 1) } }
```

### 启动、等待、停止

```powershell
Start-Process notepad                                   # 启动
$p = Start-Process notepad -PassThru                    # 拿到进程对象
Start-Process powershell -Verb RunAs                    # 以管理员身份启动（会弹 UAC）
Start-Process ping -ArgumentList '127.0.0.1','-n','2' -Wait -NoNewWindow   # 等待结束

Stop-Process -Id $p.Id                                  # 结束进程
Stop-Process -Name notepad -Force                       # 强制结束同名进程
Wait-Process -Id $p.Id -Timeout 10                      # 等待进程退出（最多 10 秒）
```

- `Stop-Process -Force` 会**强制终止**，可能导致未保存数据丢失，谨慎使用。
- 先 `Get-Process -Name xxx` 确认命中了哪些进程，再 Stop。

### 实用示例：找出占用 CPU 累计最多的进程

```powershell
Get-Process | Where-Object CPU | Sort-Object CPU -Descending | Select-Object -First 5 Name, Id, CPU
```

> `CPU` 属性是进程累计占用的处理器时间（秒），不是“当前 CPU 百分比”。要看实时百分比需要用性能计数器（`Get-Counter`），这里不展开。

---

## 12.2 服务管理

```powershell
Get-Service                                   # 所有服务
Get-Service Spooler | Select-Object Name, Status, StartType
Get-Service | Where-Object Status -eq 'Running'
Get-Service -DisplayName '*Update*'
```

```powershell
Start-Service Spooler
Stop-Service Spooler
Restart-Service Spooler
Suspend-Service / Resume-Service              # 仅部分服务支持暂停

Set-Service Spooler -StartupType Manual       # Automatic / Manual / Disabled
```

> 以上改变服务状态的命令需要管理员权限。

停掉有依赖服务的服务时，需要 `-Force`（会连带停止依赖它的服务）：

```powershell
Stop-Service Spooler -Force
```

### 查看依赖关系

```powershell
(Get-Service Spooler).DependentServices      # 依赖它的服务
(Get-Service Spooler).ServicesDependedOn     # 它依赖的服务
```

### 创建服务（了解即可）

```powershell
New-Service -Name MyLabSvc -BinaryPathName 'C:\Tools\mysvc.exe' -DisplayName 'My Lab Service' -StartupType Manual
```

`New-Service` 要求可执行文件本身是一个“真正的 Windows 服务程序”，普通 `.exe` 或 `.ps1` 不能直接这样注册。删除服务：Windows PowerShell 5.1 没有 `Remove-Service`（PowerShell 6+ 才有），可用 `sc.exe delete MyLabSvc`。

### 示例：确保关键服务在运行（幂等）

```powershell
$names = 'Spooler', 'W32Time'
foreach ($n in $names) {
    $svc = Get-Service -Name $n -ErrorAction SilentlyContinue
    if (-not $svc)                     { Write-Warning "$n 不存在"; continue }
    if ($svc.Status -ne 'Running')     { Start-Service $n; Write-Host "已启动 $n" }
    else                               { Write-Host "$n 已在运行" }
}
```

---

## 12.3 用户与账户管理

### 本地用户与组

由 `Microsoft.PowerShell.LocalAccounts` 模块提供（Windows PowerShell 5.1 内置）：

```powershell
Get-LocalUser
Get-LocalGroup
Get-LocalGroupMember -Group Administrators

$pwd = Read-Host '输入密码' -AsSecureString
New-LocalUser -Name labuser -Password $pwd -FullName 'Lab User' -Description '测试账户'
Add-LocalGroupMember -Group Users -Member labuser

Disable-LocalUser -Name labuser
Enable-LocalUser  -Name labuser
Remove-LocalUser  -Name labuser
```

> **关于 PowerShell 7**：早期的 PowerShell 7 版本中，这些本地账户 cmdlet 需要通过 Windows PowerShell 兼容层才能使用。我不确定从哪个具体版本起可以原生使用，请在你的版本上执行 `Get-Command Get-LocalUser` 验证。

### 当前身份与是否管理员

```powershell
whoami
$id = [Security.Principal.WindowsIdentity]::GetCurrent()
$id.Name

# 判断当前会话是否为管理员
$isAdmin = ([Security.Principal.WindowsPrincipal]$id).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
$isAdmin
```

脚本开头常用这个判断来要求管理员权限：

```powershell
if (-not $isAdmin) { throw '请以管理员身份运行此脚本。' }
```

### 域账户

域用户管理（`Get-ADUser` 等）依赖 **ActiveDirectory 模块**（通常来自 RSAT 工具），需要域环境，本章不展开。

### 安全提示

- 不要把明文密码写进脚本。交互输入用 `Read-Host -AsSecureString`；自动化场景可考虑 `Get-Credential`、`SecretManagement` 模块或系统凭据管理（详见第十四、十五章）。

---

## 12.4 注册表管理

注册表通过 **Registry Provider** 暴露为 `HKLM:` 和 `HKCU:` 两个驱动器。

```powershell
# 读取
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' |
    Select-Object ProductName, CurrentBuild, DisplayVersion

Get-ItemPropertyValue 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' -Name ProductName
```

> `DisplayVersion` 值在较新的 Windows 10/11 上才有，旧系统上可能没有。

### 创建、修改、删除（用自己的测试键）

```powershell
# 项（Key）= 类似目录，用 New-Item / Remove-Item
New-Item -Path 'HKCU:\Software\MyLab' -Force

# 值（Value）= 键下的属性，用 *-ItemProperty
New-ItemProperty -Path 'HKCU:\Software\MyLab' -Name Enabled -Value 1 -PropertyType DWord -Force
New-ItemProperty -Path 'HKCU:\Software\MyLab' -Name Title   -Value 'Hello' -PropertyType String -Force

Set-ItemProperty    -Path 'HKCU:\Software\MyLab' -Name Enabled -Value 0
Remove-ItemProperty -Path 'HKCU:\Software\MyLab' -Name Title
Remove-Item         -Path 'HKCU:\Software\MyLab' -Recurse
```

常用 `-PropertyType`：`String`、`ExpandString`、`Binary`、`DWord`、`QWord`、`MultiString`。

### 备份与恢复

```powershell
reg export 'HKCU\Software\MyLab' C:\Backup\mylab.reg /y
reg import C:\Backup\mylab.reg
```

### 示例：列出已安装软件（读取卸载键）

```powershell
$paths = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
         'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*'

Get-ItemProperty $paths -ErrorAction SilentlyContinue |
    Where-Object DisplayName |
    Select-Object DisplayName, DisplayVersion, Publisher |
    Sort-Object DisplayName
```

### 其他配置单元

`HKEY_USERS`、`HKEY_CLASSES_ROOT` 默认没有驱动器，可以自行映射：

```powershell
New-PSDrive -Name HKU -PSProvider Registry -Root HKEY_USERS
```

> **警告**：修改注册表错误可能导致系统或程序无法正常工作。修改前先备份，并优先在测试环境验证；改 `HKLM:` 需要管理员权限。

---

## 12.5 事件日志

推荐使用 `Get-WinEvent`（5.1 与 7.x 都有）。

```powershell
Get-WinEvent -ListLog *                                  # 列出日志（量很大，可加过滤）
Get-WinEvent -LogName System -MaxEvents 10
```

### 高效过滤：`-FilterHashtable`

```powershell
# 最近 24 小时 System 日志中的错误
Get-WinEvent -FilterHashtable @{
    LogName   = 'System'
    Level     = 2                           # 1=严重 2=错误 3=警告 4=信息
    StartTime = (Get-Date).AddDays(-1)
} -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Id, ProviderName, Message -First 20

# 指定事件 ID（例：4624 是 Security 日志中的“登录成功”，读取 Security 日志需要管理员权限）
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4624 } -MaxEvents 5
```

- 过滤要尽量放进 `-FilterHashtable`，比先取全部再 `Where-Object` 快得多。
- 没有匹配事件时，`Get-WinEvent` 会报一个非终止错误（“No events were found…”），所以示例里加了 `-ErrorAction SilentlyContinue`。

### 5.1 专有的旧 cmdlet（7.x 没有）

```powershell
Get-EventLog -LogName Application -Newest 10 -EntryType Error
New-EventLog -LogName Application -Source MyScript      # 注册事件源，需管理员
Write-EventLog -LogName Application -Source MyScript -EventId 1000 -EntryType Information -Message '脚本完成'
```

需要跨 5.1/7.x 通用时，建议脚本自己写**文件日志**（见第十五章“脚本日志”）。

### 导出

```powershell
Get-WinEvent -LogName System -MaxEvents 100 | Export-Csv C:\Temp\sys_events.csv -NoTypeInformation -Encoding UTF8
```

---

## 12.6 计划任务

`ScheduledTasks` 模块（Windows 8 / Server 2012 起）提供：

```powershell
Get-ScheduledTask | Where-Object State -ne Disabled | Select-Object TaskName, TaskPath, State
Get-ScheduledTaskInfo -TaskName 'MyLabTask'      # 上次/下次运行时间、上次结果
```

### 创建一个“每天 02:00 运行脚本”的任务

```powershell
$action  = New-ScheduledTaskAction -Execute 'powershell.exe' `
           -Argument '-NoProfile -ExecutionPolicy Bypass -File "C:\Scripts\Cleanup.ps1"'
$trigger = New-ScheduledTaskTrigger -Daily -At 2am
$principal = New-ScheduledTaskPrincipal -UserId 'SYSTEM' -LogonType ServiceAccount -RunLevel Highest
$settings  = New-ScheduledTaskSettingsSet -StartWhenAvailable -ExecutionTimeLimit (New-TimeSpan -Hours 1)

Register-ScheduledTask -TaskName 'MyLabCleanup' `
    -Action $action -Trigger $trigger -Principal $principal -Settings $settings `
    -Description '每日清理临时文件'
```

管理：

```powershell
Start-ScheduledTask  -TaskName 'MyLabCleanup'     # 立即运行一次
Disable-ScheduledTask -TaskName 'MyLabCleanup'
Enable-ScheduledTask  -TaskName 'MyLabCleanup'
Unregister-ScheduledTask -TaskName 'MyLabCleanup' -Confirm:$false
```

注意：

- 其他触发器：`-Once`、`-Weekly -DaysOfWeek Monday`、`-AtLogOn`、`-AtStartup`。
- 注册任务需要管理员权限；以 `SYSTEM` 运行的任务权限很高，务必确认脚本来源可信、路径不会被普通用户篡改。
- 在 PowerShell 7 中，把 `-Execute` 换成 `pwsh.exe` 即可使用 PowerShell 7 运行。

---

## 12.7 系统信息查询

```powershell
$PSVersionTable                                # PowerShell 自己的版本信息
Get-ComputerInfo | Select-Object OsName, OsVersion, CsName, CsTotalPhysicalMemory
hostname
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 5
Get-TimeZone
```

> `Get-ComputerInfo` 返回字段很多且速度偏慢，建议用 `Select-Object` 只取需要的字段。具体属性名请用 `Get-ComputerInfo | Get-Member` 查看。

用 CIM 查询（更通用、更快）：

```powershell
$os = Get-CimInstance Win32_OperatingSystem
$os | Select-Object Caption, Version, OSArchitecture, LastBootUpTime
"运行时长：{0:dd} 天 {0:hh} 小时" -f ((Get-Date) - $os.LastBootUpTime)

Get-CimInstance Win32_ComputerSystem | Select-Object Manufacturer, Model, TotalPhysicalMemory
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
```

---

## 12.8 磁盘与存储管理

`Storage` 模块提供一组现代 cmdlet（Windows 8 / Server 2012 起）：

```powershell
Get-Disk                         # 物理磁盘
Get-Partition                    # 分区
Get-Volume                       # 卷（盘符、文件系统、容量）
Get-PhysicalDisk                 # 物理磁盘健康状态等
```

磁盘空间报告：

```powershell
Get-Volume | Where-Object DriveLetter |
    Select-Object DriveLetter, FileSystemLabel, FileSystem,
        @{ n = 'SizeGB'; e = { [math]::Round($_.Size / 1GB, 1) } },
        @{ n = 'FreeGB'; e = { [math]::Round($_.SizeRemaining / 1GB, 1) } },
        @{ n = 'Free%';  e = { [math]::Round($_.SizeRemaining / $_.Size * 100, 1) } }
```

### 初始化并格式化新磁盘（高危操作示意）

```powershell
# ！！！以下命令会清除数据，只在确认“磁盘编号”无误的测试机/虚拟机上使用！！！
Get-Disk | Where-Object PartitionStyle -eq 'RAW'          # 先找出未初始化的磁盘

Initialize-Disk -Number 1 -PartitionStyle GPT
New-Partition   -DiskNumber 1 -UseMaximumSize -AssignDriveLetter |
    Format-Volume -FileSystem NTFS -NewFileSystemLabel 'Data'
```

> 格式化会销毁分区上的数据。强烈建议先用 `Get-Disk` 反复核对编号、大小，再操作；**不要在生产机器上随手实验**。

---

## 12.9 Windows 管理接口：CIM 与 WMI

- **WMI**（Windows Management Instrumentation）：微软对 WBEM 标准的实现，是 Windows 的管理数据接口。
- **CIM**（Common Information Model）：标准化的模型。`*-CimInstance` cmdlet 是 WMI 的现代访问方式。
- 旧的 `Get-WmiObject` 在 PowerShell 6+ 中**已不存在**，新脚本请统一使用 `Get-CimInstance`。

### 基础查询

```powershell
Get-CimInstance -ClassName Win32_LogicalDisk -Filter 'DriveType=3' |      # 3 = 本地固定磁盘
    Select-Object DeviceID,
        @{ n = 'SizeGB'; e = { [math]::Round($_.Size / 1GB, 1) } },
        @{ n = 'FreeGB'; e = { [math]::Round($_.FreeSpace / 1GB, 1) } }

Get-CimInstance Win32_Service -Filter "Name='Spooler'"
Get-CimInstance Win32_BIOS | Select-Object SerialNumber, SMBIOSBIOSVersion
```

- `-Filter` 使用 **WQL** 语法（类似 SQL 的 WHERE），在服务端过滤，比管道后 `Where-Object` 高效。
- 想知道有哪些类：`Get-CimClass -ClassName Win32_*`。
- 默认命名空间是 `root\cimv2`；其他命名空间用 `-Namespace` 指定。

### 调用方法

```powershell
# 通过 WMI 创建进程
Invoke-CimMethod -ClassName Win32_Process -MethodName Create -Arguments @{ CommandLine = 'notepad.exe' }

# 对某个实例调用方法
$svc = Get-CimInstance Win32_Service -Filter "Name='Spooler'"
Invoke-CimMethod -InputObject $svc -MethodName StopService
```

### 远程查询

```powershell
$session = New-CimSession -ComputerName SRV01 -Credential (Get-Credential)
Get-CimInstance -CimSession $session -ClassName Win32_OperatingSystem
Remove-CimSession $session
```

默认通过 WinRM（WSMan）连接；也可用 `New-CimSessionOption -Protocol Dcom` 创建 DCOM 会话来兼容旧机器。远程相关的配置与排错见第十三章。

---

## 12.10 系统配置自动化

下面是几类常见的配置自动化。核心原则：**幂等**——脚本无论运行多少次，结果都应一致；做法是“先检查当前状态，再决定是否修改”。

### 示例 1：设置时区与计算机名

```powershell
Get-TimeZone -ListAvailable | Where-Object Id -like '*Taipei*'
Set-TimeZone -Id 'Taipei Standard Time'

Rename-Computer -NewName 'LAB-PC01' -Restart       # 会重启，需管理员
```

### 示例 2：启用/禁用 Windows 可选功能

```powershell
Get-WindowsOptionalFeature -Online | Where-Object State -eq Enabled | Select-Object FeatureName
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All     # 可能需要重启
```

> Windows Server 上添加角色/功能使用 `Install-WindowsFeature`（Windows 客户端版没有）。

### 示例 3：设置环境变量（持久化）

```powershell
$env:MY_VAR = 'abc'                                              # 仅当前会话
[Environment]::SetEnvironmentVariable('MY_VAR', 'abc', 'User')   # 持久化到用户级别
[Environment]::SetEnvironmentVariable('MY_VAR', 'abc', 'Machine')# 机器级别，需管理员
```

持久化后，已经打开的程序不会立刻看到变化，需重启程序/终端。

### 示例 4：幂等的注册表配置

```powershell
$path = 'HKCU:\Software\MyLab'
if (-not (Test-Path $path)) { New-Item $path -Force | Out-Null }

$current = (Get-ItemProperty $path -Name Enabled -ErrorAction SilentlyContinue).Enabled
if ($current -ne 1) {
    Set-ItemProperty $path -Name Enabled -Value 1 -Type DWord
    Write-Host '已更新为 1'
} else {
    Write-Host '无需修改'
}
```

### 示例 5：简易系统健康检查

```powershell
$report = [pscustomobject]@{
    Computer   = $env:COMPUTERNAME
    Time       = Get-Date
    UptimeDays = [math]::Round(((Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime).TotalDays, 1)
    LowDisks   = (Get-Volume | Where-Object { $_.DriveLetter -and ($_.SizeRemaining / $_.Size) -lt 0.15 }).DriveLetter -join ','
    StoppedAuto = (Get-CimInstance Win32_Service -Filter "StartMode='Auto' AND State<>'Running'").Name -join ','
}
$report | Format-List
```

### 更高阶：DSC

如果你需要“声明期望状态并让系统自动收敛”，可以了解 **Desired State Configuration（DSC）**。DSC 的版本形态（Windows PowerShell 5.1 的 DSC v1/v2、PowerShell 7 的 DSC v3 等）变化较多，我对当前各版本的细节没有把握，学习时请以官方文档为准。

---

## 12.11 常见问题

| 现象 | 处理 |
|---|---|
| “拒绝访问”/权限不足 | 以管理员身份运行 PowerShell；有的操作还需要 UAC 提升 |
| `Get-EventLog` 找不到 | 你在 PowerShell 7，改用 `Get-WinEvent` |
| `Get-WmiObject` 找不到 | 改用 `Get-CimInstance` |
| 远程 CIM 失败 | 检查 WinRM、防火墙、凭据（见第十三章） |
| 服务停不下来 | 依赖服务未处理，试 `-Force`，或检查是否被其他进程锁定 |

---

## 12.12 练习

1. 列出内存占用前 10 的进程，导出为 CSV。
2. 写脚本：检查 `Spooler` 服务，若不在运行则启动，并输出结果。
3. 在 `HKCU:\Software\MyLab` 下创建一个 DWord 值 `Level=3`，读取后再删除整个键。
4. 用 `Get-WinEvent` 导出最近 7 天 Application 日志中的警告（Level=3）到 CSV。
5. 创建一个每天执行的计划任务，运行一个把当前时间追加到文件的脚本；验证后删除该任务。
6. 用 `Get-CimInstance Win32_LogicalDisk` 做一份磁盘空间报告，空间低于 15% 的标红（提示：`Write-Host -ForegroundColor Red`）。

---

## 12.13 小结

- 进程 `*-Process`、服务 `*-Service`、本地账户 `*-LocalUser`、注册表 `*-ItemProperty`、日志 `Get-WinEvent`、计划任务 `*-ScheduledTask`、磁盘 `Get-Disk/Volume`。
- **CIM（`Get-CimInstance`）** 是访问 WMI 数据的现代方式，PowerShell 7 里不再有 `Get-WmiObject`。
- 系统管理类脚本务必：**管理员权限检查、先备份/预演、幂等设计**。
