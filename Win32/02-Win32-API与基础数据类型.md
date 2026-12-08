# 第 2 章 Win32 API 与基础数据类型

> 本章目标：读懂 Win32 代码里那些"陌生的大写类型"——`DWORD`、`HWND`、`LPARAM`、`TCHAR`……知道它们在内存里到底是什么，并理解 Windows 为什么要这样设计。
>
> 约定：示例代码遵循 C 风格，字符串使用双引号，语句以分号结尾。内存示意图均为概念示意。

---

## 2.1 Windows 基础数据类型

### 为什么 Windows 要自己定义一套类型？

对 C 程序员来说，第一反应往往是："`unsigned long` 不是现成的吗，干嘛叫 `DWORD`？"

原因有三：

1. **宽度固定、含义明确**：C 标准里 `int`、`long` 的宽度由实现决定，而 Windows 想保证 `DWORD` 永远是 32 位。
2. **表达用途**：`HWND` 一眼就知道是窗口句柄，比 `void *` 清楚。
3. **便于跨平台演进**：16 位 → 32 位 → 64 位，类型名不变，底层 `typedef` 变。

```
   你的代码用   DWORD / WPARAM / HWND ……
                      │
              windows.h 里的 typedef
                      │
                      ▼
          unsigned long / UINT_PTR / struct HWND__ * ……
```

---

### 2.1.1 BYTE、WORD、DWORD

这三个是 Windows 的"位宽三兄弟"：

| 类型 | 底层定义（典型） | 宽度 | 范围（无符号） |
|------|------------------|------|----------------|
| `BYTE` | `unsigned char` | 8 位 | 0 ~ 255 |
| `WORD` | `unsigned short` | 16 位 | 0 ~ 65535 |
| `DWORD` | `unsigned long` | 32 位 | 0 ~ 4294967295 |

命名来历：汇编时代的叫法——Byte（字节）、Word（字，16 位）、Double Word（双字，32 位）。

```
BYTE   ┌────────┐                      1 字节
       │  8 bit │
       └────────┘

WORD   ┌────────┬────────┐             2 字节
       │ 低字节 │ 高字节 │
       └────────┴────────┘

DWORD  ┌────────┬────────┬────────┬────────┐   4 字节
       │  b0    │  b1    │  b2    │  b3    │
       └────────┴────────┴────────┴────────┘
        低地址 ───────────────────────► 高地址（x86/x64 是小端序）
```

**例子：验证宽度**

```c
#include <windows.h>
#include <stdio.h>

int main(void)
{
    printf("BYTE  : %zu\n", sizeof(BYTE));    // 1
    printf("WORD  : %zu\n", sizeof(WORD));    // 2
    printf("DWORD : %zu\n", sizeof(DWORD));   // 4

    DWORD d = 0x12345678;
    BYTE *p = (BYTE *)&d;
    printf("内存中的字节：%02X %02X %02X %02X\n", p[0], p[1], p[2], p[3]);
    // x86/x64 是小端序，输出：78 56 34 12
    return 0;
}
```

**注意：** `DWORD` 是 `unsigned long`，所以 `printf` 要用 `%lu`（十进制）或 `%lX`（十六进制）：

```c
DWORD err = GetLastError();
printf("错误码：%lu\n", err);     // 正确
// printf("%d", err);            // 不严谨：类型不匹配
```

---

### 2.1.2 BOOL、BOOLEAN

| 类型 | 底层 | 宽度 | 说明 |
|------|------|------|------|
| `BOOL` | `int` | 4 字节 | Win32 API 的"布尔"，`TRUE` 为 1，`FALSE` 为 0 |
| `BOOLEAN` | `BYTE`（`unsigned char`） | 1 字节 | 较少用，主要出现在部分内核/底层相关接口 |

> Win32 诞生时 C 还没有标准的 `bool`（C99 才有 `_Bool`），所以 Windows 自己用 `int` 当布尔。

**经典大坑：`BOOL` 不一定只有 0 和 1**

很多 API 返回非零表示成功，**不保证**是 1。所以判断时不要写 `== TRUE`：

```c
BOOL ok = SomeApi();

if (ok == TRUE)  { ... }   // 危险：返回 2 时判断失败
if (ok)          { ... }   // 正确：非零即真
```

更要命的是 `GetMessage`，它的返回值类型是 `BOOL`，**但可能返回 -1**：

```c
// 错误写法：出错返回 -1 时，条件为真，会陷入死循环
while (GetMessage(&msg, NULL, 0, 0)) { ... }

// 正确写法
BOOL r;
while ((r = GetMessage(&msg, NULL, 0, 0)) != 0) {
    if (r == -1) {
        break;                 // 出错处理
    }
    TranslateMessage(&msg);
    DispatchMessage(&msg);
}
```

> 第 1 章里我们用的是 `> 0`，就是为了同时排除 0（退出）和 -1（出错）。

---

### 2.1.3 UINT、INT、LONG

| 类型 | 底层 | 宽度（32/64 位 Windows 均相同） |
|------|------|-------------------------------|
| `INT` | `int` | 4 字节 |
| `UINT` | `unsigned int` | 4 字节 |
| `LONG` | `long` | 4 字节 |
| `ULONG` | `unsigned long` | 4 字节 |
| `SHORT` / `USHORT` | `short` / `unsigned short` | 2 字节 |
| `CHAR` | `char` | 1 字节 |

在 Windows 中经常看到：

- `UINT`：消息编号 `msg`、各类标志位。
- `LONG`：`POINT`、`RECT` 的成员类型。

**与你熟悉的 Linux 64 位对比（重点！）：**

```
                   int    long    long long    void*
Linux x64 (LP64)    4      8         8           8
Windows x64 (LLP64) 4      4         8           8
                           ▲
                           └── 最大差异：Windows 上 long 仍是 4 字节
```

因此在 Windows 上**不要**假设 `long` 能装下一个指针。

**固定宽度类型（需要精确位宽时）：**

| 类型 | 宽度 |
|------|------|
| `INT8` / `UINT8` | 8 位 |
| `INT16` / `UINT16` | 16 位 |
| `INT32` / `UINT32` | 32 位 |
| `INT64` / `UINT64` | 64 位 |

C99 的 `<stdint.h>`（`int32_t` 等）在较新的编译器上也可以使用。

---

### 2.1.4 WPARAM、LPARAM、LRESULT

这三个出现在**消息机制**的核心位置：

```c
LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam);
```

| 类型 | 底层 | 宽度 | 用途 |
|------|------|------|------|
| `WPARAM` | `UINT_PTR` | 与指针同宽（32 位下 4 字节，64 位下 8 字节） | 消息的第一个附加参数 |
| `LPARAM` | `LONG_PTR` | 与指针同宽 | 消息的第二个附加参数 |
| `LRESULT` | `LONG_PTR` | 与指针同宽 | 窗口过程的返回值 |

名字的历史：早期 16 位 Windows 里，`WPARAM` 是 Word 参数（16 位），`LPARAM` 是 Long 参数（32 位）。到 Win32 后两者都变成 32 位，名字却保留了下来；64 位下又都扩展为 64 位。

**关键认知：它们是"万能容器"**

不同消息，`wParam` / `lParam` 里装的东西完全不同：

| 消息 | `wParam` | `lParam` |
|------|----------|----------|
| `WM_LBUTTONDOWN` | 按键状态标志（如 Ctrl、Shift 是否按下） | 低 16 位 = x 坐标，高 16 位 = y 坐标 |
| `WM_COMMAND` | 低字 = 控件/菜单 ID，高字 = 通知码 | 控件窗口句柄 |
| `WM_KEYDOWN` | 虚拟键码 | 重复次数、扫描码等标志位 |
| `WM_SIZE` | 缩放类型（最大化、最小化…） | 低字 = 新客户区宽，高字 = 新客户区高 |
| `WM_CREATE` | 未使用 | 指向 `CREATESTRUCT` 的**指针** |

```
lParam（以 WM_LBUTTONDOWN 为例，32 位示意）：

   bit31                    bit16 bit15                    bit0
   ┌────────────────────────────┬────────────────────────────┐
   │         y 坐标 (HIWORD)    │         x 坐标 (LOWORD)    │
   └────────────────────────────┴────────────────────────────┘
```

**例子：处理鼠标点击，取出坐标**

```c
case WM_LBUTTONDOWN: {
    int x = LOWORD(lParam);
    int y = HIWORD(lParam);
    char buf[64];
    wsprintfA(buf, "点击位置：(%d, %d)", x, y);
    MessageBoxA(hwnd, buf, "提示", MB_OK);
    return 0;
}
```

**进阶坑：坐标可能是负数**

`LOWORD` / `HIWORD` 返回的是**无符号 `WORD`**。多显示器环境下，窗口坐标可能为负，这时应使用 `windowsx.h` 里的有符号版本：

```c
#include <windowsx.h>

int x = GET_X_LPARAM(lParam);   // 带符号
int y = GET_Y_LPARAM(lParam);
```

**例子：`lParam` 当指针用（`WM_CREATE`）**

```c
case WM_CREATE: {
    CREATESTRUCT *cs = (CREATESTRUCT *)lParam;   // 把整数还原成指针
    // cs->lpCreateParams 就是 CreateWindow 最后一个参数传进来的值
    return 0;
}
```

这正是 `LPARAM` 设计成"与指针同宽"的原因：保证 64 位下装得下指针。

---

### 2.1.5 SIZE_T、ULONG_PTR

这一组叫**指针精度整数类型（Pointer-precision types）**：它们的宽度总是与指针相同。

| 类型 | 含义 | 32 位 | 64 位 |
|------|------|-------|-------|
| `INT_PTR` / `UINT_PTR` | 能装下指针的有/无符号整数 | 4 字节 | 8 字节 |
| `LONG_PTR` / `ULONG_PTR` | 同上 | 4 字节 | 8 字节 |
| `DWORD_PTR` | 同上（无符号，常用于位掩码/指针运算） | 4 字节 | 8 字节 |
| `SIZE_T` | 大小/计数类型（底层是 `ULONG_PTR`） | 4 字节 | 8 字节 |
| `SSIZE_T` | 有符号版本 | 4 字节 | 8 字节 |

```
        32 位程序                       64 位程序
   ULONG_PTR : ┌──────┐            ULONG_PTR : ┌──────────────┐
               │ 4 字节│                        │    8 字节    │
               └──────┘                        └──────────────┘
   DWORD     : ┌──────┐            DWORD     : ┌──────┐
               │ 4 字节│                        │ 4 字节│   ← 不随位数变化
               └──────┘                        └──────┘
```

**用途 1：把指针和整数互转而不丢信息**

```c
void *p = malloc(100);

// 错误：64 位下把 8 字节指针塞进 4 字节 DWORD，高 32 位丢失
DWORD bad = (DWORD)p;

// 正确：用指针精度整数
ULONG_PTR good = (ULONG_PTR)p;
void *back = (void *)good;     // 能原样还原
```

**用途 2：`SIZE_T` 表示内存大小**

```c
SIZE_T size = 1024;
void *mem = VirtualAlloc(NULL, size, MEM_COMMIT | MEM_RESERVE, PAGE_READWRITE);
```

**例子：验证宽度**

```c
printf("sizeof(DWORD)     = %zu\n", sizeof(DWORD));
printf("sizeof(ULONG_PTR) = %zu\n", sizeof(ULONG_PTR));
printf("sizeof(SIZE_T)    = %zu\n", sizeof(SIZE_T));
// 32 位：4 4 4；64 位：4 8 8
```

---

### 2.1.6 Windows 类型与 C 原生类型的关系

Windows 类型几乎全部是 C 原生类型的 `typedef`（在 `windef.h` / `winnt.h` 等头文件中）。常见对应：

```c
typedef unsigned char   BYTE;
typedef unsigned short  WORD;
typedef unsigned long   DWORD;
typedef int             BOOL;
typedef unsigned char   BOOLEAN;
typedef unsigned int    UINT;
typedef long            LONG;
typedef UINT_PTR        WPARAM;
typedef LONG_PTR        LPARAM;
typedef LONG_PTR        LRESULT;
typedef void           *PVOID;
typedef char           *LPSTR;       // 指向 char 的指针（"Long Pointer to STRing"）
typedef const char     *LPCSTR;      // 指向常量 char 的指针
typedef wchar_t         WCHAR;
typedef WCHAR          *LPWSTR;
typedef const WCHAR    *LPCWSTR;
```

> 以上是便于理解的"典型写法"，具体 `typedef` 链在不同 SDK 版本中的细节可能略有差异，请以你本机头文件为准。

**命名前缀速查（读懂 Windows 类型名的钥匙）：**

| 前缀/片段 | 含义 | 例子 |
|-----------|------|------|
| `P` | 指针（Pointer） | `PVOID`、`PDWORD` |
| `LP` | 长指针（Long Pointer，16 位时代遗留，现在等同于 `P`） | `LPSTR`、`LPVOID` |
| `C`（在 `P`/`LP` 之后） | 常量（Const） | `LPCSTR` = `const char *` |
| `STR` | 字符串 | `LPSTR`、`LPCWSTR` |
| `W` | 宽字符（Wide） | `LPWSTR` |
| `H` | 句柄（Handle） | `HWND`、`HDC` |

拆解举例：

```
LPCWSTR  =  LP   +  C     +  W      +  STR
            指针    常量     宽字符     字符串
         =  const wchar_t *
```

**混用时的风险：**

```
C 原生类型：int / long 的宽度依赖平台与编译器
Windows 类型：DWORD 恒为 32 位，WPARAM 随位数变化
```

写 Win32 代码时的建议：

1. API 要什么类型就给什么类型，不要自作主张转换。
2. 涉及指针与整数互转，一律用 `*_PTR` 类型。
3. 格式化输出时，参数类型必须与 `%` 格式匹配（`DWORD` → `%lu`，`SIZE_T` → `%zu`）。

---

## 2.2 Windows 指针与句柄

### 2.2.1 HANDLE

`HANDLE` 是**最通用的句柄类型**，底层就是 `void *`：

```c
typedef void *HANDLE;
```

它代表"某个由系统管理的对象"，如文件、进程、线程、事件、互斥量等。

```c
HANDLE hFile    = CreateFileA("a.txt", GENERIC_READ, 0, NULL,
                              OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, NULL);
HANDLE hThread  = CreateThread(NULL, 0, ThreadProc, NULL, 0, NULL);
HANDLE hProcess = GetCurrentProcess();
```

**失败返回值不统一（高频考点）：**

| 函数 | 失败返回 |
|------|----------|
| `CreateFile` | `INVALID_HANDLE_VALUE`（即 `(HANDLE)-1`） |
| `CreateThread`、`CreateEvent`、`CreateMutex`、`CreateProcess`（通过 `BOOL`）等 | `NULL`（`CreateProcess` 返回 `FALSE`） |

```c
HANDLE h = CreateFileA(...);
if (h == INVALID_HANDLE_VALUE) { /* 失败 */ }   // 不能写 if (h == NULL)

HANDLE e = CreateEventA(NULL, TRUE, FALSE, NULL);
if (e == NULL) { /* 失败 */ }
```

**生命周期：用完必须 `CloseHandle`**

```c
CloseHandle(hFile);
CloseHandle(hThread);
```

不关闭会造成**句柄泄漏**。注意：窗口句柄 `HWND` 不是用 `CloseHandle` 释放的，而是 `DestroyWindow`——不同对象有各自配套的释放函数。

---

### 2.2.2 HWND

**`HWND`（Handle to a WiNDow）**：窗口句柄，Win32 GUI 编程里出镜率最高的类型。

```c
HWND hwnd = CreateWindow(...);       // 创建窗口，得到句柄
ShowWindow(hwnd, SW_SHOW);           // 凡是操作某个窗口，都要传它的 HWND
SetWindowTextA(hwnd, "新标题");
DestroyWindow(hwnd);
```

常见获取方式：

| 方式 | 说明 |
|------|------|
| `CreateWindow` / `CreateWindowEx` 的返回值 | 自己创建的窗口 |
| 窗口过程的第一个参数 | 当前正在处理消息的窗口 |
| `GetDlgItem(hDlg, id)` | 取对话框里某个控件的句柄 |
| `FindWindow(className, title)` | 按类名/标题查找别人的窗口 |
| `GetDesktopWindow()` | 桌面窗口 |
| `GetForegroundWindow()` | 当前前台窗口 |

**例子：找到记事本窗口并改标题（需要先手动打开记事本）**

```c
#include <windows.h>

int main(void)
{
    HWND hwnd = FindWindowA("Notepad", NULL);
    if (hwnd == NULL) {
        MessageBoxA(NULL, "没找到记事本", "提示", MB_OK);
        return 1;
    }
    SetWindowTextA(hwnd, "被我改了标题");
    return 0;
}
```

> 类名 `"Notepad"` 是以往版本记事本的窗口类名，新版本系统中是否仍然适用我不能保证，建议你用实际工具（如 Spy++）核对后再用。

`HWND` 可以是 `NULL`，在不同 API 中含义不同（如 `MessageBox` 的 `NULL` 表示无父窗口）。

---

### 2.2.3 HINSTANCE

**`HINSTANCE`（Handle to an INSTANCE）**：模块实例句柄，标识"一个被加载到进程里的 exe 或 dll 模块"。

```
进程地址空间
┌──────────────────────────────┐
│          ……                  │
│  user32.dll  的映像          │ ◄── 它有自己的 HMODULE
│  kernel32.dll的映像          │
│  ……                          │
│  你的 exe 的映像             │ ◄── WinMain 收到的 hInstance
└──────────────────────────────┘
```

要点：

- `HINSTANCE` 与 `HMODULE` 在 Win32 中是同一回事。
- 在 Win32 上，这个值实际上就是该模块被加载到内存的**基地址**（这是实现层面的事实，不应依赖它做别的事，把它当不透明值使用即可）。
- 用途：加载资源（图标、字符串、对话框模板）、注册窗口类、创建窗口时要说明"属于哪个模块"。

**获取方式：**

```c
// 方式一：WinMain 的第一个参数
int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
                   LPSTR lpCmdLine, int nCmdShow);

// 方式二：任何地方都可以取当前 exe 的句柄
HINSTANCE hInst = GetModuleHandle(NULL);

// 方式三：取别的模块
HMODULE hUser = GetModuleHandleA("user32.dll");
```

**例子：动态加载 DLL 并调用函数**

```c
#include <windows.h>

typedef int (WINAPI *MSGBOXA)(HWND, LPCSTR, LPCSTR, UINT);

int main(void)
{
    HMODULE hDll = LoadLibraryA("user32.dll");
    if (hDll == NULL) {
        return 1;
    }

    MSGBOXA pMsgBox = (MSGBOXA)GetProcAddress(hDll, "MessageBoxA");
    if (pMsgBox != NULL) {
        pMsgBox(NULL, "动态调用", "示例", MB_OK);
    }

    FreeLibrary(hDll);
    return 0;
}
```

---

### 2.2.4 HDC

**`HDC`（Handle to a Device Context）**：设备上下文句柄，GDI 绘图的"画布 + 画笔盒"。

```
HDC 背后保存着一整套"当前绘图状态"：
┌─────────────────────────────────┐
│  目标设备（窗口客户区/打印机/位图）│
│  当前画笔 (Pen)                  │
│  当前画刷 (Brush)                │
│  当前字体 (Font)                 │
│  文字颜色、背景模式               │
│  坐标映射模式 ……                  │
└─────────────────────────────────┘
```

获取与释放必须**配对**：

| 获取 | 释放 | 场景 |
|------|------|------|
| `BeginPaint` | `EndPaint` | **只能**在 `WM_PAINT` 里 |
| `GetDC` | `ReleaseDC` | 随时在窗口上绘图 |
| `GetWindowDC` | `ReleaseDC` | 含非客户区 |
| `CreateCompatibleDC` | `DeleteDC` | 内存 DC（离屏绘图） |
| `CreateDC` | `DeleteDC` | 创建指向某设备的 DC |

```c
// 在窗口上直接画（非 WM_PAINT 场合）
HDC hdc = GetDC(hwnd);
Ellipse(hdc, 10, 10, 110, 110);
ReleaseDC(hwnd, hdc);        // 配对释放
```

**为什么不推荐在别处绘图？** 窗口被遮挡后重新显示、最小化恢复等，系统会发 `WM_PAINT` 要求重绘；你画在别处的内容会丢失。所以**所有"要保留"的内容都应能在 `WM_PAINT` 里重新画出来**。

---

### 2.2.5 HICON、HCURSOR、HBRUSH

| 类型 | 含义 | 常用获取函数 | 释放 |
|------|------|--------------|------|
| `HICON` | 图标句柄 | `LoadIcon`、`LoadImage`、`ExtractIcon` | 部分需 `DestroyIcon`（共享资源不需要） |
| `HCURSOR` | 光标句柄 | `LoadCursor`、`LoadImage` | 共享光标不需要 |
| `HBRUSH` | 画刷句柄（填充图案） | `CreateSolidBrush`、`GetStockObject` | 自建的需 `DeleteObject`；库存对象不需要 |

它们最常出现在**注册窗口类**时：

```c
WNDCLASS wc = {0};
wc.hIcon         = LoadIcon(NULL, IDI_APPLICATION);   // 系统自带的默认应用图标
wc.hCursor       = LoadCursor(NULL, IDC_ARROW);       // 标准箭头光标
wc.hbrBackground = (HBRUSH)GetStockObject(WHITE_BRUSH);  // 白色背景画刷
```

**例子：三种常见背景画刷写法**

```c
// ① 库存画刷（stock object）：系统提供，不需要 DeleteObject
wc.hbrBackground = (HBRUSH)GetStockObject(WHITE_BRUSH);

// ② 系统颜色索引 + 1（这是历史惯例）
wc.hbrBackground = (HBRUSH)(COLOR_WINDOW + 1);

// ③ 自建画刷：由你负责 DeleteObject
HBRUSH hMy = CreateSolidBrush(RGB(200, 230, 255));
wc.hbrBackground = hMy;
// ……程序结束前：DeleteObject(hMy);
```

关于 `LoadIcon(NULL, IDI_APPLICATION)`：第一个参数 `NULL` 表示加载**系统预定义**图标；若加载自己 exe 里的资源，要传 `hInstance` 和资源 ID。

---

### 2.2.6 句柄的概念与作用

**句柄（Handle）**：系统给你的一个"**取货凭证**"，代表系统内部管理的某个对象。你不能直接访问对象本身，只能把这个凭证交给系统的 API，让系统替你操作。

**类比：银行取号 / 衣帽间小票**

```
你  ──(交出衣服)──►  衣帽间          你拿到：号码牌 #37
你  ──(出示 #37)──►  衣帽间  ──►  取回衣服

你不知道衣服挂在哪个架子、第几排（对象的真实地址）
你只需要号码牌（句柄）
```

**概念模型：句柄 → 系统内部对象**

```
你的程序                         系统内部（内核/子系统）
┌───────────┐                  ┌───────────────────────┐
│ HANDLE h  │─── 句柄值 ─────► │  句柄表（概念示意）   │
│  = 0x1A4  │                  │  ┌─────┬────────────┐ │
└───────────┘                  │  │ 索引│ 指向的对象 │ │
                               │  ├─────┼────────────┤ │
                               │  │ ... │    ...     │ │
                               │  │0x1A4│──► 文件对象│ │
                               │  │ ... │    ...     │ │
                               │  └─────┴────────────┘ │
                               └───────────────────────┘
```

（以上是帮助理解的概念图；不同类型对象的内部管理方式并不完全相同，具体细节我不在此断言。）

句柄的好处：

| 好处 | 说明 |
|------|------|
| **封装** | 系统可随意改变内部实现，应用代码不受影响 |
| **安全** | 应用拿不到内部地址，无法乱改系统数据结构 |
| **资源管理** | 系统能追踪资源被谁持有，进程退出时可回收 |
| **可移动** | 对象在内存中的位置可以变化，句柄值不变 |

使用句柄的**基本规则**：

1. **不要解引用**：`*hwnd` 没有任何意义。
2. **不要做算术运算**。
3. **不要猜测**句柄值的含义，也不要把它保存到另一个进程里直接用（句柄通常只在创建它的进程内有意义）。
4. **成对释放**：谁创建，谁用对应函数释放。

---

### 2.2.7 句柄与普通指针的区别

| 对比项 | 普通指针 | 句柄 |
|--------|----------|------|
| 本质 | 内存地址 | 系统分配的不透明标识 |
| 能否解引用 | 能，`*p`、`p->x` | **不能** |
| 谁管理对象 | 你（`malloc`/`free`） | 系统 |
| 对象能否被系统移动 | 一般不能 | 可以，句柄值不变 |
| 能否做算术 | 能 `p + 1` | 无意义 |
| 释放方式 | `free(p)` | 因类型而异：`CloseHandle`、`DestroyWindow`、`DeleteObject`…… |
| 无效值 | `NULL` | `NULL` 或 `INVALID_HANDLE_VALUE`（因 API 而异） |

**例子：两种"资源访问"方式**

```c
// 指针：直接访问数据
typedef struct { int x, y; } Pt;
Pt *p = (Pt *)malloc(sizeof(Pt));
p->x = 10;                          // 你直接改内存
free(p);

// 句柄：只能通过 API 间接访问
HWND hwnd = CreateWindow(...);
// hwnd->xxx = ...;                 // 不存在这种事
SetWindowPos(hwnd, NULL, 100, 100, 0, 0, SWP_NOSIZE | SWP_NOZORDER);   // 让系统替你改
DestroyWindow(hwnd);
```

**类型安全：`STRICT` 与 `DECLARE_HANDLE`**

为了避免把 `HWND` 误传给需要 `HDC` 的函数，SDK 通常把各种句柄定义成**互不兼容的指针类型**：

```c
// 概念示意：DECLARE_HANDLE(HWND) 展开后大致等价于
struct HWND__ { int unused; };
typedef struct HWND__ *HWND;

struct HDC__ { int unused; };
typedef struct HDC__ *HDC;
```

这样 `HWND` 与 `HDC` 是不同类型，混用时编译器会告警。（现代 SDK 默认启用严格类型检查，具体宏与默认行为以你使用的 SDK 为准。）而 `HANDLE`（`void *`）则比较"宽松"，多种内核对象共用它。

---

## 2.3 Windows 结构体与宏

### 2.3.1 Windows API 结构体

Win32 大量使用结构体来**打包传参**或**接收结果**。两种典型用法：

| 用法 | 说明 | 例子 |
|------|------|------|
| 输入：把一堆参数装进结构体传给 API | 填好再传 | `WNDCLASS` → `RegisterClass` |
| 输出：让 API 把结果写进你给的结构体 | 传地址 | `GetClientRect(hwnd, &rc)` |

**共同的命名习惯**：结构体名全大写，成员带**匈牙利前缀**：

| 前缀 | 含义 | 例子 |
|------|------|------|
| `dw` | DWORD | `dwStyle` |
| `n` | 整数 | `nWidth` |
| `lp` | 长指针 | `lpszClassName` |
| `lpfn` | 指向函数的长指针 | `lpfnWndProc` |
| `h` | 句柄 | `hInstance` |
| `cb` | 字节数（count of bytes） | `cbSize`、`cbClsExtra` |
| `sz` | 以 `\0` 结尾的字符串 | `szFileName` |

**很多结构体有 `cbSize` 字段：** 必须先填入 `sizeof(结构体)`，系统据此判断你用的是哪个版本的结构。

```c
WNDCLASSEX wcex = {0};
wcex.cbSize = sizeof(WNDCLASSEX);     // 别忘了！
```

**初始化技巧：** 用 `= {0}` 把整个结构体清零，避免未初始化成员带来随机值：

```c
RECT rc = {0};
WNDCLASS wc = {0};
```

---

### 2.3.2 POINT、SIZE、RECT

这三个是 GDI/窗口编程里最基础的几何结构体：

```c
typedef struct tagPOINT { LONG x; LONG y; } POINT;
typedef struct tagSIZE  { LONG cx; LONG cy; } SIZE;
typedef struct tagRECT  { LONG left; LONG top; LONG right; LONG bottom; } RECT;
```

#### POINT：一个点

```
     (0,0) ──────────► x
       │
       │      ● POINT{ x=120, y=80 }
       │
       ▼ y        （屏幕/窗口坐标系：y 轴向下）
```

#### SIZE：宽与高

```
SIZE { cx = 200, cy = 100 }   cx = 宽（c = count），cy = 高
```

#### RECT：矩形（用左上和右下两个点表示）

```
   (left, top)
        ●──────────────────────┐
        │                      │
        │        RECT          │   宽 = right - left
        │                      │   高 = bottom - top
        └──────────────────────● (right, bottom)
```

**重要约定：RECT 是"左闭右开 / 上闭下开"。** 即 `right` 和 `bottom` 这一列/行**不包含**在矩形内。

```
RECT {left=0, top=0, right=3, bottom=2} 覆盖的像素：

   x:  0 1 2 │ 3
 y=0   ■ ■ ■ │ □   ← x=3 不在内
 y=1   ■ ■ ■ │ □
       ─────────
 y=2   □ □ □ □     ← y=2 不在内

 宽 = 3 - 0 = 3，高 = 2 - 0 = 2   ✔ 与实际覆盖像素数一致
```

**例子：常用操作**

```c
#include <windows.h>
#include <stdio.h>

int main(void)
{
    RECT rc;
    SetRect(&rc, 10, 20, 110, 70);          // left, top, right, bottom

    int w = rc.right - rc.left;             // 100
    int h = rc.bottom - rc.top;             // 50
    printf("宽=%d 高=%d\n", w, h);

    POINT pt = { 50, 30 };
    if (PtInRect(&rc, pt)) {                // 点是否在矩形内
        printf("点在矩形内\n");
    }

    InflateRect(&rc, 5, 5);                 // 四周各向外扩 5
    printf("扩大后：(%ld,%ld)-(%ld,%ld)\n", rc.left, rc.top, rc.right, rc.bottom);
    return 0;
}
```

**窗口编程中的两种坐标：**

| 函数 | 获取内容 | 坐标系 |
|------|----------|--------|
| `GetClientRect(hwnd, &rc)` | 客户区矩形 | 相对客户区，`left`、`top` 总是 0 |
| `GetWindowRect(hwnd, &rc)` | 整个窗口（含标题栏、边框） | **屏幕坐标** |

坐标转换：

```c
POINT pt = { 10, 10 };            // 客户区坐标
ClientToScreen(hwnd, &pt);        // 转为屏幕坐标
ScreenToClient(hwnd, &pt);        // 再转回来
```

---

### 2.3.3 MSG

**`MSG`**：一条窗口消息的完整描述，消息循环里的主角。

```c
typedef struct tagMSG {
    HWND   hwnd;       // 目标窗口
    UINT   message;    // 消息编号，如 WM_PAINT
    WPARAM wParam;     // 附加参数 1
    LPARAM lParam;     // 附加参数 2
    DWORD  time;       // 消息产生时的时间戳（毫秒级计时）
    POINT  pt;         // 消息产生时鼠标的屏幕坐标
    // 某些平台头文件中还有额外的私有字段，应用一般不用关心
} MSG;
```

```
一条 MSG：
┌──────────┬───────────┬──────────┬──────────┬────────┬──────────┐
│  hwnd    │  message  │ wParam   │ lParam   │  time  │    pt    │
│ 发给谁   │ 是什么事  │ 参数1    │ 参数2    │ 何时   │ 鼠标位置 │
└──────────┴───────────┴──────────┴──────────┴────────┴──────────┘
        ▲
        └── 进入窗口过程时，前四项就变成了 WndProc 的四个参数
```

对应关系：

```c
// 消息循环里：
DispatchMessage(&msg);
        │
        ▼ 系统调用窗口过程，把 MSG 的前四项拆开传入：
WndProc(msg.hwnd, msg.message, msg.wParam, msg.lParam);
```

**例子：观察消息流（调试用）**

```c
MSG msg;
while (GetMessage(&msg, NULL, 0, 0) > 0) {
    char buf[128];
    wsprintfA(buf, "hwnd=%p msg=0x%04X wParam=%p lParam=%p\n",
              (void *)msg.hwnd, msg.message,
              (void *)msg.wParam, (void *)msg.lParam);
    OutputDebugStringA(buf);

    TranslateMessage(&msg);
    DispatchMessage(&msg);
}
```

（`wsprintf` 是 Windows 自带的简化版格式化函数，对格式支持有限；`%p` 的行为是否完全符合你的预期，建议你自己测试确认。）

**常见消息编号（窗口消息以 `WM_` 开头）：**

| 消息 | 含义 |
|------|------|
| `WM_CREATE` | 窗口刚创建 |
| `WM_PAINT` | 需要重绘 |
| `WM_SIZE` | 窗口大小改变 |
| `WM_LBUTTONDOWN` | 鼠标左键按下 |
| `WM_KEYDOWN` / `WM_CHAR` | 按键 / 字符输入 |
| `WM_COMMAND` | 菜单或控件事件 |
| `WM_CLOSE` / `WM_DESTROY` | 窗口将关闭 / 即将销毁 |
| `WM_QUIT` | 请求退出消息循环 |
| `WM_USER` 及以上 | 留给应用自定义 |

---

### 2.3.4 WNDCLASS、WNDCLASSEX

**窗口类结构体**，描述一类窗口的共同属性。**先填它、再注册、最后才能创建窗口**。

```c
typedef struct tagWNDCLASS {
    UINT      style;          // 类样式
    WNDPROC   lpfnWndProc;    // 窗口过程（回调函数指针）
    int       cbClsExtra;     // 类的额外字节数
    int       cbWndExtra;     // 每个窗口的额外字节数
    HINSTANCE hInstance;      // 所属模块
    HICON     hIcon;          // 图标
    HCURSOR   hCursor;        // 光标
    HBRUSH    hbrBackground;  // 背景画刷
    LPCSTR    lpszMenuName;   // 菜单资源名（或为 NULL）
    LPCSTR    lpszClassName;  // 类名（创建窗口时用它引用）
} WNDCLASS;
```

> 上面写成 `LPCSTR` 是为了便于阅读；实际头文件中随 `UNICODE` 宏切换为 `LPCTSTR`（2.4 节会讲）。

**`WNDCLASSEX`** 是扩展版，相比 `WNDCLASS`：

```
WNDCLASSEX = WNDCLASS 的所有成员
           + 开头多一个 cbSize（必须填 sizeof(WNDCLASSEX)）
           + 末尾多一个 hIconSm（小图标，用于标题栏、任务栏）
```

对应注册函数：`RegisterClass` ↔ `WNDCLASS`，`RegisterClassEx` ↔ `WNDCLASSEX`。

**各成员详解：**

| 成员 | 作用 | 常用值 |
|------|------|--------|
| `style` | 窗口类样式 | `CS_HREDRAW \| CS_VREDRAW`：宽/高变化时整个客户区重绘；`CS_DBLCLKS`：允许双击消息 |
| `lpfnWndProc` | 处理该类所有窗口消息的函数 | 你的 `WndProc` |
| `cbClsExtra` | 为"类"额外分配的字节 | 通常 0 |
| `cbWndExtra` | 为"每个窗口实例"额外分配的字节，可存私有数据 | 通常 0 |
| `hInstance` | 注册这个类的模块 | `WinMain` 的 `hInstance` |
| `hIcon` / `hIconSm` | 窗口图标 | `LoadIcon(NULL, IDI_APPLICATION)` |
| `hCursor` | 鼠标移入窗口时的光标 | `LoadCursor(NULL, IDC_ARROW)` |
| `hbrBackground` | 擦除背景时用的画刷 | `(HBRUSH)(COLOR_WINDOW + 1)` |
| `lpszMenuName` | 默认菜单 | `NULL` |
| `lpszClassName` | **类名**，区分不同窗口类，创建窗口时需完全一致 | `"MyWindowClass"` |

**完整例子：使用 `WNDCLASSEX` 注册并创建窗口（含错误检查）**

```c
#include <windows.h>

LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam)
{
    switch (msg) {
    case WM_DESTROY:
        PostQuitMessage(0);
        return 0;
    }
    return DefWindowProc(hwnd, msg, wParam, lParam);
}

int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
                   LPSTR lpCmdLine, int nCmdShow)
{
    WNDCLASSEX wcex = {0};
    wcex.cbSize        = sizeof(WNDCLASSEX);
    wcex.style         = CS_HREDRAW | CS_VREDRAW;
    wcex.lpfnWndProc   = WndProc;
    wcex.hInstance     = hInstance;
    wcex.hIcon         = LoadIcon(NULL, IDI_APPLICATION);
    wcex.hIconSm       = LoadIcon(NULL, IDI_APPLICATION);
    wcex.hCursor       = LoadCursor(NULL, IDC_ARROW);
    wcex.hbrBackground = (HBRUSH)(COLOR_WINDOW + 1);
    wcex.lpszClassName = "DemoClass";

    if (!RegisterClassEx(&wcex)) {
        MessageBoxA(NULL, "注册窗口类失败", "错误", MB_ICONERROR);
        return 1;
    }

    HWND hwnd = CreateWindow("DemoClass", "WNDCLASSEX 示例",
                             WS_OVERLAPPEDWINDOW,
                             CW_USEDEFAULT, CW_USEDEFAULT, 480, 320,
                             NULL, NULL, hInstance, NULL);
    if (hwnd == NULL) {
        MessageBoxA(NULL, "创建窗口失败", "错误", MB_ICONERROR);
        return 1;
    }

    ShowWindow(hwnd, nCmdShow);
    UpdateWindow(hwnd);

    MSG msg;
    while (GetMessage(&msg, NULL, 0, 0) > 0) {
        TranslateMessage(&msg);
        DispatchMessage(&msg);
    }
    return (int)msg.wParam;
}
```

**三个关系图：类、窗口、窗口过程**

```
   WNDCLASSEX（模板）  ──RegisterClassEx──►  系统登记："DemoClass"
        │ lpfnWndProc = WndProc
        │
        ├── CreateWindow("DemoClass", ...) ──► 窗口 1 (HWND_1) ─┐
        └── CreateWindow("DemoClass", ...) ──► 窗口 2 (HWND_2) ─┤
                                                                ▼
                                              同一个 WndProc 处理两个窗口的消息
                                              （靠第一个参数 hwnd 区分是谁）
```

---

### 2.3.5 Windows API 宏

Win32 里有大量实用宏，大致分几类。

#### ① 字/字节拆分与组合

```c
#define LOWORD(l)   ((WORD)(((DWORD_PTR)(l)) & 0xffff))
#define HIWORD(l)   ((WORD)((((DWORD_PTR)(l)) >> 16) & 0xffff))
#define LOBYTE(w)   ((BYTE)(((DWORD_PTR)(w)) & 0xff))
#define HIBYTE(w)   ((BYTE)((((DWORD_PTR)(w)) >> 8) & 0xff))
#define MAKEWORD(a, b)  /* 把两个 BYTE 拼成 WORD  */
#define MAKELONG(a, b)  /* 把两个 WORD 拼成 DWORD */
```

> 以上为便于理解的写法，实际定义以头文件为准。

```
DWORD v = 0x12345678;

   bit31          bit16 bit15           bit0
   ┌───────────────────┬───────────────────┐
   │   HIWORD = 0x1234 │   LOWORD = 0x5678 │
   └───────────────────┴───────────────────┘
        │  HIBYTE=0x56 LOBYTE=0x78 （对 WORD 0x5678 而言）
```

```c
DWORD v = MAKELONG(0x5678, 0x1234);    // 0x12345678
WORD  lo = LOWORD(v);                   // 0x5678
WORD  hi = HIWORD(v);                   // 0x1234
```

#### ② 颜色宏

```c
COLORREF c = RGB(255, 128, 0);      // 橙色
BYTE r = GetRValue(c);              // 255
BYTE g = GetGValue(c);              // 128
BYTE b = GetBValue(c);              // 0
```

`COLORREF` 是 `DWORD`，注意**字节顺序**是 `0x00BBGGRR`（蓝在高位）：

```
COLORREF:  ┌────┬────┬────┬────┐
           │ 00 │ B  │ G  │ R  │   例：RGB(255,128,0) = 0x000080FF
           └────┴────┴────┴────┘
```

这与网页常见的 `#RRGGBB` 顺序相反，从其它领域搬颜色值时要留意。

#### ③ 字符串字面量宏

```c
TEXT("hello")     // 根据 UNICODE 宏，变成 "hello" 或 L"hello"
_T("hello")       // 同上（需要 <tchar.h>）
```

（2.4 节详述。）

#### ④ 常量与杂项宏

| 宏 | 含义 |
|----|------|
| `TRUE` / `FALSE` | 1 / 0 |
| `NULL` | 空指针 |
| `MAX_PATH` | 路径缓冲区常用长度，值为 260 |
| `CW_USEDEFAULT` | 让系统选择窗口位置/大小 |
| `INVALID_HANDLE_VALUE` | 无效句柄值 |
| `IN` / `OUT` / `OPTIONAL` | 文档标注宏，在 SDK 中通常展开为空，仅说明参数方向 |
| `SUCCEEDED(hr)` / `FAILED(hr)` | 判断 `HRESULT` 返回值（COM 等接口常用） |

**例子：看懂 SDK 文档里的函数原型**

```c
BOOL GetClientRect(
    HWND   hWnd,          // 输入：窗口句柄
    LPRECT lpRect         // 输出：接收矩形的结构体指针
);
// 返回 BOOL：非零成功，零失败（失败时 GetLastError 取详情）
```

#### ⑤ 窗口样式、消息、标志位：位掩码宏

很多参数是"多个标志位按位或"的组合：

```c
DWORD style = WS_OVERLAPPED | WS_CAPTION | WS_SYSMENU | WS_MINIMIZEBOX;
//            有标题栏的普通窗口 + 系统菜单 + 最小化按钮

// 判断/去掉某个标志
if (style & WS_CAPTION) { ... }
style &= ~WS_MINIMIZEBOX;
```

```
WS_CAPTION   = 0x00C00000   （占第 22、23 位）
WS_SYSMENU   = 0x00080000   （占第 19 位）
               ────────── 各占不同的位，所以可以安全地用 | 组合
```

---

### 2.3.6 API 函数调用约定

**调用约定（Calling Convention）** 规定了：

1. 参数怎么传（压栈顺序 / 放寄存器）；
2. 谁来清理栈（调用者 or 被调用者）；
3. 函数名如何在目标文件里"修饰"。

| 约定 | 参数入栈顺序 | 谁清栈 | 说明 |
|------|--------------|--------|------|
| `__cdecl` | 从右到左 | **调用者** | C 语言默认；支持 `printf` 这类可变参数 |
| `__stdcall` | 从右到左 | **被调用者** | Win32 API 在 32 位下的标准约定 |

Windows 头文件中的约定宏：

```c
#define WINAPI    __stdcall
#define CALLBACK  __stdcall
#define APIENTRY  WINAPI
```

所以 `WinMain`、`WndProc`、`MessageBox` 等都是 `__stdcall`。

**栈图对比（32 位，调用 `f(1, 2, 3)`）：**

```
          __cdecl                          __stdcall
   调用者：                          调用者：
     push 3                            push 3
     push 2                            push 2
     push 1                            push 1
     call f                            call f
     add esp, 12   ← 调用者清栈         （无需清栈）

   f 内部：                           f 内部：
     ...                                ...
     ret           ← 只返回             ret 12       ← 返回时顺便弹出 12 字节参数

   栈（高地址 → 低地址）：
   ┌────────────┐
   │   arg3 = 3 │
   │   arg2 = 2 │
   │   arg1 = 1 │
   │ 返回地址   │ ← 栈顶
   └────────────┘
```

**为什么 Win32 选择 `__stdcall`？** 清栈代码放在被调用函数里，只写一份，比每个调用点都写一遍更省空间；缺点是不能支持可变参数（`wsprintf` 例外，因为它是 `__cdecl`）。

**如果约定写错会怎样？**

```c
// 错误示范：窗口过程漏写 CALLBACK
LRESULT WndProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam)   // 默认 __cdecl！
{
    ...
}
// 32 位下：系统按 __stdcall 调用，函数返回时没人（正确地）弹出参数，栈失衡，
// 轻则运行时报 ESP 校验错误，重则崩溃。
```

正确写法：

```c
LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam)
```

同理，自定义回调函数类型的声明里也要带上 `CALLBACK`/`WINAPI`：

```c
typedef int (WINAPI *MSGBOXA)(HWND, LPCSTR, LPCSTR, UINT);   // 2.2.3 里见过
```

**函数名修饰（对应第 1 章的链接错误）：**

```
__imp__MessageBoxA@16
         │          └─ @16 ：参数总字节数（4 个参数 × 4 字节），__stdcall 的名字修饰
         └─ MessageBoxA
```

所以第 1 章里 `unresolved external symbol __imp__MessageBoxA@16` 中的 `@16`，就是 32 位 `__stdcall` 留下的"指纹"。

**64 位下：** x64 只有一种主流调用约定，`__stdcall`、`__cdecl` 等关键字会被编译器**忽略**，因此遗漏 `CALLBACK` 在 64 位下不一定立刻出错，但代码仍应保持规范，保证 32 位也能正确。

---

## 2.4 字符编码

字符编码是 Win32 编程中**最容易踩坑**的部分。根源是：**计算机只认识数字，字符怎么变成数字（以及数字怎么变成字节），有很多套规则。**

---

### 2.4.1 ASCII

**ASCII**：最早的英文字符编码，用 **7 位**表示 0 ~ 127 共 128 个字符。

```
 0x00-0x1F  控制字符（换行 0x0A、回车 0x0D、制表 0x09 ……）
 0x20-0x7E  可打印字符（空格、数字、字母、标点）
 0x7F       DEL

 '0' = 0x30     'A' = 0x41     'a' = 0x61
```

一个字符占 1 字节，最高位为 0。

```c
char c = 'A';
printf("%c = %d = 0x%X\n", c, c, c);    // A = 65 = 0x41
```

**局限**：只覆盖英文，无法表示中文、日文等。

---

### 2.4.2 ANSI 与代码页

**代码页（Code Page）**：用 128~255 这段高位空间，扩展出各语言的字符集。不同语言用不同代码页。

| 代码页编号 | 名称 | 适用 |
|-----------|------|------|
| 437 | 美国 OEM | 老 DOS 控制台 |
| 1252 | Windows 西欧 | 英文/西欧语言 |
| 936 | GBK | 简体中文 |
| 950 | Big5 | 繁体中文 |
| 932 | Shift-JIS | 日文 |
| 65001 | UTF-8 | Unicode 的一种编码 |

在 Windows 中，"**ANSI**"一词指"**系统当前的活动代码页（ACP）**"。这个名字有点历史误会（它并不真是 ANSI 标准），但在 Windows 文档里一直沿用。

**关键特性：同一段字节，不同代码页下解释不同。**

```
字节序列：C4 E3 BA C3

  在代码页 936 (GBK)  下 ──► "你好"
  在代码页 1252      下 ──► "Ä3ºÃ" 之类的乱码（按西欧字符逐字节解释）
```

（"乱码长什么样"的具体字符以实际显示为准，这里只表达"会乱"。）

**GBK 是多字节：**

- 英文字母：1 字节（同 ASCII）。
- 汉字：2 字节。

```c
// 在简体中文系统（ACP=936）上，按 ANSI 存储 "A你"：
//   41  C4 E3
// 一个字符不再固定占一字节，所以 strlen("A你") 返回 3，而不是 2。
```

**查看当前系统 ANSI 代码页：**

```c
#include <windows.h>
#include <stdio.h>

int main(void)
{
    printf("ANSI 代码页 (ACP)：%u\n", GetACP());
    printf("控制台输出代码页：%u\n", GetConsoleOutputCP());
    return 0;
}
```

在简体中文版 Windows 上，`GetACP()` 通常是 936；但这取决于你机器的区域设置。

---

### 2.4.3 Unicode

**Unicode**：给世界上所有字符分配**唯一编号**（**码点，Code Point**）的统一标准，记作 `U+XXXX`。

```
'A'   → U+0041
'你'  → U+4F60
'好'  → U+597D
'😀'  → U+1F600
```

重要区分：

```
   字符  ──(Unicode 规定)──►  码点（一个编号）  ──(编码方案规定)──►  字节序列
  '你'                         U+4F60              UTF-8 / UTF-16 / UTF-32
```

- **Unicode 本身只规定"字符 ↔ 编号"**；
- **UTF-8 / UTF-16 / UTF-32 规定"编号 ↔ 字节"**。

码点范围：U+0000 ~ U+10FFFF。其中 U+0000 ~ U+FFFF 称为**基本多文种平面（BMP）**，常用字符大多在其中；更大的部分（如 emoji）属于**辅助平面**。

Unicode 的价值：**一套编码，全球通用**，不再有"同一字节在不同代码页下含义不同"的问题。

---

### 2.4.4 UTF-8 与 UTF-16

#### UTF-8：变长，1~4 字节

| 码点范围 | 字节数 | 二进制模板 |
|----------|--------|------------|
| U+0000 ~ U+007F | 1 | `0xxxxxxx` |
| U+0080 ~ U+07FF | 2 | `110xxxxx 10xxxxxx` |
| U+0800 ~ U+FFFF | 3 | `1110xxxx 10xxxxxx 10xxxxxx` |
| U+10000 ~ U+10FFFF | 4 | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` |

**手算示例：'你' = U+4F60**

```
U+4F60 = 0100 1111 0110 0000     （16 位）
落在 U+0800~U+FFFF → 用 3 字节模板：1110xxxx 10xxxxxx 10xxxxxx

填入：   1110 0100   10 111101   10 100000
         = E4         = BD         = A0

结果：  E4 BD A0
```

特点：兼容 ASCII（英文仍是 1 字节）；常用于文件存储、网络传输；中文通常 3 字节。

#### UTF-16：2 字节或 4 字节

- BMP 内的字符：**1 个 16 位单元**（2 字节）。
- 辅助平面字符：**两个 16 位单元**，称为**代理对（Surrogate Pair）**（共 4 字节）。

```
'你' U+4F60    → 1 个单元：4F60              （内存：60 4F，小端）
'😀' U+1F600   → 代理对：D83D DE00           （内存：3D D8 00 DE，小端）
```

**手算示例：U+1F600 → 代理对**

```
1) 码点 - 0x10000 = 0x1F600 - 0x10000 = 0xF600
2) 高 10 位 = 0xF600 >> 10    = 0x3D  → 高代理 = 0xD800 + 0x3D  = 0xD83D
3) 低 10 位 = 0xF600 & 0x3FF  = 0x200 → 低代理 = 0xDC00 + 0x200 = 0xDE00
```

**Windows 内部使用 UTF-16（小端序，LE）。**

#### 三种编码对比：字符串 "Hi你"

```
字符          'H'      'i'      '你'
码点         U+0048   U+0069   U+4F60

GBK (CP936)  48       69       C4 E3              共 4 字节
UTF-8        48       69       E4 BD A0           共 5 字节
UTF-16LE     48 00    69 00    60 4F              共 6 字节
```

内存示意（地址从左到右递增）：

```
GBK     : [48][69][C4][E3]
UTF-8   : [48][69][E4][BD][A0]
UTF-16LE: [48][00][69][00][60][4F]
```

对比表：

| 对比项 | UTF-8 | UTF-16 |
|--------|-------|--------|
| 单元大小 | 1 字节 | 2 字节 |
| 英文占用 | 1 字节 | 2 字节 |
| 中文占用 | 通常 3 字节 | 通常 2 字节 |
| 兼容 ASCII | 是 | 否 |
| 字节序问题 | 无 | 有（LE / BE） |
| Windows 内部 | 非原生（需转换） | **原生** |

---

### 2.4.5 WCHAR 与 wchar_t

- `wchar_t`：C 标准定义的"宽字符"类型。
- `WCHAR`：Windows 对它的 `typedef`：

```c
typedef wchar_t WCHAR;
```

在 Windows 上，`wchar_t` 是 **2 字节**，存放一个 **UTF-16 编码单元**。

> **跨平台警告：** `wchar_t` 的宽度在不同平台不同——Windows 上 2 字节，常见的 Linux（gcc）上通常是 4 字节。所以含 `wchar_t` 的代码不能不加思考地跨平台移植。

**宽字符串字面量：前缀 `L`**

```c
const char    *a = "Hi";      // 窄字符串：2 个字符 + '\0'，每字符 1 字节
const wchar_t *w = L"Hi";     // 宽字符串：2 个字符 + L'\0'，每字符 2 字节
```

内存：

```
"Hi"  :  [48][69][00]                      → 3 字节
L"Hi" :  [48 00][69 00][00 00]             → 6 字节（Windows）
```

**相关 C 库函数（宽字符版）：**

| 窄字符版 | 宽字符版 |
|----------|----------|
| `strlen` | `wcslen` |
| `strcpy` | `wcscpy` |
| `strcmp` | `wcscmp` |
| `printf` | `wprintf` |
| `sprintf` | `swprintf` |

**例子：长度与字节数的区别**

```c
#include <windows.h>
#include <stdio.h>
#include <wchar.h>

int main(void)
{
    WCHAR s[] = L"Hi你";

    printf("字符个数（wcslen）：%zu\n", wcslen(s));            // 3
    printf("占用字节数（sizeof）：%zu\n", sizeof(s));          // 8 = (3+1) * 2
    printf("数组元素个数：%zu\n", sizeof(s) / sizeof(s[0]));  // 4（含结尾 0）
    return 0;
}
```

**一个必须记牢的区分：**

| 概念 | 单位 | 例子 |
|------|------|------|
| 缓冲区大小 | **字符数**（WCHAR 个数）还是**字节数**？ | `GetWindowTextW(hwnd, buf, 64)` 的 `64` 是**字符数** |
| 字节数 | 字节 | `sizeof(buf)` 是字节数 |

混淆这两者是缓冲区溢出的常见原因。推荐写法：

```c
WCHAR buf[64];
GetWindowTextW(hwnd, buf, (int)(sizeof(buf) / sizeof(buf[0])));   // 传"字符数"
// 或使用宏 _countof(buf)（MSVC 提供）
```

**注意：** UTF-16 下，一个"字符"可能是两个 `WCHAR`（代理对），所以 `wcslen` 返回的是**UTF-16 单元个数**，不一定等于用户看到的字符个数。

---

### 2.4.6 TCHAR

**`TCHAR`**：一个"可变宽度"的字符类型——根据编译选项，在 `char` 与 `WCHAR` 之间切换。

```c
#ifdef UNICODE
    typedef WCHAR TCHAR;
    #define TEXT(s)  L##s
#else
    typedef char  TCHAR;
    #define TEXT(s)  s
#endif
```

**目的**：让**同一份源码**既能编译成 ANSI 版，也能编译成 Unicode 版（这在 Windows 9x 与 NT 并存的年代非常有用）。

配套的"泛型"类型与宏：

| 泛型名 | ANSI 下 | Unicode 下 |
|--------|---------|------------|
| `TCHAR` | `char` | `WCHAR` |
| `LPTSTR` | `char *` | `WCHAR *` |
| `LPCTSTR` | `const char *` | `const WCHAR *` |
| `TEXT("abc")` / `_T("abc")` | `"abc"` | `L"abc"` |
| `_tcslen`（`<tchar.h>`） | `strlen` | `wcslen` |
| `_tcscpy` | `strcpy` | `wcscpy` |
| `_tprintf` | `printf` | `wprintf` |
| `_tmain` | `main` | `wmain` |
| `_tWinMain` | `WinMain` | `wWinMain` |

**两个控制宏，建议同时定义：**

```c
#define UNICODE      // 控制 Windows API（如 MessageBox → MessageBoxW）
#define _UNICODE     // 控制 C 运行库的 TCHAR 系列（如 _tcslen → wcslen）
```

只定义其一会导致"API 走 Unicode、C 库走 ANSI"之类的不匹配。

**例子：泛型写法**

```c
#include <windows.h>
#include <tchar.h>

int WINAPI _tWinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
                     LPTSTR lpCmdLine, int nCmdShow)
{
    TCHAR text[64];
    _tcscpy_s(text, _countof(text), TEXT("你好 TCHAR"));
    MessageBox(NULL, text, TEXT("标题"), MB_OK);
    return 0;
}
```

- 定义 `UNICODE` / `_UNICODE`：`MessageBox` → `MessageBoxW`，`text` 是 `WCHAR` 数组。
- 不定义：`MessageBox` → `MessageBoxA`，`text` 是 `char` 数组。

**现状与建议：**

今天的 Windows（基于 NT 内核）内部全部是 Unicode，ANSI 版 API 反而要多一层转换。因此：

| 做法 | 评价 |
|------|------|
| 新项目：直接用 `W` 版 API + `WCHAR` / `L"..."` | 推荐，简单明确 |
| 到处写 `TCHAR`、`_T()` | 旧项目常见，新项目不再必要 |
| 混用 `A` 与 `W` 且不注意转换 | 最容易出 bug |

---

### 2.4.7 A 版本与 W 版本 API

凡是**参数里涉及字符串**的 Win32 API，通常有**两个真正的函数**：

```
MessageBoxA    ← ANSI 版本，参数是 char *（按系统 ANSI 代码页解释）
MessageBoxW    ← Unicode 版本，参数是 wchar_t *（UTF-16）

MessageBox     ← 只是一个"宏"，根据是否定义 UNICODE 在两者间切换
```

头文件里的做法（概念示意）：

```c
#ifdef UNICODE
    #define MessageBox  MessageBoxW
#else
    #define MessageBox  MessageBoxA
#endif
```

**分层关系：**

```
   你的代码
     │
     ├─ MessageBoxW(L"你好") ───────────────────────────► 系统（原生 UTF-16）
     │
     └─ MessageBoxA("你好")
            │
            ▼ 先按 ACP 把 char* 转成 UTF-16（一层转换）
        MessageBoxW ───────────────────────────────────► 系统
```

**三种写法对照：**

```c
#include <windows.h>

int main(void)
{
    // ① 显式 W 版本：参数必须是宽字符串
    MessageBoxW(NULL, L"你好，世界", L"W 版本", MB_OK);

    // ② 显式 A 版本：参数是窄字符串，按系统 ANSI 代码页解释
    MessageBoxA(NULL, "Hello", "A 版本", MB_OK);

    // ③ 泛型宏：由 UNICODE 宏决定；参数要配合用 TEXT() 包裹
    MessageBox(NULL, TEXT("泛型"), TEXT("宏版本"), MB_OK);

    return 0;
}
```

**常见错误（编译警告或运行乱码）：**

```c
MessageBoxW(NULL, "你好", "标题", MB_OK);     // 错：把 char* 传给需要 wchar_t* 的参数
MessageBoxA(NULL, L"你好", L"标题", MB_OK);   // 错：反过来
```

**什么情况下"看起来中文能显示，换台机器就乱码"？**

```
A 版本 API + 窄字符串里的中文
        │
        ▼ 依赖"当前系统 ANSI 代码页"
   中文系统 (936)    → 显示正常
   英文系统 (1252)   → 乱码或问号
```

使用 `W` 版本 + Unicode 字符串则不依赖系统区域设置。

#### 源文件编码也会影响结果

源代码里写的 `"你好"` 和 `L"你好"`，编译器需要把源文件里的**字节**解释为字符：

| 情形 | 可能结果 |
|------|----------|
| 源文件保存为 UTF-8（无 BOM），MSVC 未指定 `/utf-8` | MSVC 可能按系统代码页解释源文件，导致字面量内容错误 |
| 源文件为 UTF-8 且编译参数含 `/utf-8` | 字面量按 UTF-8 解释，通常符合预期 |
| 源文件为带 BOM 的 UTF-8 | MSVC 通常能识别 |

具体规则请以所用编译器的官方文档为准（我不对所有版本的行为作保证）。排查中文乱码时，应分别检查三层：**源文件编码 → 编译器解释方式 → 运行时所调用的 API 版本**。

#### 编码转换：`MultiByteToWideChar` 与 `WideCharToMultiByte`

当数据来自文件、网络（常为 UTF-8）而你要调用 `W` 版 API 时，需要转换。

```
 UTF-8 的 char*  ──MultiByteToWideChar(CP_UTF8, ...)──►  UTF-16 的 WCHAR*
 UTF-16 的 WCHAR* ──WideCharToMultiByte(CP_UTF8, ...)──►  UTF-8 的 char*
```

**经典"两次调用"模式：第一次问长度，第二次真正转换**

```c
#include <windows.h>
#include <stdio.h>
#include <stdlib.h>

// 把 UTF-8 字符串转换成新分配的 UTF-16 字符串；失败返回 NULL，调用者负责 free
WCHAR *Utf8ToWide(const char *utf8)
{
    // 第一次：cchWideChar 传 0，返回所需的 WCHAR 个数（含结尾 0，因为 cbMultiByte = -1）
    int len = MultiByteToWideChar(CP_UTF8, 0, utf8, -1, NULL, 0);
    if (len <= 0) {
        return NULL;
    }

    WCHAR *wide = (WCHAR *)malloc((size_t)len * sizeof(WCHAR));
    if (wide == NULL) {
        return NULL;
    }

    // 第二次：真正转换
    if (MultiByteToWideChar(CP_UTF8, 0, utf8, -1, wide, len) == 0) {
        free(wide);
        return NULL;
    }
    return wide;
}

// 反向：UTF-16 → UTF-8
char *WideToUtf8(const WCHAR *wide)
{
    int len = WideCharToMultiByte(CP_UTF8, 0, wide, -1, NULL, 0, NULL, NULL);
    if (len <= 0) {
        return NULL;
    }

    char *utf8 = (char *)malloc((size_t)len);
    if (utf8 == NULL) {
        return NULL;
    }

    if (WideCharToMultiByte(CP_UTF8, 0, wide, -1, utf8, len, NULL, NULL) == 0) {
        free(utf8);
        return NULL;
    }
    return utf8;
}

int main(void)
{
    // 用十六进制转义写出 "你好" 的 UTF-8 字节，避免受源文件编码影响
    const char utf8Text[] = "\xE4\xBD\xA0\xE5\xA5\xBD";

    WCHAR *w = Utf8ToWide(utf8Text);
    if (w != NULL) {
        MessageBoxW(NULL, w, L"UTF-8 → UTF-16", MB_OK);
        free(w);
    }
    return 0;
}
```

关键参数（以 `MultiByteToWideChar` 为例）：

| 参数 | 含义 |
|------|------|
| `CodePage` | 源字符串的编码：`CP_ACP`（系统 ANSI）、`CP_UTF8` 等 |
| `dwFlags` | 标志，常用 0 |
| `lpMultiByteStr` | 源字符串 |
| `cbMultiByte` | 源长度（字节）；传 `-1` 表示以 `\0` 结尾，自动计算且结果包含结尾符 |
| `lpWideCharStr` | 输出缓冲区；传 `NULL` 时只返回所需大小 |
| `cchWideChar` | 输出缓冲区大小（**字符数**）；传 0 表示只查询所需大小 |

返回值：成功返回写入（或所需）的 `WCHAR` 个数；失败返回 0。

#### 控制台输出中文的两个提示

控制台有自己的输出代码页，中文乱码常见于此：

```c
SetConsoleOutputCP(CP_UTF8);     // 把控制台输出代码页设为 UTF-8（再用 UTF-8 的 char* 输出）
```

或者直接使用宽字符输出（如 `WriteConsoleW`）。具体效果受控制台程序（旧版 conhost / Windows Terminal）与字体影响，请以你的环境实测为准。

另外，Windows 10 的较新版本支持通过应用程序清单把进程的 ANSI 代码页设为 UTF-8（清单中的 `activeCodePage` 设置）。这一点我是凭记忆说的，**支持的最低版本和细节请以微软官方文档为准**，不要仅凭我这句话就依赖它。

---

## 本章小结

| 主题 | 要点 |
|------|------|
| 基础类型 | `BYTE`=8 位、`WORD`=16 位、`DWORD`=32 位；`BOOL` 是 `int`，别写 `== TRUE` |
| 与指针同宽的类型 | `WPARAM`、`LPARAM`、`LRESULT`、`*_PTR`、`SIZE_T` |
| LLP64 | Windows 64 位下 `long` 仍是 4 字节，指针不要塞进 `long`/`DWORD` |
| 句柄 | 系统发的"取货凭证"：不透明、不可解引用、要配对释放 |
| 常用句柄 | `HWND` 窗口、`HINSTANCE` 模块、`HDC` 设备上下文、`HICON`/`HCURSOR`/`HBRUSH` |
| 结构体 | `POINT`/`SIZE`/`RECT`（右下不含）、`MSG`、`WNDCLASS(EX)`；先清零，注意 `cbSize` |
| 宏 | `LOWORD`/`HIWORD`、`RGB`（`0x00BBGGRR`）、`TEXT`、位掩码组合 |
| 调用约定 | Win32 回调用 `CALLBACK`（`__stdcall`），32 位下写错会破坏栈 |
| 编码 | ASCII → 代码页（ANSI）→ Unicode；UTF-8 变长 1~4，UTF-16 为 2 或 4 字节 |
| 字符类型 | `WCHAR`（Windows 上 2 字节）、`TCHAR` 随宏切换 |
| A/W API | `MessageBox` 只是宏；新项目优先直接用 `W` 版；A 版有一层 ACP 转换 |

## 自测题

1. 为什么 `DWORD` 不能用来保存指针？应该用什么类型？
2. `GetMessage` 的返回值类型是 `BOOL`，为什么 `while (GetMessage(...))` 有隐患？
3. 句柄和普通指针最大的区别是什么？为什么不能 `*hwnd`？
4. `RECT {left=10, top=20, right=110, bottom=70}` 的宽和高分别是多少？`(110, 30)` 这个点在矩形内吗？
5. 窗口过程漏写 `CALLBACK`，在 32 位下可能出现什么后果？
6. 字符串 `"Hi你"` 在 GBK、UTF-8、UTF-16LE 下分别占多少字节？
7. `MessageBox` 与 `MessageBoxW` 是什么关系？什么时候需要同时定义 `UNICODE` 和 `_UNICODE`？
8. 为什么 `GetWindowTextW(hwnd, buf, sizeof(buf))` 是错的？应该怎么写？
