# 第 6 章 GDI 图形绘制基础

> 编译：`gcc -municode -mwindows demo.c -o demo.exe -lgdi32`
> 或 MSVC：`cl /utf-8 demo.c user32.lib gdi32.lib`

---

## 6.1 GDI 基础概念

### 6.1.1 什么是 GDI

**GDI（Graphics Device Interface，图形设备接口）** 是 Windows 的传统二维绘图 API，实现主要在 `gdi32.dll`。用它可以画线、图形、文字和位图。

特点：

- **设备无关**：同一套函数可以画到屏幕、内存位图、打印机。
- 简单、稳定，适合学习和传统桌面界面。
- 基本图形不带抗锯齿，斜线和圆会有锯齿。需要更好的效果时可了解 GDI+ 或 Direct2D。

### 6.1.2 GDI 的工作机制

```
你的程序 ──GDI 函数──→ 设备上下文 DC ──→ 显示驱动 / 打印驱动 / 内存位图
                          │
                          ├─ 当前画笔（描边）
                          ├─ 当前画刷（填充）
                          ├─ 当前字体
                          ├─ 当前位图（内存 DC）
                          └─ 文字颜色、背景模式、裁剪区域、坐标映射……
```

核心思想是**状态机**：先把工具选进 DC，再下绘图命令。绘图函数本身不带颜色和线宽参数。

第二个要点：**系统一般不替你保存窗口画过的内容**。窗口需要重画时会发 `WM_PAINT`，你得根据自己保存的数据重新画一遍。

### 6.1.3 设备上下文 DC

DC 是一个保存绘图状态的系统对象。常见种类：

| 种类 | 获取方式 | 释放方式 | 用途 |
|---|---|---|---|
| 绘制 DC | `BeginPaint` | `EndPaint` | 处理 `WM_PAINT` |
| 客户区 DC | `GetDC(hwnd)` | `ReleaseDC` | 其他时刻临时绘制 |
| 整窗 DC | `GetWindowDC(hwnd)` | `ReleaseDC` | 含非客户区 |
| 内存 DC | `CreateCompatibleDC` | `DeleteDC` | 离屏绘制、贴图 |
| 打印机 DC | `CreateDCW` / `PrintDlgW` | `DeleteDC` | 打印 |

记忆规则：**`Create` 出来的用 `DeleteDC`，`Get` 到的用 `ReleaseDC`**。

### 6.1.4 HDC 句柄

`HDC` 是 DC 的句柄，几乎所有 GDI 绘图函数的第一个参数。

```c
HDC hdc = GetDC(hwnd);
TextOutW(hdc, 10, 10, L"hi", 2);

int dpi    = GetDeviceCaps(hdc, LOGPIXELSY);   // 查询设备信息
int colors = GetDeviceCaps(hdc, BITSPIXEL);
ReleaseDC(hwnd, hdc);
```

不要把 `HDC` 长期保存在全局变量里反复使用（`CS_OWNDC` 窗口是特例）。

`SaveDC` / `RestoreDC` 可以整体保存和恢复 DC 状态：

```c
int saved = SaveDC(hdc);
SetTextColor(hdc, RGB(255, 0, 0));
SelectObject(hdc, GetStockObject(BLACK_BRUSH));
// ……绘图
RestoreDC(hdc, saved);      // 颜色、选入的对象、裁剪区全部还原
```

### 6.1.5 绘图坐标系统

默认映射模式是 `MM_TEXT`：1 个逻辑单位 = 1 像素，原点在左上角，x 向右，y 向下。

**矩形类函数的右边界和下边界不包含在内**：`Rectangle(hdc, 0, 0, 10, 10)` 覆盖的是 0～9 像素。

移动原点，做一个"数学坐标系"（y 向上）：

```c
RECT rc;
GetClientRect(hwnd, &rc);
SetMapMode(hdc, MM_ANISOTROPIC);
SetWindowExtEx(hdc, 100, 100, NULL);
SetViewportExtEx(hdc, 100, -100, NULL);               // 负号：y 轴翻转
SetViewportOrgEx(hdc, rc.right / 2, rc.bottom / 2, NULL);  // 原点移到中心
MoveToEx(hdc, 0, 0, NULL);
LineTo(hdc, 100, 80);        // 向右上方
```

初学阶段保持默认模式即可。

---

## 6.2 基本绘图操作

### 6.2.1 BeginPaint 与 EndPaint

只在处理 `WM_PAINT` 时使用。

```c
case WM_PAINT: {
    PAINTSTRUCT ps;
    HDC hdc = BeginPaint(hwnd, &ps);
    // 绘图……
    EndPaint(hwnd, &ps);
    return 0;
}
```

`BeginPaint` 做了三件事：

1. 返回一个**裁剪到无效区域**的 DC。
2. 视情况发送 `WM_ERASEBKGND` 擦背景。
3. 把无效区域标记为有效。

`PAINTSTRUCT` 中最有用的是 `rcPaint`（需要重画的矩形）和 `fErase`。

### 6.2.2 GetDC 与 ReleaseDC

在 `WM_PAINT` 之外临时绘图：

```c
case WM_LBUTTONDOWN: {
    HDC hdc = GetDC(hwnd);
    Ellipse(hdc, 10, 10, 60, 60);
    ReleaseDC(hwnd, hdc);        // 必须配对
    return 0;
}
```

这样画的内容在窗口下次重画时**可能消失**。正确做法是改数据，再让窗口重画：

```c
case WM_LBUTTONDOWN:
    g_showCircle = TRUE;                // 记录状态
    InvalidateRect(hwnd, NULL, TRUE);   // WM_PAINT 里按状态画
    return 0;
```

### 6.2.3 MoveToEx

移动"当前位置"，不画任何东西。

```c
MoveToEx(hdc, 20, 20, NULL);   // 最后一个参数可接收旧位置
```

### 6.2.4 LineTo

从当前位置画到目标点，并把当前位置移到目标点。**终点像素本身不画**。

```c
MoveToEx(hdc, 20, 20, NULL);
LineTo(hdc, 120, 20);
LineTo(hdc, 120, 100);
LineTo(hdc, 20, 20);           // 画出三角形

POINT pts[] = { {200,20}, {250,80}, {300,30}, {350,90} };
Polyline(hdc, pts, 4);         // 一次画折线，不使用当前位置
```

### 6.2.5 Rectangle

```c
Rectangle(hdc, left, top, right, bottom);
Rectangle(hdc, 20, 20, 140, 90);   // 当前画笔描边，当前画刷填充
```

相关函数：

```c
RECT r = { 20, 100, 140, 160 };
FillRect(hdc, &r, (HBRUSH)GetStockObject(GRAY_BRUSH));   // 只填充，画刷作参数
FrameRect(hdc, &r, (HBRUSH)GetStockObject(BLACK_BRUSH)); // 用画刷画 1 像素边框
```

### 6.2.6 Ellipse

画外接矩形内的椭圆。画圆要自己换算：

```c
Ellipse(hdc, 20, 20, 200, 100);                      // 椭圆
void Circle(HDC dc, int cx, int cy, int r) {
    Ellipse(dc, cx - r, cy - r, cx + r + 1, cy + r + 1);
}
```

同类函数：`Arc`（弧）、`Pie`（扇形）、`Chord`（弓形）。

### 6.2.7 RoundRect

```c
// 最后两个参数是圆角椭圆的宽和高
RoundRect(hdc, 20, 20, 180, 80, 20, 20);
```

### 6.2.8 Polygon

自动闭合并填充。

```c
POINT tri[] = { {100, 20}, {180, 140}, {20, 140} };
Polygon(hdc, tri, 3);
```

---

## 6.3 GDI 绘图对象

使用任何 GDI 对象都遵循同一个套路：

```
创建 → SelectObject 选入（保存旧对象）→ 绘图 → 选回旧对象 → DeleteObject
```

### 6.3.1 画笔 Pen

决定线条和图形轮廓。

```c
HPEN pen = CreatePen(PS_SOLID, 3, RGB(255, 0, 0));   // 样式、宽度、颜色
HPEN old = (HPEN)SelectObject(hdc, pen);
Rectangle(hdc, 10, 10, 110, 80);
SelectObject(hdc, old);
DeleteObject(pen);
```

系统自带的库存对象（不需要删除）：`BLACK_PEN`（默认）、`WHITE_PEN`、`NULL_PEN`（不描边）、`DC_PEN`。

频繁换颜色时用 `DC_PEN` 很方便：

```c
SelectObject(hdc, GetStockObject(DC_PEN));
SetDCPenColor(hdc, RGB(0, 128, 0));
```

### 6.3.2 画刷 Brush

决定图形内部的填充。

```c
HBRUSH b1 = CreateSolidBrush(RGB(0, 120, 215));               // 纯色
HBRUSH b2 = CreateHatchBrush(HS_DIAGCROSS, RGB(0, 0, 0));     // 阴影线
HBRUSH b3 = CreatePatternBrush(hBitmap);                      // 图案（位图）
```

不想填充时选入空画刷：

```c
SelectObject(hdc, GetStockObject(NULL_BRUSH));
Ellipse(hdc, 10, 10, 100, 100);          // 只有轮廓
```

### 6.3.3 字体 Font

```c
HFONT font = CreateFontW(
    -24,                      // 高度（负值表示按字符高度匹配）
    0,                        // 宽度，0 = 自动
    0, 0,                     // 倾斜角度（0.1 度为单位）
    FW_BOLD,                  // 粗细
    FALSE, FALSE, FALSE,      // 斜体、下划线、删除线
    DEFAULT_CHARSET,
    OUT_DEFAULT_PRECIS,
    CLIP_DEFAULT_PRECIS,
    CLEARTYPE_QUALITY,
    DEFAULT_PITCH | FF_DONTCARE,
    L"微软雅黑");
```

按"磅值"指定字号：

```c
int height = -MulDiv(12 /* 磅 */, GetDeviceCaps(hdc, LOGPIXELSY), 72);
```

也可以填 `LOGFONTW` 结构后调用 `CreateFontIndirectW`，可读性更好。

### 6.3.4 位图 Bitmap

位图要先选入**内存 DC**，再拷贝到屏幕。

```c
// 加载磁盘上的 .bmp
HBITMAP bmp = (HBITMAP)LoadImageW(NULL, L"cat.bmp", IMAGE_BITMAP,
                                  0, 0, LR_LOADFROMFILE);
if (bmp) {
    BITMAP info;
    GetObjectW(bmp, sizeof(info), &info);          // 取宽高

    HDC mem = CreateCompatibleDC(hdc);
    HBITMAP old = (HBITMAP)SelectObject(mem, bmp);

    BitBlt(hdc, 0, 0, info.bmWidth, info.bmHeight, mem, 0, 0, SRCCOPY);   // 原样
    SetStretchBltMode(hdc, HALFTONE);
    SetBrushOrgEx(hdc, 0, 0, NULL);
    StretchBlt(hdc, 0, 200, info.bmWidth / 2, info.bmHeight / 2,
               mem, 0, 0, info.bmWidth, info.bmHeight, SRCCOPY);          // 缩放

    SelectObject(mem, old);
    DeleteDC(mem);
    DeleteObject(bmp);
}
```

透明色贴图用 `TransparentBlt`，半透明混合用 `AlphaBlend`（链接 `msimg32`）。`LoadImageW` 这种用法不支持 PNG/JPG，需要 GDI+ 或 WIC。

### 6.3.5 创建与删除 GDI 对象

三条规则：

1. **自己 `Create` 的要 `DeleteObject`**，库存对象不需要。
2. **不要删除仍选在 DC 里的对象**，先选回旧对象。
3. 反复使用的对象在 `WM_CREATE` 创建、`WM_DESTROY` 删除，不必每次重画都创建。

泄漏的后果：每个进程的 GDI 句柄数有上限（默认 10000），耗尽后绘图失败、界面异常。

排查方法：任务管理器 →"详细信息"→ 添加"GDI 对象"列；或在代码里查询：

```c
DWORD n = GetGuiResources(GetCurrentProcess(), GR_GDIOBJECTS);
```

### 6.3.6 SelectObject

```c
HGDIOBJ SelectObject(HDC hdc, HGDIOBJ h);   // 返回同类型的旧对象
```

- 画笔、画刷、字体、位图在 DC 里各有一个"槽位"，选入新的会替换同类的旧对象。
- 位图只能选入内存 DC，且同一时刻只能选入一个 DC。
- 区域对象请用 `SelectClipRgn`，它的返回值含义和其他类型不同。

---

## 6.4 文本绘制

### 6.4.1 TextOut

```c
const wchar_t *s = L"你好，GDI";
TextOutW(hdc, 20, 20, s, lstrlenW(s));   // 最后一个参数是字符数，不含结尾 0
```

只画单行，不处理换行符。测量文字大小：

```c
SIZE sz;
GetTextExtentPoint32W(hdc, s, lstrlenW(s), &sz);   // sz.cx 宽，sz.cy 高
```

### 6.4.2 DrawText

在矩形内排版。

```c
RECT rc = { 20, 20, 300, 120 };
DrawTextW(hdc, L"这是一段较长的文字，会在矩形内自动换行。", -1, &rc, DT_WORDBREAK);
```

| 标志 | 效果 |
|---|---|
| `DT_LEFT` / `DT_CENTER` / `DT_RIGHT` | 水平对齐 |
| `DT_VCENTER` | 垂直居中（**需配合 `DT_SINGLELINE`**） |
| `DT_SINGLELINE` | 单行 |
| `DT_WORDBREAK` | 自动换行 |
| `DT_END_ELLIPSIS` | 放不下时末尾显示 `...` |
| `DT_CALCRECT` | 只计算所需矩形，不绘制 |
| `DT_NOPREFIX` | 不把 `&` 当作下划线助记符 |

先量后画：

```c
RECT need = { 0, 0, 200, 0 };
DrawTextW(hdc, text, -1, &need, DT_WORDBREAK | DT_CALCRECT);
// need.bottom 就是宽度 200 时需要的高度
```

### 6.4.3 SetTextColor

```c
COLORREF old = SetTextColor(hdc, RGB(200, 0, 0));
```

### 6.4.4 SetBkColor

设置文字背后的底色（也影响阴影画刷和虚线的间隙）。只在背景模式为 `OPAQUE`（默认）时生效。

```c
SetBkColor(hdc, RGB(255, 255, 0));      // 黄色底
TextOutW(hdc, 10, 10, L"高亮", 2);

SetBkMode(hdc, TRANSPARENT);            // 透明背景，最常用
TextOutW(hdc, 10, 40, L"透明", 2);
```

### 6.4.5 文本对齐

`TextOut` 的对齐基准由 `SetTextAlign` 决定，默认 `TA_LEFT | TA_TOP`。

```c
SetTextAlign(hdc, TA_CENTER | TA_TOP);
TextOutW(hdc, 200, 20, L"以 x=200 为中心", lstrlenW(L"以 x=200 为中心"));

SetTextAlign(hdc, TA_RIGHT | TA_TOP);
TextOutW(hdc, 400, 50, L"右对齐", 3);

SetTextAlign(hdc, TA_LEFT | TA_TOP);   // 记得改回
```

逐行输出时取行高：

```c
TEXTMETRICW tm;
GetTextMetricsW(hdc, &tm);
int lineHeight = tm.tmHeight + tm.tmExternalLeading;
```

### 6.4.6 字体设置

```c
LOGFONTW lf = {0};
lf.lfHeight  = -28;
lf.lfWeight  = FW_NORMAL;
lf.lfItalic  = TRUE;
lf.lfCharSet = DEFAULT_CHARSET;
lstrcpyW(lf.lfFaceName, L"Consolas");

HFONT f = CreateFontIndirectW(&lf);
HFONT old = (HFONT)SelectObject(hdc, f);
TextOutW(hdc, 20, 20, L"Hello", 5);
SelectObject(hdc, old);
DeleteObject(f);
```

让用户挑字体可用通用对话框 `ChooseFontW`（链接 `comdlg32`）。

---

## 6.5 绘图高级基础

### 6.5.1 颜色与 RGB

`COLORREF` 是 32 位整数，内存值为 `0x00BBGGRR`（注意蓝在高位）。

```c
COLORREF c = RGB(255, 128, 0);       // 橙色
int r = GetRValue(c), g = GetGValue(c), b = GetBValue(c);
COLORREF sys = GetSysColor(COLOR_HIGHLIGHT);   // 系统主题色

SetPixel(hdc, 10, 10, c);            // 单点绘制很慢，大量像素用 DIB
```

渐变示例：

```c
for (int x = 0; x < 256; x++) {
    SetDCPenColor(hdc, RGB(x, 0, 255 - x));
    SelectObject(hdc, GetStockObject(DC_PEN));
    MoveToEx(hdc, x, 0, NULL);
    LineTo(hdc, x, 40);
}
```

### 6.5.2 线条样式

| 样式 | 效果 |
|---|---|
| `PS_SOLID` | 实线 |
| `PS_DASH` | 虚线 |
| `PS_DOT` | 点线 |
| `PS_DASHDOT` | 点划线 |
| `PS_NULL` | 不画 |

**`CreatePen` 的虚线样式只在宽度 ≤ 1 时有效。** 要画粗虚线用 `ExtCreatePen`：

```c
LOGBRUSH lb = { BS_SOLID, RGB(0, 0, 0), 0 };
HPEN pen = ExtCreatePen(PS_GEOMETRIC | PS_DASH | PS_ENDCAP_FLAT, 4, &lb, 0, NULL);
```

`SetROP2` 可改变画笔与底图的混合方式。`R2_NOTXORPEN` 画两次会还原，常用于拖动时的"橡皮筋"框。

### 6.5.3 填充模式

多边形自相交时，"哪些部分算内部"由 `SetPolyFillMode` 决定。

```c
POINT star[5] = { {100,10}, {153,173}, {14,72}, {186,72}, {47,173} };

SetPolyFillMode(hdc, ALTERNATE);   // 默认：交替规则，五角星中间是空的
Polygon(hdc, star, 5);

SetPolyFillMode(hdc, WINDING);     // 环绕规则：整个星形填满
Polygon(hdc, star, 5);
```

### 6.5.4 裁剪区域

限制绘图只在某个范围内生效。

```c
int saved = SaveDC(hdc);
IntersectClipRect(hdc, 20, 20, 120, 80);   // 矩形裁剪
TextOutW(hdc, 30, 50, L"超出部分会被切掉超出部分会被切掉", 16);
RestoreDC(hdc, saved);

// 圆形裁剪
HRGN rgn = CreateEllipticRgn(200, 20, 320, 140);
SelectClipRgn(hdc, rgn);       // DC 使用的是副本
DeleteObject(rgn);             // 所以可以立刻删除
Rectangle(hdc, 190, 60, 340, 110);
SelectClipRgn(hdc, NULL);      // 取消
```

### 6.5.5 绘图区域更新

| 函数 | 作用 |
|---|---|
| `InvalidateRect(hwnd, &rc, bErase)` | 标记区域需要重画 |
| `ValidateRect` | 取消标记 |
| `UpdateWindow` | 立即处理待重画区域 |
| `GetUpdateRect` | 查询当前无效矩形 |
| `RedrawWindow` | 组合控制，可连子窗口一起 |

只刷新变化的部分，效率高、闪烁少：

```c
RECT oldRc = { x, y, x + 50, y + 50 };
x += 10;
RECT newRc = { x, y, x + 50, y + 50 };
InvalidateRect(hwnd, &oldRc, TRUE);
InvalidateRect(hwnd, &newRc, TRUE);
```

### 6.5.6 双缓冲绘图

闪烁的原因：先擦成背景色，再画内容，眼睛看到了中间状态。解决办法：**先在内存里画完整一帧，再一次性贴到屏幕**。

```c
case WM_ERASEBKGND:
    return 1;                       // ① 阻止系统擦背景

case WM_PAINT: {
    PAINTSTRUCT ps;
    HDC hdc = BeginPaint(hwnd, &ps);
    RECT rc;
    GetClientRect(hwnd, &rc);

    HDC mem = CreateCompatibleDC(hdc);                         // ② 内存 DC
    HBITMAP bmp = CreateCompatibleBitmap(hdc, rc.right, rc.bottom);
    HBITMAP old = (HBITMAP)SelectObject(mem, bmp);

    FillRect(mem, &rc, (HBRUSH)(COLOR_WINDOW + 1));            // ③ 自己擦
    Ellipse(mem, 20, 20, 120, 120);                            // ④ 画内容

    BitBlt(hdc, 0, 0, rc.right, rc.bottom, mem, 0, 0, SRCCOPY); // ⑤ 一次贴出

    SelectObject(mem, old);
    DeleteObject(bmp);
    DeleteDC(mem);
    EndPaint(hwnd, &ps);
    return 0;
}
```

> `CreateCompatibleBitmap` 要传**屏幕 DC** `hdc`。传 `mem` 会得到黑白位图。

---

## 本章综合示例

双缓冲的弹跳小球，附带虚线框、五角星和自定义字体。

```c
// FILE: ch6_demo.c
#include <windows.h>

static int  g_x = 40, g_y = 40, g_dx = 5, g_dy = 4;
static HFONT g_font;
#define R 25

static void Draw(HDC dc, RECT rc)
{
    FillRect(dc, &rc, (HBRUSH)GetStockObject(WHITE_BRUSH));

    // 虚线边框
    HPEN dash = CreatePen(PS_DASH, 1, RGB(128, 128, 128));
    HGDIOBJ oldPen = SelectObject(dc, dash);
    HGDIOBJ oldBrush = SelectObject(dc, GetStockObject(NULL_BRUSH));
    Rectangle(dc, 10, 10, rc.right - 10, rc.bottom - 10);

    // 五角星
    POINT star[5] = { {100,60}, {135,170}, {41,102}, {159,102}, {65,170} };
    SelectObject(dc, GetStockObject(DC_BRUSH));
    SetDCBrushColor(dc, RGB(255, 200, 0));
    SelectObject(dc, GetStockObject(NULL_PEN));
    SetPolyFillMode(dc, WINDING);
    Polygon(dc, star, 5);

    // 小球
    SelectObject(dc, GetStockObject(BLACK_PEN));
    SetDCBrushColor(dc, RGB(0, 120, 215));
    Ellipse(dc, g_x - R, g_y - R, g_x + R, g_y + R);

    // 文字
    HGDIOBJ oldFont = SelectObject(dc, g_font);
    SetBkMode(dc, TRANSPARENT);
    SetTextColor(dc, RGB(180, 0, 0));
    RECT t = rc;
    DrawTextW(dc, L"GDI 双缓冲动画", -1, &t, DT_CENTER | DT_BOTTOM | DT_SINGLELINE);

    SelectObject(dc, oldFont);
    SelectObject(dc, oldBrush);
    SelectObject(dc, oldPen);
    DeleteObject(dash);
}

static LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wp, LPARAM lp)
{
    switch (msg) {
    case WM_CREATE:
        g_font = CreateFontW(-28, 0, 0, 0, FW_BOLD, FALSE, FALSE, FALSE,
            DEFAULT_CHARSET, OUT_DEFAULT_PRECIS, CLIP_DEFAULT_PRECIS,
            CLEARTYPE_QUALITY, DEFAULT_PITCH, L"微软雅黑");
        SetTimer(hwnd, 1, 16, NULL);
        return 0;

    case WM_TIMER: {
        RECT rc;
        GetClientRect(hwnd, &rc);
        g_x += g_dx;
        g_y += g_dy;
        if (g_x - R < 0)         g_dx =  5;
        if (g_x + R > rc.right)  g_dx = -5;
        if (g_y - R < 0)         g_dy =  4;
        if (g_y + R > rc.bottom) g_dy = -4;
        InvalidateRect(hwnd, NULL, FALSE);
        return 0;
    }

    case WM_ERASEBKGND:
        return 1;

    case WM_PAINT: {
        PAINTSTRUCT ps;
        HDC dc = BeginPaint(hwnd, &ps);
        RECT rc;
        GetClientRect(hwnd, &rc);
        HDC mem = CreateCompatibleDC(dc);
        HBITMAP bmp = CreateCompatibleBitmap(dc, rc.right, rc.bottom);
        HGDIOBJ old = SelectObject(mem, bmp);
        Draw(mem, rc);
        BitBlt(dc, 0, 0, rc.right, rc.bottom, mem, 0, 0, SRCCOPY);
        SelectObject(mem, old);
        DeleteObject(bmp);
        DeleteDC(mem);
        EndPaint(hwnd, &ps);
        return 0;
    }

    case WM_DESTROY:
        KillTimer(hwnd, 1);
        DeleteObject(g_font);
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
    wc.lpszClassName = L"Ch6Demo";
    RegisterClassExW(&wc);

    HWND hwnd = CreateWindowExW(0, L"Ch6Demo", L"第 6 章示例", WS_OVERLAPPEDWINDOW,
        CW_USEDEFAULT, CW_USEDEFAULT, 600, 400, NULL, NULL, hi, NULL);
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

1. 去掉 `WM_ERASEBKGND` 和双缓冲，直接在窗口 DC 上画，观察闪烁。
2. 画一个带刻度和三根指针的时钟（用到 `<math.h>` 的 `sin`/`cos`）。
3. 故意不删除画笔，用任务管理器观察"GDI 对象"数量。
