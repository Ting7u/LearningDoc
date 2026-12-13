# 第 15 章 Windows 程序工程化

> 本章用一个小型画板程序 `ch15demo` 贯穿全章:鼠标画线、双缓冲绘制、菜单清空、输出资源统计。
>
> **验证范围:**文中完整工程已用 MinGW-w64 目标交叉编译通过(`-Wall -Wextra` 下编译 C 代码),**没有在真实 Windows 上运行过,也没有用 MSVC 编译过**。Visual Studio 的菜单位置、快捷键可能随版本略有差异。

---

## 15.1 Win32 项目结构

### 15.1.1 C 项目目录组织

```text
ch15demo/
├── CMakeLists.txt
├── include/          对外头文件(模块接口)
│   ├── app.h
│   ├── canvas.h
│   └── util.h
├── src/              实现
│   ├── main.c        入口、消息循环
│   ├── mainwnd.c     主窗口过程(界面层)
│   ├── canvas.c      笔迹数据与绘制(业务层)
│   └── util.c        日志、错误报告
└── res/              资源
    ├── app.rc
    └── resource.h
```

目录结构没有官方强制标准,上面是常见做法。原则:**接口、实现、资源分开;构建产物(`build/`)不进版本库。**

**构建文件 `CMakeLists.txt`**

`CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.20)
project(ch15demo C RC)
set(CMAKE_C_STANDARD 11)

add_executable(ch15demo WIN32
    src/main.c src/mainwnd.c src/canvas.c src/util.c
    res/app.rc)

target_include_directories(ch15demo PRIVATE include res)
target_compile_definitions(ch15demo PRIVATE UNICODE _UNICODE)

if(MSVC)
    target_compile_options(ch15demo PRIVATE /W4 /utf-8)
    target_compile_definitions(ch15demo PRIVATE _CRT_SECURE_NO_WARNINGS)
else()
    target_compile_options(ch15demo PRIVATE -Wall -Wextra)
    target_link_options(ch15demo PRIVATE -municode)
endif()
```

构建命令(在 "Developer PowerShell for VS" 中):

```powershell
cmake -S . -B build
cmake --build build --config Debug
```

要点:

| 设置 | 作用 |
|---|---|
| `WIN32` | 生成 GUI 子系统程序,不弹控制台 |
| `UNICODE` / `_UNICODE` | 分别影响 Windows 头文件和 CRT 的 `TCHAR` 系列 |
| `/utf-8` | 让 MSVC 按 UTF-8 读取含中文的源文件 |
| `-municode` | MinGW 使用 `wWinMain` 时需要 |

### 15.1.2 头文件与源文件

规则:

1. 头文件放**声明**(类型、函数原型、宏),源文件放**定义**。
2. 每个头文件加包含保护(`#ifndef` 或 `#pragma once`)。
3. 模块内部函数一律 `static`,不进头文件。
4. 头文件应能独立编译:用到 `HWND` 就自己 `#include <windows.h>`。

`include/canvas.h`

```c
#ifndef CANVAS_H
#define CANVAS_H
#include <windows.h>

/* 数据模块:只管"点"和"怎么画",不处理窗口消息 */
typedef struct {
    POINT pt;
    BOOL  start;          /* 是否为一笔的起点 */
} StrokePoint;

typedef struct {
    StrokePoint *items;   /* 动态数组 */
    size_t count;
    size_t capacity;
} Canvas;

void Canvas_Init(Canvas *c);
BOOL Canvas_Add(Canvas *c, POINT pt, BOOL start);
void Canvas_Clear(Canvas *c);
void Canvas_Free(Canvas *c);
void Canvas_Draw(const Canvas *c, HDC dc, HPEN pen);

#endif
```

常见错误:

```c
/* bad.h */
int g_count = 0;          /* 错:被多个 .c 包含时重复定义 */

/* good.h */
extern int g_count;       /* 声明 */
/* good.c */
int g_count = 0;          /* 定义,只有一处 */
```

还要注意包含顺序:`shellapi.h`、`commctrl.h`、`commdlg.h` 等要放在 `windows.h` **之后**,否则可能出现大量莫名其妙的语法错误。

### 15.1.3 资源文件组织

`resource.h` 只放 ID,`.rc` 和 `.c` 共同包含它,保证两边数值一致。

`res/resource.h`

```c
#define IDR_MAINMENU 101
#define IDM_CLEAR    40001
#define IDM_STATS    40002
#define IDM_EXIT     40003
```

`res/app.rc`

```rc
// 资源脚本(本文件用 UTF-8 保存)
#pragma code_page(65001)
#include <windows.h>
#include "resource.h"

IDR_MAINMENU MENU
BEGIN
    POPUP "文件(&F)"
    BEGIN
        MENUITEM "清空画布(&C)",     IDM_CLEAR
        MENUITEM "输出资源统计(&S)", IDM_STATS
        MENUITEM SEPARATOR
        MENUITEM "退出(&X)",         IDM_EXIT
    END
END
```

ID 分段是一种便于排查的习惯(非强制):资源用 100 起,控件用 1000 起,菜单命令用 40000 起。

### 15.1.4 模块划分

按"变化原因"划分:

```text
main.c ──> mainwnd.c ──> canvas.c
               │
               └──────> util.c
```

依赖应单向。`canvas.c` 不知道窗口消息的存在,只接收 `HDC` 和坐标,因此换一个窗口(甚至打印机 DC)也能复用。

`src/canvas.c`

```c
#include <stdlib.h>
#include "canvas.h"

void Canvas_Init(Canvas *c)
{
    c->items = NULL;
    c->count = c->capacity = 0;
}

BOOL Canvas_Add(Canvas *c, POINT pt, BOOL start)
{
    if (c->count == c->capacity) {
        size_t cap = c->capacity ? c->capacity * 2 : 256;
        /* 先用临时变量接收 realloc,失败时原内存不会丢 */
        StrokePoint *p = realloc(c->items, cap * sizeof *p);
        if (!p) return FALSE;
        c->items = p;
        c->capacity = cap;
    }
    c->items[c->count].pt = pt;
    c->items[c->count].start = start;
    c->count++;
    return TRUE;
}

void Canvas_Clear(Canvas *c)
{
    c->count = 0;
}

void Canvas_Free(Canvas *c)
{
    free(c->items);
    Canvas_Init(c);       /* 置空,重复调用也安全 */
}

void Canvas_Draw(const Canvas *c, HDC dc, HPEN pen)
{
    HGDIOBJ old = SelectObject(dc, pen);
    for (size_t i = 0; i < c->count; i++) {
        const StrokePoint *p = &c->items[i];
        if (p->start) MoveToEx(dc, p->pt.x, p->pt.y, NULL);
        else          LineTo(dc, p->pt.x, p->pt.y);
    }
    SelectObject(dc, old); /* 选回旧对象 */
}
```

### 15.1.5 全局状态管理

反面写法:

```c
HPEN g_pen;
BOOL g_drawing;
StrokePoint *g_points;   /* 任何函数都能改;开第二个窗口立刻串数据 */
```

推荐做法:状态放进结构体,通过 `CreateWindowExW` 的最后一个参数传给窗口,在 `WM_NCCREATE` 中存入 `GWLP_USERDATA`。

`include/app.h`

```c
#ifndef APP_H
#define APP_H
#include <windows.h>
#include "canvas.h"

/* 每个主窗口一份状态,代替一堆全局变量 */
typedef struct {
    HINSTANCE hInst;
    HPEN      pen;        /* 窗口创建时建立,销毁时释放 */
    Canvas    canvas;
    BOOL      drawing;
} AppState;

BOOL MainWnd_Register(HINSTANCE hInst);
HWND MainWnd_Create(HINSTANCE hInst, AppState *st, int nCmdShow);

#endif
```

要点:

- `WM_NCCREATE` 之前还可能收到其他消息(如 `WM_GETMINMAXINFO`),所以取到的指针**必须判空**。
- 用 `SetWindowLongPtrW`,不要用 `SetWindowLongW`,否则 64 位下指针被截断。
- 全局变量并非绝对禁止;进程级的少量数据(如窗口计数)用 `static` 全局很合理。

**入口与主窗口完整代码**

`src/main.c`

```c
#include "app.h"
#include "util.h"

#if defined(_MSC_VER) && defined(_DEBUG)
#include <crtdbg.h>
#endif

int WINAPI wWinMain(HINSTANCE hInst, HINSTANCE hPrev, PWSTR cmdLine, int nCmdShow)
{
    (void)hPrev; (void)cmdLine;

#if defined(_MSC_VER) && defined(_DEBUG)
    /* 进程退出时把未释放的 CRT 堆内存打印到"输出"窗口 */
    _CrtSetDbgFlag(_CRTDBG_ALLOC_MEM_DF | _CRTDBG_LEAK_CHECK_DF);
#endif

    AppState st = {0};
    st.hInst = hInst;
    Canvas_Init(&st.canvas);

    if (!MainWnd_Register(hInst)) {
        ReportError(NULL, L"RegisterClassExW", GetLastError());
        return 1;
    }
    if (!MainWnd_Create(hInst, &st, nCmdShow)) {
        ReportError(NULL, L"CreateWindowExW", GetLastError());
        return 1;
    }

    MSG msg;
    BOOL ret;
    while ((ret = GetMessageW(&msg, NULL, 0, 0)) != 0) {
        if (ret == -1) {
            ReportError(NULL, L"GetMessageW", GetLastError());
            return 1;
        }
        TranslateMessage(&msg);
        DispatchMessageW(&msg);
    }
    return (int)msg.wParam;
}
```

`src/mainwnd.c`

```c
#include <windowsx.h>
#include "app.h"
#include "util.h"
#include "resource.h"

#define CLASS_NAME L"Ch15MainWindow"

static void OnPaint(HWND hwnd, AppState *st)
{
    PAINTSTRUCT ps;
    HDC dc = BeginPaint(hwnd, &ps);
    RECT rc;
    GetClientRect(hwnd, &rc);

    /* 双缓冲:每一步申请都检查,释放顺序与申请顺序相反 */
    HDC mem = CreateCompatibleDC(dc);
    if (mem) {
        HBITMAP bmp = CreateCompatibleBitmap(dc, rc.right, rc.bottom);
        if (bmp) {
            HGDIOBJ oldBmp = SelectObject(mem, bmp);
            FillRect(mem, &rc, GetSysColorBrush(COLOR_WINDOW)); /* 系统画刷,不要删 */
            Canvas_Draw(&st->canvas, mem, st->pen);
            BitBlt(dc, 0, 0, rc.right, rc.bottom, mem, 0, 0, SRCCOPY);
            SelectObject(mem, oldBmp);  /* 先选出 */
            DeleteObject(bmp);          /* 再删除 */
        }
        DeleteDC(mem);                  /* CreateCompatibleDC 对应 DeleteDC */
    }
    EndPaint(hwnd, &ps);                /* BeginPaint 对应 EndPaint */
}

static void AddPoint(HWND hwnd, AppState *st, LPARAM lp, BOOL start)
{
    POINT pt = { GET_X_LPARAM(lp), GET_Y_LPARAM(lp) };
    if (!Canvas_Add(&st->canvas, pt, start)) {
        st->drawing = FALSE;
        ReleaseCapture();
        MessageBoxW(hwnd, L"内存不足", L"错误", MB_ICONERROR);
        return;
    }
    InvalidateRect(hwnd, NULL, FALSE);
}

static LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wp, LPARAM lp)
{
    AppState *st;

    if (msg == WM_NCCREATE) {
        CREATESTRUCTW *cs = (CREATESTRUCTW *)lp;
        SetWindowLongPtrW(hwnd, GWLP_USERDATA, (LONG_PTR)cs->lpCreateParams);
        return DefWindowProcW(hwnd, msg, wp, lp);
    }
    st = (AppState *)GetWindowLongPtrW(hwnd, GWLP_USERDATA);
    if (!st) return DefWindowProcW(hwnd, msg, wp, lp);

    switch (msg) {
    case WM_CREATE:
        st->pen = CreatePen(PS_SOLID, 3, RGB(30, 90, 200));
        return st->pen ? 0 : -1;   /* -1:创建失败,CreateWindowExW 返回 NULL */

    case WM_LBUTTONDOWN:
        st->drawing = TRUE;
        SetCapture(hwnd);
        AddPoint(hwnd, st, lp, TRUE);
        return 0;

    case WM_MOUSEMOVE:
        if (st->drawing) AddPoint(hwnd, st, lp, FALSE);
        return 0;

    case WM_LBUTTONUP:
        if (st->drawing) ReleaseCapture();   /* 会触发 WM_CAPTURECHANGED */
        return 0;

    case WM_CAPTURECHANGED:
        st->drawing = FALSE;
        return 0;

    case WM_COMMAND:
        switch (LOWORD(wp)) {
        case IDM_CLEAR:
            Canvas_Clear(&st->canvas);
            InvalidateRect(hwnd, NULL, FALSE);
            return 0;
        case IDM_STATS:
            DebugLog(L"points=%u gdi=%lu user=%lu",
                     (unsigned)st->canvas.count,
                     (unsigned long)GetGuiResources(GetCurrentProcess(), GR_GDIOBJECTS),
                     (unsigned long)GetGuiResources(GetCurrentProcess(), GR_USEROBJECTS));
            return 0;
        case IDM_EXIT:
            SendMessageW(hwnd, WM_CLOSE, 0, 0);
            return 0;
        }
        break;

    case WM_ERASEBKGND:
        return 1;                  /* 背景在 WM_PAINT 里画,避免闪烁 */

    case WM_PAINT:
        OnPaint(hwnd, st);
        return 0;

    case WM_CLOSE:
        if (st->canvas.count == 0 ||
            MessageBoxW(hwnd, L"画布有内容,确定退出?", L"确认",
                        MB_YESNO | MB_ICONQUESTION) == IDYES)
            DestroyWindow(hwnd);
        return 0;

    case WM_DESTROY:
        if (st->pen) { DeleteObject(st->pen); st->pen = NULL; }
        Canvas_Free(&st->canvas);
        PostQuitMessage(0);
        return 0;
    }
    return DefWindowProcW(hwnd, msg, wp, lp);
}

BOOL MainWnd_Register(HINSTANCE hInst)
{
    WNDCLASSEXW wc = {0};
    wc.cbSize        = sizeof wc;
    wc.lpfnWndProc   = WndProc;
    wc.hInstance     = hInst;
    wc.hCursor       = LoadCursorW(NULL, (LPCWSTR)IDC_ARROW);
    wc.hIcon         = LoadIconW(NULL, (LPCWSTR)IDI_APPLICATION);
    wc.lpszMenuName  = MAKEINTRESOURCEW(IDR_MAINMENU);
    wc.lpszClassName = CLASS_NAME;
    return RegisterClassExW(&wc) != 0;
}

HWND MainWnd_Create(HINSTANCE hInst, AppState *st, int nCmdShow)
{
    HWND hwnd = CreateWindowExW(0, CLASS_NAME, L"第15章示例", WS_OVERLAPPEDWINDOW,
                                CW_USEDEFAULT, CW_USEDEFAULT, 640, 420,
                                NULL, NULL, hInst, st);
    if (hwnd) {
        ShowWindow(hwnd, nCmdShow);
        UpdateWindow(hwnd);
    }
    return hwnd;
}
```

---

## 15.2 程序健壮性

### 15.2.1 Windows API 错误处理

不同 API 家族报告错误的方式不同,**以各函数的官方文档为准**:

| 类型 | 失败表现 | 取错误码 |
|---|---|---|
| 多数 Win32 API | 返回 `FALSE` / `NULL` / `0` | `GetLastError()` |
| `CreateFileW`、`FindFirstFileW` | 返回 `INVALID_HANDLE_VALUE` | `GetLastError()` |
| `CreateThread`、`CreateEventW` | 返回 `NULL` | `GetLastError()` |
| 注册表 `Reg*` | 返回非 `ERROR_SUCCESS` | **返回值本身** |
| COM / Shell(`HRESULT`) | `FAILED(hr)` | `hr` 本身 |
| 多数 GDI 函数 | 返回 `NULL` / `0` | 文档通常不保证 `GetLastError` |

### 15.2.2 GetLastError

```c
HANDLE h = CreateFileW(L"不存在.txt", GENERIC_READ, FILE_SHARE_READ, NULL,
                       OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, NULL);
if (h == INVALID_HANDLE_VALUE) {
    DWORD err = GetLastError();              /* 第一时间保存 */
    ReportError(hwnd, L"CreateFileW", err);  /* 预期是 2:ERROR_FILE_NOT_FOUND */
    return;
}
```

三条规则:

1. **只在函数表明失败后读取**(个别函数例外,文档会说明,如 `CreateMutexW` 成功时用它返回 `ERROR_ALREADY_EXISTS`)。
2. **立刻读取**。中间插入任何 API 或库调用都可能覆盖它。
3. 返回 0 也可能是合法值时(如 `GetWindowLongPtrW`、`GetWindowTextLengthW`),先 `SetLastError(0)` 再调用,然后检查。

把错误码翻成文字:

`src/util.c`

```c
#include <stdarg.h>
#include <stdio.h>
#include <wchar.h>
#include "util.h"

void DebugLog(const wchar_t *fmt, ...)
{
    wchar_t buf[512];
    va_list ap;
    va_start(ap, fmt);
    vswprintf(buf, ARRAYSIZE(buf), fmt, ap);
    va_end(ap);
    buf[ARRAYSIZE(buf) - 1] = L'\0';
    OutputDebugStringW(buf);
    OutputDebugStringW(L"\n");
}

void ReportError(HWND owner, const wchar_t *what, DWORD err)
{
    wchar_t *sys = NULL;
    wchar_t text[768];

    FormatMessageW(FORMAT_MESSAGE_ALLOCATE_BUFFER |
                   FORMAT_MESSAGE_FROM_SYSTEM |
                   FORMAT_MESSAGE_IGNORE_INSERTS,
                   NULL, err, 0, (LPWSTR)&sys, 0, NULL);

    _snwprintf(text, ARRAYSIZE(text), L"%ls 失败\n错误码 %lu: %ls",
               what, (unsigned long)err, sys ? sys : L"(无系统描述)");
    text[ARRAYSIZE(text) - 1] = L'\0';

    DebugLog(L"%ls", text);
    MessageBoxW(owner, text, L"错误", MB_ICONERROR);

    if (sys) LocalFree(sys);   /* ALLOCATE_BUFFER 分配的内存用 LocalFree */
}
```

注:`WM_CREATE` 返回 -1 导致 `CreateWindowExW` 失败时,`GetLastError` 未必有意义,应在 `WM_CREATE` 内部记录具体原因。

### 15.2.3 内存管理

**谁分配,谁规定怎么释放:**

| 分配 | 释放 |
|---|---|
| `malloc` / `calloc` / `realloc` | `free` |
| `HeapAlloc` | `HeapFree` |
| `LocalAlloc`、`FormatMessageW(ALLOCATE_BUFFER)` | `LocalFree` |
| `GlobalAlloc` | `GlobalFree`(交给剪贴板后除外) |
| `CoTaskMemAlloc`、`SHGetKnownFolderPath` | `CoTaskMemFree` |
| `VirtualAlloc` | `VirtualFree(p, 0, MEM_RELEASE)` |

`realloc` 的经典错误:

```c
buf = realloc(buf, n);          /* 错:失败返回 NULL,原内存泄漏 */

void *tmp = realloc(buf, n);    /* 对 */
if (!tmp) { /* buf 仍然有效 */ return FALSE; }
buf = tmp;
```

多资源函数推荐"单一清理出口":

```c
BOOL Work(const wchar_t *path)
{
    BOOL ok = FALSE;
    HANDLE h = INVALID_HANDLE_VALUE;
    char *buf = NULL;

    h = CreateFileW(path, GENERIC_READ, FILE_SHARE_READ, NULL,
                    OPEN_EXISTING, 0, NULL);
    if (h == INVALID_HANDLE_VALUE) goto done;
    buf = malloc(4096);
    if (!buf) goto done;
    /* ... */
    ok = TRUE;
done:
    free(buf);                              /* free(NULL) 安全 */
    if (h != INVALID_HANDLE_VALUE) CloseHandle(h);
    return ok;
}
```

### 15.2.4 句柄生命周期

| 获取 | 释放 |
|---|---|
| `CreateFileW`、`CreateThread`、`CreateEventW`、`CreateMutexW` | `CloseHandle` |
| `FindFirstFileW` | `FindClose` |
| `RegOpenKeyExW` / `RegCreateKeyExW` | `RegCloseKey` |
| `LoadLibraryW` | `FreeLibrary` |
| `CreateWindowExW` | `DestroyWindow` |
| `CreateMenu` / `LoadMenuW` | `DestroyMenu`(已挂到窗口的菜单随窗口销毁) |
| `LoadIconW`、`LoadCursorW` | 共享资源,**不要**销毁 |
| `CreateIconIndirect`、`CopyIcon` | `DestroyIcon` |

- `CloseHandle` 关闭线程句柄**不会**结束线程。
- 释放后把变量置为 `NULL`,防止重复释放。

### 15.2.5 GDI 对象释放

记住两组配对和一个顺序:

| 获取 | 释放 |
|---|---|
| `GetDC` / `GetWindowDC` | `ReleaseDC` |
| `BeginPaint` | `EndPaint` |
| `CreateCompatibleDC` | `DeleteDC` |
| `CreatePen` / `CreateSolidBrush` / `CreateFontW` / `CreateCompatibleBitmap` | `DeleteObject` |
| `GetStockObject` / `GetSysColorBrush` | 不需要删除 |

顺序:**选入 → 使用 → 选回旧对象 → 删除**。仍被选入 DC 的对象不能正常删除。

```c
/* 泄漏示例:每次重绘漏一支画笔 */
case WM_PAINT: {
    PAINTSTRUCT ps;
    HDC dc = BeginPaint(hwnd, &ps);
    SelectObject(dc, CreatePen(PS_SOLID, 1, RGB(255,0,0)));  /* 无人删除 */
    EndPaint(hwnd, &ps);
    return 0;
}
```

排查方法:任务管理器"详细信息"页添加"GDI 对象"列,反复触发重绘,数字持续上涨即有泄漏。示例程序的菜单"输出资源统计"用 `GetGuiResources` 做同样的事。默认每进程 GDI 句柄上限为 10000。

### 15.2.6 程序退出清理

```text
用户点 X → WM_CLOSE(可询问/取消)
         → DestroyWindow → WM_DESTROY(释放资源、PostQuitMessage)
         → 子窗口销毁 → WM_NCDESTROY(释放窗口状态结构体的合适时机)
         → GetMessageW 返回 0 → wWinMain 返回
```

- 进程结束时系统会回收内存和内核句柄,但**不会**替你刷新应用层缓冲、保存文档或删除临时文件;长期运行中的泄漏也要靠自己避免。
- `WM_DESTROY` 中子窗口仍然存在,`WM_NCDESTROY` 时子窗口已销毁。
- 注销/关机时收到 `WM_QUERYENDSESSION` / `WM_ENDSESSION`,需要保存数据的程序应处理(见第 16 章 MiniPad)。

---

## 15.3 GUI 程序调试

### 15.3.1 Visual Studio 调试

| 操作 | 常用快捷键 |
|---|---|
| 启动调试 / 继续 | F5 |
| 切换断点 | F9 |
| 逐过程 / 逐语句 / 跳出 | F10 / F11 / Shift+F11 |

进阶用法:

- **条件断点:**右键断点 → 条件,例如 `msg == WM_COMMAND && LOWORD(wp) == IDM_CLEAR`。(宏在条件表达式里可能无法识别,此时改用数值,`WM_COMMAND` 为 `0x0111`。)
- **跟踪点:**断点操作里写 `points={st->canvas.count}`,只打印不中断。
- **数据断点:**监视某地址被谁改写。
- **不要在 `WM_PAINT` 里直接下断点:**切到调试器再切回会再次触发重绘,形成循环。用跟踪点,或远程/双屏调试。

### 15.3.2 Windows API 调试

监视窗口中输入:

| 表达式 | 含义 |
|---|---|
| `$err` | 当前线程的 last error 值 |
| `$err,hr` | 连同文字描述显示 |
| `变量,hr` | 把 HRESULT 或错误码翻译出来 |

`OutputDebugStringW` 的输出在 VS "输出"窗口可见;脱离 VS 时可用 Sysinternals 的 **DebugView**。

工具:

- **Application Verifier:**检查无效句柄使用、堆损坏等。
- **AddressSanitizer:**MSVC `/fsanitize=address`,查越界和释放后使用。它在 Windows 上**不做泄漏检测**。
- **Process Monitor:**查看文件、注册表访问为什么失败。

### 15.3.3 消息跟踪

自写一个简单跟踪器(放在 `WndProc` 开头):

```c
#ifdef _DEBUG
static void TraceMsg(UINT msg, WPARAM wp, LPARAM lp)
{
    const wchar_t *name = NULL;
    switch (msg) {
#define M(x) case x: name = L## #x; break
        M(WM_CREATE); M(WM_SIZE); M(WM_PAINT); M(WM_COMMAND);
        M(WM_LBUTTONDOWN); M(WM_LBUTTONUP); M(WM_CLOSE); M(WM_DESTROY);
#undef M
    default: return;          /* 只跟踪关心的消息,避免刷屏 */
    }
    DebugLog(L"%ls wp=0x%llX lp=0x%llX", name,
             (unsigned long long)wp, (unsigned long long)lp);
}
#endif
```

`_DEBUG` 由 MSVC 调试运行库配置定义;MinGW 下需自己 `-D_DEBUG`。

也可用 **Spy++**(随 VS 的 C++ 工具安装)记录某个窗口的消息。Spy++ 有 32 位和 64 位版本,应与目标程序位数匹配。

### 15.3.4 内存泄漏检测

CRT 调试堆(仅 MSVC Debug 版):

```c
#define _CRTDBG_MAP_ALLOC       /* 让报告带文件名和行号 */
#include <stdlib.h>
#include <crtdbg.h>

int main(void)
{
    _CrtSetDbgFlag(_CRTDBG_ALLOC_MEM_DF | _CRTDBG_LEAK_CHECK_DF);
    char *p = malloc(100);      /* 故意不释放 */
    (void)p;
    return 0;
}
```

调试运行后"输出"窗口出现 `Detected memory leaks!`,并列出分配序号 `{n}`、大小和内容。再加 `_CrtSetBreakAlloc(n);` 可在第 n 次分配处中断(两次运行的分配顺序需一致)。

它**只管 CRT 堆**。其他资源的检查方法:

| 资源 | 方法 |
|---|---|
| GDI / USER 对象 | 任务管理器列、`GetGuiResources` |
| 内核句柄 | 任务管理器"句柄"列 |
| 进程整体内存 | VS 诊断工具的内存快照对比 |

### 15.3.5 窗口与控件调试

| 现象 | 常见原因 |
|---|---|
| 窗口不出现 | 类未注册成功、`WM_CREATE` 返回 -1、漏了 `ShowWindow` |
| 控件看不见 | 缺 `WS_VISIBLE`、尺寸为 0、被兄弟窗口遮住 |
| 收不到按钮点击 | 控件父窗口不是你以为的那个 |
| 双击无反应 | 窗口类缺 `CS_DBLCLKS` |
| CPU 占用高、不停重绘 | `WM_PAINT` 没调用 `BeginPaint/EndPaint` |
| 新版控件样式不生效 | 缺 Common Controls 6 清单 |
| 界面模糊 | 未声明 DPI 感知 |

工具:**Spy++** 看窗口层级、类名、样式、控件 ID;**Inspect.exe**(Windows SDK)看 UI Automation 属性。

临时打印窗口信息:

```c
static BOOL CALLBACK DumpChild(HWND child, LPARAM lp)
{
    wchar_t cls[64];
    RECT rc;
    (void)lp;
    GetClassNameW(child, cls, 64);
    GetWindowRect(child, &rc);
    DebugLog(L"%p %ls id=%d %ldx%ld visible=%d", (void *)child, cls,
             GetDlgCtrlID(child), rc.right - rc.left, rc.bottom - rc.top,
             IsWindowVisible(child));
    return TRUE;    /* 继续枚举 */
}
/* 调用:EnumChildWindows(hwnd, DumpChild, 0); */
```

---

## 本章检查清单

- [ ] 每个可能失败的 API 都检查了返回值
- [ ] 错误码在失败后立即保存
- [ ] 每个"获取"都能找到对应的"释放",错误路径也一样
- [ ] GDI 对象先选出再删除
- [ ] 反复操作后 GDI/USER/句柄数量稳定
- [ ] `/W4` 下没有未处理的警告

## 练习

1. 给画板加"撤销上一笔"(提示:从后往前找 `start == TRUE`)。
2. 故意删掉 `DeleteObject(bmp)`,观察 GDI 对象数变化。
3. 给画板加颜色菜单,正确释放旧画笔。
