# 第 16 章 完整 GUI 应用程序开发

> 本章包含 5 个程序:
>
> | 程序 | 覆盖内容 |
> |---|---|
> | **MiniPad**(综合项目) | 架构、多窗口、文本编辑器、设置窗口、注册表、剪贴板、拖放、托盘、通知、图标与版本 |
> | `calc` | 简单计算器 |
> | `browser` | 文件浏览器 |
> | `viewer` | 图片查看器 |
> | `pages` | 多页面界面 |
>
> **验证范围:**所有程序已用 MinGW-w64 目标交叉编译通过;计算器核心逻辑的单元测试在 Linux 上运行通过。**GUI 部分没有在真实 Windows 上运行过,也没有用 MSVC 编译过。**运行时行为请以实测为准。完整源码见随附的压缩包。

---

## 16.1 应用程序架构

```text
          ┌──────────── main.c ───────────┐   入口、消息循环
          ▼
     mainwnd.c   界面层:窗口、控件、对话框、命令分发
      │      │        │
      ▼      ▼        ▼
 document.c  settings.c  shellutil.c
 文件读写/统计  注册表       剪贴板/托盘/通知
```

### 16.1.1 程序入口与初始化

初始化顺序:公共控件 → 注册窗口类 → 加载加速键 → 创建窗口 → 消息循环。用到 COM 的程序在最前面调 `CoInitializeEx`,退出前 `CoUninitialize`。

`minipad/main.c`

```c
#include <windows.h>
#include <commctrl.h>
#include "mainwnd.h"
#include "resource.h"

static BOOL IsDialog(HWND hwnd)
{
    wchar_t cls[16];
    return GetClassNameW(hwnd, cls, 16) && !lstrcmpW(cls, L"#32770");
}

int WINAPI wWinMain(HINSTANCE hInst, HINSTANCE hPrev, PWSTR cmdLine, int nCmdShow)
{
    (void)hPrev; (void)cmdLine;

    /* 1. 公共控件  2. 注册窗口类  3. 加载加速键  4. 创建首个窗口  5. 消息循环 */
    INITCOMMONCONTROLSEX icc = { sizeof icc, ICC_STANDARD_CLASSES };
    InitCommonControlsEx(&icc);

    if (!MainWnd_Register(hInst)) return 1;

    HACCEL accel = LoadAcceleratorsW(hInst, MAKEINTRESOURCEW(IDR_ACCEL));
    if (!MainWnd_Create(hInst, nCmdShow)) return 1;

    MSG msg;
    BOOL ret;
    while ((ret = GetMessageW(&msg, NULL, 0, 0)) != 0) {
        if (ret == -1) return 1;

        /* msg.hwnd 可能是主窗口的子控件,找到它所属的顶层窗口 */
        HWND top = msg.hwnd ? GetAncestor(msg.hwnd, GA_ROOT) : NULL;
        if (top && MainWnd_IsMain(top)) {
            if (TranslateAcceleratorW(top, accel, &msg)) continue;
        } else if (top && IsDialog(top) && IsDialogMessageW(top, &msg)) {
            continue;                       /* 无模式对话框的 Tab/Esc */
        }
        TranslateMessage(&msg);
        DispatchMessageW(&msg);
    }
    return (int)msg.wParam;
}
```

消息循环里的三条路径:

1. 主窗口及其子控件的消息 → 先尝试**加速键**。
2. 对话框的消息 → `IsDialogMessageW`(让 Tab、Esc、回车正常工作)。
3. 其余 → `TranslateMessage` + `DispatchMessageW`。

### 16.1.2 主窗口设计

主窗口只做三件事:持有子控件、响应布局、分发命令。每个窗口的状态放在自己的 `Window` 结构体中,在 `WM_NCCREATE` 分配、`WM_NCDESTROY` 释放,所以开多少个窗口都互不干扰。

`minipad/mainwnd.h`

```c
#ifndef MAINWND_H
#define MAINWND_H
#include <windows.h>

BOOL MainWnd_Register(HINSTANCE hInst);
HWND MainWnd_Create(HINSTANCE hInst, int nCmdShow);
BOOL MainWnd_IsMain(HWND hwnd);

#endif
```

### 16.1.3 消息处理组织

`WndProc` 只做分发,复杂逻辑放进独立函数(`OnCreate`、`OnCommand`、`OnDropFiles`)。当分支很多时,也可以用 `<windowsx.h>` 的 `HANDLE_MSG` 宏或自己的消息表。

`minipad/mainwnd.c`

```c
#include <stdlib.h>
#include <wchar.h>
#include <windows.h>
#include <commdlg.h>
#include <shellapi.h>
#include "mainwnd.h"
#include "document.h"
#include "settings.h"
#include "shellutil.h"
#include "resource.h"

#define CLASS_NAME L"MiniPadMain"

typedef struct {
    HINSTANCE hInst;
    HWND      edit;
    HWND      stats;        /* 无模式对话框 */
    HFONT     font;
    Settings  cfg;
    BOOL      inTray;
    wchar_t   path[MAX_PATH];
} Window;

static int  g_windowCount;       /* 少数确实属于"整个进程"的全局状态 */
static UINT g_taskbarCreated;    /* 资源管理器重启时广播的消息 */

/* ---------- 界面辅助 ---------- */

static void UpdateTitle(HWND hwnd, Window *w)
{
    wchar_t title[MAX_PATH + 32];
    _snwprintf(title, ARRAYSIZE(title), L"%ls%ls - MiniPad",
               SendMessageW(w->edit, EM_GETMODIFY, 0, 0) ? L"*" : L"",
               w->path[0] ? w->path : L"无标题");
    title[ARRAYSIZE(title) - 1] = L'\0';
    SetWindowTextW(hwnd, title);
}

static void ApplyFont(HWND hwnd, Window *w)
{
    HDC dc = GetDC(hwnd);
    int height = -MulDiv((int)w->cfg.fontSize, GetDeviceCaps(dc, LOGPIXELSY), 72);
    ReleaseDC(hwnd, dc);

    HFONT f = CreateFontW(height, 0, 0, 0, FW_NORMAL, 0, 0, 0, DEFAULT_CHARSET,
                          0, 0, CLEARTYPE_QUALITY, FIXED_PITCH, L"Consolas");
    if (!f) return;
    SendMessageW(w->edit, WM_SETFONT, (WPARAM)f, TRUE);
    if (w->font) DeleteObject(w->font);   /* 控件换用新字体后再删旧的 */
    w->font = f;
}

static wchar_t *GetEditText(HWND edit)
{
    int len = GetWindowTextLengthW(edit);
    wchar_t *s = malloc(((size_t)len + 1) * sizeof *s);
    if (s) GetWindowTextW(edit, s, len + 1);
    return s;
}

static void ShowError(HWND hwnd, const wchar_t *what, DWORD err)
{
    wchar_t text[128];
    _snwprintf(text, ARRAYSIZE(text), L"%ls失败,错误码 %lu", what, (unsigned long)err);
    text[ARRAYSIZE(text) - 1] = L'\0';
    MessageBoxW(hwnd, text, L"MiniPad", MB_ICONERROR);
}

/* ---------- 命令:把"界面"和"业务层"接起来 ---------- */

static void LoadFile(HWND hwnd, Window *w, const wchar_t *path)
{
    wchar_t *text;
    DWORD err = Doc_Load(path, &text);
    if (err != ERROR_SUCCESS) { ShowError(hwnd, L"打开文件", err); return; }
    SetWindowTextW(w->edit, text);
    free(text);
    lstrcpynW(w->path, path, ARRAYSIZE(w->path));
    SendMessageW(w->edit, EM_SETMODIFY, FALSE, 0);
    UpdateTitle(hwnd, w);
}

static BOOL PickFile(HWND owner, wchar_t *path, DWORD cap, BOOL save)
{
    OPENFILENAMEW ofn = {0};
    ofn.lStructSize = sizeof ofn;
    ofn.hwndOwner   = owner;
    ofn.lpstrFilter = L"文本文件\0*.txt\0所有文件\0*.*\0";
    ofn.lpstrFile   = path;
    ofn.nMaxFile    = cap;
    ofn.lpstrDefExt = L"txt";
    ofn.Flags = save ? OFN_OVERWRITEPROMPT : OFN_FILEMUSTEXIST;
    return save ? GetSaveFileNameW(&ofn) : GetOpenFileNameW(&ofn);
}

static BOOL SaveFile(HWND hwnd, Window *w, BOOL saveAs)
{
    wchar_t path[MAX_PATH];
    lstrcpynW(path, w->path, ARRAYSIZE(path));
    if ((saveAs || !path[0]) && !PickFile(hwnd, path, ARRAYSIZE(path), TRUE))
        return FALSE;

    wchar_t *text = GetEditText(w->edit);
    if (!text) { ShowError(hwnd, L"分配内存", ERROR_OUTOFMEMORY); return FALSE; }
    DWORD err = Doc_Save(path, text);
    free(text);
    if (err != ERROR_SUCCESS) { ShowError(hwnd, L"保存文件", err); return FALSE; }

    lstrcpynW(w->path, path, ARRAYSIZE(w->path));
    SendMessageW(w->edit, EM_SETMODIFY, FALSE, 0);
    UpdateTitle(hwnd, w);
    return TRUE;
}

/* 返回 TRUE 表示可以丢弃当前内容继续 */
static BOOL ConfirmDiscard(HWND hwnd, Window *w)
{
    if (!SendMessageW(w->edit, EM_GETMODIFY, 0, 0)) return TRUE;
    int r = MessageBoxW(hwnd, L"内容已修改,是否保存?", L"MiniPad",
                        MB_YESNOCANCEL | MB_ICONQUESTION);
    if (r == IDYES) return SaveFile(hwnd, w, FALSE);
    return r == IDNO;
}

/* ---------- 对话框 ---------- */

static INT_PTR CALLBACK SettingsProc(HWND dlg, UINT msg, WPARAM wp, LPARAM lp)
{
    switch (msg) {
    case WM_INITDIALOG: {
        SetWindowLongPtrW(dlg, DWLP_USER, lp);
        const Settings *s = (const Settings *)lp;
        SetDlgItemInt(dlg, IDC_FONTSIZE, s->fontSize, FALSE);
        CheckDlgButton(dlg, IDC_TOTRAY, s->minimizeToTray ? BST_CHECKED : BST_UNCHECKED);
        return TRUE;
    }
    case WM_COMMAND:
        if (LOWORD(wp) == IDOK) {
            Settings *s = (Settings *)GetWindowLongPtrW(dlg, DWLP_USER);
            BOOL ok;
            UINT size = GetDlgItemInt(dlg, IDC_FONTSIZE, &ok, FALSE);
            if (!ok || size < 8 || size > 72) {
                MessageBoxW(dlg, L"字号应为 8 到 72", L"设置", MB_ICONWARNING);
                return TRUE;
            }
            s->fontSize = size;
            s->minimizeToTray = IsDlgButtonChecked(dlg, IDC_TOTRAY) == BST_CHECKED;
            EndDialog(dlg, IDOK);
            return TRUE;
        }
        if (LOWORD(wp) == IDCANCEL) { EndDialog(dlg, IDCANCEL); return TRUE; }
        break;
    }
    return FALSE;
}

static INT_PTR CALLBACK StatsProc(HWND dlg, UINT msg, WPARAM wp, LPARAM lp)
{
    (void)lp;
    if (msg == WM_INITDIALOG) return TRUE;
    if (msg == WM_COMMAND && LOWORD(wp) == IDCANCEL) {
        DestroyWindow(dlg);          /* 无模式:DestroyWindow,不是 EndDialog */
        return TRUE;
    }
    return FALSE;
}

static void ShowStats(HWND hwnd, Window *w)
{
    if (!w->stats || !IsWindow(w->stats))
        w->stats = CreateDialogParamW(w->hInst, MAKEINTRESOURCEW(IDD_STATS),
                                      hwnd, StatsProc, 0);
    if (!w->stats) return;

    wchar_t *text = GetEditText(w->edit);
    if (!text) return;
    size_t chars, lines;
    Doc_Count(text, &chars, &lines);
    free(text);

    wchar_t msg[96];
    _snwprintf(msg, ARRAYSIZE(msg), L"字符:%u    行:%u", (unsigned)chars, (unsigned)lines);
    msg[ARRAYSIZE(msg) - 1] = L'\0';
    SetDlgItemTextW(w->stats, IDC_STATTEXT, msg);
    ShowWindow(w->stats, SW_SHOW);
}

/* ---------- 托盘 ---------- */

static void HideToTray(HWND hwnd, Window *w)
{
    HICON icon = LoadIconW(w->hInst, MAKEINTRESOURCEW(IDI_APP));
    if (!Tray_Add(hwnd, icon, L"MiniPad")) return;  /* 失败就保持普通最小化 */
    w->inTray = TRUE;
    ShowWindow(hwnd, SW_HIDE);
    Tray_Notify(hwnd, L"MiniPad", L"程序仍在运行,双击托盘图标可恢复");
}

static void RestoreFromTray(HWND hwnd, Window *w)
{
    Tray_Remove(hwnd);
    w->inTray = FALSE;
    ShowWindow(hwnd, SW_RESTORE);
    SetForegroundWindow(hwnd);
}

static void ShowTrayMenu(HWND hwnd, Window *w)
{
    HMENU menu = LoadMenuW(w->hInst, MAKEINTRESOURCEW(IDR_TRAYMENU));
    if (!menu) return;
    POINT pt;
    GetCursorPos(&pt);
    SetForegroundWindow(hwnd);              /* 否则点别处菜单不消失 */
    TrackPopupMenu(GetSubMenu(menu, 0), TPM_RIGHTBUTTON, pt.x, pt.y, 0, hwnd, NULL);
    PostMessageW(hwnd, WM_NULL, 0, 0);
    DestroyMenu(menu);                      /* 没挂到窗口上的菜单要自己销毁 */
}

/* ---------- 消息处理:每个消息一个函数 ---------- */

static LRESULT OnCreate(HWND hwnd, Window *w)
{
    w->edit = CreateWindowExW(0, L"EDIT", L"",
        WS_CHILD | WS_VISIBLE | WS_VSCROLL | ES_MULTILINE |
        ES_AUTOVSCROLL | ES_WANTRETURN | ES_NOHIDESEL,
        0, 0, 0, 0, hwnd, (HMENU)(INT_PTR)IDC_EDIT, w->hInst, NULL);
    if (!w->edit) return -1;
    SendMessageW(w->edit, EM_SETLIMITTEXT, 0, 0);   /* 取消默认长度限制 */
    Settings_Load(&w->cfg);
    ApplyFont(hwnd, w);
    DragAcceptFiles(hwnd, TRUE);
    UpdateTitle(hwnd, w);
    return 0;
}

static void OnDropFiles(HWND hwnd, Window *w, HDROP drop)
{
    wchar_t path[MAX_PATH];
    if (DragQueryFileW(drop, 0, path, ARRAYSIZE(path)) && ConfirmDiscard(hwnd, w))
        LoadFile(hwnd, w, path);
    DragFinish(drop);
}

static void OnCommand(HWND hwnd, Window *w, WPARAM wp)
{
    wchar_t path[MAX_PATH] = L"";

    switch (LOWORD(wp)) {
    case IDC_EDIT:
        if (HIWORD(wp) == EN_CHANGE) UpdateTitle(hwnd, w);
        break;
    case IDM_NEWWINDOW: MainWnd_Create(w->hInst, SW_SHOW); break;
    case IDM_OPEN:
        if (ConfirmDiscard(hwnd, w) && PickFile(hwnd, path, ARRAYSIZE(path), FALSE))
            LoadFile(hwnd, w, path);
        break;
    case IDM_SAVE:   SaveFile(hwnd, w, FALSE); break;
    case IDM_SAVEAS: SaveFile(hwnd, w, TRUE);  break;
    case IDM_UNDO:   SendMessageW(w->edit, EM_UNDO, 0, 0); break;
    case IDM_CUT:    SendMessageW(w->edit, WM_CUT, 0, 0);  break;
    case IDM_COPY:   SendMessageW(w->edit, WM_COPY, 0, 0); break;
    case IDM_PASTE:  SendMessageW(w->edit, WM_PASTE, 0, 0); break;
    case IDM_SELALL: SendMessageW(w->edit, EM_SETSEL, 0, -1); break;
    case IDM_COPYPATH:
        if (w->path[0] && !Clip_SetText(hwnd, w->path))
            ShowError(hwnd, L"写剪贴板", GetLastError());
        break;
    case IDM_STATS: ShowStats(hwnd, w); break;
    case IDM_SETTINGS:
        if (DialogBoxParamW(w->hInst, MAKEINTRESOURCEW(IDD_SETTINGS), hwnd,
                            SettingsProc, (LPARAM)&w->cfg) == IDOK) {
            LSTATUS s = Settings_Save(&w->cfg);
            if (s != ERROR_SUCCESS) ShowError(hwnd, L"保存设置", (DWORD)s);
            ApplyFont(hwnd, w);
        }
        break;
    case IDM_TRAYSHOW: RestoreFromTray(hwnd, w); break;
    case IDM_TRAYEXIT:
        RestoreFromTray(hwnd, w);
        SendMessageW(hwnd, WM_CLOSE, 0, 0);
        break;
    case IDM_EXIT: SendMessageW(hwnd, WM_CLOSE, 0, 0); break;
    }
}

static LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wp, LPARAM lp)
{
    if (msg == WM_NCCREATE) {
        CREATESTRUCTW *cs = (CREATESTRUCTW *)lp;
        Window *nw = calloc(1, sizeof *nw);
        if (!nw) return FALSE;
        nw->hInst = cs->hInstance;
        SetWindowLongPtrW(hwnd, GWLP_USERDATA, (LONG_PTR)nw);
        g_windowCount++;
        return DefWindowProcW(hwnd, msg, wp, lp);
    }

    Window *w = (Window *)GetWindowLongPtrW(hwnd, GWLP_USERDATA);
    if (!w) return DefWindowProcW(hwnd, msg, wp, lp);

    if (g_taskbarCreated && msg == g_taskbarCreated && w->inTray) {
        Tray_Add(hwnd, LoadIconW(w->hInst, MAKEINTRESOURCEW(IDI_APP)), L"MiniPad");
        return 0;
    }

    switch (msg) {
    case WM_CREATE:    return OnCreate(hwnd, w);
    case WM_SIZE:
        if (wp == SIZE_MINIMIZED) {
            if (w->cfg.minimizeToTray) HideToTray(hwnd, w);
        } else {
            MoveWindow(w->edit, 0, 0, LOWORD(lp), HIWORD(lp), TRUE);
        }
        return 0;
    case WM_SETFOCUS:  SetFocus(w->edit); return 0;
    case WM_COMMAND:   OnCommand(hwnd, w, wp); return 0;
    case WM_DROPFILES: OnDropFiles(hwnd, w, (HDROP)wp); return 0;
    case WM_APP_TRAY:
        if (lp == WM_LBUTTONDBLCLK) RestoreFromTray(hwnd, w);
        else if (lp == WM_RBUTTONUP) ShowTrayMenu(hwnd, w);
        return 0;
    case WM_CLOSE:
        if (ConfirmDiscard(hwnd, w)) DestroyWindow(hwnd);
        return 0;
    case WM_QUERYENDSESSION:            /* 注销/关机 */
        return ConfirmDiscard(hwnd, w);
    case WM_DESTROY:
        if (w->inTray) Tray_Remove(hwnd);
        if (--g_windowCount == 0) PostQuitMessage(0); /* 最后一个窗口才退出 */
        return 0;
    case WM_NCDESTROY:                  /* 窗口收到的最后一个消息 */
        if (w->font) DeleteObject(w->font);
        SetWindowLongPtrW(hwnd, GWLP_USERDATA, 0);
        free(w);
        break;
    }
    return DefWindowProcW(hwnd, msg, wp, lp);
}

BOOL MainWnd_Register(HINSTANCE hInst)
{
    WNDCLASSEXW wc = {0};
    wc.cbSize        = sizeof wc;
    wc.lpfnWndProc   = WndProc;
    wc.hInstance     = hInst;
    wc.hIcon         = LoadIconW(hInst, MAKEINTRESOURCEW(IDI_APP));
    wc.hCursor       = LoadCursorW(NULL, (LPCWSTR)IDC_ARROW);
    wc.hbrBackground = (HBRUSH)(COLOR_WINDOW + 1);
    wc.lpszMenuName  = MAKEINTRESOURCEW(IDR_MAINMENU);
    wc.lpszClassName = CLASS_NAME;
    g_taskbarCreated = RegisterWindowMessageW(L"TaskbarCreated");
    return RegisterClassExW(&wc) != 0;
}

HWND MainWnd_Create(HINSTANCE hInst, int nCmdShow)
{
    HWND hwnd = CreateWindowExW(0, CLASS_NAME, L"MiniPad", WS_OVERLAPPEDWINDOW,
        CW_USEDEFAULT, CW_USEDEFAULT, 720, 480, NULL, NULL, hInst, NULL);
    if (hwnd) { ShowWindow(hwnd, nCmdShow); UpdateWindow(hwnd); }
    return hwnd;
}

BOOL MainWnd_IsMain(HWND hwnd)
{
    wchar_t cls[32];
    return GetClassNameW(hwnd, cls, ARRAYSIZE(cls)) && !wcscmp(cls, CLASS_NAME);
}
```

### 16.1.4 控件与业务逻辑分离

`document.c` 里没有任何 `HWND` 控件操作:输入路径和字符串,输出字符串和错误码。好处是可单独测试、可换界面。

`minipad/document.h`

```c
#ifndef DOCUMENT_H
#define DOCUMENT_H
#include <windows.h>

/* 业务层:只处理字符串与文件,不认识任何控件。失败时返回 Win32 错误码 */
DWORD Doc_Load(const wchar_t *path, wchar_t **outText);  /* 调用者 free */
DWORD Doc_Save(const wchar_t *path, const wchar_t *text);
void  Doc_Count(const wchar_t *text, size_t *chars, size_t *lines);

#endif
```

`minipad/document.c`

```c
#include <stdlib.h>
#include <string.h>
#include <wchar.h>
#include "document.h"

#define MAX_BYTES (16 * 1024 * 1024)

/* 把单独的 \n 转成 \r\n,EDIT 控件需要后者 */
static wchar_t *ToCrlf(const wchar_t *s)
{
    size_t n = 0;
    for (size_t i = 0; s[i]; i++)
        n += (s[i] == L'\n' && (i == 0 || s[i - 1] != L'\r')) ? 2 : 1;
    wchar_t *d = malloc((n + 1) * sizeof *d), *p = d;
    if (!d) return NULL;
    for (size_t i = 0; s[i]; i++) {
        if (s[i] == L'\n' && (i == 0 || s[i - 1] != L'\r')) *p++ = L'\r';
        *p++ = s[i];
    }
    *p = L'\0';
    return d;
}

DWORD Doc_Load(const wchar_t *path, wchar_t **outText)
{
    DWORD err = ERROR_SUCCESS, got = 0;
    char *bytes = NULL;
    wchar_t *wide = NULL;
    LARGE_INTEGER size;
    *outText = NULL;

    HANDLE h = CreateFileW(path, GENERIC_READ, FILE_SHARE_READ, NULL,
                           OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, NULL);
    if (h == INVALID_HANDLE_VALUE) return GetLastError();

    if (!GetFileSizeEx(h, &size))  { err = GetLastError(); goto done; }
    if (size.QuadPart > MAX_BYTES) { err = ERROR_FILE_TOO_LARGE; goto done; }

    bytes = malloc((size_t)size.QuadPart + 1);
    if (!bytes) { err = ERROR_OUTOFMEMORY; goto done; }
    if (!ReadFile(h, bytes, (DWORD)size.QuadPart, &got, NULL)) {
        err = GetLastError(); goto done;
    }

    /* 本示例只支持 UTF-8(可带 BOM) */
    const char *start = bytes;
    int len = (int)got;
    if (len >= 3 && memcmp(start, "\xEF\xBB\xBF", 3) == 0) { start += 3; len -= 3; }

    int wlen = 0;
    if (len > 0) {
        wlen = MultiByteToWideChar(CP_UTF8, MB_ERR_INVALID_CHARS, start, len, NULL, 0);
        if (wlen == 0) { err = GetLastError(); goto done; }
    }
    wide = malloc(((size_t)wlen + 1) * sizeof *wide);
    if (!wide) { err = ERROR_OUTOFMEMORY; goto done; }
    if (wlen) MultiByteToWideChar(CP_UTF8, 0, start, len, wide, wlen);
    wide[wlen] = L'\0';

    *outText = ToCrlf(wide);
    if (!*outText) err = ERROR_OUTOFMEMORY;

done:   /* 单一出口:所有资源在此释放 */
    free(wide);
    free(bytes);
    CloseHandle(h);
    return err;
}

DWORD Doc_Save(const wchar_t *path, const wchar_t *text)
{
    DWORD err = ERROR_SUCCESS, written = 0;
    int chars = (int)wcslen(text), n = 0;
    char *bytes = NULL;

    if (chars > 0) {
        n = WideCharToMultiByte(CP_UTF8, 0, text, chars, NULL, 0, NULL, NULL);
        if (n == 0) return GetLastError();
        bytes = malloc((size_t)n);
        if (!bytes) return ERROR_OUTOFMEMORY;
        WideCharToMultiByte(CP_UTF8, 0, text, chars, bytes, n, NULL, NULL);
    }

    HANDLE h = CreateFileW(path, GENERIC_WRITE, 0, NULL,
                           CREATE_ALWAYS, FILE_ATTRIBUTE_NORMAL, NULL);
    if (h == INVALID_HANDLE_VALUE) { err = GetLastError(); free(bytes); return err; }

    if (n && !WriteFile(h, bytes, (DWORD)n, &written, NULL))
        err = GetLastError();
    else if (written != (DWORD)n)
        err = ERROR_WRITE_FAULT;

    CloseHandle(h);
    free(bytes);
    return err;
}

void Doc_Count(const wchar_t *text, size_t *chars, size_t *lines)
{
    size_t c = 0, l = 1;
    for (; *text; text++) {
        if (*text == L'\n') l++;
        else if (*text != L'\r' && !(*text >= 0xDC00 && *text <= 0xDFFF)) c++;
        /* 跳过低代理项,使一个代理对只计 1 个字符 */
    }
    *chars = c;
    *lines = l;
}
```

反面写法:

```c
case IDM_SAVE:
    /* 在这里直接取编辑框文本、转码、CreateFile、WriteFile、弹窗……
       上百行挤在 switch 里,无法测试也无法复用 */
```

### 16.1.5 多窗口管理

| 类型 | 创建 | 关闭 | 特点 |
|---|---|---|---|
| 多个主窗口 | `CreateWindowExW` | `DestroyWindow` | 最后一个关闭时才 `PostQuitMessage` |
| 模态对话框 | `DialogBoxParamW` | `EndDialog` | 父窗口被禁用,函数返回才继续 |
| 无模式对话框 | `CreateDialogParamW` | `DestroyWindow` | 需要 `IsDialogMessageW` |

MiniPad 中:`Ctrl+N` 新建窗口(靠 `g_windowCount` 计数);"设置"是模态;"字数统计"是无模式。

已知简化:所有窗口共享同一份注册表设置,但在一个窗口改字号不会立刻刷新其他窗口;注销时未保存内容的处理也只是最基本的询问。

---

## 16.2 常见应用功能

### 16.2.1 文本编辑器

核心是一个多行 `EDIT` 控件:

| 需求 | 做法 |
|---|---|
| 随窗口缩放 | `WM_SIZE` 中 `MoveWindow` |
| 解除默认长度限制 | `EM_SETLIMITTEXT` |
| 是否修改过 | `EM_GETMODIFY` / `EM_SETMODIFY` |
| 剪切/复制/粘贴 | `WM_CUT` / `WM_COPY` / `WM_PASTE` |
| 撤销 | `EM_UNDO`(只有一级) |
| 打开/保存对话框 | `GetOpenFileNameW` / `GetSaveFileNameW` |

限制与改进方向:

- 只支持 UTF-8;GBK(ANSI)文件会报错 1113(无法映射的字符)。
- 文件中含 `\0` 时其后内容不显示。
- `CREATE_ALWAYS` 会先清空原文件,写到一半失败会丢数据。正式软件应先写临时文件,再用 `ReplaceFileW` 或 `MoveFileExW` 替换。
- 需要多级撤销、富文本时考虑 RichEdit 或 Scintilla。

### 16.2.2 文件浏览器

用 `ListView`(报表视图)+ `FindFirstFileW`。双击目录进入,双击文件用 `ShellExecuteW` 打开。

`demos/browser.c`

```c
#include <windows.h>
#include <commctrl.h>
#include <shellapi.h>
#include <shlobj.h>
#include <wchar.h>

#define ID_PATH 1
#define ID_UP   2
#define ID_LIST 3

static wchar_t g_dir[MAX_PATH];
static HWND g_list, g_path;

static void SetCell(int row, int col, wchar_t *text)
{
    ListView_SetItemText(g_list, row, col, text);
}

static BOOL Join(wchar_t *out, size_t cap, const wchar_t *dir, const wchar_t *name)
{
    size_t n = wcslen(dir);
    const wchar_t *sep = (n && dir[n - 1] == L'\\') ? L"" : L"\\";
    int r = _snwprintf(out, cap, L"%ls%ls%ls", dir, sep, name);
    return r >= 0 && (size_t)r < cap;       /* 截断则视为失败 */
}

static void Fill(HWND hwnd)
{
    wchar_t pattern[MAX_PATH];
    if (!Join(pattern, MAX_PATH, g_dir, L"*")) return;

    WIN32_FIND_DATAW fd;
    HANDLE h = FindFirstFileW(pattern, &fd);
    if (h == INVALID_HANDLE_VALUE) {
        MessageBoxW(hwnd, L"无法读取该目录", g_dir, MB_ICONWARNING);
        return;
    }

    SetWindowTextW(g_path, g_dir);
    SendMessageW(g_list, WM_SETREDRAW, FALSE, 0);
    ListView_DeleteAllItems(g_list);
    int row = 0;
    do {
        if (!wcscmp(fd.cFileName, L".") || !wcscmp(fd.cFileName, L"..")) continue;
        BOOL isDir = (fd.dwFileAttributes & FILE_ATTRIBUTE_DIRECTORY) != 0;

        LVITEMW item = {0};
        item.mask = LVIF_TEXT | LVIF_PARAM;
        item.iItem = row;
        item.pszText = fd.cFileName;
        item.lParam = isDir;
        ListView_InsertItem(g_list, &item);

        wchar_t size[32] = L"";
        if (!isDir) {
            ULONGLONG bytes = ((ULONGLONG)fd.nFileSizeHigh << 32) | fd.nFileSizeLow;
            _snwprintf(size, 31, L"%llu KB", (unsigned long long)((bytes + 1023) / 1024));
        }
        SetCell(row, 1, isDir ? L"文件夹" : L"文件");
        SetCell(row, 2, size);
        row++;
    } while (FindNextFileW(h, &fd));
    FindClose(h);                       /* 查找句柄用 FindClose */
    SendMessageW(g_list, WM_SETREDRAW, TRUE, 0);
    InvalidateRect(g_list, NULL, TRUE);
}

static void Open(HWND hwnd, int row)
{
    wchar_t name[MAX_PATH], full[MAX_PATH];
    LVITEMW item = {0};
    item.mask = LVIF_TEXT | LVIF_PARAM;
    item.iItem = row;
    item.pszText = name;
    item.cchTextMax = MAX_PATH;
    if (!ListView_GetItem(g_list, &item)) return;
    if (!Join(full, MAX_PATH, g_dir, item.pszText)) return;

    if (item.lParam) {                  /* 目录:进入 */
        lstrcpynW(g_dir, full, MAX_PATH);
        Fill(hwnd);
    } else {                            /* 文件:用关联程序打开 */
        HINSTANCE r = ShellExecuteW(hwnd, L"open", full, NULL, g_dir, SW_SHOWNORMAL);
        if ((INT_PTR)r <= 32)
            MessageBoxW(hwnd, L"无法打开", full, MB_ICONWARNING);
    }
}

static void Up(HWND hwnd)
{
    wchar_t *p = wcsrchr(g_dir, L'\\');
    if (!p || p[1] == L'\0') return;    /* 已在根目录 */
    if (p == g_dir + 2) p[1] = L'\0';   /* 保留 "C:\" */
    else                *p = L'\0';
    Fill(hwnd);
}

static LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wp, LPARAM lp)
{
    switch (msg) {
    case WM_CREATE: {
        HINSTANCE hi = ((CREATESTRUCTW *)lp)->hInstance;
        CreateWindowExW(0, L"BUTTON", L"上级", WS_CHILD | WS_VISIBLE,
            4, 4, 60, 24, hwnd, (HMENU)ID_UP, hi, NULL);
        g_path = CreateWindowExW(WS_EX_CLIENTEDGE, L"EDIT", L"",
            WS_CHILD | WS_VISIBLE | ES_READONLY | ES_AUTOHSCROLL,
            70, 4, 100, 24, hwnd, (HMENU)ID_PATH, hi, NULL);
        g_list = CreateWindowExW(0, WC_LISTVIEWW, L"",
            WS_CHILD | WS_VISIBLE | LVS_REPORT | LVS_SINGLESEL,
            0, 32, 0, 0, hwnd, (HMENU)ID_LIST, hi, NULL);

        const wchar_t *titles[] = { L"名称", L"类型", L"大小" };
        const int widths[] = { 320, 80, 100 };
        for (int i = 0; i < 3; i++) {
            LVCOLUMNW col = {0};
            col.mask = LVCF_TEXT | LVCF_WIDTH;
            col.pszText = (LPWSTR)titles[i];
            col.cx = widths[i];
            ListView_InsertColumn(g_list, i, &col);
        }

        PWSTR docs = NULL;
        if (SUCCEEDED(SHGetKnownFolderPath(&FOLDERID_Documents, 0, NULL, &docs)))
            lstrcpynW(g_dir, docs, MAX_PATH);
        else
            lstrcpynW(g_dir, L"C:\\", MAX_PATH);
        CoTaskMemFree(docs);            /* 成功失败都应调用 */
        Fill(hwnd);
        return 0;
    }
    case WM_SIZE:
        MoveWindow(g_path, 70, 4, LOWORD(lp) - 74, 24, TRUE);
        MoveWindow(g_list, 0, 32, LOWORD(lp), HIWORD(lp) - 32, TRUE);
        return 0;
    case WM_COMMAND:
        if (LOWORD(wp) == ID_UP) Up(hwnd);
        return 0;
    case WM_NOTIFY: {
        NMHDR *nm = (NMHDR *)lp;
        if (nm->idFrom == ID_LIST && nm->code == NM_DBLCLK) {
            int row = ((NMITEMACTIVATE *)lp)->iItem;
            if (row >= 0) Open(hwnd, row);
        }
        return 0;
    }
    case WM_DESTROY:
        PostQuitMessage(0);
        return 0;
    }
    return DefWindowProcW(hwnd, msg, wp, lp);
}

int WINAPI wWinMain(HINSTANCE hi, HINSTANCE prev, PWSTR cmd, int show)
{
    (void)prev; (void)cmd;
    INITCOMMONCONTROLSEX icc = { sizeof icc, ICC_LISTVIEW_CLASSES };
    InitCommonControlsEx(&icc);

    WNDCLASSW wc = {0};
    wc.lpfnWndProc = WndProc;
    wc.hInstance = hi;
    wc.hCursor = LoadCursorW(NULL, (LPCWSTR)IDC_ARROW);
    wc.hbrBackground = (HBRUSH)(COLOR_BTNFACE + 1);
    wc.lpszClassName = L"Browser";
    if (!RegisterClassW(&wc)) return 1;
    HWND hwnd = CreateWindowExW(0, L"Browser", L"文件浏览器", WS_OVERLAPPEDWINDOW,
        CW_USEDEFAULT, CW_USEDEFAULT, 560, 420, NULL, NULL, hi, NULL);
    if (!hwnd) return 1;
    ShowWindow(hwnd, show);

    MSG msg;
    while (GetMessageW(&msg, NULL, 0, 0) > 0) {
        TranslateMessage(&msg);
        DispatchMessageW(&msg);
    }
    return (int)msg.wParam;
}
```

要点:

- `WM_SETREDRAW` 关闭重绘,批量插入完再打开,避免闪烁。
- 本例用 `MAX_PATH` 缓冲区,超长路径会被忽略。
- 大目录会卡界面,应放到工作线程(第 13 章的做法:线程里枚举,用 `PostMessageW` 回传)。
- 可扩展:排序(`LVN_COLUMNCLICK`)、系统图标(`SHGetFileInfoW`)。

### 16.2.3 简单计算器

关键是把**状态机**和界面分开。

`demos/calc_core.h`

```c
#ifndef CALC_CORE_H
#define CALC_CORE_H

/* 计算器状态机:纯 C,不包含 windows.h,可单独做单元测试 */
typedef struct {
    double acc;          /* 左操作数 */
    char   entry[32];    /* 正在输入/显示的文本 */
    char   op;           /* 待执行的运算符,0 表示没有 */
    int    fresh;        /* 下一个数字是否开始新输入 */
    int    error;
} Calc;

void        Calc_Reset(Calc *c);
void        Calc_Press(Calc *c, char key);  /* 0-9 . + - * / = C */
const char *Calc_Display(const Calc *c);

#endif
```

`demos/calc_core.c`

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "calc_core.h"

void Calc_Reset(Calc *c)
{
    memset(c, 0, sizeof *c);
    strcpy(c->entry, "0");
    c->fresh = 1;
}

static void Apply(Calc *c)
{
    double rhs = atof(c->entry);
    switch (c->op) {
    case '+': c->acc += rhs; break;
    case '-': c->acc -= rhs; break;
    case '*': c->acc *= rhs; break;
    case '/':
        if (rhs == 0.0) { c->error = 1; return; }
        c->acc /= rhs;
        break;
    default:  c->acc = rhs; break;
    }
    snprintf(c->entry, sizeof c->entry, "%.12g", c->acc);
}

void Calc_Press(Calc *c, char key)
{
    if (key == 'C') { Calc_Reset(c); return; }
    if (c->error) return;                      /* 出错后只接受 C */

    if ((key >= '0' && key <= '9') || key == '.') {
        if (c->fresh) { strcpy(c->entry, "0"); c->fresh = 0; }
        size_t n = strlen(c->entry);
        if (key == '.') {
            if (strchr(c->entry, '.')) return;
        } else if (strcmp(c->entry, "0") == 0) {
            n = 0;                             /* 去掉前导 0 */
        }
        if (n < 15) { c->entry[n] = key; c->entry[n + 1] = '\0'; }
    } else if (strchr("+-*/=", key) && key) {
        /* 连按两次运算符时,只替换运算符 */
        if (!c->fresh || key == '=') Apply(c);
        c->op = (key == '=') ? 0 : key;
        c->fresh = 1;
    }
}

const char *Calc_Display(const Calc *c)
{
    return c->error ? "除数不能为零" : c->entry;
}
```

单元测试(任意 C 编译器即可运行):

`demos/calc_test.c`

```c
#include <assert.h>
#include <stdio.h>
#include <string.h>
#include "calc_core.h"

static void Check(const char *keys, const char *expect)
{
    Calc c;
    Calc_Reset(&c);
    for (; *keys; keys++) Calc_Press(&c, *keys);
    printf("%-10s\n", Calc_Display(&c));
    assert(strcmp(Calc_Display(&c), expect) == 0);
}

int main(void)
{
    Check("12+30=", "42");
    Check("2+3*4=", "20");       /* 简单计算器按输入顺序计算 */
    Check("9+*2=", "18");
    Check("007.5.=", "7.5");
    Check("1/0=", "除数不能为零");
    Check("1/0=C5", "5");
    return 0;
}
```

```bash
gcc -Wall -Wextra -std=c11 calc_core.c calc_test.c -o calc_test && ./calc_test
```

界面只负责把按钮和键盘翻译成"按键字符":

`demos/calc_gui.c`

```c
#include <windows.h>
#include "calc_core.h"

#define ID_DISPLAY 100
#define ID_KEY     200           /* 按钮 ID = ID_KEY + 下标 */

static const char KEYS[] = "789/456*123-C0.+=";

static void Refresh(HWND hwnd, const Calc *c)
{
    wchar_t w[64];
    MultiByteToWideChar(CP_UTF8, 0, Calc_Display(c), -1, w, ARRAYSIZE(w));
    SetDlgItemTextW(hwnd, ID_DISPLAY, w);
}

static LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wp, LPARAM lp)
{
    static Calc calc;            /* 单窗口小程序,用 static 即可 */

    switch (msg) {
    case WM_CREATE: {
        HINSTANCE hi = ((CREATESTRUCTW *)lp)->hInstance;
        Calc_Reset(&calc);
        CreateWindowExW(WS_EX_CLIENTEDGE, L"STATIC", L"0",
            WS_CHILD | WS_VISIBLE | SS_RIGHT, 10, 10, 230, 30,
            hwnd, (HMENU)(INT_PTR)ID_DISPLAY, hi, NULL);
        for (int i = 0; KEYS[i]; i++) {
            wchar_t text[2] = { (wchar_t)KEYS[i], 0 };
            int w = (KEYS[i] == '=') ? 230 : 55;
            CreateWindowExW(0, L"BUTTON", text, WS_CHILD | WS_VISIBLE,
                10 + (i % 4) * 58, 50 + (i / 4) * 45, w, 40,
                hwnd, (HMENU)(INT_PTR)(ID_KEY + i), hi, NULL);
        }
        return 0;
    }
    case WM_COMMAND: {
        int i = LOWORD(wp) - ID_KEY;
        if (i >= 0 && i < (int)sizeof(KEYS) - 1) {
            Calc_Press(&calc, KEYS[i]);
            Refresh(hwnd, &calc);
            SetFocus(hwnd);      /* 焦点还给主窗口,以便继续接收键盘 */
        }
        return 0;
    }
    case WM_CHAR: {
        char k = (wp == L'\r') ? '=' : (wp == 27) ? 'C' : (wp < 128 ? (char)wp : 0);
        if (k) { Calc_Press(&calc, k); Refresh(hwnd, &calc); }
        return 0;
    }
    case WM_DESTROY:
        PostQuitMessage(0);
        return 0;
    }
    return DefWindowProcW(hwnd, msg, wp, lp);
}

int WINAPI wWinMain(HINSTANCE hi, HINSTANCE prev, PWSTR cmd, int show)
{
    (void)prev; (void)cmd;
    WNDCLASSW wc = {0};
    wc.lpfnWndProc = WndProc;
    wc.hInstance = hi;
    wc.hCursor = LoadCursorW(NULL, (LPCWSTR)IDC_ARROW);
    wc.hbrBackground = (HBRUSH)(COLOR_BTNFACE + 1);
    wc.lpszClassName = L"Calc";
    if (!RegisterClassW(&wc)) return 1;

    DWORD style = WS_OVERLAPPED | WS_CAPTION | WS_SYSMENU | WS_MINIMIZEBOX;
    RECT rc = { 0, 0, 250, 285 };           /* 想要的客户区大小 */
    AdjustWindowRect(&rc, style, FALSE);
    HWND hwnd = CreateWindowExW(0, L"Calc", L"计算器", style,
        CW_USEDEFAULT, CW_USEDEFAULT, rc.right - rc.left, rc.bottom - rc.top,
        NULL, NULL, hi, NULL);
    if (!hwnd) return 1;
    ShowWindow(hwnd, show);

    MSG msg;
    while (GetMessageW(&msg, NULL, 0, 0) > 0) {
        TranslateMessage(&msg);
        DispatchMessageW(&msg);
    }
    return (int)msg.wParam;
}
```

说明:按输入顺序计算(`2+3*4=` 得 20),没有运算符优先级;使用 `double`,存在常见的浮点精度限制。

### 16.2.4 图片查看器

`LoadImageW` 主要处理 BMP/图标/光标;要读 PNG、JPEG,C 语言项目可用 **WIC**(Windows Imaging Component)。

```text
工厂 → 解码器 → 帧 → 格式转换(32bpp PBGRA) → DIBSection → AlphaBlend
```

`demos/viewer.c`

```c
#define COBJMACROS              /* 在 C 中使用 COM 接口的辅助宏 */
#include <windows.h>
#include <commdlg.h>
#include <wincodec.h>

static HBITMAP g_bmp;
static UINT g_w, g_h;

/* 用 WIC 解码 PNG/JPEG/BMP/GIF(首帧),生成 32 位预乘 Alpha 位图 */
static HRESULT LoadImageFile(const wchar_t *path)
{
    IWICImagingFactory    *factory = NULL;
    IWICBitmapDecoder     *decoder = NULL;
    IWICBitmapFrameDecode *frame = NULL;
    IWICFormatConverter   *conv = NULL;
    HBITMAP bmp = NULL;
    void *bits = NULL;
    UINT w = 0, h = 0;

    HRESULT hr = CoCreateInstance(&CLSID_WICImagingFactory, NULL,
        CLSCTX_INPROC_SERVER, &IID_IWICImagingFactory, (void **)&factory);
    if (FAILED(hr)) goto done;
    hr = IWICImagingFactory_CreateDecoderFromFilename(factory, path, NULL,
        GENERIC_READ, WICDecodeMetadataCacheOnDemand, &decoder);
    if (FAILED(hr)) goto done;
    hr = IWICBitmapDecoder_GetFrame(decoder, 0, &frame);
    if (FAILED(hr)) goto done;
    hr = IWICImagingFactory_CreateFormatConverter(factory, &conv);
    if (FAILED(hr)) goto done;
    hr = IWICFormatConverter_Initialize(conv, (IWICBitmapSource *)frame,
        &GUID_WICPixelFormat32bppPBGRA, WICBitmapDitherTypeNone, NULL, 0.0,
        WICBitmapPaletteTypeCustom);
    if (FAILED(hr)) goto done;
    hr = IWICFormatConverter_GetSize(conv, &w, &h);
    if (FAILED(hr)) goto done;
    if (!w || !h || w > 16384 || h > 16384) { hr = E_FAIL; goto done; }

    BITMAPINFO bi = {0};
    bi.bmiHeader.biSize = sizeof(BITMAPINFOHEADER);
    bi.bmiHeader.biWidth = (LONG)w;
    bi.bmiHeader.biHeight = -(LONG)h;           /* 负值 = 自上而下 */
    bi.bmiHeader.biPlanes = 1;
    bi.bmiHeader.biBitCount = 32;
    bi.bmiHeader.biCompression = BI_RGB;
    bmp = CreateDIBSection(NULL, &bi, DIB_RGB_COLORS, &bits, NULL, 0);
    if (!bmp) { hr = E_OUTOFMEMORY; goto done; }

    hr = IWICFormatConverter_CopyPixels(conv, NULL, w * 4, w * 4 * h, bits);
    if (FAILED(hr)) goto done;

    if (g_bmp) DeleteObject(g_bmp);             /* 全部成功后才替换旧图 */
    g_bmp = bmp; g_w = w; g_h = h;
    bmp = NULL;

done:
    if (bmp) DeleteObject(bmp);
    if (conv) IWICFormatConverter_Release(conv);
    if (frame) IWICBitmapFrameDecode_Release(frame);
    if (decoder) IWICBitmapDecoder_Release(decoder);
    if (factory) IWICImagingFactory_Release(factory);
    return hr;
}

static void Paint(HWND hwnd)
{
    PAINTSTRUCT ps;
    HDC dc = BeginPaint(hwnd, &ps);
    if (g_bmp) {
        RECT rc;
        GetClientRect(hwnd, &rc);
        /* 等比缩放并居中 */
        double sx = (double)rc.right / g_w, sy = (double)rc.bottom / g_h;
        double s = sx < sy ? sx : sy;
        if (s > 1.0) s = 1.0;                   /* 小图不放大 */
        int w = (int)(g_w * s), h = (int)(g_h * s);

        HDC mem = CreateCompatibleDC(dc);
        if (mem) {
            HGDIOBJ old = SelectObject(mem, g_bmp);
            BLENDFUNCTION bf = { AC_SRC_OVER, 0, 255, AC_SRC_ALPHA };
            AlphaBlend(dc, (rc.right - w) / 2, (rc.bottom - h) / 2, w, h,
                       mem, 0, 0, (int)g_w, (int)g_h, bf);
            SelectObject(mem, old);
            DeleteDC(mem);
        }
    }
    EndPaint(hwnd, &ps);
}

static void OpenImage(HWND hwnd)
{
    wchar_t path[MAX_PATH] = L"";
    OPENFILENAMEW ofn = {0};
    ofn.lStructSize = sizeof ofn;
    ofn.hwndOwner = hwnd;
    ofn.lpstrFilter = L"图片\0*.png;*.jpg;*.jpeg;*.bmp;*.gif\0";
    ofn.lpstrFile = path;
    ofn.nMaxFile = MAX_PATH;
    ofn.Flags = OFN_FILEMUSTEXIST;
    if (!GetOpenFileNameW(&ofn)) return;

    if (FAILED(LoadImageFile(path)))
        MessageBoxW(hwnd, L"无法加载图片", path, MB_ICONERROR);
    InvalidateRect(hwnd, NULL, TRUE);
}

static LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wp, LPARAM lp)
{
    switch (msg) {
    case WM_LBUTTONDBLCLK: OpenImage(hwnd); return 0;
    case WM_SIZE:  InvalidateRect(hwnd, NULL, TRUE); return 0;
    case WM_PAINT: Paint(hwnd); return 0;
    case WM_DESTROY:
        if (g_bmp) DeleteObject(g_bmp);
        PostQuitMessage(0);
        return 0;
    }
    return DefWindowProcW(hwnd, msg, wp, lp);
}

int WINAPI wWinMain(HINSTANCE hi, HINSTANCE prev, PWSTR cmd, int show)
{
    (void)prev; (void)cmd;
    HRESULT hr = CoInitializeEx(NULL, COINIT_APARTMENTTHREADED);
    if (FAILED(hr)) return 1;

    WNDCLASSW wc = {0};
    wc.style = CS_DBLCLKS;                      /* 否则收不到双击 */
    wc.lpfnWndProc = WndProc;
    wc.hInstance = hi;
    wc.hCursor = LoadCursorW(NULL, (LPCWSTR)IDC_ARROW);
    wc.hbrBackground = (HBRUSH)GetStockObject(DKGRAY_BRUSH);
    wc.lpszClassName = L"Viewer";

    MSG msg = {0};
    if (RegisterClassW(&wc)) {
        HWND hwnd = CreateWindowExW(0, L"Viewer", L"图片查看器(双击打开)",
            WS_OVERLAPPEDWINDOW, CW_USEDEFAULT, CW_USEDEFAULT, 640, 480,
            NULL, NULL, hi, NULL);
        if (hwnd) {
            ShowWindow(hwnd, show);
            while (GetMessageW(&msg, NULL, 0, 0) > 0) {
                TranslateMessage(&msg);
                DispatchMessageW(&msg);
            }
        }
    }
    CoUninitialize();
    return (int)msg.wParam;
}
```

要点:

- C 里调用 COM 要定义 `COBJMACROS`,用 `接口_方法(对象, ...)` 形式。
- 每个拿到的接口都要 `Release`。
- 需链接 `windowscodecs`、`ole32`、`uuid`、`msimg32`。
- GIF 只显示第一帧。

### 16.2.5 设置窗口

流程:**读设置 → 填控件 → 用户确定 → 校验 → 写回结构体 → 保存 → 应用**。取消时什么都不改。见 `mainwnd.c` 的 `SettingsProc`。

对话框资源在 `app.rc` 中(见 16.3.7)。注意:

- 结构体指针经 `DialogBoxParamW` 传入,用 `DWLP_USER` 保存。
- 对话框过程返回 `TRUE/FALSE`,**不要**调用 `DefWindowProcW`。
- 设置项很多时可用属性页 `PropertySheetW`。

### 16.2.6 多页面界面

`Tab` 控件只画标签,页面内容要自己显示和隐藏。

`demos/pages.c`

```c
#include <windows.h>
#include <commctrl.h>

#define ID_TAB 1
#define PAGE_COUNT 3

static HWND g_tab, g_pages[PAGE_COUNT];

/* 让页面容器填满 Tab 的显示区域 */
static void Layout(HWND hwnd)
{
    RECT rc;
    GetClientRect(hwnd, &rc);
    MoveWindow(g_tab, 0, 0, rc.right, rc.bottom, TRUE);
    TabCtrl_AdjustRect(g_tab, FALSE, &rc);
    for (int i = 0; i < PAGE_COUNT; i++)
        SetWindowPos(g_pages[i], HWND_TOP, rc.left, rc.top,
                     rc.right - rc.left, rc.bottom - rc.top, SWP_NOACTIVATE);
}

static void ShowPage(int index)
{
    for (int i = 0; i < PAGE_COUNT; i++)
        ShowWindow(g_pages[i], i == index ? SW_SHOW : SW_HIDE);
}

static LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wp, LPARAM lp)
{
    switch (msg) {
    case WM_CREATE: {
        HINSTANCE hi = ((CREATESTRUCTW *)lp)->hInstance;
        const wchar_t *names[PAGE_COUNT] = { L"常规", L"外观", L"关于" };
        const wchar_t *texts[PAGE_COUNT] =
            { L"这里放常规选项", L"这里放外观选项", L"版本 1.0" };

        g_tab = CreateWindowExW(0, WC_TABCONTROLW, L"",
            WS_CHILD | WS_VISIBLE | WS_CLIPSIBLINGS,
            0, 0, 0, 0, hwnd, (HMENU)ID_TAB, hi, NULL);
        for (int i = 0; i < PAGE_COUNT; i++) {
            TCITEMW item = {0};
            item.mask = TCIF_TEXT;
            item.pszText = (LPWSTR)names[i];
            TabCtrl_InsertItem(g_tab, i, &item);
            g_pages[i] = CreateWindowExW(0, L"STATIC", texts[i],
                WS_CHILD | SS_CENTER, 0, 0, 0, 0, hwnd, NULL, hi, NULL);
        }
        ShowPage(0);
        return 0;
    }
    case WM_SIZE: Layout(hwnd); return 0;
    case WM_NOTIFY: {
        NMHDR *nm = (NMHDR *)lp;
        if (nm->idFrom == ID_TAB && nm->code == TCN_SELCHANGE)
            ShowPage(TabCtrl_GetCurSel(g_tab));
        return 0;
    }
    case WM_DESTROY: PostQuitMessage(0); return 0;
    }
    return DefWindowProcW(hwnd, msg, wp, lp);
}

int WINAPI wWinMain(HINSTANCE hi, HINSTANCE prev, PWSTR cmd, int show)
{
    (void)prev; (void)cmd;
    INITCOMMONCONTROLSEX icc = { sizeof icc, ICC_TAB_CLASSES };
    InitCommonControlsEx(&icc);

    WNDCLASSW wc = {0};
    wc.lpfnWndProc = WndProc;
    wc.hInstance = hi;
    wc.hCursor = LoadCursorW(NULL, (LPCWSTR)IDC_ARROW);
    wc.hbrBackground = (HBRUSH)(COLOR_BTNFACE + 1);
    wc.lpszClassName = L"Pages";
    if (!RegisterClassW(&wc)) return 1;
    HWND hwnd = CreateWindowExW(0, L"Pages", L"多页面界面", WS_OVERLAPPEDWINDOW,
        CW_USEDEFAULT, CW_USEDEFAULT, 420, 280, NULL, NULL, hi, NULL);
    if (!hwnd) return 1;
    ShowWindow(hwnd, show);

    MSG msg;
    while (GetMessageW(&msg, NULL, 0, 0) > 0) {
        if (IsDialogMessageW(hwnd, &msg)) continue;
        TranslateMessage(&msg);
        DispatchMessageW(&msg);
    }
    return (int)msg.wParam;
}
```

要点:

- `TabCtrl_AdjustRect(tab, FALSE, &rc)` 把控件矩形换算成页面显示区域。
- 页面含多个控件时,通常每页做一个子对话框(`DS_CONTROL | WS_CHILD`),父窗口只需切换子对话框。
- 本例页面是静态文本;若页面换成自定义容器并放按钮,容器需要把 `WM_COMMAND` / `WM_NOTIFY` 转发给主窗口。

### 编译这些小程序

MSVC("Developer PowerShell for VS",在 `demos` 目录,命令未经实测):

```powershell
$f = "/utf-8","/W4","/DUNICODE","/D_UNICODE","/D_CRT_SECURE_NO_WARNINGS"
$l = "/link","/SUBSYSTEM:WINDOWS","user32.lib","gdi32.lib","comctl32.lib","comdlg32.lib","shell32.lib","ole32.lib","uuid.lib","windowscodecs.lib","msimg32.lib"
cl @f calc_gui.c calc_core.c /Fe:calc.exe @l
cl @f browser.c /Fe:browser.exe @l
cl @f viewer.c  /Fe:viewer.exe  @l
cl @f pages.c   /Fe:pages.exe   @l
```

MinGW:

```bash
gcc -municode -mwindows -DUNICODE -D_UNICODE calc_gui.c calc_core.c -o calc.exe
gcc -municode -mwindows -DUNICODE -D_UNICODE browser.c -o browser.exe -lcomctl32 -lshell32 -lole32 -luuid
gcc -municode -mwindows -DUNICODE -D_UNICODE viewer.c -o viewer.exe -lcomdlg32 -lwindowscodecs -lole32 -luuid -lmsimg32
gcc -municode -mwindows -DUNICODE -D_UNICODE pages.c -o pages.exe -lcomctl32
```

---

## 16.3 Windows 系统集成

### 16.3.1 文件系统 API

| 功能 | 函数 |
|---|---|
| 打开/创建 | `CreateFileW` |
| 读/写/大小 | `ReadFile` / `WriteFile` / `GetFileSizeEx` |
| 遍历 | `FindFirstFileW` / `FindNextFileW` / `FindClose` |
| 复制/移动/删除 | `CopyFileW` / `MoveFileExW` / `DeleteFileW` |
| 目录 | `CreateDirectoryW` / `RemoveDirectoryW`(仅空目录) |
| 属性 | `GetFileAttributesW` |
| 已知文件夹 | `SHGetKnownFolderPath` |

在用户数据目录下安全地建立自己的文件夹:

```c
#include <windows.h>
#include <shlobj.h>
#include <wchar.h>

BOOL GetAppDataDir(wchar_t *out, size_t cap)
{
    PWSTR base = NULL;
    BOOL ok = FALSE;
    if (SUCCEEDED(SHGetKnownFolderPath(&FOLDERID_LocalAppData, 0, NULL, &base))) {
        int n = _snwprintf(out, cap, L"%ls\\MiniPad", base);
        if (n > 0 && (size_t)n < cap)
            ok = CreateDirectoryW(out, NULL) ||
                 GetLastError() == ERROR_ALREADY_EXISTS;
    }
    CoTaskMemFree(base);
    return ok;
}
/* 链接 shell32、ole32、uuid */
```

(此片段未单独编译。)不要往 `Program Files` 写用户数据,普通权限下没有写入权限。

### 16.3.2 注册表基础

```text
根键(HKEY_CURRENT_USER) → 子键(Software\公司\产品) → 值(名称, 类型, 数据)
```

常见类型:`REG_DWORD`、`REG_SZ`、`REG_BINARY`。

`minipad/settings.h`

```c
#ifndef SETTINGS_H
#define SETTINGS_H
#include <windows.h>

typedef struct {
    DWORD fontSize;
    DWORD minimizeToTray;
} Settings;

void    Settings_Load(Settings *s);
LSTATUS Settings_Save(const Settings *s);

#endif
```

`minipad/settings.c`

```c
#include "settings.h"

#define KEY_PATH L"Software\\ExampleCompany\\MiniPad"

static DWORD ReadDword(const wchar_t *name, DWORD fallback)
{
    DWORD value = 0, size = sizeof value;
    LSTATUS s = RegGetValueW(HKEY_CURRENT_USER, KEY_PATH, name,
                             RRF_RT_REG_DWORD, NULL, &value, &size);
    return s == ERROR_SUCCESS ? value : fallback;
}

void Settings_Load(Settings *s)
{
    s->fontSize = ReadDword(L"FontSize", 12);
    if (s->fontSize < 8 || s->fontSize > 72) s->fontSize = 12; /* 外部数据要校验 */
    s->minimizeToTray = ReadDword(L"MinimizeToTray", 0) != 0;
}

LSTATUS Settings_Save(const Settings *s)
{
    HKEY key;
    /* 注册表函数直接返回错误码,不要用 GetLastError */
    LSTATUS st = RegCreateKeyExW(HKEY_CURRENT_USER, KEY_PATH, 0, NULL, 0,
                                 KEY_SET_VALUE, NULL, &key, NULL);
    if (st != ERROR_SUCCESS) return st;

    st = RegSetValueExW(key, L"FontSize", 0, REG_DWORD,
                        (const BYTE *)&s->fontSize, sizeof(DWORD));
    if (st == ERROR_SUCCESS)
        st = RegSetValueExW(key, L"MinimizeToTray", 0, REG_DWORD,
                            (const BYTE *)&s->minimizeToTray, sizeof(DWORD));
    RegCloseKey(key);
    return st;
}
```

要点:

- 用户设置写 `HKCU`;写 `HKLM` 通常需要管理员权限。
- 读字符串优先用 `RegGetValueW`,它保证结果以 `\0` 结尾;长度参数单位是**字节**。
- 写字符串时数据长度要包含结尾 `\0`:`(wcslen(s) + 1) * sizeof(wchar_t)`。
- 读出的值要校验范围。
- 可用 `regedit` 查看结果。

### 16.3.3 剪贴板操作

`minipad/shellutil.h`

```c
#ifndef SHELLUTIL_H
#define SHELLUTIL_H
#include <windows.h>

#define WM_APP_TRAY (WM_APP + 1)

BOOL Clip_SetText(HWND owner, const wchar_t *text);
BOOL Tray_Add(HWND hwnd, HICON icon, const wchar_t *tip);
void Tray_Remove(HWND hwnd);
void Tray_Notify(HWND hwnd, const wchar_t *title, const wchar_t *text);

#endif
```

`minipad/shellutil.c`

```c
#include <string.h>
#include <wchar.h>
#include "shellutil.h"
#include <shellapi.h>

#define TRAY_ID 1

BOOL Clip_SetText(HWND owner, const wchar_t *text)
{
    size_t bytes = (wcslen(text) + 1) * sizeof(wchar_t);
    HGLOBAL mem = GlobalAlloc(GMEM_MOVEABLE, bytes);
    if (!mem) return FALSE;

    void *p = GlobalLock(mem);
    if (!p) { GlobalFree(mem); return FALSE; }
    memcpy(p, text, bytes);
    GlobalUnlock(mem);

    if (!OpenClipboard(owner)) { GlobalFree(mem); return FALSE; }
    BOOL ok = EmptyClipboard() && SetClipboardData(CF_UNICODETEXT, mem) != NULL;
    CloseClipboard();

    if (!ok) GlobalFree(mem);   /* 成功后内存归系统,绝不能再释放 */
    return ok;
}

static void InitNid(NOTIFYICONDATAW *nid, HWND hwnd)
{
    memset(nid, 0, sizeof *nid);
    nid->cbSize = sizeof *nid;
    nid->hWnd = hwnd;
    nid->uID = TRAY_ID;
}

BOOL Tray_Add(HWND hwnd, HICON icon, const wchar_t *tip)
{
    NOTIFYICONDATAW nid;
    InitNid(&nid, hwnd);
    nid.uFlags = NIF_MESSAGE | NIF_ICON | NIF_TIP;
    nid.uCallbackMessage = WM_APP_TRAY;
    nid.hIcon = icon;
    lstrcpynW(nid.szTip, tip, ARRAYSIZE(nid.szTip));
    return Shell_NotifyIconW(NIM_ADD, &nid);
}

void Tray_Remove(HWND hwnd)
{
    NOTIFYICONDATAW nid;
    InitNid(&nid, hwnd);
    Shell_NotifyIconW(NIM_DELETE, &nid);
}

void Tray_Notify(HWND hwnd, const wchar_t *title, const wchar_t *text)
{
    NOTIFYICONDATAW nid;
    InitNid(&nid, hwnd);
    nid.uFlags = NIF_INFO;
    nid.dwInfoFlags = NIIF_INFO;
    lstrcpynW(nid.szInfoTitle, title, ARRAYSIZE(nid.szInfoTitle));
    lstrcpynW(nid.szInfo, text, ARRAYSIZE(nid.szInfo));
    Shell_NotifyIconW(NIM_MODIFY, &nid);
}
```

写入流程:`GlobalAlloc(GMEM_MOVEABLE)` → 拷贝 → `OpenClipboard` → `EmptyClipboard` → `SetClipboardData` → `CloseClipboard`。

读取示例:

```c
wchar_t *Clip_GetText(HWND owner)      /* 返回值由调用者 free */
{
    wchar_t *copy = NULL;
    if (!OpenClipboard(owner)) return NULL;
    HANDLE h = GetClipboardData(CF_UNICODETEXT);
    if (h) {
        const wchar_t *p = GlobalLock(h);
        if (p) {
            copy = _wcsdup(p);
            GlobalUnlock(h);
        }
    }
    CloseClipboard();                  /* 句柄归剪贴板所有,不要 GlobalFree */
    return copy;
}
```

`OpenClipboard` 可能因其他程序正在占用而失败,属正常情况,不要假设一定成功。

### 16.3.4 拖放操作

```text
DragAcceptFiles(hwnd, TRUE)
  → WM_DROPFILES(wParam = HDROP)
  → DragQueryFileW
  → DragFinish
```

拖入多个文件的写法:

```c
UINT count = DragQueryFileW(drop, 0xFFFFFFFF, NULL, 0);
for (UINT i = 0; i < count; i++) {
    wchar_t path[MAX_PATH];
    if (DragQueryFileW(drop, i, path, MAX_PATH)) {
        /* 处理 path */
    }
}
DragFinish(drop);
```

注意:以管理员身份运行的程序,默认收不到来自普通权限资源管理器的拖放(UIPI 限制)。拖放文本或向外拖出需要 OLE 接口 `IDropTarget` / `IDropSource`。

### 16.3.5 系统托盘图标

用 `Shell_NotifyIconW`:

| 操作 | 含义 |
|---|---|
| `NIM_ADD` | 添加 |
| `NIM_MODIFY` | 修改(含弹出通知) |
| `NIM_DELETE` | 删除 |

必须处理的细节(代码见 `shellutil.c` 和 `mainwnd.c`):

1. 退出时 `NIM_DELETE`,否则残留"幽灵图标"。
2. 弹右键菜单前 `SetForegroundWindow`,之后 `PostMessageW(WM_NULL)`,否则菜单点别处不消失。
3. 资源管理器重启后会广播 `TaskbarCreated` 消息,需重新添加图标。
4. 本例未设置 `NOTIFYICON_VERSION_4`,所以回调中 `lParam` 直接是鼠标消息;启用版本 4 后参数含义不同。

### 16.3.6 Windows 通知基础

最简单的方式是托盘气泡:`uFlags = NIF_INFO`,填 `szInfoTitle` 和 `szInfo`。Windows 10 及以后通常以系统通知横幅样式显示。

- 是否显示受用户通知设置、专注模式等影响,**不能当作可靠的提示手段**。
- 带按钮、图片的现代 Toast 通知需要 WinRT API,并涉及应用标识(AppUserModelID)配置,纯 C 实现较繁琐。本章不提供代码。

### 16.3.7 程序图标与版本信息

`minipad/resource.h`

```c
#define IDI_APP          100
#define IDR_MAINMENU     101
#define IDR_ACCEL        102
#define IDD_SETTINGS     103
#define IDD_STATS        104
#define IDR_TRAYMENU     105

#define IDC_EDIT        1001
#define IDC_FONTSIZE    1002
#define IDC_TOTRAY      1003
#define IDC_STATTEXT    1004

#define IDM_NEWWINDOW  40001
#define IDM_OPEN       40002
#define IDM_SAVE       40003
#define IDM_SAVEAS     40004
#define IDM_EXIT       40005
#define IDM_UNDO       40006
#define IDM_CUT        40007
#define IDM_COPY       40008
#define IDM_PASTE      40009
#define IDM_SELALL     40010
#define IDM_COPYPATH   40011
#define IDM_SETTINGS   40012
#define IDM_STATS      40013
#define IDM_TRAYSHOW   40014
#define IDM_TRAYEXIT   40015
```

`minipad/app.rc`

```rc
// MiniPad 资源脚本(UTF-8)
#pragma code_page(65001)
#include <windows.h>
#include "resource.h"

IDI_APP ICON "app.ico"
1 RT_MANIFEST "app.manifest"

IDR_MAINMENU MENU
BEGIN
    POPUP "文件(&F)"
    BEGIN
        MENUITEM "新建窗口(&N)\tCtrl+N", IDM_NEWWINDOW
        MENUITEM "打开(&O)...\tCtrl+O",  IDM_OPEN
        MENUITEM "保存(&S)\tCtrl+S",     IDM_SAVE
        MENUITEM "另存为(&A)...",         IDM_SAVEAS
        MENUITEM SEPARATOR
        MENUITEM "退出(&X)",              IDM_EXIT
    END
    POPUP "编辑(&E)"
    BEGIN
        MENUITEM "撤销(&U)\tCtrl+Z",      IDM_UNDO
        MENUITEM SEPARATOR
        MENUITEM "剪切(&T)\tCtrl+X",      IDM_CUT
        MENUITEM "复制(&C)\tCtrl+C",      IDM_COPY
        MENUITEM "粘贴(&P)\tCtrl+V",      IDM_PASTE
        MENUITEM "全选(&A)\tCtrl+A",      IDM_SELALL
        MENUITEM SEPARATOR
        MENUITEM "复制文件路径",          IDM_COPYPATH
    END
    POPUP "工具(&T)"
    BEGIN
        MENUITEM "字数统计(&W)",          IDM_STATS
        MENUITEM "设置(&S)...",           IDM_SETTINGS
    END
END

IDR_TRAYMENU MENU
BEGIN
    POPUP "tray"
    BEGIN
        MENUITEM "显示窗口", IDM_TRAYSHOW
        MENUITEM "退出",     IDM_TRAYEXIT
    END
END

IDR_ACCEL ACCELERATORS
BEGIN
    "N", IDM_NEWWINDOW, VIRTKEY, CONTROL
    "O", IDM_OPEN,      VIRTKEY, CONTROL
    "S", IDM_SAVE,      VIRTKEY, CONTROL
    "A", IDM_SELALL,    VIRTKEY, CONTROL
END

IDD_SETTINGS DIALOGEX 0, 0, 180, 80
STYLE DS_MODALFRAME | DS_CENTER | WS_POPUP | WS_CAPTION | WS_SYSMENU
CAPTION "设置"
FONT 9, "Segoe UI"
BEGIN
    LTEXT           "字号(8-72):", -1, 10, 12, 55, 10
    EDITTEXT        IDC_FONTSIZE, 70, 10, 40, 13, ES_NUMBER | WS_TABSTOP
    AUTOCHECKBOX    "最小化到托盘", IDC_TOTRAY, 10, 32, 100, 12, WS_TABSTOP
    DEFPUSHBUTTON   "确定", IDOK, 68, 58, 48, 14
    PUSHBUTTON      "取消", IDCANCEL, 122, 58, 48, 14
END

IDD_STATS DIALOGEX 0, 0, 160, 60
STYLE DS_MODALFRAME | WS_POPUP | WS_CAPTION | WS_SYSMENU
CAPTION "字数统计"
FONT 9, "Segoe UI"
BEGIN
    LTEXT       "", IDC_STATTEXT, 10, 10, 140, 20
    PUSHBUTTON  "关闭", IDCANCEL, 102, 40, 48, 14
END

VS_VERSION_INFO VERSIONINFO
FILEVERSION     1,0,0,0
PRODUCTVERSION  1,0,0,0
FILEFLAGSMASK   0x3fL
FILEFLAGS       0
FILEOS          VOS_NT_WINDOWS32
FILETYPE        VFT_APP
BEGIN
    BLOCK "StringFileInfo"
    BEGIN
        BLOCK "080404b0"          // 0804=简体中文, 04b0=Unicode
        BEGIN
            VALUE "CompanyName",      "Example"
            VALUE "FileDescription",  "MiniPad 示例编辑器"
            VALUE "FileVersion",      "1.0.0.0"
            VALUE "OriginalFilename", "minipad.exe"
            VALUE "ProductName",      "MiniPad"
            VALUE "ProductVersion",   "1.0.0.0"
        END
    END
    BLOCK "VarFileInfo"
    BEGIN
        VALUE "Translation", 0x0804, 1200
    END
END
```

清单文件(Common Controls 6 与 DPI 感知):

`minipad/app.manifest`

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<assembly xmlns="urn:schemas-microsoft-com:asm.v1" manifestVersion="1.0">
  <dependency><dependentAssembly>
    <assemblyIdentity type="win32" name="Microsoft.Windows.Common-Controls"
      version="6.0.0.0" processorArchitecture="*"
      publicKeyToken="6595b64144ccf1df" language="*"/>
  </dependentAssembly></dependency>
  <application xmlns="urn:schemas-microsoft-com:asm.v3">
    <windowsSettings>
      <dpiAware xmlns="http://schemas.microsoft.com/SMI/2005/WindowsSettings">true/pm</dpiAware>
    </windowsSettings>
  </application>
</assembly>
```

说明:

- `.ico` 建议包含 16、32、48、256 等多种尺寸;随附的 `app.ico` 只是 32×32 占位图。
- 资源管理器通常取 ID 值最小的图标组作为 exe 图标。
- 版本信息在 exe"属性 → 详细信息"中查看。
- 本例声明了每显示器 DPI 感知,但**没有处理 `WM_DPICHANGED`**,拖到不同缩放的显示器时不会自动调整字体和布局。

**MiniPad 构建文件**

`minipad/CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.20)
project(minipad C RC)
set(CMAKE_C_STANDARD 11)

add_executable(minipad WIN32
    main.c mainwnd.c document.c settings.c shellutil.c app.rc)
target_compile_definitions(minipad PRIVATE UNICODE _UNICODE)
target_link_libraries(minipad PRIVATE comctl32 comdlg32 shell32 advapi32)

if(MSVC)
    target_compile_options(minipad PRIVATE /W4 /utf-8)
    target_compile_definitions(minipad PRIVATE _CRT_SECURE_NO_WARNINGS)
    target_link_options(minipad PRIVATE /MANIFEST:NO)  # 清单已写在 app.rc 里
else()
    target_link_options(minipad PRIVATE -municode)
endif()
```

```powershell
cmake -S . -B build
cmake --build build --config Release
```

如果不用 CMake、直接建 VS 工程,链接器默认也会生成清单,与 `app.rc` 里的清单冲突。把"链接器 → 清单文件 → 生成清单"设为"否"。

---

## 本章小结与练习

**架构要点:**状态跟着窗口走;界面层调业务层,业务层不反向依赖界面;每项资源有明确的释放点。

**建议自测清单(请在 Windows 上实际验证):**

- [ ] 修改后关闭窗口会提示保存,选"取消"不退出
- [ ] 打开、保存中文 UTF-8 文件内容一致
- [ ] 开两个窗口,关一个后另一个仍正常
- [ ] 拖入文件能打开
- [ ] 勾选"最小化到托盘"后能隐藏、恢复、退出
- [ ] 重启程序后设置仍在
- [ ] 反复改字号,GDI 对象数不增长

**练习:**

1. 给 MiniPad 加"查找"(`FindTextW` 是无模式通用对话框)。
2. 实现安全保存(临时文件 + `ReplaceFileW`)。
3. 给图片查看器加拖放和左右键切换上一张/下一张。
4. 把文件浏览器的目录枚举移到工作线程。
