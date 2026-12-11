# 第 3 章 Windows 窗口基础

> 约定：示例统一使用 Unicode 版本（`W` 后缀、`L"..."` 字符串）和 C 语言。
>
> 编译方法（任选其一）：
> - MSVC：`cl /utf-8 /DUNICODE /D_UNICODE demo.c user32.lib gdi32.lib`
> - MinGW-w64：`gcc -municode -mwindows demo.c -o demo.exe -lgdi32`

---

## 3.1 窗口的基本概念

### 3.1.1 什么是窗口

在 Win32 里，**窗口是由系统管理的一个对象**，程序只拿到它的句柄 `HWND`。它通常对应屏幕上的一块矩形区域，负责两件事：

1. **显示**：在自己的区域里绘制内容。
2. **接收消息**：鼠标、键盘、系统通知都以消息形式交给它。

不只是"带标题栏的框"才叫窗口，按钮、编辑框、列表框也都是窗口。也有永远不显示的窗口（例如只用来收消息的 *消息专用窗口*，父窗口填 `HWND_MESSAGE`）。

```c
HWND hwnd = FindWindowW(L"Notepad", NULL);   // 按类名找记事本
if (hwnd)
    SetWindowTextW(hwnd, L"我改了记事本的标题");
```

`HWND` 是句柄，不要把它当指针去解引用，只能交给 API 使用。

一个窗口分为两部分：

```
┌─────────────────────────────────┐
│ 图标  标题栏              _ □ × │ ← 非客户区（系统默认负责绘制）
│ 菜单栏                          │ ← 非客户区
├─────────────────────────────────┤
│                                 │
│        客户区 (Client Area)     │ ← 你的程序负责绘制
│                                 │
└─────────────────────────────────┘ ← 边框也属于非客户区
```

### 3.1.2 顶层窗口

**没有 `WS_CHILD` 样式、直接放在桌面上的窗口**就是顶层窗口。

- 位置用**屏幕坐标**表示。
- 可以独立移动。
- 通常（不是一定）在任务栏上有按钮。

常见的两种风格：

| 样式 | 含义 | 典型用途 |
|---|---|---|
| `WS_OVERLAPPEDWINDOW` | 有标题栏、可调边框、系统菜单、最小化和最大化按钮 | 程序主窗口 |
| `WS_POPUP` | 默认什么装饰都没有 | 菜单式弹窗、启动画面、无边框窗口 |

### 3.1.3 子窗口

带 `WS_CHILD` 样式的窗口。规则：

- 必须有父窗口。
- 坐标相对于**父窗口客户区左上角**。
- 超出父窗口客户区的部分被裁掉。
- 父窗口隐藏、最小化、销毁时，子窗口跟着走。

```c
// 在 hwndMain 里放一个按钮。按钮就是一个子窗口
HWND hBtn = CreateWindowExW(
    0, L"BUTTON", L"确定",
    WS_CHILD | WS_VISIBLE | BS_PUSHBUTTON,
    20, 20, 100, 30,                 // 相对父窗口客户区
    hwndMain,                        // 父窗口
    (HMENU)(INT_PTR)1001,            // 子窗口：这个参数是控件 ID，不是菜单
    hInstance, NULL);
```

### 3.1.4 父窗口与所有者窗口

这是初学者最容易混淆的一点。

| 对比项 | 父子关系 (Parent / Child) | 所有者关系 (Owner / Owned) |
|---|---|---|
| 被拥有方的样式 | `WS_CHILD` | 顶层窗口（常用 `WS_POPUP` 或 `WS_OVERLAPPED`） |
| 能否移出对方范围 | 不能（被裁剪） | 能 |
| 坐标基准 | 父窗口客户区 | 屏幕 |
| Z 顺序 | 在父窗口内部 | **永远在所有者之上** |
| 所有者/父窗口最小化 | 一起看不见 | 被拥有窗口自动隐藏 |
| 所有者/父窗口销毁 | 一起销毁 | 一起销毁 |
| 典型例子 | 按钮、编辑框 | 对话框、浮动工具栏 |

**两者都用 `CreateWindowEx` 的 `hWndParent` 参数指定**，区别只看样式：

```c
// 子窗口：有 WS_CHILD，hwndMain 是它的"父"
CreateWindowExW(0, L"STATIC", L"我是子窗口", WS_CHILD | WS_VISIBLE,
                10, 10, 120, 20, hwndMain, NULL, hInst, NULL);

// 被拥有窗口：没有 WS_CHILD，hwndMain 是它的"所有者"
CreateWindowExW(WS_EX_TOOLWINDOW, L"MyClass", L"浮动工具窗",
                WS_POPUP | WS_CAPTION | WS_SYSMENU | WS_VISIBLE,
                300, 300, 200, 150, hwndMain, NULL, hInst, NULL);
```

查询方式：

```c
HWND p = GetAncestor(hwnd, GA_PARENT);  // 真正的父窗口
HWND o = GetWindow(hwnd, GW_OWNER);     // 所有者
// GetParent() 比较特殊：子窗口返回父窗口；带 WS_POPUP 的顶层窗口返回所有者；
// 其他顶层窗口返回 NULL
```

### 3.1.5 窗口类

**窗口类是创建窗口用的"模板"**（和 C++ 的 `class` 不是一回事）。它规定同一类窗口共有的东西：窗口过程、图标、光标、背景画刷、类名。

```
窗口类 "BUTTON" ──┬─→ 窗口：确定按钮
                  ├─→ 窗口：取消按钮
                  └─→ 窗口：应用按钮
```

三个按钮共用同一个窗口过程，所以行为一致；各自的文字、位置、ID 不同。

- **系统预定义类**（直接用）：`BUTTON`、`EDIT`、`STATIC`、`LISTBOX`、`COMBOBOX`、`SCROLLBAR`。
- **通用控件类**（先调用 `InitCommonControlsEx`）：`SysListView32`、`SysTreeView32`、进度条等。
- **自定义类**：用 `RegisterClassExW` 注册。

```c
wchar_t name[256];
GetClassNameW(hwnd, name, 256);   // 查询某个窗口属于哪个类
```

### 3.1.6 窗口样式与扩展样式

两个 32 位标志集合，用 `|` 组合。

**普通样式 (`dwStyle`, `WS_*`)**

| 样式 | 作用 |
|---|---|
| `WS_OVERLAPPED` | 普通层叠窗口（值为 0） |
| `WS_POPUP` | 弹出窗口 |
| `WS_CHILD` | 子窗口（不能与 `WS_POPUP` 同用） |
| `WS_VISIBLE` | 创建后即可见 |
| `WS_DISABLED` | 初始禁用 |
| `WS_CAPTION` | 标题栏（包含 `WS_BORDER`） |
| `WS_SYSMENU` | 系统菜单和关闭按钮 |
| `WS_THICKFRAME` | 可拖动改变大小的边框 |
| `WS_MINIMIZEBOX` / `WS_MAXIMIZEBOX` | 最小化 / 最大化按钮 |
| `WS_HSCROLL` / `WS_VSCROLL` | 滚动条 |
| `WS_CLIPCHILDREN` | 父窗口绘图时避开子窗口区域（减少闪烁） |
| `WS_CLIPSIBLINGS` | 绘图时避开兄弟窗口区域 |

组合宏：

```c
WS_OVERLAPPEDWINDOW = WS_OVERLAPPED | WS_CAPTION | WS_SYSMENU |
                      WS_THICKFRAME | WS_MINIMIZEBOX | WS_MAXIMIZEBOX
WS_POPUPWINDOW      = WS_POPUP | WS_BORDER | WS_SYSMENU
```

**扩展样式 (`dwExStyle`, `WS_EX_*`)**

| 扩展样式 | 作用 |
|---|---|
| `WS_EX_TOPMOST` | 置顶 |
| `WS_EX_TOOLWINDOW` | 工具窗口：小标题栏，不出现在任务栏 |
| `WS_EX_APPWINDOW` | 可见时强制在任务栏显示 |
| `WS_EX_CLIENTEDGE` | 凹陷边缘 |
| `WS_EX_LAYERED` | 分层窗口，可做半透明 |
| `WS_EX_ACCEPTFILES` | 接受拖放文件 |
| `WS_EX_NOACTIVATE` | 点击时不激活 |

**运行时读取和修改：**

```c
// 禁止用户改变大小
LONG_PTR style = GetWindowLongPtrW(hwnd, GWL_STYLE);
style &= ~(WS_THICKFRAME | WS_MAXIMIZEBOX);
SetWindowLongPtrW(hwnd, GWL_STYLE, style);
// 边框类样式改完后必须通知系统重新计算非客户区
SetWindowPos(hwnd, NULL, 0, 0, 0, 0,
             SWP_NOMOVE | SWP_NOSIZE | SWP_NOZORDER | SWP_FRAMECHANGED);

// 半透明
SetWindowLongPtrW(hwnd, GWL_EXSTYLE,
    GetWindowLongPtrW(hwnd, GWL_EXSTYLE) | WS_EX_LAYERED);
SetLayeredWindowAttributes(hwnd, 0, 200, LWA_ALPHA);   // 0 全透明，255 不透明
```

> 置顶状态要用 `SetWindowPos(hwnd, HWND_TOPMOST, ...)` 切换，直接改 `WS_EX_TOPMOST` 位不起作用。

---

## 3.2 窗口创建过程

整体流程：

```
wWinMain
  ├─ ① 填写 WNDCLASSEXW
  ├─ ② RegisterClassExW       注册窗口类
  ├─ ③ CreateWindowExW        创建窗口（期间 WndProc 就已经被调用）
  ├─ ④ ShowWindow             显示
  ├─ ⑤ UpdateWindow           立即绘制
  └─ ⑥ 消息循环               直到收到 WM_QUIT
```

### 完整示例：最小的 Win32 窗口程序

```c
// FILE: ch3_hello.c
#include <windows.h>

LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam)
{
    switch (msg) {
    case WM_PAINT: {
        PAINTSTRUCT ps;
        HDC hdc = BeginPaint(hwnd, &ps);
        TextOutW(hdc, 20, 20, L"Hello, Win32!", 13);
        EndPaint(hwnd, &ps);
        return 0;
    }
    case WM_DESTROY:
        PostQuitMessage(0);
        return 0;
    }
    return DefWindowProcW(hwnd, msg, wParam, lParam);
}

int WINAPI wWinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
                    PWSTR pCmdLine, int nCmdShow)
{
    // ① 填写窗口类
    WNDCLASSEXW wc = {0};
    wc.cbSize        = sizeof(wc);
    wc.style         = CS_HREDRAW | CS_VREDRAW;
    wc.lpfnWndProc   = WndProc;
    wc.hInstance     = hInstance;
    wc.hIcon         = LoadIcon(NULL, IDI_APPLICATION);
    wc.hCursor       = LoadCursor(NULL, IDC_ARROW);
    wc.hbrBackground = (HBRUSH)(COLOR_WINDOW + 1);
    wc.lpszClassName = L"HelloWindowClass";
    wc.hIconSm       = LoadIcon(NULL, IDI_APPLICATION);

    // ② 注册
    if (!RegisterClassExW(&wc)) {
        MessageBoxW(NULL, L"窗口类注册失败", L"错误", MB_ICONERROR);
        return 1;
    }

    // ③ 创建
    HWND hwnd = CreateWindowExW(
        0, L"HelloWindowClass", L"我的第一个窗口",
        WS_OVERLAPPEDWINDOW,
        CW_USEDEFAULT, CW_USEDEFAULT, 640, 400,
        NULL, NULL, hInstance, NULL);
    if (!hwnd) {
        MessageBoxW(NULL, L"窗口创建失败", L"错误", MB_ICONERROR);
        return 1;
    }

    // ④⑤ 显示并绘制
    ShowWindow(hwnd, nCmdShow);
    UpdateWindow(hwnd);

    // ⑥ 消息循环
    MSG msg;
    BOOL ret;
    while ((ret = GetMessageW(&msg, NULL, 0, 0)) != 0) {
        if (ret == -1) return 1;
        TranslateMessage(&msg);
        DispatchMessageW(&msg);
    }
    return (int)msg.wParam;
}
```

### 3.2.1 WinMain 入口函数

```c
int WINAPI wWinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
                    PWSTR pCmdLine, int nCmdShow);
```

| 参数 | 含义 |
|---|---|
| `hInstance` | 当前程序模块的实例句柄，注册类、创建窗口、加载资源时要用 |
| `hPrevInstance` | 16 位 Windows 遗留，在 Win32 中总是 `NULL` |
| `pCmdLine` | 命令行参数（不含程序名） |
| `nCmdShow` | 启动方建议的显示方式（正常、最小化、最大化等） |

`WinMain` 是 ANSI 版（`pCmdLine` 为 `LPSTR`），`wWinMain` 是 Unicode 版。MinGW 使用 `wWinMain` 需要 `-municode`。返回值通常是 `WM_QUIT` 的 `wParam`。

### 3.2.2 窗口类注册

创建自定义窗口前必须先注册类，相当于告诉系统："叫这个名字的窗口，消息交给这个函数处理"。

- 一个类注册一次，可以创建任意多个窗口。
- 同一模块里重复注册同名类会失败，`GetLastError()` 返回 `ERROR_CLASS_ALREADY_EXISTS`。
- EXE 注册的类在进程结束时自动注销；DLL 注册的类应在卸载时用 `UnregisterClassW` 注销。

### 3.2.3 WNDCLASS 结构体

实际常用扩展版 `WNDCLASSEXW`，它比 `WNDCLASSW` 多了 `cbSize` 和 `hIconSm`。

```c
typedef struct tagWNDCLASSEXW {
    UINT      cbSize;         // 必须填 sizeof(WNDCLASSEXW)
    UINT      style;          // 类样式 CS_*（不是 WS_*）
    WNDPROC   lpfnWndProc;    // 窗口过程
    int       cbClsExtra;     // 类的额外字节
    int       cbWndExtra;     // 每个窗口的额外字节
    HINSTANCE hInstance;      // 模块句柄
    HICON     hIcon;          // 大图标
    HCURSOR   hCursor;        // 鼠标光标
    HBRUSH    hbrBackground;  // 背景画刷
    LPCWSTR   lpszMenuName;   // 菜单资源名
    LPCWSTR   lpszClassName;  // 类名
    HICON     hIconSm;        // 小图标
} WNDCLASSEXW;
```

常用类样式：

| 类样式 | 作用 |
|---|---|
| `CS_HREDRAW` / `CS_VREDRAW` | 宽度 / 高度变化时整个客户区重绘 |
| `CS_DBLCLKS` | 让窗口能收到双击消息 |
| `CS_OWNDC` | 每个窗口拥有独立 DC |
| `CS_NOCLOSE` | 禁用关闭按钮 |
| `CS_DROPSHADOW` | 阴影（常用于弹出菜单类窗口） |

两个常见疑问：

- `(HBRUSH)(COLOR_WINDOW + 1)` 是系统颜色的约定写法，`+1` 用来避免出现值 0（`NULL` 表示没有背景画刷）。
- 结构体要先清零（`= {0}`），否则没赋值的字段是垃圾值，注册可能失败。

### 3.2.4 RegisterClassEx

```c
ATOM RegisterClassExW(const WNDCLASSEXW *lpwcx);
```

成功返回类原子（非 0），失败返回 0。

```c
if (!RegisterClassExW(&wc)) {
    wchar_t buf[64];
    wsprintfW(buf, L"注册失败，错误码 %lu", GetLastError());
    MessageBoxW(NULL, buf, L"错误", MB_OK);
}
```

### 3.2.5 CreateWindowEx

```c
HWND CreateWindowExW(
    DWORD     dwExStyle,     // 扩展样式
    LPCWSTR   lpClassName,   // 类名
    LPCWSTR   lpWindowName,  // 标题（对控件是文字）
    DWORD     dwStyle,       // 样式
    int       X, int Y,      // 位置
    int       nWidth,        // 宽（整个窗口，含边框和标题栏）
    int       nHeight,       // 高
    HWND      hWndParent,    // 父窗口或所有者
    HMENU     hMenu,         // 顶层窗口：菜单句柄；子窗口：控件 ID
    HINSTANCE hInstance,
    LPVOID    lpParam);      // 传给 WM_NCCREATE / WM_CREATE 的自定义数据
```

**重点：`CreateWindowExW` 返回之前，`WndProc` 已经被调用过多次**，其中包括 `WM_NCCREATE`、`WM_NCCALCSIZE`、`WM_CREATE`。

**用 `lpParam` 给窗口绑定数据**（避免全局变量的标准做法）：

```c
typedef struct { int clickCount; } AppState;

// 创建时传入
static AppState state = {0};
CreateWindowExW(0, L"MyClass", L"标题", WS_OVERLAPPEDWINDOW,
    CW_USEDEFAULT, CW_USEDEFAULT, 400, 300, NULL, NULL, hInstance, &state);

// WndProc 里取出
LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam)
{
    AppState *s;
    if (msg == WM_NCCREATE) {
        CREATESTRUCTW *cs = (CREATESTRUCTW *)lParam;
        s = (AppState *)cs->lpCreateParams;
        SetWindowLongPtrW(hwnd, GWLP_USERDATA, (LONG_PTR)s);
    } else {
        s = (AppState *)GetWindowLongPtrW(hwnd, GWLP_USERDATA);
    }
    // 注意：WM_NCCREATE 之前也可能有消息，那时 s 为 NULL，使用前要判断
    if (msg == WM_LBUTTONDOWN && s) s->clickCount++;
    if (msg == WM_DESTROY) PostQuitMessage(0);
    return DefWindowProcW(hwnd, msg, wParam, lParam);
}
```

### 3.2.6 ShowWindow

```c
BOOL ShowWindow(HWND hWnd, int nCmdShow);
```

| 常量 | 效果 |
|---|---|
| `SW_HIDE` | 隐藏 |
| `SW_SHOWNORMAL` | 正常显示并激活（最小化/最大化时先还原） |
| `SW_SHOW` | 按当前大小位置显示 |
| `SW_SHOWMINIMIZED` | 最小化显示并激活 |
| `SW_MINIMIZE` | 最小化并激活下一个顶层窗口 |
| `SW_SHOWMAXIMIZED` / `SW_MAXIMIZE` | 最大化 |
| `SW_RESTORE` | 从最小化/最大化还原 |
| `SW_SHOWNA` | 显示但不激活 |

返回值**不是成功与否**，而是调用前窗口是否可见。程序第一次显示主窗口时应传入 `wWinMain` 收到的 `nCmdShow`。

### 3.2.7 UpdateWindow

```c
BOOL UpdateWindow(HWND hWnd);
```

如果窗口存在"无效区域"（需要重画的部分），就**绕过消息队列直接发送 `WM_PAINT`**，立即画出来；没有无效区域则什么都不做。

三个相关函数的区别：

| 函数 | 作用 |
|---|---|
| `InvalidateRect` | 只标记"这里要重画"，稍后才处理 `WM_PAINT` |
| `UpdateWindow` | 已经标记过的，现在马上画 |
| `RedrawWindow` | 两者的加强版，可组合标志 |

```c
InvalidateRect(hwnd, NULL, TRUE);  // 整个客户区无效，TRUE 表示擦背景
UpdateWindow(hwnd);                // 立刻重画
```

### 3.2.8 窗口销毁

点击关闭按钮后的链条：

```
点击 ×
 → WM_SYSCOMMAND (SC_CLOSE)
 → WM_CLOSE            "有人请求关闭"，可以拒绝
 → DefWindowProc 调用 DestroyWindow
 → WM_DESTROY          "窗口正在销毁"，此时子窗口还存在
 → 子窗口被销毁
 → WM_NCDESTROY        这个窗口收到的最后阶段消息
 （你在 WM_DESTROY 里调用 PostQuitMessage）
 → 消息循环取到 WM_QUIT，退出
```

```c
case WM_CLOSE:
    if (MessageBoxW(hwnd, L"确定要退出吗？", L"提示",
                    MB_YESNO | MB_ICONQUESTION) == IDYES)
        DestroyWindow(hwnd);
    return 0;               // 返回 0 且不销毁 = 拒绝关闭

case WM_DESTROY:
    // 在这里释放画刷、字体、定时器等资源
    PostQuitMessage(0);     // 只有主窗口才这么做
    return 0;
```

常见错误：

- 忘记处理 `WM_DESTROY`：窗口消失了，但进程还在后台运行。
- 子窗口或工具窗口也调用 `PostQuitMessage`：关一个小窗口整个程序退出。
- 跨线程调用 `DestroyWindow`：线程只能销毁自己创建的窗口。

---

## 3.3 窗口基本属性

### 3.3.1 窗口标题

```c
SetWindowTextW(hwnd, L"新标题");

int len = GetWindowTextLengthW(hwnd);
wchar_t *buf = (wchar_t *)malloc((len + 1) * sizeof(wchar_t));  // 需要 <stdlib.h>
GetWindowTextW(hwnd, buf, len + 1);
free(buf);
```

对控件同样适用：读取编辑框内容就是 `GetWindowTextW(hEdit, ...)`。

### 3.3.2 窗口位置与大小

创建时由 `X, Y, nWidth, nHeight` 指定，之后用 `MoveWindow` / `SetWindowPos` 修改（第 5 章详述）。

```c
// 把窗口居中到主显示器的工作区（不含任务栏）
void CenterWindow(HWND hwnd)
{
    RECT wr, wa;
    GetWindowRect(hwnd, &wr);
    SystemParametersInfoW(SPI_GETWORKAREA, 0, &wa, 0);
    int w = wr.right - wr.left, h = wr.bottom - wr.top;
    SetWindowPos(hwnd, NULL,
        wa.left + (wa.right - wa.left - w) / 2,
        wa.top  + (wa.bottom - wa.top - h) / 2,
        0, 0, SWP_NOSIZE | SWP_NOZORDER | SWP_NOACTIVATE);
}
```

注意：`nWidth/nHeight` 是**整个窗口**的尺寸。想让客户区正好是 800×600，见 5.2.5。

### 3.3.3 窗口边框

| 样式 | 外观与行为 |
|---|---|
| 无（`WS_POPUP`） | 无边框 |
| `WS_BORDER` | 细边框，不可调整大小 |
| `WS_DLGFRAME` | 对话框式边框 |
| `WS_THICKFRAME` | 可拖动调整大小 |

无边框窗口默认拖不动，可以让客户区"假装"是标题栏：

```c
case WM_NCHITTEST: {
    LRESULT hit = DefWindowProcW(hwnd, msg, wParam, lParam);
    return hit == HTCLIENT ? HTCAPTION : hit;   // 按住任意处即可拖动
}
```

副作用：客户区将收不到普通的鼠标点击消息（变成 `WM_NCLBUTTONDOWN` 等）。

### 3.3.4 标题栏

`WS_CAPTION` 提供标题栏；最小化、最大化按钮还要求同时有 `WS_SYSMENU`。

```c
// 固定大小、只有最小化和关闭按钮的窗口
DWORD style = WS_OVERLAPPED | WS_CAPTION | WS_SYSMENU | WS_MINIMIZEBOX;
```

更换图标：

```c
SendMessageW(hwnd, WM_SETICON, ICON_BIG,   (LPARAM)LoadIcon(NULL, IDI_WARNING));
SendMessageW(hwnd, WM_SETICON, ICON_SMALL, (LPARAM)LoadIcon(NULL, IDI_WARNING));
```

### 3.3.5 系统菜单

点击标题栏图标或按 `Alt+空格` 弹出的菜单。可以修改，点击后收到 `WM_SYSCOMMAND`。

```c
#define IDM_ABOUT 0x0010     // 自定义 ID 要小于 0xF000，且低 4 位为 0

case WM_CREATE: {
    HMENU hSys = GetSystemMenu(hwnd, FALSE);
    AppendMenuW(hSys, MF_SEPARATOR, 0, NULL);
    AppendMenuW(hSys, MF_STRING, IDM_ABOUT, L"关于...");
    return 0;
}
case WM_SYSCOMMAND:
    if ((wParam & 0xFFF0) == IDM_ABOUT) {   // 低 4 位系统内部使用，必须屏蔽
        MessageBoxW(hwnd, L"Win32 学习程序", L"关于", MB_OK);
        return 0;
    }
    break;                                  // 其他命令交给 DefWindowProc
```

禁用关闭按钮：

```c
EnableMenuItem(GetSystemMenu(hwnd, FALSE), SC_CLOSE, MF_BYCOMMAND | MF_GRAYED);
```

### 3.3.6 最小化与最大化

```c
ShowWindow(hwnd, SW_MINIMIZE);
ShowWindow(hwnd, SW_MAXIMIZE);
ShowWindow(hwnd, SW_RESTORE);

BOOL isMin = IsIconic(hwnd);   // 是否最小化
BOOL isMax = IsZoomed(hwnd);   // 是否最大化
```

在 `WM_SIZE` 中感知变化：

```c
case WM_SIZE:
    if (wParam == SIZE_MINIMIZED)      { /* 可以暂停动画 */ }
    else if (wParam == SIZE_MAXIMIZED) { /* 重新布局 */ }
    else if (wParam == SIZE_RESTORED)  { /* 普通的大小变化 */ }
    return 0;
```

### 3.3.7 窗口显示状态

```c
IsWindow(hwnd);         // 句柄是否指向存在的窗口
IsWindowVisible(hwnd);  // 自己和所有祖先都带 WS_VISIBLE 才返回 TRUE
IsWindowEnabled(hwnd);  // 是否可用
EnableWindow(hwnd, FALSE);
```

`IsWindowVisible` 返回 `TRUE` 的窗口仍可能被别的窗口完全挡住。

保存并恢复窗口位置（记住上次关闭时的状态）：

```c
WINDOWPLACEMENT wp = { sizeof(wp) };
GetWindowPlacement(hwnd, &wp);
// wp.showCmd：当前显示状态
// wp.rcNormalPosition：还原状态下的矩形（普通顶层窗口使用工作区坐标）
// ……写入配置文件，下次启动读出后：
SetWindowPlacement(hwnd, &wp);
```

---

## 本章综合示例

演示：子窗口、被拥有窗口、系统菜单、关闭确认、窗口数据绑定。

```c
// FILE: ch3_demo.c
#include <windows.h>

#define ID_BTN_TOOL  1001
#define IDM_ABOUT    0x0010

typedef struct { HINSTANCE hInst; HWND hTool; } AppState;

static LRESULT CALLBACK ToolProc(HWND h, UINT m, WPARAM w, LPARAM l)
{
    // 工具窗口不调用 PostQuitMessage
    return DefWindowProcW(h, m, w, l);
}

static LRESULT CALLBACK MainProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam)
{
    AppState *s = (AppState *)GetWindowLongPtrW(hwnd, GWLP_USERDATA);

    switch (msg) {
    case WM_NCCREATE:
        SetWindowLongPtrW(hwnd, GWLP_USERDATA,
            (LONG_PTR)((CREATESTRUCTW *)lParam)->lpCreateParams);
        break;

    case WM_CREATE: {
        CreateWindowExW(0, L"BUTTON", L"打开工具窗",
            WS_CHILD | WS_VISIBLE | BS_PUSHBUTTON,
            20, 20, 140, 32, hwnd, (HMENU)(INT_PTR)ID_BTN_TOOL, s->hInst, NULL);
        HMENU sys = GetSystemMenu(hwnd, FALSE);
        AppendMenuW(sys, MF_SEPARATOR, 0, NULL);
        AppendMenuW(sys, MF_STRING, IDM_ABOUT, L"关于...");
        return 0;
    }

    case WM_COMMAND:
        if (LOWORD(wParam) == ID_BTN_TOOL && !IsWindow(s->hTool)) {
            s->hTool = CreateWindowExW(WS_EX_TOOLWINDOW, L"ToolClass", L"工具窗",
                WS_POPUP | WS_CAPTION | WS_SYSMENU | WS_VISIBLE,
                200, 200, 220, 160,
                hwnd /* 所有者 */, NULL, s->hInst, NULL);
        }
        return 0;

    case WM_SYSCOMMAND:
        if ((wParam & 0xFFF0) == IDM_ABOUT) {
            MessageBoxW(hwnd, L"第 3 章示例", L"关于", MB_OK);
            return 0;
        }
        break;

    case WM_CLOSE:
        if (MessageBoxW(hwnd, L"确定退出？", L"提示", MB_YESNO) == IDYES)
            DestroyWindow(hwnd);
        return 0;

    case WM_DESTROY:
        PostQuitMessage(0);
        return 0;
    }
    return DefWindowProcW(hwnd, msg, wParam, lParam);
}

int WINAPI wWinMain(HINSTANCE hInst, HINSTANCE hPrev, PWSTR cmd, int show)
{
    AppState state = { hInst, NULL };

    WNDCLASSEXW wc = { sizeof(wc) };
    wc.hInstance     = hInst;
    wc.hCursor       = LoadCursor(NULL, IDC_ARROW);
    wc.hbrBackground = (HBRUSH)(COLOR_WINDOW + 1);

    wc.lpfnWndProc   = MainProc;
    wc.lpszClassName = L"MainClass";
    RegisterClassExW(&wc);

    wc.lpfnWndProc   = ToolProc;
    wc.lpszClassName = L"ToolClass";
    RegisterClassExW(&wc);

    HWND hwnd = CreateWindowExW(0, L"MainClass", L"第 3 章综合示例",
        WS_OVERLAPPEDWINDOW, CW_USEDEFAULT, CW_USEDEFAULT, 500, 320,
        NULL, NULL, hInst, &state);
    if (!hwnd) return 1;

    ShowWindow(hwnd, show);
    UpdateWindow(hwnd);

    MSG msg;
    while (GetMessageW(&msg, NULL, 0, 0) > 0) {
        TranslateMessage(&msg);
        DispatchMessageW(&msg);
    }
    return (int)msg.wParam;
}
```

**运行后试一试：** 拖动工具窗到主窗口外面（可以）；点击主窗口（工具窗仍在上面）；最小化主窗口（工具窗一起消失）。

## 练习

1. 把工具窗改成 `WS_CHILD`，观察拖动和裁剪行为的变化。
2. 去掉 `WM_DESTROY` 里的 `PostQuitMessage`，用任务管理器看进程是否还在。
3. 做一个无边框、半透明、可拖动的小窗口，按 `Esc` 关闭。
