# 第 4 章 Windows 消息机制

> 编译：`gcc -municode -mwindows demo.c -o demo.exe -lgdi32 -lcomctl32`
> 或 MSVC：`cl /utf-8 /DUNICODE /D_UNICODE demo.c user32.lib gdi32.lib comctl32.lib`

---

## 4.1 消息机制基础

### 4.1.1 什么是 Windows 消息

Windows GUI 程序是**事件驱动**的：程序大部分时间在等待，发生了事情（按键、点击、需要重画、定时器到期）系统就用一条**消息**告诉你。

```
鼠标/键盘 ─→ 系统输入队列 ─→ 线程消息队列 ─→ GetMessage ─→ DispatchMessage ─→ WndProc
PostMessage ───────────────────────┘                                            ↑
SendMessage ────────────────────────（不经过投递队列，直接交给窗口过程）─────────┘
```

两类消息：

| | 队列消息（posted / 输入） | 非队列消息（sent） |
|---|---|---|
| 产生方式 | `PostMessage`、鼠标键盘 | `SendMessage` |
| 发送方是否等待 | 不等待 | 等处理完才返回 |
| 返回值 | 拿不到处理结果 | 拿得到 |
| 例子 | `WM_KEYDOWN`、`WM_QUIT` | `WM_CREATE`、`WM_SIZE` |

### 4.1.2 消息的组成

窗口过程收到四样东西：

```c
LRESULT CALLBACK WndProc(
    HWND   hwnd,    // 发给哪个窗口
    UINT   msg,     // 什么消息
    WPARAM wParam,  // 附加信息 1
    LPARAM lParam); // 附加信息 2
```

队列里的 `MSG` 结构另外还记录时间和鼠标位置（见 4.2.4）。

### 4.1.3 消息编号

消息本质是一个整数，`WM_*` 是宏。例如 `WM_CREATE` = `0x0001`，`WM_PAINT` = `0x000F`，`WM_COMMAND` = `0x0111`。

| 范围 | 用途 |
|---|---|
| `0x0000` ～ `0x03FF` | 系统消息 |
| `0x0400`（`WM_USER`）～ `0x7FFF` | 某个窗口类私有的消息 |
| `0x8000`（`WM_APP`）～ `0xBFFF` | 应用程序自定义消息 |
| `0xC000` ～ `0xFFFF` | `RegisterWindowMessage` 注册的字符串消息 |
| 大于 `0xFFFF` | 系统保留 |

自定义消息推荐用 `WM_APP + n`。`WM_USER + n` 容易和控件自己的消息撞号。

### 4.1.4 消息参数

`WPARAM` 和 `LPARAM` 都是指针大小的整数（32 位程序 4 字节，64 位程序 8 字节），**含义完全由消息决定**。常见三种用法：

```c
// 1) 直接是数值
case WM_KEYDOWN:
    if (wParam == VK_ESCAPE) DestroyWindow(hwnd);
    return 0;

// 2) 一个参数里打包两个 16 位值
case WM_LBUTTONDOWN: {
    int x = GET_X_LPARAM(lParam);   // 需要 #include <windowsx.h>
    int y = GET_Y_LPARAM(lParam);
    return 0;
}

// 3) 是指针
case WM_GETMINMAXINFO: {
    MINMAXINFO *mmi = (MINMAXINFO *)lParam;
    mmi->ptMinTrackSize.x = 400;
    return 0;
}
```

> 坐标要用 `GET_X_LPARAM`，不要用 `LOWORD`：多显示器时坐标可能为负，`LOWORD` 是无符号的。

发送带指针的数据时注意生命周期：`PostMessage` 返回时消息还没处理，**不能传局部变量的地址**。

### 4.1.5 消息队列

- 系统有一个输入队列，再把输入分发给各 GUI 线程的队列。
- 投递消息按先进先出处理，但取消息时有优先顺序：**发送来的消息 → 投递的消息 → 输入消息 → `WM_PAINT` → `WM_TIMER`**。
- `WM_PAINT`、`WM_TIMER` 优先级低，且多次触发会合并成一条。
- 每个队列的投递消息数量有上限（默认 10000），满了 `PostMessage` 返回 `FALSE`。

| 函数 | 行为 |
|---|---|
| `PostMessageW(hwnd, ...)` | 放进目标窗口所属线程的队列，立即返回 |
| `SendMessageW(hwnd, ...)` | 同线程：相当于直接调用窗口过程；跨线程：阻塞等对方处理 |
| `SendMessageTimeoutW` | 带超时的 `SendMessage`，对方卡死时不会陪着卡 |
| `PostThreadMessageW(tid, ...)` | 投给线程，不指定窗口 |
| `PostQuitMessage(code)` | 请求本线程的消息循环退出 |

### 4.1.6 线程消息队列

- 队列属于**线程**，不属于进程或窗口。
- 线程第一次调用与消息/窗口相关的函数时，系统才为它创建队列。
- 窗口属于创建它的线程，消息也只能由那个线程取出处理。

所以：**界面线程里不要做耗时操作**，否则消息没人取，窗口显示"未响应"。耗时工作放到工作线程，完成后 `PostMessage` 通知界面线程：

```c
#define WM_APP_PROGRESS (WM_APP + 1)

static DWORD WINAPI Worker(LPVOID param)
{
    HWND hwnd = (HWND)param;
    for (int i = 0; i <= 100; i += 10) {
        Sleep(200);                                   // 模拟耗时工作
        PostMessageW(hwnd, WM_APP_PROGRESS, i, 0);    // 通知界面
    }
    return 0;
}

// 启动
HANDLE h = CreateThread(NULL, 0, Worker, hwnd, 0, NULL);
if (h) CloseHandle(h);

// WndProc 里
case WM_APP_PROGRESS: {
    wchar_t buf[32];
    wsprintfW(buf, L"进度 %d%%", (int)wParam);
    SetWindowTextW(hwnd, buf);
    return 0;
}
```

> 如果工作线程里用到 C 运行库较多，MSVC 下建议用 `_beginthreadex` 代替 `CreateThread`。

`PostThreadMessageW` 的消息没有窗口，`DispatchMessage` 不会交给任何窗口过程，要在循环里自己判断；而且在对话框、拖动窗口等**模态循环**期间可能丢失。界面程序优先投给窗口。

---

## 4.2 消息循环

```c
MSG msg;
BOOL ret;
while ((ret = GetMessageW(&msg, NULL, 0, 0)) != 0) {
    if (ret == -1) { /* 出错 */ break; }
    TranslateMessage(&msg);
    DispatchMessageW(&msg);
}
```

### 4.2.1 GetMessage

```c
BOOL GetMessageW(LPMSG lpMsg, HWND hWnd, UINT wMsgFilterMin, UINT wMsgFilterMax);
```

- 队列为空时**阻塞**，线程休眠，不占 CPU。
- `hWnd = NULL`：取本线程所有窗口的消息和线程消息。
- 过滤范围都填 0：不过滤。
- 返回值有三种：

| 返回值 | 含义 |
|---|---|
| 非 0 | 取到普通消息 |
| 0 | 取到 `WM_QUIT`，应退出循环 |
| -1 | 出错（例如 `hWnd` 无效） |

`while (GetMessage(...))` 会把 -1 当成真，可能死循环。简洁的安全写法是 `while (GetMessageW(&msg, NULL, 0, 0) > 0)`。

不要把 `hWnd` 填成主窗口句柄：那样取不到 `WM_QUIT` 这类线程消息，窗口销毁后还会返回 -1。

### 4.2.2 TranslateMessage

把键盘的**按键消息翻译成字符消息**：看到 `WM_KEYDOWN` 时，如果对应一个字符，就向队列追加一条 `WM_CHAR`。原消息不变。

```
按下 A 键：WM_KEYDOWN (wParam = 'A')
        → TranslateMessage
        → WM_CHAR (wParam = 'a' 或 'A'，取决于 Shift / CapsLock)
        → WM_KEYUP
```

- 处理功能键、方向键用 `WM_KEYDOWN`。
- 处理文字输入用 `WM_CHAR`。
- 删掉 `TranslateMessage`，你就收不到 `WM_CHAR`。

### 4.2.3 DispatchMessage

根据 `msg.hwnd` 找到该窗口的窗口过程并调用它。返回值就是窗口过程的返回值（通常忽略）。

```
DispatchMessage(&msg)  ≈  找到 msg.hwnd 的 WndProc
                          WndProc(msg.hwnd, msg.message, msg.wParam, msg.lParam)
```

例外：`WM_TIMER` 的 `lParam` 是回调函数指针时，调用的是那个回调。

### 4.2.4 MSG 结构体

```c
typedef struct tagMSG {
    HWND   hwnd;     // 目标窗口（线程消息为 NULL）
    UINT   message;  // 消息编号
    WPARAM wParam;
    LPARAM lParam;
    DWORD  time;     // 投递时间（毫秒）
    POINT  pt;       // 投递时鼠标的屏幕坐标
} MSG;
```

### 4.2.5 消息循环的运行过程

以点击一个按钮为例：

```
1. 用户在按钮上按下并松开鼠标
2. WM_LBUTTONDOWN / WM_LBUTTONUP 进入线程队列，目标是按钮窗口
3. GetMessage 取出 → DispatchMessage
4. 系统内置的 BUTTON 窗口过程处理，判断构成一次"单击"
5. 按钮向父窗口 SendMessage(WM_COMMAND, ...)
6. 你的 WndProc 收到 WM_COMMAND
```

实际项目里常在循环中加两样东西：

```c
while (GetMessageW(&msg, NULL, 0, 0) > 0) {
    if (hAccel && TranslateAcceleratorW(hwndMain, hAccel, &msg)) continue; // 快捷键
    if (IsDialogMessageW(hwndMain, &msg)) continue;   // 让 Tab 键在控件间切换
    TranslateMessage(&msg);
    DispatchMessageW(&msg);
}
```

（`IsDialogMessage` 配合控件的 `WS_TABSTOP` 样式使用。）

### 4.2.6 PostQuitMessage

```c
void PostQuitMessage(int nExitCode);
```

表示"本线程请求退出"。之后 `GetMessage` 会在合适的时候返回 `WM_QUIT`，`msg.wParam` 就是退出码。

- 不要用 `PostMessage(hwnd, WM_QUIT, ...)` 代替它。
- `WM_QUIT` 不会进入窗口过程，在 `WndProc` 里写 `case WM_QUIT` 永远不会触发。

### 4.2.7 GetMessage 与 PeekMessage 的区别

| | `GetMessage` | `PeekMessage` |
|---|---|---|
| 队列为空 | 阻塞等待 | 立即返回 `FALSE` |
| 取到消息后 | 移除 | `PM_REMOVE` 移除，`PM_NOREMOVE` 保留 |
| `WM_QUIT` | 返回 0 | 返回非 0，需自己检查 `msg.message` |
| 适合 | 普通桌面程序 | 游戏、动画、长任务中途处理界面 |

**游戏循环示例**（空闲时持续渲染）：

```c
// FILE: ch4_peek.c
#include <windows.h>

static LRESULT CALLBACK Proc(HWND h, UINT m, WPARAM w, LPARAM l)
{
    if (m == WM_DESTROY) { PostQuitMessage(0); return 0; }
    return DefWindowProcW(h, m, w, l);
}

int WINAPI wWinMain(HINSTANCE hi, HINSTANCE hp, PWSTR cmd, int show)
{
    WNDCLASSEXW wc = { sizeof(wc) };
    wc.lpfnWndProc = Proc;
    wc.hInstance = hi;
    wc.hCursor = LoadCursor(NULL, IDC_ARROW);
    wc.hbrBackground = (HBRUSH)(COLOR_WINDOW + 1);
    wc.lpszClassName = L"PeekDemo";
    RegisterClassExW(&wc);
    HWND hwnd = CreateWindowExW(0, L"PeekDemo", L"PeekMessage 动画",
        WS_OVERLAPPEDWINDOW, CW_USEDEFAULT, CW_USEDEFAULT, 500, 300,
        NULL, NULL, hi, NULL);
    ShowWindow(hwnd, show);

    MSG msg = {0};
    int x = 0;
    while (msg.message != WM_QUIT) {
        if (PeekMessageW(&msg, NULL, 0, 0, PM_REMOVE)) {
            TranslateMessage(&msg);
            DispatchMessageW(&msg);
        } else if (IsWindow(hwnd)) {
            HDC dc = GetDC(hwnd);
            PatBlt(dc, x, 100, 40, 40, WHITENESS);   // 擦掉旧方块
            x = (x + 4) % 460;
            PatBlt(dc, x, 100, 40, 40, BLACKNESS);   // 画新方块
            ReleaseDC(hwnd, dc);
            Sleep(16);                               // 防止占满 CPU
        }
    }
    return (int)msg.wParam;
}
```

---

## 4.3 窗口过程

### 4.3.1 WndProc

窗口过程是一个回调函数，名字随意，签名固定：

```c
LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam)
{
    switch (msg) {
    case WM_DESTROY:
        PostQuitMessage(0);
        return 0;
    default:
        return DefWindowProcW(hwnd, msg, wParam, lParam);
    }
}
```

同一类的所有窗口共用一个 `WndProc`，所以**不要用 `static` 局部变量保存某个窗口的状态**（单窗口小示例除外），应使用 `GWLP_USERDATA`（见 3.2.5）。

### 4.3.2 窗口过程的调用机制

你从不直接调用它，调用者是系统：

1. `DispatchMessage` 分发队列消息时。
2. 有人 `SendMessage` 时。
3. 某些 API 内部发消息时，例如 `CreateWindowEx`、`DestroyWindow`、`MoveWindow`、`SetWindowText`。

第 3 点意味着 **`WndProc` 会重入**：

```c
case WM_SIZE:
    // MoveWindow 内部会让子窗口立即处理消息，然后才返回
    MoveWindow(hChild, 0, 0, LOWORD(lParam), HIWORD(lParam), TRUE);
    return 0;

// 危险写法：在 WM_SIZE 里无条件改自己的大小，会反复触发
```

跨线程的 `SendMessage`，只有当目标线程在 `GetMessage`、`PeekMessage` 等函数中时才会被处理。两个线程互相 `SendMessage` 或持锁时发送，要小心死锁。

### 4.3.3 DefWindowProc

系统提供的**默认处理**。你不关心的消息必须交给它，否则窗口无法正常工作（拖不动、关不掉，`WM_NCCREATE` 返回 0 会直接导致创建失败）。

| 消息 | `DefWindowProc` 做什么 |
|---|---|
| `WM_CLOSE` | 调用 `DestroyWindow` |
| `WM_PAINT` | 验证无效区域（什么也不画） |
| `WM_ERASEBKGND` | 用类的背景画刷填充 |
| `WM_NCHITTEST` | 判断鼠标在标题栏、边框还是客户区 |
| `WM_SYSCOMMAND` | 执行移动、缩放、最小化、关闭等 |
| `WM_SETTEXT` | 保存窗口标题 |

两种扩展写法：

```c
// 先走默认处理，再修改结果
LRESULT r = DefWindowProcW(hwnd, msg, wParam, lParam);

// 自己处理一部分，其余用 break 落到末尾的 DefWindowProc
```

对话框过程不同：返回 `TRUE/FALSE` 表示是否处理过，**不要**调用 `DefWindowProc`。

### 4.3.4 消息分发

消息多了以后，把每个分支拆成函数：

```c
static void OnCreate(HWND hwnd)               { /* ... */ }
static void OnSize(HWND hwnd, int cx, int cy) { /* ... */ }

switch (msg) {
case WM_CREATE: OnCreate(hwnd); return 0;
case WM_SIZE:   OnSize(hwnd, LOWORD(lParam), HIWORD(lParam)); return 0;
}
```

`<windowsx.h>` 提供了现成的"消息解包宏"：

```c
#include <windowsx.h>

static BOOL OnCreate(HWND hwnd, LPCREATESTRUCTW cs) { return TRUE; }
static void OnDestroy(HWND hwnd) { PostQuitMessage(0); }

switch (msg) {
    HANDLE_MSG(hwnd, WM_CREATE,  OnCreate);
    HANDLE_MSG(hwnd, WM_DESTROY, OnDestroy);
}
return DefWindowProcW(hwnd, msg, wParam, lParam);
```

### 4.3.5 自定义消息处理

**方式一：`WM_APP + n`**（本程序内部使用）

```c
#define WM_APP_SETCOUNT (WM_APP + 2)
SendMessageW(hwnd, WM_APP_SETCOUNT, 42, 0);
```

**方式二：`RegisterWindowMessageW`**（多个程序之间约定）

```c
UINT WM_MYPING = RegisterWindowMessageW(L"MyCompany.MyApp.Ping");

// 它是变量不是常量，不能写在 case 里
if (msg == WM_MYPING) { /* ... */ return 0; }
```

**跨进程传数据用 `WM_COPYDATA`**（普通指针在别的进程里无效）：

```c
const wchar_t *text = L"你好";
COPYDATASTRUCT cds;
cds.dwData = 1;                                   // 自定义类型标识
cds.cbData = (lstrlenW(text) + 1) * sizeof(wchar_t);
cds.lpData = (void *)text;
SendMessageW(hTarget, WM_COPYDATA, (WPARAM)hwnd, (LPARAM)&cds);  // 必须用 Send

// 接收方
case WM_COPYDATA: {
    COPYDATASTRUCT *p = (COPYDATASTRUCT *)lParam;
    MessageBoxW(hwnd, (const wchar_t *)p->lpData, L"收到", MB_OK);
    return TRUE;
}
```

（实际项目中接收方应检查 `dwData`、`cbData` 和字符串结尾。）

### 4.3.6 消息处理与返回值

返回值的含义**每个消息都不同**，以文档为准。

| 消息 | 返回值含义 |
|---|---|
| 大多数消息 | 返回 0 表示已处理 |
| `WM_NCCREATE` | `FALSE` 中止创建 |
| `WM_CREATE` | `0` 继续，`-1` 中止创建 |
| `WM_ERASEBKGND` | 非 0 表示背景已擦除 |
| `WM_SETCURSOR` | `TRUE` 表示不再继续处理 |
| `WM_QUERYENDSESSION` | `FALSE` 请求阻止关机/注销 |
| `WM_CTLCOLORSTATIC` | 返回用来画背景的画刷 |

```c
case WM_CTLCOLORSTATIC: {
    HDC dc = (HDC)wParam;
    SetTextColor(dc, RGB(200, 0, 0));
    SetBkMode(dc, TRANSPARENT);
    return (LRESULT)GetSysColorBrush(COLOR_WINDOW);
}
```

---

## 4.4 常见窗口消息

### 4.4.1 WM_CREATE

窗口创建过程中发送一次，适合创建子控件、分配资源、启动定时器。

```c
case WM_CREATE: {
    CREATESTRUCTW *cs = (CREATESTRUCTW *)lParam;
    CreateWindowExW(0, L"EDIT", L"", WS_CHILD | WS_VISIBLE | WS_BORDER,
                    10, 10, 200, 24, hwnd, (HMENU)(INT_PTR)101, cs->hInstance, NULL);
    return 0;      // -1 表示创建失败
}
```

### 4.4.2 WM_DESTROY

窗口正在销毁（已从屏幕移除），用于清理资源。主窗口在此调用 `PostQuitMessage(0)`。

### 4.4.3 WM_CLOSE

关闭**请求**。可以弹确认框，或改为隐藏到后台：

```c
case WM_CLOSE:
    ShowWindow(hwnd, SW_HIDE);   // 注意：要另外提供找回窗口和退出的途径（如托盘图标）
    return 0;
```

| | `WM_CLOSE` | `WM_DESTROY` | `WM_QUIT` |
|---|---|---|---|
| 含义 | 想关闭吗 | 窗口正在销毁 | 消息循环该结束了 |
| 能否取消 | 能 | 不能 | — |
| 进入 WndProc | 是 | 是 | 否 |

### 4.4.4 WM_SIZE

客户区大小改变后发送。

```c
case WM_SIZE: {
    int cx = LOWORD(lParam);   // 新的客户区宽
    int cy = HIWORD(lParam);   // 新的客户区高
    if (wParam != SIZE_MINIMIZED)
        MoveWindow(hEdit, 0, 0, cx, cy, TRUE);   // 编辑框铺满窗口
    return 0;
}
```

### 4.4.5 WM_MOVE

窗口移动后发送。`lParam` 是**客户区左上角**坐标：顶层窗口为屏幕坐标，子窗口为父窗口客户区坐标。

```c
case WM_MOVE: {
    int x = GET_X_LPARAM(lParam);   // <windowsx.h>
    int y = GET_Y_LPARAM(lParam);
    return 0;
}
```

### 4.4.6 WM_PAINT

当客户区有无效区域时发送。**绘图代码应集中在这里**，因为窗口随时可能需要重画。

```c
case WM_PAINT: {
    PAINTSTRUCT ps;
    HDC hdc = BeginPaint(hwnd, &ps);
    RECT rc;
    GetClientRect(hwnd, &rc);
    DrawTextW(hdc, L"居中文字", -1, &rc, DT_CENTER | DT_VCENTER | DT_SINGLELINE);
    EndPaint(hwnd, &ps);
    return 0;
}
```

规则：

- `WM_PAINT` 中用 `BeginPaint` / `EndPaint`，其他地方用 `GetDC` / `ReleaseDC`。
- 数据变了不要直接画，调用 `InvalidateRect`，让 `WM_PAINT` 来画。
- 处理了 `WM_PAINT` 却既不调 `BeginPaint` 也不交给 `DefWindowProc`，无效区域一直在，消息会不停地来，CPU 占满。

### 4.4.7 WM_COMMAND

菜单、快捷键、标准控件通知都走它。

| 来源 | `HIWORD(wParam)` | `LOWORD(wParam)` | `lParam` |
|---|---|---|---|
| 菜单 | 0 | 菜单项 ID | 0 |
| 快捷键 | 1 | 命令 ID | 0 |
| 控件 | 通知码 | 控件 ID | 控件 `HWND` |

```c
case WM_COMMAND:
    switch (LOWORD(wParam)) {
    case ID_BTN_OK:
        if (HIWORD(wParam) == BN_CLICKED) { /* 按钮被点击 */ }
        break;
    case ID_EDIT:
        if (HIWORD(wParam) == EN_CHANGE) { /* 编辑框内容变化 */ }
        break;
    }
    return 0;
```

### 4.4.8 WM_NOTIFY

通用控件（ListView、TreeView 等）要传的信息比 `WM_COMMAND` 能装下的多，于是用 `WM_NOTIFY`，`lParam` 指向一个以 `NMHDR` 开头的结构：

```c
typedef struct tagNMHDR {
    HWND     hwndFrom;  // 哪个控件
    UINT_PTR idFrom;    // 控件 ID
    UINT     code;      // 通知码
} NMHDR;
```

```c
case WM_NOTIFY: {
    NMHDR *hdr = (NMHDR *)lParam;
    if (hdr->idFrom == ID_LIST && hdr->code == NM_DBLCLK) {
        NMITEMACTIVATE *ia = (NMITEMACTIVATE *)lParam;  // 按通知码转成更大的结构
        if (ia->iItem >= 0) { /* 双击了第 iItem 行 */ }
    }
    return 0;
}
```

完整可运行版本见本章末尾的综合示例。

### 4.4.9 WM_TIMER

```c
#define TIMER_CLOCK 1

SetTimer(hwnd, TIMER_CLOCK, 1000, NULL);   // 每 1000 毫秒

case WM_TIMER:
    if (wParam == TIMER_CLOCK) InvalidateRect(hwnd, NULL, TRUE);
    return 0;

case WM_DESTROY:
    KillTimer(hwnd, TIMER_CLOCK);
```

定时器**不精确**：它是低优先级消息，忙时会延迟和合并；最小间隔为 `USER_TIMER_MINIMUM`（10 毫秒）。计时要用 `GetTickCount64` 或 `QueryPerformanceCounter` 取实际时间，而不是数 `WM_TIMER` 的次数。

---

## 本章综合示例

包含：定时器时钟、按钮 (`WM_COMMAND`)、列表 (`WM_NOTIFY`)、工作线程发自定义消息、尺寸自适应。

```c
// FILE: ch4_demo.c
#include <windows.h>
#include <commctrl.h>

#define ID_BTN   101
#define ID_LIST  102
#define TIMER_ID 1
#define WM_APP_PROGRESS (WM_APP + 1)

static HWND g_btn, g_list;
static BOOL g_working = FALSE;

static DWORD WINAPI Worker(LPVOID p)
{
    HWND hwnd = (HWND)p;
    for (int i = 20; i <= 100; i += 20) {
        Sleep(500);
        PostMessageW(hwnd, WM_APP_PROGRESS, i, 0);
    }
    return 0;
}

static void AddRow(const wchar_t *text)
{
    LVITEMW item = {0};
    item.mask = LVIF_TEXT;
    item.iItem = (int)SendMessageW(g_list, LVM_GETITEMCOUNT, 0, 0);
    item.pszText = (LPWSTR)text;
    SendMessageW(g_list, LVM_INSERTITEMW, 0, (LPARAM)&item);
}

static LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam)
{
    switch (msg) {
    case WM_CREATE: {
        HINSTANCE hi = ((CREATESTRUCTW *)lParam)->hInstance;
        g_btn = CreateWindowExW(0, L"BUTTON", L"开始任务",
            WS_CHILD | WS_VISIBLE, 10, 10, 120, 30,
            hwnd, (HMENU)(INT_PTR)ID_BTN, hi, NULL);
        g_list = CreateWindowExW(WS_EX_CLIENTEDGE, WC_LISTVIEWW, L"",
            WS_CHILD | WS_VISIBLE | LVS_REPORT, 10, 50, 100, 100,
            hwnd, (HMENU)(INT_PTR)ID_LIST, hi, NULL);
        LVCOLUMNW col = {0};
        col.mask = LVCF_TEXT | LVCF_WIDTH;
        col.cx = 300;
        col.pszText = (LPWSTR)L"日志（双击一行）";
        SendMessageW(g_list, LVM_INSERTCOLUMNW, 0, (LPARAM)&col);
        SetTimer(hwnd, TIMER_ID, 1000, NULL);
        return 0;
    }

    case WM_SIZE: {
        int cx = LOWORD(lParam), cy = HIWORD(lParam);
        if (wParam != SIZE_MINIMIZED)
            MoveWindow(g_list, 10, 50, cx - 20, cy - 60, TRUE);
        return 0;
    }

    case WM_TIMER: {
        SYSTEMTIME t;
        wchar_t buf[64];
        GetLocalTime(&t);
        wsprintfW(buf, L"第 4 章示例  %02d:%02d:%02d", t.wHour, t.wMinute, t.wSecond);
        SetWindowTextW(hwnd, buf);
        return 0;
    }

    case WM_COMMAND:
        if (LOWORD(wParam) == ID_BTN && HIWORD(wParam) == BN_CLICKED && !g_working) {
            HANDLE h = CreateThread(NULL, 0, Worker, hwnd, 0, NULL);
            if (h) {
                CloseHandle(h);
                g_working = TRUE;
                EnableWindow(g_btn, FALSE);
                AddRow(L"任务开始");
            }
        }
        return 0;

    case WM_APP_PROGRESS: {
        wchar_t buf[32];
        wsprintfW(buf, L"进度 %d%%", (int)wParam);
        AddRow(buf);
        if (wParam == 100) {
            g_working = FALSE;
            EnableWindow(g_btn, TRUE);
        }
        return 0;
    }

    case WM_NOTIFY: {
        NMHDR *hdr = (NMHDR *)lParam;
        if (hdr->idFrom == ID_LIST && hdr->code == NM_DBLCLK) {
            int row = ((NMITEMACTIVATE *)lParam)->iItem;
            if (row >= 0) {
                wchar_t buf[48];
                wsprintfW(buf, L"你双击了第 %d 行", row + 1);
                MessageBoxW(hwnd, buf, L"WM_NOTIFY", MB_OK);
            }
        }
        return 0;
    }

    case WM_DESTROY:
        KillTimer(hwnd, TIMER_ID);
        PostQuitMessage(0);
        return 0;
    }
    return DefWindowProcW(hwnd, msg, wParam, lParam);
}

int WINAPI wWinMain(HINSTANCE hi, HINSTANCE hp, PWSTR cmd, int show)
{
    INITCOMMONCONTROLSEX icc = { sizeof(icc), ICC_LISTVIEW_CLASSES };
    InitCommonControlsEx(&icc);

    WNDCLASSEXW wc = { sizeof(wc) };
    wc.lpfnWndProc = WndProc;
    wc.hInstance = hi;
    wc.hCursor = LoadCursor(NULL, IDC_ARROW);
    wc.hbrBackground = (HBRUSH)(COLOR_BTNFACE + 1);
    wc.lpszClassName = L"Ch4Demo";
    RegisterClassExW(&wc);

    HWND hwnd = CreateWindowExW(0, L"Ch4Demo", L"第 4 章示例",
        WS_OVERLAPPEDWINDOW, CW_USEDEFAULT, CW_USEDEFAULT, 480, 360,
        NULL, NULL, hi, NULL);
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

## 调试技巧：把消息打印出来

```c
wchar_t buf[128];
wsprintfW(buf, L"msg=0x%04X wParam=%Iu lParam=%Id\n", msg, wParam, lParam);
OutputDebugStringW(buf);   // 在 VS 输出窗口或 DebugView 中查看
```

Visual Studio 附带的 **Spy++** 也可以直接监视某个窗口收到的消息。

## 练习

1. 去掉 `TranslateMessage`，验证 `WM_CHAR` 是否消失。
2. 在按钮处理里直接 `Sleep(5000)`，感受界面卡死，再和工作线程版本比较。
3. 用 `OutputDebugString` 记录窗口从创建到关闭收到的消息顺序。
