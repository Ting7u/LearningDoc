# 第 8 章 Windows 标准控件

> 编译：`gcc -municode -mwindows demo.c -o demo.exe -lgdi32 -lcomctl32`
> 或 MSVC：`cl /utf-8 demo.c user32.lib gdi32.lib comctl32.lib`

---

## 8.1 控件基础

### 8.1.1 什么是控件

控件是系统预先写好的**可复用交互组件**：按钮、输入框、列表等。

| 类别 | 提供者 | 例子 | 通知方式 |
|---|---|---|---|
| 标准控件 | `user32.dll` | Button、Edit、Static、ListBox、ComboBox、ScrollBar | 主要是 `WM_COMMAND` |
| 通用控件 | `comctl32.dll` | ListView、TreeView、Tab、ProgressBar | 主要是 `WM_NOTIFY` |
| Rich Edit | `Msftedit.dll` | 富文本框 | 两者都有 |

### 8.1.2 控件与窗口的关系

**控件就是窗口**，所以窗口函数对它全部适用：

```c
MoveWindow(hEdit, 10, 10, 200, 24, TRUE);
ShowWindow(hButton, SW_HIDE);
EnableWindow(hButton, FALSE);
SetWindowTextW(hStatic, L"新内容");
```

区别在于：它的窗口类和窗口过程由系统提供。

### 8.1.3 标准控件的工作机制

双向通信：

```
            ① 父窗口 → 控件：SendMessage(控件消息)
  父窗口  ───────────────────────────────→  控件
          ←───────────────────────────────
            ② 控件 → 父窗口：WM_COMMAND / WM_NOTIFY（通知）
```

控件自己处理鼠标、键盘和绘制，只在"发生了值得告诉你的事"时通知父窗口。

### 8.1.4 控件 ID

创建时通过 `hMenu` 参数指定，用来区分是哪个控件。

```c
#define IDC_NAME  101
#define IDC_OK    102

HWND h  = GetDlgItem(hwnd, IDC_NAME);   // ID → 句柄
int  id = GetDlgCtrlID(h);              // 句柄 → ID
```

`IDOK`(1)、`IDCANCEL`(2) 是系统预定义值，自定义 ID 从 100 起比较安全。

### 8.1.5 控件父子关系

控件是子窗口：坐标相对父窗口客户区，随父窗口销毁，**通知发给直接父窗口**。

所以如果把按钮放在一个容器子窗口里，`WM_COMMAND` 发给容器而不是主窗口，容器需要自己转发。

### 8.1.6 CreateWindowEx 创建控件

```c
HWND CreateControl(HWND parent, LPCWSTR cls, LPCWSTR text, DWORD style,
                   int x, int y, int w, int h, int id)
{
    HWND c = CreateWindowExW(0, cls, text,
        WS_CHILD | WS_VISIBLE | style,
        x, y, w, h, parent, (HMENU)(INT_PTR)id,
        (HINSTANCE)GetWindowLongPtrW(parent, GWLP_HINSTANCE), NULL);
    // 默认字体较老旧，换成界面字体
    SendMessageW(c, WM_SETFONT, (WPARAM)GetStockObject(DEFAULT_GUI_FONT), TRUE);
    return c;
}
```

**启用现代视觉样式**（否则控件是 Windows 经典外观，部分功能不可用）。MSVC 可在源码中加：

```c
#pragma comment(linker, "\"/manifestdependency:type='win32' \
name='Microsoft.Windows.Common-Controls' version='6.0.0.0' \
processorArchitecture='*' publicKeyToken='6595b64144ccf1df' language='*'\"")
```

MinGW 需要写一个清单文件并通过资源脚本 (`windres`) 链接进去。

**让 Tab 键能切换控件**：控件加 `WS_TABSTOP`，消息循环中调用 `IsDialogMessageW`。

---

## 8.2 常见标准控件

### 8.2.1 Static 静态文本

类名 `L"STATIC"`。显示文字、图标、分隔线。

```c
CreateControl(hwnd, L"STATIC", L"姓名：", SS_LEFT, 20, 20, 60, 20, 100);
CreateControl(hwnd, L"STATIC", L"", SS_ETCHEDHORZ, 20, 50, 300, 2, 100);  // 分隔线
```

默认不发送点击通知，要加 `SS_NOTIFY` 才有 `STN_CLICKED`。

改文字颜色：

```c
case WM_CTLCOLORSTATIC:
    if ((HWND)lParam == g_hWarn) {
        SetTextColor((HDC)wParam, RGB(220, 0, 0));
        SetBkMode((HDC)wParam, TRANSPARENT);
        return (LRESULT)GetSysColorBrush(COLOR_BTNFACE);
    }
    break;
```

### 8.2.2 Button 按钮

类名 `L"BUTTON"`，靠样式变出多种形态。

| 样式 | 形态 |
|---|---|
| `BS_PUSHBUTTON` | 普通按钮 |
| `BS_DEFPUSHBUTTON` | 默认按钮 |
| `BS_AUTOCHECKBOX` | 复选框（自动切换） |
| `BS_AUTORADIOBUTTON` | 单选按钮 |
| `BS_AUTO3STATE` | 三态复选框 |
| `BS_GROUPBOX` | 分组框 |

```c
CreateControl(hwnd, L"BUTTON", L"订阅", BS_AUTOCHECKBOX, 20, 20, 80, 24, IDC_SUB);

// 单选组：每组第一个加 WS_GROUP
CreateControl(hwnd, L"BUTTON", L"男", BS_AUTORADIOBUTTON | WS_GROUP, 20, 50, 50, 24, IDC_M);
CreateControl(hwnd, L"BUTTON", L"女", BS_AUTORADIOBUTTON,            80, 50, 50, 24, IDC_F);

CheckRadioButton(hwnd, IDC_M, IDC_F, IDC_M);      // 设默认值
BOOL sub = IsDlgButtonChecked(hwnd, IDC_SUB) == BST_CHECKED;
CheckDlgButton(hwnd, IDC_SUB, BST_CHECKED);
```

用代码改勾选状态**不会**产生 `BN_CLICKED`。

### 8.2.3 Edit 编辑框

类名 `L"EDIT"`。

| 样式 | 作用 |
|---|---|
| `ES_AUTOHSCROLL` | 超宽时自动横向滚动 |
| `ES_PASSWORD` | 密码掩码 |
| `ES_NUMBER` | 只能键入数字（粘贴内容仍需自行校验） |
| `ES_READONLY` | 只读 |
| `ES_MULTILINE` | 多行 |
| `ES_WANTRETURN` | 多行时回车换行 |
| `ES_AUTOVSCROLL` + `WS_VSCROLL` | 多行纵向滚动 |

```c
SendMessageW(hEdit, EM_LIMITTEXT, 20, 0);               // 最多 20 个字符
SendMessageW(hEdit, EM_SETSEL, 0, -1);                  // 全选

// 追加日志（多行编辑框换行要用 \r\n）
int end = GetWindowTextLengthW(hLog);
SendMessageW(hLog, EM_SETSEL, end, end);
SendMessageW(hLog, EM_REPLACESEL, FALSE, (LPARAM)L"新的一行\r\n");

// 读取整数
BOOL ok;
UINT n = GetDlgItemInt(hwnd, IDC_AGE, &ok, FALSE);
```

### 8.2.4 ListBox 列表框

类名 `L"LISTBOX"`。要收到选择通知必须有 `LBS_NOTIFY`。

```c
HWND lb = CreateControl(hwnd, L"LISTBOX", L"",
    LBS_NOTIFY | WS_BORDER | WS_VSCROLL, 20, 20, 160, 120, IDC_LIST);

SendMessageW(lb, LB_ADDSTRING, 0, (LPARAM)L"苹果");
SendMessageW(lb, LB_ADDSTRING, 0, (LPARAM)L"香蕉");

int sel = (int)SendMessageW(lb, LB_GETCURSEL, 0, 0);
if (sel != LB_ERR) {
    wchar_t buf[128];
    // 缓冲区要够大；长度不确定时先用 LB_GETTEXTLEN 查询
    SendMessageW(lb, LB_GETTEXT, sel, (LPARAM)buf);
    SendMessageW(lb, LB_DELETESTRING, sel, 0);
}
SendMessageW(lb, LB_RESETCONTENT, 0, 0);   // 清空
```

每项可附带一个自定义整数或指针：`LB_SETITEMDATA` / `LB_GETITEMDATA`。多选用 `LBS_EXTENDEDSEL`。

### 8.2.5 ComboBox 组合框

类名 `L"COMBOBOX"`。

| 样式 | 形态 |
|---|---|
| `CBS_DROPDOWNLIST` | 只能从列表选 |
| `CBS_DROPDOWN` | 可输入，也可下拉选 |
| `CBS_SIMPLE` | 列表常驻显示 |

**创建时的高度要包含下拉列表**，写太小会看不到选项（启用视觉样式后系统行为会有所不同）。

```c
HWND cb = CreateControl(hwnd, L"COMBOBOX", L"",
    CBS_DROPDOWNLIST | WS_VSCROLL, 20, 20, 160, 200, IDC_CITY);
SendMessageW(cb, CB_ADDSTRING, 0, (LPARAM)L"北京");
SendMessageW(cb, CB_ADDSTRING, 0, (LPARAM)L"上海");
SendMessageW(cb, CB_SETCURSEL, 0, 0);

case WM_COMMAND:
    if (LOWORD(wParam) == IDC_CITY && HIWORD(wParam) == CBN_SELCHANGE) {
        int i = (int)SendMessageW(cb, CB_GETCURSEL, 0, 0);
        wchar_t city[64];
        SendMessageW(cb, CB_GETLBTEXT, i, (LPARAM)city);
        // 此时用 GetWindowText 可能还是旧值，应按索引取
    }
    return 0;
```

### 8.2.6 ScrollBar 滚动条

两种来源：窗口自带（`WS_VSCROLL`）和独立的 `SCROLLBAR` 控件。通知消息是 `WM_VSCROLL` / `WM_HSCROLL`，**不是** `WM_COMMAND`。

**滚动条不会自己移动滑块位置，需要你设置。**

```c
SCROLLINFO si = { sizeof(si), SIF_RANGE | SIF_PAGE | SIF_POS };
si.nMin = 0;
si.nMax = 99;        // 内容总量 - 1
si.nPage = 10;       // 一页可见量
si.nPos = 0;         // 位置最大为 nMax - nPage + 1
SetScrollInfo(hwnd, SB_VERT, &si, TRUE);

case WM_VSCROLL: {
    SCROLLINFO s = { sizeof(s), SIF_ALL };
    GetScrollInfo(hwnd, SB_VERT, &s);
    int pos = s.nPos;
    switch (LOWORD(wParam)) {
    case SB_LINEUP:     pos--; break;
    case SB_LINEDOWN:   pos++; break;
    case SB_PAGEUP:     pos -= s.nPage; break;
    case SB_PAGEDOWN:   pos += s.nPage; break;
    case SB_THUMBTRACK: pos = s.nTrackPos; break;
    }
    s.fMask = SIF_POS;
    s.nPos = pos;
    SetScrollInfo(hwnd, SB_VERT, &s, TRUE);   // 系统会自动限制到合法范围
    GetScrollInfo(hwnd, SB_VERT, &s);
    InvalidateRect(hwnd, NULL, TRUE);         // 按 s.nPos 重画内容
    return 0;
}
```

独立控件：`SetScrollInfo(hBar, SB_CTL, ...)`，消息的 `lParam` 是它的句柄。

### 8.2.7 GroupBox 分组框

它是 `BS_GROUPBOX` 样式的按钮，**只是一个视觉边框**。

```c
CreateControl(hwnd, L"BUTTON", L"性别", BS_GROUPBOX, 10, 10, 160, 60, 100);
CreateControl(hwnd, L"BUTTON", L"男", BS_AUTORADIOBUTTON | WS_GROUP, 20, 35, 50, 24, IDC_M);
CreateControl(hwnd, L"BUTTON", L"女", BS_AUTORADIOBUTTON, 90, 35, 50, 24, IDC_F);
```

里面的控件父窗口仍应是**主窗口**（和分组框是兄弟），不要把分组框当父窗口，否则通知到不了你的 `WndProc`。

---

## 8.3 控件消息处理

### 8.3.1 WM_COMMAND

```c
case WM_COMMAND: {
    int  id   = LOWORD(wParam);   // 控件 ID
    int  code = HIWORD(wParam);   // 通知码
    HWND ctl  = (HWND)lParam;     // 控件句柄（菜单、快捷键时为 NULL）
    return 0;
}
```

### 8.3.2 控件通知码

| 控件 | 常用通知码 |
|---|---|
| Button | `BN_CLICKED` |
| Edit | `EN_CHANGE`、`EN_SETFOCUS`、`EN_KILLFOCUS` |
| ListBox | `LBN_SELCHANGE`、`LBN_DBLCLK` |
| ComboBox | `CBN_SELCHANGE`、`CBN_EDITCHANGE`、`CBN_DROPDOWN` |
| Static | `STN_CLICKED`（需 `SS_NOTIFY`） |

两个陷阱：

- `EN_CHANGE` 里又 `SetWindowText` 同一个编辑框，可能递归触发，要加标志位。
- 控件在 `WM_CREATE` 期间就可能发通知，此时其他控件句柄也许还是 `NULL`。

### 8.3.3 SendMessage

同步调用，**能拿到返回值**，控件查询都用它。

```c
LRESULT n = SendMessageW(hList, LB_GETCOUNT, 0, 0);
```

### 8.3.4 PostMessage

异步投递，立即返回。适合"稍后再做"和跨线程通知。

```c
PostMessageW(hButton, BM_CLICK, 0, 0);   // 稍后模拟点击
PostMessageW(hwnd, WM_CLOSE, 0, 0);      // 当前处理结束后关闭
```

| | `SendMessage` | `PostMessage` |
|---|---|---|
| 何时处理 | 立即 | 消息循环取到时 |
| 返回值 | 处理结果 | 是否投递成功 |
| 能否传局部指针 | 能 | 不能 |

带指针的系统消息（如 `WM_SETTEXT`）不能跨线程用 `PostMessage` 发送。

### 8.3.5 控件文本获取与设置

```c
wchar_t name[64];
GetWindowTextW(hEdit, name, 64);                 // 超长会截断
GetDlgItemTextW(hwnd, IDC_NAME, name, 64);       // 按 ID
SetDlgItemTextW(hwnd, IDC_NAME, L"张三");
int len = GetWindowTextLengthW(hEdit);
```

### 8.3.6 控件状态管理

典型需求：输入为空时禁用"确定"按钮。

```c
case WM_COMMAND:
    if (LOWORD(wParam) == IDC_NAME && HIWORD(wParam) == EN_CHANGE) {
        BOOL has = GetWindowTextLengthW((HWND)lParam) > 0;
        EnableWindow(GetDlgItem(hwnd, IDC_OK), has);
    }
    return 0;
```

| 状态 | 设置 | 查询 |
|---|---|---|
| 启用 | `EnableWindow` | `IsWindowEnabled` |
| 可见 | `ShowWindow` | `IsWindowVisible` |
| 焦点 | `SetFocus` | `GetFocus` |
| 勾选 | `BM_SETCHECK` | `BM_GETCHECK` |
| 只读 | `EM_SETREADONLY` | 样式位 `ES_READONLY` |

不要禁用当前拥有焦点的控件后就不管了，先把焦点移到别处。

### 本节综合示例：登记表单

```c
// FILE: ch8_standard.c
#ifndef UNICODE
#define UNICODE
#endif
#include <windows.h>

enum { IDC_NAME = 101, IDC_SUB, IDC_M, IDC_F, IDC_CITY, IDC_LIST, IDC_ADD, IDC_DEL };

static HWND Make(HWND p, LPCWSTR cls, LPCWSTR text, DWORD style,
                 int x, int y, int w, int h, int id)
{
    HWND c = CreateWindowExW(0, cls, text, WS_CHILD | WS_VISIBLE | style,
        x, y, w, h, p, (HMENU)(INT_PTR)id,
        (HINSTANCE)GetWindowLongPtrW(p, GWLP_HINSTANCE), NULL);
    SendMessageW(c, WM_SETFONT, (WPARAM)GetStockObject(DEFAULT_GUI_FONT), TRUE);
    return c;
}

static void AddPerson(HWND hwnd)
{
    wchar_t name[32], city[32], line[128];
    GetDlgItemTextW(hwnd, IDC_NAME, name, 32);
    if (!name[0]) return;
    HWND cb = GetDlgItem(hwnd, IDC_CITY);
    int i = (int)SendMessageW(cb, CB_GETCURSEL, 0, 0);
    SendMessageW(cb, CB_GETLBTEXT, i, (LPARAM)city);
    wsprintfW(line, L"%s / %s / %s%s", name,
        IsDlgButtonChecked(hwnd, IDC_M) ? L"男" : L"女", city,
        IsDlgButtonChecked(hwnd, IDC_SUB) ? L" / 已订阅" : L"");
    SendDlgItemMessageW(hwnd, IDC_LIST, LB_ADDSTRING, 0, (LPARAM)line);
    SetDlgItemTextW(hwnd, IDC_NAME, L"");
    SetFocus(GetDlgItem(hwnd, IDC_NAME));
}

static LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wp, LPARAM lp)
{
    switch (msg) {
    case WM_CREATE: {
        Make(hwnd, L"STATIC", L"姓名：", 0, 20, 23, 50, 20, 100);
        Make(hwnd, L"EDIT", L"", WS_BORDER | WS_TABSTOP | ES_AUTOHSCROLL,
             80, 20, 160, 24, IDC_NAME);
        Make(hwnd, L"BUTTON", L"性别", BS_GROUPBOX, 20, 55, 220, 55, 100);
        Make(hwnd, L"BUTTON", L"男", BS_AUTORADIOBUTTON | WS_GROUP | WS_TABSTOP,
             40, 75, 60, 24, IDC_M);
        Make(hwnd, L"BUTTON", L"女", BS_AUTORADIOBUTTON, 120, 75, 60, 24, IDC_F);
        CheckRadioButton(hwnd, IDC_M, IDC_F, IDC_M);
        Make(hwnd, L"STATIC", L"城市：", WS_GROUP, 20, 123, 50, 20, 100);
        HWND cb = Make(hwnd, L"COMBOBOX", L"", CBS_DROPDOWNLIST | WS_TABSTOP,
                       80, 120, 160, 200, IDC_CITY);
        const wchar_t *cities[] = { L"北京", L"上海", L"广州", L"深圳" };
        for (int i = 0; i < 4; i++)
            SendMessageW(cb, CB_ADDSTRING, 0, (LPARAM)cities[i]);
        SendMessageW(cb, CB_SETCURSEL, 0, 0);
        Make(hwnd, L"BUTTON", L"订阅通知", BS_AUTOCHECKBOX | WS_TABSTOP,
             80, 155, 120, 24, IDC_SUB);
        Make(hwnd, L"BUTTON", L"添加", WS_TABSTOP, 20, 190, 100, 30, IDC_ADD);
        Make(hwnd, L"BUTTON", L"删除选中", WS_TABSTOP, 140, 190, 100, 30, IDC_DEL);
        Make(hwnd, L"LISTBOX", L"", LBS_NOTIFY | WS_BORDER | WS_VSCROLL | WS_TABSTOP,
             260, 20, 250, 200, IDC_LIST);
        EnableWindow(GetDlgItem(hwnd, IDC_ADD), FALSE);
        return 0;
    }

    case WM_COMMAND:
        switch (LOWORD(wp)) {
        case IDC_NAME:
            if (HIWORD(wp) == EN_CHANGE)
                EnableWindow(GetDlgItem(hwnd, IDC_ADD),
                             GetWindowTextLengthW((HWND)lp) > 0);
            break;
        case IDC_ADD:
            AddPerson(hwnd);
            break;
        case IDC_DEL: {
            HWND lb = GetDlgItem(hwnd, IDC_LIST);
            int i = (int)SendMessageW(lb, LB_GETCURSEL, 0, 0);
            if (i != LB_ERR) SendMessageW(lb, LB_DELETESTRING, i, 0);
            break;
        }
        }
        return 0;

    case WM_DESTROY:
        PostQuitMessage(0);
        return 0;
    }
    return DefWindowProcW(hwnd, msg, wp, lp);
}

int WINAPI wWinMain(HINSTANCE hi, HINSTANCE hp, PWSTR cmd, int show)
{
    WNDCLASSEXW wc = { sizeof(wc) };
    wc.lpfnWndProc = WndProc;
    wc.hInstance = hi;
    wc.hCursor = LoadCursor(NULL, IDC_ARROW);
    wc.hbrBackground = (HBRUSH)(COLOR_BTNFACE + 1);
    wc.lpszClassName = L"FormDemo";
    RegisterClassExW(&wc);
    HWND hwnd = CreateWindowExW(0, L"FormDemo", L"登记表单", WS_OVERLAPPEDWINDOW,
        CW_USEDEFAULT, CW_USEDEFAULT, 550, 290, NULL, NULL, hi, NULL);
    if (!hwnd) return 1;
    ShowWindow(hwnd, show);

    MSG msg;
    while (GetMessageW(&msg, NULL, 0, 0) > 0) {
        if (IsDialogMessageW(hwnd, &msg)) continue;    // 支持 Tab 键
        TranslateMessage(&msg);
        DispatchMessageW(&msg);
    }
    return (int)msg.wParam;
}
```

---

## 8.4 常见高级控件

使用前初始化（Rich Edit 除外）：

```c
#include <commctrl.h>
INITCOMMONCONTROLSEX icc = { sizeof(icc),
    ICC_LISTVIEW_CLASSES | ICC_TREEVIEW_CLASSES | ICC_TAB_CLASSES |
    ICC_PROGRESS_CLASS | ICC_BAR_CLASSES | ICC_UPDOWN_CLASS };
InitCommonControlsEx(&icc);
```

下面用到的 `ListView_*`、`TreeView_*` 等宏依赖 `UNICODE` 定义，请在包含头文件前定义它。

### 8.4.1 ListView

类名 `WC_LISTVIEWW`。视图样式：`LVS_ICON`、`LVS_SMALLICON`、`LVS_LIST`、`LVS_REPORT`（表格）。

```c
ListView_SetExtendedListViewStyle(lv, LVS_EX_FULLROWSELECT | LVS_EX_GRIDLINES);

LVCOLUMNW col = { LVCF_TEXT | LVCF_WIDTH };
col.pszText = L"姓名"; col.cx = 100;
ListView_InsertColumn(lv, 0, &col);
col.pszText = L"分数"; col.cx = 80;
ListView_InsertColumn(lv, 1, &col);

LVITEMW it = { LVIF_TEXT };
it.iItem = 0;
it.pszText = L"小明";
int row = ListView_InsertItem(lv, &it);          // 第一列
ListView_SetItemText(lv, row, 1, L"95");         // 其他列

int sel = ListView_GetNextItem(lv, -1, LVNI_SELECTED);   // -1 表示没有选中
```

通知：`LVN_ITEMCHANGED`、`LVN_COLUMNCLICK`（用于排序）、`NM_DBLCLK`、`NM_RCLICK`。数据量很大时用虚拟列表 `LVS_OWNERDATA`。

### 8.4.2 TreeView

类名 `WC_TREEVIEWW`。常用样式 `TVS_HASLINES | TVS_HASBUTTONS | TVS_LINESATROOT`。

```c
HTREEITEM AddNode(HWND tv, HTREEITEM parent, LPCWSTR text)
{
    TVINSERTSTRUCTW is = {0};
    is.hParent = parent;
    is.hInsertAfter = TVI_LAST;
    is.item.mask = TVIF_TEXT;
    is.item.pszText = (LPWSTR)text;
    return TreeView_InsertItem(tv, &is);
}

HTREEITEM root = AddNode(tv, TVI_ROOT, L"我的电脑");
AddNode(tv, root, L"C 盘");
TreeView_Expand(tv, root, TVE_EXPAND);

// 选中变化
case WM_NOTIFY: {
    NMHDR *h = (NMHDR *)lParam;
    if (h->code == TVN_SELCHANGEDW) {
        NMTREEVIEWW *n = (NMTREEVIEWW *)lParam;
        wchar_t buf[128];
        TVITEMW item = { TVIF_TEXT };
        item.hItem = n->itemNew.hItem;
        item.pszText = buf;
        item.cchTextMax = 128;
        TreeView_GetItem(tv, &item);
    }
    return 0;
}
```

### 8.4.3 Tab Control

类名 `WC_TABCONTROLW`。**它只画页签，不管理页面内容**，切换时要自己显示/隐藏控件。如果页面控件和页签控件是兄弟窗口，要用 `SetWindowPos(tab, HWND_BOTTOM, ...)` 把页签放到底层，否则它可能盖住页面控件。

```c
TCITEMW ti = { TCIF_TEXT };
ti.pszText = L"常规";  TabCtrl_InsertItem(tab, 0, &ti);
ti.pszText = L"高级";  TabCtrl_InsertItem(tab, 1, &ti);

RECT rc;
GetClientRect(tab, &rc);
TabCtrl_AdjustRect(tab, FALSE, &rc);   // 得到页签下方的内容区域

case WM_NOTIFY:
    if (((NMHDR *)lParam)->code == TCN_SELCHANGE) {
        int page = TabCtrl_GetCurSel(tab);
        ShowWindow(page0Ctrl, page == 0 ? SW_SHOW : SW_HIDE);
        ShowWindow(page1Ctrl, page == 1 ? SW_SHOW : SW_HIDE);
    }
    return 0;
```

### 8.4.4 Progress Bar

类名 `PROGRESS_CLASSW`。

```c
SendMessageW(pb, PBM_SETRANGE32, 0, 100);
SendMessageW(pb, PBM_SETPOS, 40, 0);
SendMessageW(pb, PBM_SETSTEP, 5, 0);
SendMessageW(pb, PBM_STEPIT, 0, 0);          // 前进一步
```

进度未知时用滚动动画：样式加 `PBS_MARQUEE`，再发 `PBM_SETMARQUEE`（需视觉样式清单）。

### 8.4.5 Trackbar

类名 `TRACKBAR_CLASSW`（滑块）。

```c
SendMessageW(tb, TBM_SETRANGE, TRUE, MAKELPARAM(0, 100));
SendMessageW(tb, TBM_SETPOS, TRUE, 30);

case WM_HSCROLL:                    // 注意：通过滚动消息通知
    if ((HWND)lParam == tb) {
        int v = (int)SendMessageW(tb, TBM_GETPOS, 0, 0);
    }
    return 0;
```

### 8.4.6 Up-Down Control

类名 `UPDOWN_CLASSW`（微调按钮），通常和一个编辑框（伙伴控件）配合。

```c
HWND ed = CreateControl(hwnd, L"EDIT", L"", WS_BORDER | ES_NUMBER,
                        20, 20, 80, 24, IDC_EDIT);
HWND ud = CreateControl(hwnd, UPDOWN_CLASSW, L"",
                        UDS_SETBUDDYINT | UDS_ALIGNRIGHT | UDS_ARROWKEYS,
                        0, 0, 0, 0, IDC_UPDOWN);
SendMessageW(ud, UDM_SETBUDDY, (WPARAM)ed, 0);
SendMessageW(ud, UDM_SETRANGE32, 0, 100);   // 要显式设置，默认范围是反向的
SendMessageW(ud, UDM_SETPOS32, 0, 10);
```

值变化前会收到 `UDN_DELTAPOS` 通知。

### 8.4.7 Rich Edit

支持不同字体颜色的富文本框。不靠 `InitCommonControlsEx`，而是**先加载 DLL**：

```c
#include <richedit.h>

LoadLibraryW(L"Msftedit.dll");              // 必须在创建控件之前
HWND re = CreateWindowExW(0, MSFTEDIT_CLASS, L"普通文字 重要文字",
    WS_CHILD | WS_VISIBLE | WS_BORDER | ES_MULTILINE | WS_VSCROLL,
    10, 10, 300, 100, hwnd, NULL, hInst, NULL);

// 把后 4 个字设为红色粗体
SendMessageW(re, EM_SETSEL, 5, 9);
CHARFORMAT2W cf = {0};
cf.cbSize = sizeof(cf);
cf.dwMask = CFM_BOLD | CFM_COLOR;
cf.dwEffects = CFE_BOLD;
cf.crTextColor = RGB(220, 0, 0);
SendMessageW(re, EM_SETCHARFORMAT, SCF_SELECTION, (LPARAM)&cf);

// 默认不发 EN_CHANGE，需要打开
SendMessageW(re, EM_SETEVENTMASK, 0, ENM_CHANGE);
```

读写 RTF 内容用 `EM_STREAMIN` / `EM_STREAMOUT`。

---

## 本章综合示例：高级控件展示

两个页签：第一页是树和表格，第二页是滑块、微调框、进度条和富文本。

```c
// FILE: ch8_advanced.c
#ifndef UNICODE
#define UNICODE
#endif
#include <windows.h>
#include <commctrl.h>
#include <richedit.h>

static HWND g_tab, g_tv, g_lv, g_tb, g_ed, g_ud, g_pb, g_re;
static HINSTANCE g_hi;

static HWND Make(HWND p, LPCWSTR cls, LPCWSTR text, DWORD style,
                 int x, int y, int w, int h, int id)
{
    HWND c = CreateWindowExW(0, cls, text, WS_CHILD | style,
        x, y, w, h, p, (HMENU)(INT_PTR)id, g_hi, NULL);
    SendMessageW(c, WM_SETFONT, (WPARAM)GetStockObject(DEFAULT_GUI_FONT), TRUE);
    return c;
}

static HTREEITEM AddNode(HTREEITEM parent, LPCWSTR text)
{
    TVINSERTSTRUCTW is = {0};
    is.hParent = parent;
    is.hInsertAfter = TVI_LAST;
    is.item.mask = TVIF_TEXT;
    is.item.pszText = (LPWSTR)text;
    return TreeView_InsertItem(g_tv, &is);
}

static void AddRow(LPCWSTR name, LPCWSTR score)
{
    LVITEMW it = {0};
    it.mask = LVIF_TEXT;
    it.iItem = ListView_GetItemCount(g_lv);
    it.pszText = (LPWSTR)name;
    int row = ListView_InsertItem(g_lv, &it);
    ListView_SetItemText(g_lv, row, 1, (LPWSTR)score);
}

static void ShowPage(int page)
{
    ShowWindow(g_tv, page == 0 ? SW_SHOW : SW_HIDE);
    ShowWindow(g_lv, page == 0 ? SW_SHOW : SW_HIDE);
    HWND second[] = { g_tb, g_ed, g_ud, g_pb, g_re };
    for (int i = 0; i < 5; i++)
        ShowWindow(second[i], page == 1 ? SW_SHOW : SW_HIDE);
}

static void CreateAll(HWND hwnd)
{
    g_tab = Make(hwnd, WC_TABCONTROLW, L"", WS_VISIBLE | WS_CLIPSIBLINGS,
                 5, 5, 520, 320, 100);
    TCITEMW ti = {0};
    ti.mask = TCIF_TEXT;
    ti.pszText = (LPWSTR)L"树与表格";  TabCtrl_InsertItem(g_tab, 0, &ti);
    ti.pszText = (LPWSTR)L"数值与文本"; TabCtrl_InsertItem(g_tab, 1, &ti);

    g_tv = Make(hwnd, WC_TREEVIEWW, L"",
        WS_BORDER | TVS_HASLINES | TVS_HASBUTTONS | TVS_LINESATROOT,
        20, 45, 160, 260, 101);
    HTREEITEM root = AddNode(TVI_ROOT, L"学校");
    AddNode(root, L"一班");
    AddNode(root, L"二班");
    TreeView_Expand(g_tv, root, TVE_EXPAND);

    g_lv = Make(hwnd, WC_LISTVIEWW, L"", WS_BORDER | LVS_REPORT,
                190, 45, 320, 260, 102);
    ListView_SetExtendedListViewStyle(g_lv, LVS_EX_FULLROWSELECT | LVS_EX_GRIDLINES);
    LVCOLUMNW col = {0};
    col.mask = LVCF_TEXT | LVCF_WIDTH;
    col.pszText = (LPWSTR)L"姓名"; col.cx = 150; ListView_InsertColumn(g_lv, 0, &col);
    col.pszText = (LPWSTR)L"分数"; col.cx = 100; ListView_InsertColumn(g_lv, 1, &col);
    AddRow(L"小明", L"95");
    AddRow(L"小红", L"88");

    g_tb = Make(hwnd, TRACKBAR_CLASSW, L"", TBS_AUTOTICKS, 20, 50, 300, 35, 103);
    SendMessageW(g_tb, TBM_SETRANGE, TRUE, MAKELPARAM(0, 100));
    SendMessageW(g_tb, TBM_SETTICFREQ, 10, 0);
    SendMessageW(g_tb, TBM_SETPOS, TRUE, 30);

    g_ed = Make(hwnd, L"EDIT", L"", WS_BORDER | ES_NUMBER, 340, 55, 80, 24, 104);
    g_ud = Make(hwnd, UPDOWN_CLASSW, L"",
                UDS_SETBUDDYINT | UDS_ALIGNRIGHT | UDS_ARROWKEYS, 0, 0, 0, 0, 105);
    SendMessageW(g_ud, UDM_SETBUDDY, (WPARAM)g_ed, 0);
    SendMessageW(g_ud, UDM_SETRANGE32, 0, 100);
    SendMessageW(g_ud, UDM_SETPOS32, 0, 30);

    g_pb = Make(hwnd, PROGRESS_CLASSW, L"", 0, 20, 100, 400, 20, 106);
    SendMessageW(g_pb, PBM_SETRANGE32, 0, 100);
    SendMessageW(g_pb, PBM_SETPOS, 30, 0);

    g_re = Make(hwnd, MSFTEDIT_CLASS, L"普通文字 重要文字",
                WS_BORDER | ES_MULTILINE | WS_VSCROLL, 20, 140, 400, 150, 107);
    SendMessageW(g_re, EM_SETSEL, 5, 9);
    CHARFORMAT2W cf = {0};
    cf.cbSize = sizeof(cf);
    cf.dwMask = CFM_BOLD | CFM_COLOR;
    cf.dwEffects = CFE_BOLD;
    cf.crTextColor = RGB(220, 0, 0);
    SendMessageW(g_re, EM_SETCHARFORMAT, SCF_SELECTION, (LPARAM)&cf);
    SendMessageW(g_re, EM_SETSEL, 0, 0);

    // 页面控件和页签控件是兄弟窗口，把页签放到 Z 顺序底部，避免盖住它们
    SetWindowPos(g_tab, HWND_BOTTOM, 0, 0, 0, 0,
                 SWP_NOMOVE | SWP_NOSIZE | SWP_NOACTIVATE);

    ShowPage(0);
}

static LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wp, LPARAM lp)
{
    switch (msg) {
    case WM_CREATE:
        CreateAll(hwnd);
        return 0;

    case WM_NOTIFY: {
        NMHDR *h = (NMHDR *)lp;
        if (h->hwndFrom == g_tab && h->code == TCN_SELCHANGE)
            ShowPage(TabCtrl_GetCurSel(g_tab));
        return 0;
    }

    case WM_HSCROLL:                       // 滑块 → 微调框和进度条
        if ((HWND)lp == g_tb) {
            int v = (int)SendMessageW(g_tb, TBM_GETPOS, 0, 0);
            SendMessageW(g_ud, UDM_SETPOS32, 0, v);
            SendMessageW(g_pb, PBM_SETPOS, v, 0);
        }
        return 0;

    case WM_VSCROLL:                       // 微调按钮 → 滑块和进度条
        if ((HWND)lp == g_ud) {
            int v = (int)SendMessageW(g_ud, UDM_GETPOS32, 0, 0);
            SendMessageW(g_tb, TBM_SETPOS, TRUE, v);
            SendMessageW(g_pb, PBM_SETPOS, v, 0);
        }
        return 0;

    case WM_DESTROY:
        PostQuitMessage(0);
        return 0;
    }
    return DefWindowProcW(hwnd, msg, wp, lp);
}

int WINAPI wWinMain(HINSTANCE hi, HINSTANCE hp, PWSTR cmd, int show)
{
    g_hi = hi;
    INITCOMMONCONTROLSEX icc = { sizeof(icc),
        ICC_LISTVIEW_CLASSES | ICC_TREEVIEW_CLASSES | ICC_TAB_CLASSES |
        ICC_PROGRESS_CLASS | ICC_BAR_CLASSES | ICC_UPDOWN_CLASS };
    InitCommonControlsEx(&icc);
    LoadLibraryW(L"Msftedit.dll");

    WNDCLASSEXW wc = { sizeof(wc) };
    wc.lpfnWndProc = WndProc;
    wc.hInstance = hi;
    wc.hCursor = LoadCursor(NULL, IDC_ARROW);
    wc.hbrBackground = (HBRUSH)(COLOR_BTNFACE + 1);
    wc.lpszClassName = L"AdvDemo";
    RegisterClassExW(&wc);
    HWND hwnd = CreateWindowExW(0, L"AdvDemo", L"高级控件",
        WS_OVERLAPPEDWINDOW | WS_CLIPCHILDREN,
        CW_USEDEFAULT, CW_USEDEFAULT, 550, 370, NULL, NULL, hi, NULL);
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

## 练习

1. 给登记表单加"双击列表项删除"（`LBN_DBLCLK`）。
2. 把登记表单的列表框换成 ListView，分列显示。
3. 让树节点的选择过滤表格内容。
