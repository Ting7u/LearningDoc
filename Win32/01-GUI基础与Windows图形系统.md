# 第 1 章 GUI 基础与 Windows 图形系统

> 本章目标：搞清楚"一个带窗口的程序到底是怎么跑起来的"，认识 Win32 API 背后的三大 DLL，并能在自己的机器上编译、运行第一个 Win32 程序。
>
> 约定：示例代码遵循 C 风格，字符串使用双引号，语句以分号结尾。

---

## 1.1 GUI 的基本概念

### 1.1.1 什么是 GUI

**GUI（Graphical User Interface，图形用户界面）**：用户通过窗口、图标、菜单、按钮等**图形元素**，配合鼠标、键盘、触摸等输入设备，与程序交互的界面形式。

一个直观的对比：

```
你想"复制一个文件"：

  GUI：  用鼠标选中文件 → 右键 → 复制 → 到目标位置 → 右键 → 粘贴
  CLI：  copy C:\a.txt D:\b.txt
```

GUI 的核心特点：

| 特点 | 说明 |
|------|------|
| 所见即所得 | 界面元素直接呈现在屏幕上，可直接操作 |
| 事件驱动 | 程序等待用户操作（点击、按键），而不是按固定流程一路执行到底 |
| 多任务可视化 | 多个窗口同时存在，各自独立 |
| 直接操作 | 拖拽、点击、缩放，操作结果立即可见 |

---

### 1.1.2 GUI 与 CLI 的区别

**CLI（Command Line Interface，命令行界面）**：通过键入文本命令交互。

两者最本质的区别，不是"好不好看"，而是**程序的控制流结构不同**：

```
┌───────────── CLI 程序（顺序/流程驱动）─────────────┐
│                                                     │
│   main()                                            │
│     │                                               │
│     ├─ printf("请输入数字：");                      │
│     ├─ scanf(...);        ← 程序主动"等"输入        │
│     ├─ 计算                                         │
│     └─ printf("结果：...");                         │
│                                                     │
│   程序决定下一步做什么                              │
└─────────────────────────────────────────────────────┘

┌───────────── GUI 程序（事件/消息驱动）─────────────┐
│                                                     │
│   WinMain()                                         │
│     │                                               │
│     ├─ 创建窗口                                     │
│     └─ 消息循环 ◄───────────────┐                   │
│           │                     │                   │
│           ├─ 取一条消息         │                   │
│           ├─ 分发给窗口过程 ────┤  （点击/按键/重绘）│
│           └─ 处理完，回到循环 ──┘                   │
│                                                     │
│   用户操作决定下一步做什么                          │
└─────────────────────────────────────────────────────┘
```

对比表：

| 对比项 | CLI | GUI |
|--------|-----|-----|
| 输入方式 | 键盘输入文本 | 鼠标、键盘、触摸等 |
| 输出方式 | 文本流 | 窗口、图形、控件 |
| 程序结构 | 顺序执行 | 事件（消息）驱动 |
| 学习成本 | 需记命令 | 直观，但开发复杂 |
| 开发复杂度 | 低 | 高（要管窗口、重绘、消息） |
| 自动化/脚本 | 容易 | 相对困难 |

**例子：同一个功能，两种写法的骨架**

CLI 版（你已经很熟悉）：

```c
#include <stdio.h>

int main(void)
{
    int a = 0;
    printf("请输入一个数：");
    scanf("%d", &a);
    printf("平方是：%d\n", a * a);
    return 0;
}
```

GUI 版（先看骨架，1.1.5 会详细讲）：

```c
// 伪代码：GUI 程序的骨架
创建窗口();
while (取到消息()) {
    分发消息();   // 消息可能是"按钮被点了"，然后才执行计算
}
```

> 关键认知转变：**GUI 程序大部分时间都在"等消息"，而不是在"执行代码"。**

---

### 1.1.3 GUI 的基本组成

一个典型 GUI 应用由以下元素组成：

```
┌──────────────────────────────────────────────┐ ◄── 顶层窗口（主窗口）
│ ▣ 标题栏                          ─  □  ✕    │ ◄── 非客户区：标题栏、系统按钮
├──────────────────────────────────────────────┤
│ 文件(F)  编辑(E)  帮助(H)                    │ ◄── 菜单栏
├──────────────────────────────────────────────┤
│ ┌────────────────────────────────────────┐   │
│ │                                        │   │
│ │   客户区（Client Area）                │   │ ◄── 程序自己绘制/放控件的区域
│ │                                        │   │
│ │     [ 确定 ]   [ 取消 ]  ← 按钮控件    │   │
│ │     [______输入框______] ← 编辑框控件  │   │
│ │                                        │   │
│ └────────────────────────────────────────┘   │
├──────────────────────────────────────────────┤
│ 状态栏                                       │
└──────────────────────────────────────────────┘
 ▲
 └── 边框（可拖动改变大小）
```

基本组成元素：

| 元素 | 说明 |
|------|------|
| 窗口（Window） | 屏幕上的一块矩形区域，GUI 的基本单位 |
| 控件（Control） | 有特定功能的"小窗口"：按钮、文本框、列表框、复选框等 |
| 菜单（Menu） | 命令的分层列表 |
| 图标（Icon）/ 光标（Cursor） | 图形标识 |
| 对话框（Dialog） | 用于短暂交互的窗口，如"另存为" |
| 输入设备 | 鼠标、键盘等产生输入事件 |

**非客户区与客户区**是 Win32 里的重要概念：

- **非客户区（Non-client Area）**：标题栏、边框、系统菜单、最大化/最小化按钮——由系统负责绘制。
- **客户区（Client Area）**：窗口内部，程序自己负责内容。

---

### 1.1.4 窗口、控件与界面的关系

在 Windows 里有一个很重要的事实：

> **控件本质上也是窗口。** 按钮、编辑框都是"带有特定行为的子窗口"。

```
              桌面窗口（Desktop，所有窗口的根）
                      │
        ┌─────────────┼───────────────┐
        │             │               │
   主窗口 A        主窗口 B       主窗口 C
   (顶层窗口)
        │
   ┌────┼──────────┐
   │    │          │
 按钮  编辑框    子窗口
 (子窗口) (子窗口)   │
                  ┌─┴──┐
                列表框  滚动条
```

关系要点：

| 概念 | 说明 |
|------|------|
| 父窗口 / 子窗口 | 子窗口显示在父窗口客户区内，随父窗口移动、隐藏、销毁 |
| 顶层窗口 | 没有父窗口（或父为桌面）的窗口，通常带标题栏 |
| 所有者窗口（Owner） | 与父窗口不同，主要用于对话框等弹出窗口 |
| 控件 | 系统预先注册好的"窗口类"，如 `"BUTTON"`、`"EDIT"`、`"STATIC"`、`"LISTBOX"` |
| 界面 | 所有窗口与控件组合在一起呈现给用户的整体 |

**例子：创建一个按钮，本质上是在调用 `CreateWindow`**

```c
HWND hButton = CreateWindow(
    "BUTTON",                 // 窗口类名：系统预定义的按钮类
    "点我",                   // 按钮上的文字
    WS_CHILD | WS_VISIBLE,    // 样式：子窗口 + 可见
    20, 20, 100, 30,          // 位置 x, y 与大小 宽, 高
    hParentWnd,               // 父窗口句柄
    (HMENU)1001,              // 控件 ID（对子窗口，这个参数当作 ID 用）
    hInstance,                // 实例句柄
    NULL
);
```

> 这里出现的 `HWND`、`HMENU`、`HINSTANCE` 等类型，第 2 章会专门讲。

用户点击这个按钮后，按钮会向它的父窗口发送一条 `WM_COMMAND` 消息，里面带着控件 ID（1001），父窗口据此知道"是哪个按钮被点了"。

---

### 1.1.5 GUI 程序的运行机制

GUI 程序的运行机制可以概括为四个字：**消息驱动**。

#### 总体流程

```
   键盘 / 鼠标 / 系统事件
            │
            ▼
    ┌───────────────────┐
    │  Windows 系统     │   把事件翻译成"消息"
    └─────────┬─────────┘
              ▼
    ┌───────────────────┐
    │ 线程的消息队列    │   一个 GUI 线程一个队列
    └─────────┬─────────┘
              ▼
    ┌───────────────────┐
    │ 消息循环          │   GetMessage → TranslateMessage → DispatchMessage
    └─────────┬─────────┘
              ▼
    ┌───────────────────┐
    │ 窗口过程 WndProc  │   按消息类型 switch，处理或交给默认处理
    └───────────────────┘
```

#### 一个最小的完整 Win32 窗口程序

先通读一遍，后面逐段解释：

```c
#include <windows.h>

// ① 窗口过程：所有发给本窗口的消息都会进入这里
LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam)
{
    switch (msg) {
    case WM_PAINT: {
        PAINTSTRUCT ps;
        HDC hdc = BeginPaint(hwnd, &ps);
        TextOut(hdc, 20, 20, "Hello, Win32!", 13);
        EndPaint(hwnd, &ps);
        return 0;
    }
    case WM_DESTROY:
        PostQuitMessage(0);     // 往消息队列里投一条 WM_QUIT
        return 0;
    }
    return DefWindowProc(hwnd, msg, wParam, lParam);   // 其余交给系统默认处理
}

// ② 程序入口（GUI 子系统的入口是 WinMain，不是 main）
int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
                   LPSTR lpCmdLine, int nCmdShow)
{
    const char *className = "MyWindowClass";

    // ③ 注册窗口类
    WNDCLASS wc = {0};
    wc.lpfnWndProc   = WndProc;                          // 指定窗口过程
    wc.hInstance     = hInstance;
    wc.hCursor       = LoadCursor(NULL, IDC_ARROW);
    wc.hbrBackground = (HBRUSH)(COLOR_WINDOW + 1);
    wc.lpszClassName = className;
    RegisterClass(&wc);

    // ④ 创建窗口
    HWND hwnd = CreateWindow(className, "我的第一个窗口",
                             WS_OVERLAPPEDWINDOW,
                             CW_USEDEFAULT, CW_USEDEFAULT, 400, 300,
                             NULL, NULL, hInstance, NULL);

    // ⑤ 显示并刷新
    ShowWindow(hwnd, nCmdShow);
    UpdateWindow(hwnd);

    // ⑥ 消息循环
    MSG msg;
    while (GetMessage(&msg, NULL, 0, 0) > 0) {
        TranslateMessage(&msg);   // 把按键消息翻译成字符消息
        DispatchMessage(&msg);    // 交给窗口过程
    }
    return (int)msg.wParam;
}
```

#### 逐段讲解

**① 窗口过程 `WndProc`**

| 参数 | 含义 |
|------|------|
| `hwnd` | 收到消息的窗口句柄 |
| `msg` | 消息编号，如 `WM_PAINT`、`WM_DESTROY`、`WM_LBUTTONDOWN` |
| `wParam` / `lParam` | 消息的附加参数，含义随消息类型而变 |

- 它是一个**回调函数**：你不会自己调用它，是系统（通过 `DispatchMessage`）调用它。
- 不关心的消息一定要交给 `DefWindowProc`，否则窗口连最基本的移动、缩放、关闭都不正常。

**② `WinMain`**

| 参数 | 含义 |
|------|------|
| `hInstance` | 当前程序实例句柄（可理解为"本 exe 加载到内存的基址"） |
| `hPrevInstance` | 历史遗留，在 Win32 中永远是 `NULL` |
| `lpCmdLine` | 命令行参数（不含程序名） |
| `nCmdShow` | 窗口初始显示方式（正常、最大化、最小化等） |

**③ 注册窗口类 `RegisterClass`**

窗口类是"窗口的模板"：指定窗口过程、光标、背景刷等。**先注册类，才能按类名创建窗口。**

**④ 创建窗口 `CreateWindow`**：返回窗口句柄 `HWND`，失败返回 `NULL`。（实际项目中应检查返回值，这里为了简洁省略。）

**⑤ `ShowWindow` / `UpdateWindow`**：窗口创建后默认不可见，要显式显示；`UpdateWindow` 促使立即发送一次 `WM_PAINT`。

**⑥ 消息循环**

```
GetMessage(&msg, NULL, 0, 0)
   │
   ├─ 返回 > 0 ：取到一条普通消息 → 翻译 → 分发 → 继续循环
   ├─ 返回 = 0 ：取到 WM_QUIT      → 退出循环，程序结束
   └─ 返回 < 0 ：出错
```

- `GetMessage` 在队列为空时会**阻塞**（线程睡眠，不占 CPU），这就是 GUI 程序"空闲时 CPU 占用几乎为 0"的原因。

#### 关闭窗口时发生了什么

```
用户点 ✕
   │
   ▼
WM_CLOSE   ──(DefWindowProc 默认调用 DestroyWindow)──►  WM_DESTROY
                                                            │
                                         我们调用 PostQuitMessage(0)
                                                            │
                                                            ▼
                                            消息队列出现 WM_QUIT
                                                            │
                                      GetMessage 返回 0 → 循环结束 → 程序退出
```

---

## 1.2 Windows 图形系统概述

### 1.2.1 Windows 图形界面的发展

简要时间线（版本与年份为通行的公开资料，具体日期细节如需引用请以微软官方资料为准）：

```
1985  Windows 1.0       首个图形界面（运行在 MS-DOS 之上）
 ...
1990s Windows 3.x       16 位，Win16 API，普及开来
1993  Windows NT 3.1    32 位内核，Win32 API 随之出现
1995  Windows 95        面向消费者的 32 位系统
 ...
2000s Windows 2000/XP   NT 内核成为主流
 ...
      64 位 Windows     仍沿用"Win32 API"这个名字（地址空间变 64 位）
```

要点：

- 早期 Windows 是 DOS 之上的"外壳"，后来逐渐发展成完整的操作系统。
- **16 位 → 32 位 → 64 位**，API 接口的名字和风格基本保持连续，所以今天写 64 位程序，用的仍叫 "Win32 API"。
- 图形接口也在演进：最早是 **GDI**，之后有 GDI+、DirectX/Direct2D 等更现代的接口。本书主线使用 GDI。

---

### 1.2.2 Win32 API 简介

**API（Application Programming Interface）**：操作系统提供给程序员调用的函数集合。

**Win32 API**：Windows 提供的、以 C 语言函数形式暴露的 API，覆盖：

| 类别 | 例子 |
|------|------|
| 窗口与消息 | `CreateWindow`、`GetMessage`、`SendMessage` |
| 图形绘制 | `TextOut`、`Rectangle`、`BitBlt` |
| 进程与线程 | `CreateProcess`、`CreateThread` |
| 内存管理 | `VirtualAlloc`、`HeapAlloc` |
| 文件与 IO | `CreateFile`、`ReadFile`、`WriteFile` |
| 注册表、网络、同步…… | `RegOpenKeyEx`、`WaitForSingleObject` …… |

最简单的体验——不用写窗口，一行就能弹出对话框：

```c
#include <windows.h>

int main(void)
{
    MessageBox(NULL, "你好，Win32！", "标题", MB_OK | MB_ICONINFORMATION);
    return 0;
}
```

`MessageBox` 参数：

| 参数 | 含义 |
|------|------|
| `hWnd` | 父窗口句柄，`NULL` 表示无父窗口 |
| `lpText` | 消息正文 |
| `lpCaption` | 标题 |
| `uType` | 按钮与图标类型，用 `\|` 组合 |

> 注意：如果你的源码里写了中文，实际显示是否乱码取决于**源文件编码**与**A/W 版本**的搭配，这是 2.4 节的核心内容。

---

### 1.2.3 Win32 API 与 Windows 操作系统的关系

Win32 API 是**应用程序通往操作系统功能的"入口"**。

```
┌─────────────────────────────────────────────┐
│               你的应用程序 (.exe)           │   用户模式
├─────────────────────────────────────────────┤
│      Win32 API 所在的 DLL（子系统层）       │   用户模式
│   kernel32.dll   user32.dll   gdi32.dll ... │
├─────────────────────────────────────────────┤
│                  ntdll.dll                  │   用户模式 → 内核的桥
├═════════════════ 系统调用边界 ═══════════════┤
│  Windows 执行体 / 内核 (ntoskrnl.exe)       │   内核模式
│  窗口与 GDI 的内核部分（win32k 系列驱动）   │
│  硬件抽象层、设备驱动 ……                    │
└─────────────────────────────────────────────┘
```

要点：

1. 你调用 `CreateFile`，实际是进入 `kernel32.dll` 里的函数，它再通过 `ntdll.dll` 触发系统调用，进入内核。
2. 应用程序**不直接**操作硬件，一切经过系统层，这样系统才能保护资源、实现多任务。
3. 窗口和 GDI 的底层实现有一部分在内核模式中（win32k 系列），这是 `user32` / `gdi32` 的"后端"。

> 细节说明：`ntdll.dll` 之下的 Native API 属于内部接口，微软不鼓励应用直接使用，本书不展开。

---

### 1.2.4 User32.dll

**职责：用户界面管理——窗口、消息、输入、菜单、对话框等。**

| 功能 | 代表函数 |
|------|----------|
| 窗口创建与管理 | `RegisterClass`、`CreateWindow`、`ShowWindow`、`DestroyWindow` |
| 消息机制 | `GetMessage`、`PeekMessage`、`DispatchMessage`、`SendMessage`、`PostMessage` |
| 输入处理 | `GetCursorPos`、`SetCapture`、`GetKeyState` |
| 菜单、对话框 | `CreateMenu`、`DialogBox`、`MessageBox` |
| 资源加载 | `LoadIcon`、`LoadCursor`、`LoadString` |

**例子：获取鼠标当前屏幕坐标**

```c
#include <windows.h>
#include <stdio.h>

int main(void)
{
    POINT pt;
    if (GetCursorPos(&pt)) {
        printf("鼠标位置：(%ld, %ld)\n", pt.x, pt.y);
    }
    return 0;
}
```

`GetCursorPos` 属于 `user32.dll`。（`POINT` 的两个成员是 `LONG`，所以用 `%ld`，第 2 章会解释。）

---

### 1.2.5 Gdi32.dll

**GDI（Graphics Device Interface，图形设备接口）**：负责在屏幕、打印机等设备上绘图。

核心思想：**设备无关**。你对一个"设备上下文（DC）"画图，至于最终画到屏幕还是打印机，由 DC 背后的驱动处理。

```
   你的绘图代码
        │   Rectangle(hdc, ...)   TextOut(hdc, ...)
        ▼
     ┌──────┐
     │  DC  │   设备上下文 HDC：保存当前画笔、画刷、字体、颜色……
     └──┬───┘
        ├──► 屏幕
        ├──► 打印机
        └──► 内存位图（离屏缓冲）
```

| 功能 | 代表函数 |
|------|----------|
| 获取/释放 DC | `GetDC`（user32）、`ReleaseDC`、`BeginPaint`、`EndPaint` |
| 基本图形 | `MoveToEx`、`LineTo`、`Rectangle`、`Ellipse` |
| 文本 | `TextOut`、`SetTextColor`、`CreateFont` |
| 位图 | `CreateCompatibleDC`、`CreateCompatibleBitmap`、`BitBlt` |
| GDI 对象 | `CreatePen`、`CreateSolidBrush`、`SelectObject`、`DeleteObject` |

**例子：在 `WM_PAINT` 里画一个红色矩形**

```c
case WM_PAINT: {
    PAINTSTRUCT ps;
    HDC hdc = BeginPaint(hwnd, &ps);

    HBRUSH hBrush = CreateSolidBrush(RGB(255, 0, 0));   // 创建红色画刷
    HBRUSH hOld   = (HBRUSH)SelectObject(hdc, hBrush);  // 选入 DC，保存旧画刷

    Rectangle(hdc, 20, 20, 200, 120);                   // 画矩形 (left, top, right, bottom)

    SelectObject(hdc, hOld);                            // 还原旧画刷
    DeleteObject(hBrush);                               // 删除自己创建的对象

    EndPaint(hwnd, &ps);
    return 0;
}
```

**GDI 对象使用的"铁律"：**

```
创建  →  SelectObject 选入 DC  →  使用  →  SelectObject 选回旧对象  →  DeleteObject 删除
```

忘记 `DeleteObject` 会造成 **GDI 对象泄漏**，长期运行程序会因此出问题。

---

### 1.2.6 Kernel32.dll

**职责：操作系统核心服务——进程、线程、内存、文件、同步、时间等。**

| 功能 | 代表函数 |
|------|----------|
| 进程/线程 | `CreateProcess`、`CreateThread`、`ExitProcess`、`GetCurrentProcessId` |
| 内存 | `VirtualAlloc`、`HeapAlloc`、`GlobalAlloc` |
| 文件 | `CreateFile`、`ReadFile`、`WriteFile`、`CloseHandle` |
| 模块 | `LoadLibrary`、`GetProcAddress`、`GetModuleHandle` |
| 同步 | `CreateMutex`、`CreateEvent`、`WaitForSingleObject` |
| 时间/杂项 | `GetTickCount`、`Sleep`、`GetLastError` |

**例子：用 Win32 API 写一个文件**

```c
#include <windows.h>
#include <stdio.h>

int main(void)
{
    HANDLE hFile = CreateFileA("test.txt", GENERIC_WRITE, 0, NULL,
                               CREATE_ALWAYS, FILE_ATTRIBUTE_NORMAL, NULL);
    if (hFile == INVALID_HANDLE_VALUE) {
        printf("打开失败，错误码：%lu\n", GetLastError());
        return 1;
    }

    const char *text = "hello win32";
    DWORD written = 0;
    WriteFile(hFile, text, (DWORD)lstrlenA(text), &written, NULL);
    printf("写入 %lu 字节\n", written);

    CloseHandle(hFile);
    return 0;
}
```

注意三点：

1. `CreateFile` 失败返回的是 `INVALID_HANDLE_VALUE`，**不是** `NULL`——这是个常见坑。
2. 出错后用 `GetLastError()` 取错误码。
3. 用完要 `CloseHandle`，句柄是系统资源。

三大 DLL 分工总结：

```
        ┌─────────── Win32 子系统 ───────────┐
        │                                    │
   user32.dll        gdi32.dll         kernel32.dll
   "窗口与输入"      "画图"            "系统核心服务"
   窗口/消息/菜单     DC/画笔/位图       进程/线程/内存/文件
```

> 还有其他常见 DLL，如 `shell32.dll`（外壳）、`comctl32.dll`（通用控件）、`advapi32.dll`（注册表、安全）。本书后续按需引入。

---

### 1.2.7 Windows API 与 C 语言的关系

Win32 API 是**纯 C 接口**：

| 特征 | 说明 |
|------|------|
| 函数 | 普通 C 函数，导出自 DLL |
| 数据结构 | C `struct` |
| 常量 | `#define` 宏 |
| 回调 | C 函数指针（如 `WndProc`） |
| 对象 | 用**句柄**（不透明的值）代表，而非 C++ 对象 |

这意味着：

- 你对 C 的掌握（指针、结构体、函数指针、位运算）几乎都能直接用上。
- 没有类、没有继承，"面向对象"是通过**窗口类 + 窗口过程 + 句柄**手工实现的。
- C++ 的 MFC、ATL 等框架，本质上是对这套 C API 的封装。

**例子：回调与函数指针的对应关系**

```c
// 你熟悉的 C 函数指针
int (*op)(int, int) = add;

// Win32 里的窗口过程，本质相同：
WNDPROC proc = WndProc;     // WNDPROC 就是 LRESULT (CALLBACK *)(HWND, UINT, WPARAM, LPARAM)
wc.lpfnWndProc = WndProc;   // 把函数指针填进结构体，系统将来回调它
```

---

## 1.3 Win32 程序开发环境

### 1.3.1 Windows SDK

**Windows SDK（Software Development Kit）** 提供开发 Windows 程序所需的：

```
Windows SDK
├── 头文件   (Include)   windows.h、winuser.h、wingdi.h ……
├── 库文件   (Lib)       user32.lib、gdi32.lib、kernel32.lib ……
├── 工具     (bin)       rc.exe（资源编译器）、signtool 等
└── 文档与示例
```

获取方式（常见）：

- 安装 **Visual Studio**（勾选 C++ 桌面开发时会带上 Windows SDK）；
- 或单独安装 Windows SDK / Build Tools；
- 使用 **MinGW-w64** 时，它自带一套兼容的头文件和导入库，不依赖微软 SDK。

> 具体安装路径与版本号因机器而异，这里不给出固定路径，请以你本机为准。

---

### 1.3.2 Windows API 头文件

最常用的入口：

```c
#include <windows.h>
```

它是一个"总头文件"，内部再包含一批子头文件：

| 头文件 | 内容 |
|--------|------|
| `windef.h` / `minwindef.h` | 基础类型（`DWORD`、`BOOL` 等）、宏 |
| `winnt.h` | 底层类型、`HANDLE` 等 |
| `winbase.h` | kernel32 相关函数 |
| `winuser.h` | user32 相关函数、窗口消息、`WM_xxx`、`MSG` 等 |
| `wingdi.h` | gdi32 相关函数、DC、画笔画刷等 |

常用的开关宏（写在 `#include <windows.h>` **之前**）：

```c
#define WIN32_LEAN_AND_MEAN   // 去掉一些很少用的部分，加快编译
#define UNICODE               // 使用 Unicode 版本 API（见 2.4）
#define _UNICODE              // 让 C 运行库的 TCHAR 版本也走 Unicode
#include <windows.h>
```

---

### 1.3.3 Windows API 库文件

头文件只告诉编译器"函数长什么样"，**函数本体在 DLL 里**。链接时需要**导入库（import library，`.lib`）**告诉链接器："这个函数来自哪个 DLL"。

```
 源码 hello.c ──编译──► hello.obj ──链接──► hello.exe
                                   ▲
                                   │ 需要 user32.lib / gdi32.lib / kernel32.lib
                                   │ （导入库：记录"函数名 → 所在 DLL"）
                                   ▼
                    运行时由系统加载 user32.dll 等，并填好函数地址
```

| 导入库 | 对应 DLL | 典型函数 |
|--------|----------|----------|
| `kernel32.lib` | `kernel32.dll` | `CreateFile`、`CreateThread` |
| `user32.lib` | `user32.dll` | `CreateWindow`、`MessageBox` |
| `gdi32.lib` | `gdi32.dll` | `Rectangle`、`TextOut` |
| `comctl32.lib` | `comctl32.dll` | 通用控件 |
| `shell32.lib` | `shell32.dll` | `ShellExecute` |

指定库的两种常用方式：

```c
// 方式一：源码里用 pragma（MSVC 支持）
#pragma comment(lib, "user32.lib")
#pragma comment(lib, "gdi32.lib")
```

```bat
:: 方式二：命令行指定
cl hello.c user32.lib gdi32.lib
```

MinGW（gcc）下一般用 `-luser32 -lgdi32`（部分库默认已链接）。

---

### 1.3.4 编译与链接

整个过程：

```
 hello.c
    │  预处理（展开 #include / #define）
    ▼
 编译（生成目标文件 .obj / .o）
    │
    ▼
 链接（合并目标文件 + 导入库 → 可执行文件 .exe）
    │
    ▼
 hello.exe  ——运行时——► 加载器映射 exe，并加载其依赖的 DLL
```

**使用 MSVC（在 "Developer Command Prompt" 中）：**

```bat
cl hello.c user32.lib
```

**使用 MinGW-w64：**

```bat
gcc hello.c -o hello.exe
```

**一个可验证的小练习**——先保存为 `hello.c`：

```c
#include <windows.h>

int main(void)
{
    MessageBoxA(NULL, "Hello, Win32!", "第一个程序", MB_OK);
    return 0;
}
```

编译运行，会弹出对话框。如果提示找不到 `windows.h`，说明环境没配好（MSVC 要用 Developer 命令行；MinGW 要确认 `gcc` 在 PATH 中）。

> 我没有在你的机器上验证过具体命令输出，不同工具链版本的提示信息可能略有不同。

链接错误的典型例子：

```
unresolved external symbol __imp__MessageBoxA@16
```

含义：链接器没找到 `MessageBoxA`——通常是**忘了链接 `user32.lib`**。

---

### 1.3.5 控制台程序与 Windows GUI 子系统

Windows 的 exe 里记录了一个**子系统（Subsystem）**字段，决定系统如何启动它：

| 子系统 | 链接选项（MSVC） | 入口函数 | 特点 |
|--------|------------------|----------|------|
| **Console** | `/SUBSYSTEM:CONSOLE` | `main` | 启动时关联/创建控制台窗口，有 stdin/stdout |
| **Windows (GUI)** | `/SUBSYSTEM:WINDOWS` | `WinMain` | 不会自动弹出控制台窗口 |

```
         ┌─ /SUBSYSTEM:CONSOLE ─►  main()      ─► 黑色控制台窗口
 exe ────┤
         └─ /SUBSYSTEM:WINDOWS ─►  WinMain()   ─► 无控制台（自己创建窗口）
```

**GUI 子系统的入口：**

```c
int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
                   LPSTR lpCmdLine, int nCmdShow);
```

（Unicode 入口为 `wWinMain`，命令行参数是宽字符串。）

**实用要点：**

- 用 `/SUBSYSTEM:WINDOWS` 链接但写的是 `main` → MSVC 会报找不到 `WinMain` 的链接错误（除非另行指定入口）。
- 反过来，控制台程序里也**完全可以**调用 `CreateWindow` 创建窗口，只是会同时有个黑窗口。
- MinGW 中用 `-mwindows` 指定 GUI 子系统：

```bat
gcc gui.c -o gui.exe -mwindows
```

- 调试 GUI 程序时，`printf` 看不到输出，常用 `OutputDebugString` 输出到调试器，或者临时用控制台子系统。

```c
OutputDebugStringA("进入了 WM_PAINT\n");   // 在调试器的输出窗口里能看到
```

---

### 1.3.6 32 位与 64 位程序

| 对比项 | 32 位 (x86) | 64 位 (x64) |
|--------|-------------|-------------|
| 指针大小 | 4 字节 | 8 字节 |
| 可寻址虚拟空间 | 受限（理论上 4GB 级别） | 大得多 |
| 句柄、`WPARAM`、`LPARAM` 宽度 | 32 位 | 64 位 |
| `int` / `long` | 4 / 4 字节 | 4 / **4** 字节（Windows 的 LLP64 模型） |
| 调用约定 | `__stdcall`、`__cdecl` 等多种 | 基本只有一种 x64 约定 |

```
        32 位程序                    64 位程序
   ┌──────────────┐             ┌──────────────────────┐
   │ void*   4 字节│             │ void*          8 字节│
   │ HWND    4 字节│             │ HWND           8 字节│
   │ long    4 字节│             │ long           4 字节│  ← 注意！
   └──────────────┘             └──────────────────────┘
```

**重要提醒（对 C 背景的人尤其重要）：**

Linux 64 位下 `long` 通常是 8 字节（LP64），而 **Windows 64 位下 `long` 仍是 4 字节**（LLP64）。所以：

- 把指针存进 `long` / `DWORD` 会在 64 位下被截断；
- 要存指针大小的整数，用 `INT_PTR` / `UINT_PTR` / `LONG_PTR` / `ULONG_PTR`（详见 2.1.5）。

**例子：查看当前程序是几位的**

```c
#include <windows.h>
#include <stdio.h>

int main(void)
{
    printf("sizeof(void*)  = %zu\n", sizeof(void *));
    printf("sizeof(HWND)   = %zu\n", sizeof(HWND));
    printf("sizeof(long)   = %zu\n", sizeof(long));
    printf("sizeof(WPARAM) = %zu\n", sizeof(WPARAM));

#ifdef _WIN64
    printf("这是 64 位程序\n");
#else
    printf("这是 32 位程序\n");
#endif
    return 0;
}
```

预期（在我的理解中）：64 位下前两项与 `WPARAM` 为 8，`long` 为 4；32 位下均为 4。请你自己编译运行验证。

**WOW64**：64 位 Windows 提供的兼容层，允许运行 32 位程序。选择哪种位数，取决于你使用的编译器环境（如 MSVC 的 x86 / x64 命令行环境）。

---

## 本章小结

| 主题 | 一句话 |
|------|--------|
| GUI | 图形元素 + 事件驱动 |
| GUI 与 CLI | 区别核心在于控制流：事件驱动 vs 顺序执行 |
| 控件 | 本质是预定义窗口类的"窗口" |
| 运行机制 | 事件 → 消息队列 → 消息循环 → 窗口过程 |
| Win32 API | 纯 C 接口，由多个 DLL 提供 |
| 三大 DLL | user32（窗口/输入）、gdi32（绘图）、kernel32（系统核心） |
| 开发环境 | 头文件 + 导入库 + 编译器；子系统决定入口是 `main` 还是 `WinMain` |
| 32/64 位 | 指针与句柄变宽；Windows 64 位下 `long` 仍是 4 字节 |

## 自测题

1. GUI 程序为什么在"没有事件"的时候几乎不占 CPU？（提示：`GetMessage` 的行为）
2. 为什么不处理的消息必须交给 `DefWindowProc`？
3. `CreateFile` 失败时返回什么？为什么不能用 `if (h == NULL)` 判断？
4. 链接时出现 `unresolved external symbol __imp__MessageBoxA@16`，最可能缺什么？
5. 在 64 位 Windows 下，能否安全地把 `HWND` 存进一个 `DWORD`？为什么？
