# 第 13 章 多线程与 GUI 程序

> 编译：`gcc -municode -mwindows demo.c -o demo.exe -lcomctl32`
> 或 MSVC：`cl /utf-8 demo.c user32.lib gdi32.lib comctl32.lib`

---

## 13.1 Windows 线程基础

### 13.1.1 进程与线程

| | 进程 | 线程 |
|---|---|---|
| 是什么 | 资源的容器（地址空间、句柄表） | 执行代码的单位 |
| 内存 | 进程间相互隔离 | 同一进程内共享全局变量和堆 |
| 各自独有 | 地址空间 | 栈、寄存器、线程局部存储 |
| 创建开销 | 大 | 较小 |

每个进程至少有一个线程（主线程）。**线程共享内存**既方便传数据，也是出错的根源。

### 13.1.2 CreateThread

```c
HANDLE CreateThread(
    LPSECURITY_ATTRIBUTES attr,   // 一般 NULL
    SIZE_T stackSize,             // 0 = 默认
    LPTHREAD_START_ROUTINE func,  // 线程函数
    LPVOID param,                 // 传给线程函数
    DWORD flags,                  // 0 或 CREATE_SUSPENDED
    LPDWORD threadId);            // 可为 NULL
```

```c
HANDLE h = CreateThread(NULL, 0, Worker, arg, 0, NULL);
if (!h) { /* 失败 */ }
WaitForSingleObject(h, INFINITE);   // 等它结束
DWORD code;
GetExitCodeThread(h, &code);        // 运行中会得到 STILL_ACTIVE (259)
CloseHandle(h);                     // 关句柄不会结束线程
```

使用 C 运行库的程序，推荐 `_beginthreadex`（`<process.h>`）：

```c
unsigned __stdcall Worker(void *p) { return 0; }
HANDLE h = (HANDLE)_beginthreadex(NULL, 0, Worker, arg, 0, NULL);
```

### 13.1.3 线程函数

```c
typedef struct { int from, to; int result; } Job;

DWORD WINAPI Worker(LPVOID param)
{
    Job *job = (Job *)param;
    for (int i = job->from; i <= job->to; i++) job->result += i;
    return 0;                     // 返回即线程正常结束
}
```

**参数生命周期**是最常见的坑：

```c
void Start(void)
{
    Job job = {1, 100, 0};
    CreateThread(NULL, 0, Worker, &job, 0, NULL);
}   // 错误：函数返回后 job 失效，线程访问了无效内存
```

应使用堆内存（线程用完释放）、全局变量，或保证调用方等到线程结束。

### 13.1.4 线程同步

问题演示：两个线程各执行 100 万次 `count++`，结果常常小于 200 万。因为 `++` 是"读、改、写"三步。

| 工具 | 用途 | 特点 |
|---|---|---|
| `Interlocked*` | 单个整数的原子操作 | 最轻量 |
| 临界区 / SRW 锁 | 保护一段代码 | 进程内 |
| 互斥量 | 同上 | 可跨进程 |
| 事件 | "某件事发生了" | 通知 |
| 信号量 | 限制同时访问数 | 计数 |

```c
LONG count = 0;
InterlockedIncrement(&count);

// 事件：手动重置、初始无信号，常用作"请停止"标志
HANDLE stop = CreateEventW(NULL, TRUE, FALSE, NULL);
SetEvent(stop);                                       // 发信号
BOOL asked = WaitForSingleObject(stop, 0) == WAIT_OBJECT_0;   // 非阻塞检查
```

`volatile` **不能**代替同步。

### 13.1.5 临界区与互斥量

**临界区**

```c
CRITICAL_SECTION cs;
InitializeCriticalSection(&cs);

EnterCriticalSection(&cs);
total += value;              // 同一时刻只有一个线程在这里
LeaveCriticalSection(&cs);   // 每条路径都要离开

DeleteCriticalSection(&cs);
```

**互斥量**

```c
HANDLE m = CreateMutexW(NULL, FALSE, NULL);   // 命名后可跨进程

DWORD r = WaitForSingleObject(m, 1000);       // 可以带超时
if (r == WAIT_OBJECT_0 || r == WAIT_ABANDONED) {
    // WAIT_ABANDONED：前一个持有者没释放就退出了，数据可能不一致
    ReleaseMutex(m);
}
CloseHandle(m);
```

**SRW 锁**（轻量、分读写，**不可递归**）

```c
SRWLOCK lock = SRWLOCK_INIT;
AcquireSRWLockShared(&lock);    /* 读 */  ReleaseSRWLockShared(&lock);
AcquireSRWLockExclusive(&lock); /* 写 */  ReleaseSRWLockExclusive(&lock);
```

| | 临界区 | 互斥量 |
|---|---|---|
| 跨进程 | 否 | 是 |
| 超时等待 | 否（只有 `TryEnter`） | 是 |
| 开销 | 小（无竞争时不进内核） | 较大 |
| 同线程重复进入 | 可以 | 可以 |

**死锁**：线程 1 持 A 等 B，线程 2 持 B 等 A。避免方法：所有线程按同一顺序加锁；持锁时不要 `SendMessage` 或做耗时操作。

---

## 13.2 GUI 线程机制

### 13.2.1 窗口与线程的关系

- 窗口**属于创建它的线程**。
- 窗口过程总是在那个线程上执行。
- 只有该线程能 `DestroyWindow` 它。
- 线程结束时，它创建的窗口失效。

```c
DWORD pid;
DWORD tid = GetWindowThreadProcessId(hwnd, &pid);
BOOL sameThread = (tid == GetCurrentThreadId());
```

### 13.2.2 消息队列与线程

每个 GUI 线程有自己的消息队列，需要自己的消息循环。

工作线程默认没有队列。如果要用 `PostThreadMessageW` 给它发消息：

```c
DWORD WINAPI Worker(LPVOID p)
{
    MSG msg;
    PeekMessageW(&msg, NULL, WM_USER, WM_USER, PM_NOREMOVE);  // 强制创建队列
    SetEvent((HANDLE)p);                       // 告诉创建者：可以发了
    while (GetMessageW(&msg, NULL, 0, 0) > 0) {
        if (msg.message == WM_APP + 1) { /* 处理任务 */ }
    }
    return 0;
}
// 结束它：PostThreadMessageW(tid, WM_QUIT, 0, 0);
```

### 13.2.3 GUI 主线程

通常约定：**一个 UI 线程管所有窗口，其他线程只做计算和 I/O**。

可以让多个线程各自拥有窗口，但父子/所有者关系跨线程会把两个线程的输入队列绑在一起，容易互相拖住，初学阶段避免。

### 13.2.4 跨线程窗口操作

从工作线程直接调用 `SetWindowTextW(hwnd, ...)` 语法上可行，但它内部是向 UI 线程 `SendMessage`：

- UI 线程忙 → 工作线程被卡住。
- UI 线程正在等这个工作线程 → 死锁。
- 工作线程直接改界面相关的全局数据 → 数据竞争。

正确做法：**工作线程只"发通知"，界面更新由 UI 线程完成。**

另外，在工作线程上拿 UI 线程的 `GetFocus` 之类结果是不对的，这些状态按线程维护。

### 13.2.5 跨线程消息传递

传整数直接放进参数；传字符串或结构用堆内存，**约定接收方释放**：

```c
// 工作线程
wchar_t *text = (wchar_t *)HeapAlloc(GetProcessHeap(), 0, 256 * sizeof(wchar_t));
if (text) {
    lstrcpyW(text, L"处理完成");
    if (!PostMessageW(hwnd, WM_APP_LOG, 0, (LPARAM)text))
        HeapFree(GetProcessHeap(), 0, text);      // 投递失败自己释放
}

// UI 线程
case WM_APP_LOG: {
    wchar_t *text = (wchar_t *)lParam;
    SetWindowTextW(hLabel, text);
    HeapFree(GetProcessHeap(), 0, text);
    return 0;
}
```

| 选择 | 适合 |
|---|---|
| `PostMessage` | 进度、完成通知（首选） |
| `SendMessage` | 必须等 UI 给出结果（如询问用户），注意死锁 |

---

## 13.3 GUI 多线程实践机制

### 13.3.1 后台任务处理

| 方案 | 适合 |
|---|---|
| 专用线程 | 长时间运行的任务 |
| 线程池 `QueueUserWorkItem` / `CreateThreadpoolWork` | 大量短任务 |
| 定时器分片 | 可拆成小步的轻量任务 |

```c
DWORD WINAPI Task(LPVOID p) { /* 短任务 */ return 0; }
QueueUserWorkItem(Task, arg, WT_EXECUTEDEFAULT);
```

### 13.3.2 界面响应与阻塞

反例：

```c
case WM_COMMAND:
    Sleep(10000);     // 10 秒内无法重画、移动、点击，窗口显示"未响应"
    return 0;
```

UI 线程里应避免：长循环、同步网络请求、大文件读写、无超时地等待线程或锁。

### 13.3.3 工作线程通知主线程

```
UI 线程                          工作线程
 点击"开始" ── CreateThread ──→  循环计算
     ↑                            │
     ├──── PostMessage(进度) ─────┤
     ├──── PostMessage(进度) ─────┤
     └──── PostMessage(完成) ─────┘
 点击"取消" ── SetEvent ───────→  检查到信号，退出
```

进度不要发太频繁（例如每处理一项发一次，上百万次会塞满队列），按百分比变化发送即可。

### 13.3.4 线程安全

三种思路，优先级从高到低：

1. **不共享**：每个线程用自己的数据，结束后通过消息交回结果。
2. **只读共享**：启动前准备好，运行期间不修改。
3. **加锁**：共享且会修改的数据，所有读写都在同一把锁内。

```c
// 在锁内复制，在锁外使用，缩短持锁时间
EnterCriticalSection(&cs);
Result copy = shared;
LeaveCriticalSection(&cs);
Draw(&copy);
```

### 13.3.5 线程退出与资源清理

**协作式退出**：

```c
// 工作线程
while (WaitForSingleObject(stopEvent, 0) != WAIT_OBJECT_0) {
    DoOneStep();
}

// 关闭窗口时
SetEvent(stopEvent);
WaitForSingleObject(hThread, INFINITE);   // 前提：线程不会反过来 SendMessage 给自己
CloseHandle(hThread);
CloseHandle(stopEvent);
```

**不要用 `TerminateThread`**：锁不会释放、内存不会回收、状态可能损坏。

如果工作线程退出较慢，更好的做法是：收到 `WM_CLOSE` 时只发停止信号，等收到"线程完成"消息后再 `DestroyWindow`，界面始终不阻塞。下面的示例采用这种方式。

---

## 本章综合示例：可取消的素数统计

两个线程分段统计，带进度条、取消和安全关闭。

```c
// FILE: ch13_demo.c
#include <windows.h>
#include <commctrl.h>

#define WM_APP_PROGRESS (WM_APP + 1)
#define WM_APP_DONE     (WM_APP + 2)
#define LIMIT 4000000
#define NT 2
enum { IDC_START = 101, IDC_CANCEL };

typedef struct { HWND hwnd; int first; } Job;

static HANDLE g_stop, g_threads[NT];
static Job g_jobs[NT];
static CRITICAL_SECTION g_cs;
static long g_primes;
static LONG g_done;                 // 已处理的数字个数
static int g_alive = 0;
static BOOL g_closing = FALSE;
static HWND g_bar, g_label, g_start, g_cancel;

static BOOL IsPrime(int n)
{
    if (n < 2) return FALSE;
    for (int d = 2; (long long)d * d <= n; d++)
        if (n % d == 0) return FALSE;
    return TRUE;
}

static DWORD WINAPI Worker(LPVOID p)
{
    Job *job = (Job *)p;
    long found = 0;                 // 局部累计，不用频繁加锁
    int batch = 0;

    for (int n = job->first; n < LIMIT; n += NT) {
        if (IsPrime(n)) found++;
        if (++batch == 20000) {
            if (WaitForSingleObject(g_stop, 0) == WAIT_OBJECT_0) break;
            LONG total = InterlockedExchangeAdd(&g_done, batch) + batch;
            PostMessageW(job->hwnd, WM_APP_PROGRESS,
                         (WPARAM)((long long)total * 100 / LIMIT), 0);
            batch = 0;
        }
    }

    EnterCriticalSection(&g_cs);
    g_primes += found;
    LeaveCriticalSection(&g_cs);

    PostMessageW(job->hwnd, WM_APP_DONE, 0, 0);
    return 0;
}

static void SetBusy(BOOL busy)
{
    EnableWindow(g_start, !busy);
    EnableWindow(g_cancel, busy);
}

static void Start(HWND hwnd)
{
    ResetEvent(g_stop);
    g_primes = 0;
    g_done = 0;
    SendMessageW(g_bar, PBM_SETPOS, 0, 0);
    SetWindowTextW(g_label, L"计算中……");
    for (int i = 0; i < NT; i++) {
        g_jobs[i].hwnd = hwnd;
        g_jobs[i].first = i;
        g_threads[i] = CreateThread(NULL, 0, Worker, &g_jobs[i], 0, NULL);
        if (g_threads[i]) g_alive++;
    }
    SetBusy(g_alive > 0);
}

static void Finish(HWND hwnd)
{
    for (int i = 0; i < NT; i++) {
        if (g_threads[i]) {
            WaitForSingleObject(g_threads[i], INFINITE);
            CloseHandle(g_threads[i]);
            g_threads[i] = NULL;
        }
    }
    if (g_closing) {
        DestroyWindow(hwnd);
        return;
    }
    if (WaitForSingleObject(g_stop, 0) == WAIT_OBJECT_0) {
        SetWindowTextW(g_label, L"已取消");
    } else {
        wchar_t buf[80];
        wsprintfW(buf, L"%d 以内共有 %ld 个素数", LIMIT, g_primes);
        SetWindowTextW(g_label, buf);
        SendMessageW(g_bar, PBM_SETPOS, 100, 0);
    }
    SetBusy(FALSE);
}

static LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wp, LPARAM lp)
{
    switch (msg) {
    case WM_CREATE: {
        HINSTANCE hi = ((CREATESTRUCTW *)lp)->hInstance;
        g_start = CreateWindowExW(0, L"BUTTON", L"开始", WS_CHILD | WS_VISIBLE,
            20, 20, 90, 30, hwnd, (HMENU)(INT_PTR)IDC_START, hi, NULL);
        g_cancel = CreateWindowExW(0, L"BUTTON", L"取消",
            WS_CHILD | WS_VISIBLE | WS_DISABLED,
            120, 20, 90, 30, hwnd, (HMENU)(INT_PTR)IDC_CANCEL, hi, NULL);
        g_bar = CreateWindowExW(0, PROGRESS_CLASSW, NULL, WS_CHILD | WS_VISIBLE,
            20, 65, 340, 22, hwnd, NULL, hi, NULL);
        g_label = CreateWindowExW(0, L"STATIC", L"拖动窗口试试，界面不会卡",
            WS_CHILD | WS_VISIBLE, 20, 100, 340, 20, hwnd, NULL, hi, NULL);
        return 0;
    }

    case WM_COMMAND:
        if (LOWORD(wp) == IDC_START && g_alive == 0) Start(hwnd);
        if (LOWORD(wp) == IDC_CANCEL) SetEvent(g_stop);
        return 0;

    case WM_APP_PROGRESS:
        // 两个线程的消息可能交错到达，只让进度前进
        if ((LRESULT)wp > SendMessageW(g_bar, PBM_GETPOS, 0, 0))
            SendMessageW(g_bar, PBM_SETPOS, wp, 0);
        return 0;

    case WM_APP_DONE:
        if (--g_alive == 0) Finish(hwnd);
        return 0;

    case WM_CLOSE:
        if (g_alive > 0) {          // 先让线程停下，收齐通知后再销毁
            g_closing = TRUE;
            SetEvent(g_stop);
            return 0;
        }
        DestroyWindow(hwnd);
        return 0;

    case WM_DESTROY:
        PostQuitMessage(0);
        return 0;
    }
    return DefWindowProcW(hwnd, msg, wp, lp);
}

int WINAPI wWinMain(HINSTANCE hi, HINSTANCE hp, PWSTR cmd, int show)
{
    INITCOMMONCONTROLSEX icc = { sizeof(icc), ICC_PROGRESS_CLASS };
    InitCommonControlsEx(&icc);
    InitializeCriticalSection(&g_cs);
    g_stop = CreateEventW(NULL, TRUE, FALSE, NULL);
    if (!g_stop) return 1;

    WNDCLASSEXW wc = { sizeof(wc) };
    wc.lpfnWndProc = WndProc;
    wc.hInstance = hi;
    wc.hCursor = LoadCursor(NULL, IDC_ARROW);
    wc.hbrBackground = (HBRUSH)(COLOR_BTNFACE + 1);
    wc.lpszClassName = L"ThreadDemo";
    RegisterClassExW(&wc);
    HWND hwnd = CreateWindowExW(0, L"ThreadDemo", L"第 13 章示例", WS_OVERLAPPEDWINDOW,
        CW_USEDEFAULT, CW_USEDEFAULT, 400, 180, NULL, NULL, hi, NULL);
    if (!hwnd) return 1;
    ShowWindow(hwnd, show);

    MSG msg;
    while (GetMessageW(&msg, NULL, 0, 0) > 0) {
        TranslateMessage(&msg);
        DispatchMessageW(&msg);
    }
    CloseHandle(g_stop);
    DeleteCriticalSection(&g_cs);
    return (int)msg.wParam;
}
```

> 说明：示例假设两条"完成"通知都能投递成功。要求更高的程序应检查 `PostMessageW` 的返回值，或改用等待线程句柄的方式确认结束。

## 练习

1. 去掉临界区，让线程直接对 `g_primes++`，多运行几次比较结果。
2. 把线程数改为 4 或 8，用 `GetTickCount64` 比较耗时。
3. 把计算直接放进按钮处理里，体验"未响应"。
