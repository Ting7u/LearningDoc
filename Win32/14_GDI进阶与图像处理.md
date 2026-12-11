# 第 14 章 GDI 进阶与图像处理

> 编译：`gcc -municode -mwindows demo.c -o demo.exe -lgdi32 -lmsimg32`
> 或 MSVC：`cl /utf-8 demo.c user32.lib gdi32.lib msimg32.lib`

---

## 14.1 位图操作

### 14.1.1 HBITMAP

`HBITMAP` 是 GDI 位图对象的句柄。查询信息：

```c
BITMAP bm;
GetObjectW(hbmp, sizeof(bm), &bm);
// bm.bmWidth, bm.bmHeight, bm.bmBitsPixel, bm.bmWidthBytes
```

用完 `DeleteObject`。

### 14.1.2 LoadImage

```c
HANDLE LoadImageW(HINSTANCE hInst, LPCWSTR name, UINT type,
                  int cx, int cy, UINT flags);
```

```c
// 从文件
HBITMAP a = (HBITMAP)LoadImageW(NULL, L"photo.bmp", IMAGE_BITMAP, 0, 0,
                                LR_LOADFROMFILE | LR_CREATEDIBSECTION);
// 从资源
HBITMAP b = (HBITMAP)LoadImageW(hInst, MAKEINTRESOURCEW(IDB_LOGO),
                                IMAGE_BITMAP, 0, 0, 0);
```

`LR_CREATEDIBSECTION` 得到 DIB 段，保留原颜色格式，可以访问像素。相对路径以**当前工作目录**为准，不一定是 EXE 所在目录。

### 14.1.3 BitBlt

位块传输：把源 DC 的一块矩形拷到目标 DC。

```c
BitBlt(dst, x, y, w, h, src, sx, sy, SRCCOPY);
```

| 光栅操作 | 效果 |
|---|---|
| `SRCCOPY` | 直接复制 |
| `SRCAND` / `SRCPAINT` | 按位与 / 或（老式透明掩码技术） |
| `SRCINVERT` | 异或 |
| `NOTSRCCOPY` | 反色 |
| `BLACKNESS` / `WHITENESS` | 填黑 / 白 |

截取屏幕：

```c
HDC screen = GetDC(NULL);
HDC mem = CreateCompatibleDC(screen);
HBITMAP shot = CreateCompatibleBitmap(screen, 400, 300);
HGDIOBJ old = SelectObject(mem, shot);
BitBlt(mem, 0, 0, 400, 300, screen, 0, 0, SRCCOPY);
SelectObject(mem, old);
DeleteDC(mem);
ReleaseDC(NULL, screen);
// shot 可用于显示或保存
```

### 14.1.4 StretchBlt

带缩放的传输。

```c
SetStretchBltMode(dst, HALFTONE);   // 缩小时质量较好
SetBrushOrgEx(dst, 0, 0, NULL);     // HALFTONE 之后应调用
StretchBlt(dst, 0, 0, dw, dh, src, 0, 0, sw, sh, SRCCOPY);
```

宽或高给负值可以镜像：

```c
// 水平翻转
StretchBlt(dst, w - 1, 0, -w, h, src, 0, 0, w, h, SRCCOPY);
```

### 14.1.5 内存 DC

内存 DC 是"画在内存里的画布"。**新建时里面只有一个 1×1 的单色位图**，必须选入自己的位图。

```c
HDC mem = CreateCompatibleDC(screenDC);
HBITMAP bmp = CreateCompatibleBitmap(screenDC, w, h);  // 用屏幕 DC！
HGDIOBJ old = SelectObject(mem, bmp);
// 在 mem 上随意绘图
SelectObject(mem, old);
DeleteObject(bmp);
DeleteDC(mem);
```

### 14.1.6 DIB 与 DDB

| | DDB（设备相关位图） | DIB（设备无关位图） |
|---|---|---|
| 像素格式 | 由设备决定 | 自带描述信息 |
| 直接读写像素 | 不能 | DIB 段可以 |
| 保存到文件 | 需先转换 | 直接对应 BMP |
| 创建 | `CreateCompatibleBitmap` | `CreateDIBSection` |

**创建 DIB 段**：

```c
BITMAPINFO bi = {0};
bi.bmiHeader.biSize        = sizeof(BITMAPINFOHEADER);
bi.bmiHeader.biWidth       = w;
bi.bmiHeader.biHeight      = -h;       // 负数：自上而下，第一行在最上面
bi.bmiHeader.biPlanes      = 1;
bi.bmiHeader.biBitCount    = 32;
bi.bmiHeader.biCompression = BI_RGB;

DWORD *pixels = NULL;
HBITMAP dib = CreateDIBSection(NULL, &bi, DIB_RGB_COLORS, (void **)&pixels, NULL, 0);
pixels[y * w + x] = 0x00FF0000;        // 0x00RRGGBB → 红色
```

DDB 与 DIB 互转用 `GetDIBits` / `SetDIBits`（调用 `GetDIBits` 时位图不应选在 DC 里）。直接访问像素前如果刚用 GDI 画过，先调用 `GdiFlush()`。

---

## 14.2 图像处理

### 14.2.1 BMP 文件结构

```
┌────────────────────────┐
│ BITMAPFILEHEADER 14字节│ "BM"、文件大小、像素数据偏移
├────────────────────────┤
│ BITMAPINFOHEADER 40字节│ 宽、高、位数、压缩方式
├────────────────────────┤
│ 调色板（8 位及以下才有）│
├────────────────────────┤
│ 像素数据               │ 每行按 4 字节对齐
└────────────────────────┘
```

（还有更大的 V4、V5 信息头，所以定位像素要用 `bfOffBits`，不要写死 54。）

保存 32 位 DIB：

```c
BOOL SaveBmp32(const wchar_t *path, const DWORD *pixels, int w, int h)
{
    BITMAPFILEHEADER fh = {0};
    BITMAPINFOHEADER ih = {0};
    DWORD size = (DWORD)w * h * 4, written;

    fh.bfType    = 0x4D42;                       // "BM"
    fh.bfOffBits = sizeof(fh) + sizeof(ih);
    fh.bfSize    = fh.bfOffBits + size;
    ih.biSize = sizeof(ih);
    ih.biWidth = w;
    ih.biHeight = -h;
    ih.biPlanes = 1;
    ih.biBitCount = 32;

    HANDLE f = CreateFileW(path, GENERIC_WRITE, 0, NULL, CREATE_ALWAYS,
                           FILE_ATTRIBUTE_NORMAL, NULL);
    if (f == INVALID_HANDLE_VALUE) return FALSE;
    BOOL ok = WriteFile(f, &fh, sizeof(fh), &written, NULL)
           && WriteFile(f, &ih, sizeof(ih), &written, NULL)
           && WriteFile(f, pixels, size, &written, NULL);
    CloseHandle(f);
    return ok;
}
```

自上而下（负高度）的 BMP 是合法的，但个别老软件支持不佳。

### 14.2.2 图像像素数据

每行字节数（stride）：

```c
int stride = ((width * bitsPerPixel + 31) / 32) * 4;
```

例：宽 3 的 24 位图，一行 9 字节有效数据，对齐后 12 字节。

高度为**正数**时数据从**最下面一行**开始存。

```c
// 24 位、自下而上的位图中取 (x, y)
BYTE *row = bits + (height - 1 - y) * stride;
BYTE *p = row + x * 3;        // p[0]=B, p[1]=G, p[2]=R
```

### 14.2.3 RGB 与像素格式

| 格式 | 每像素 | 内存字节顺序 |
|---|---|---|
| 8 位 | 1 字节 | 调色板索引 |
| 16 位 | 2 字节 | 常见 5-5-5 或 5-6-5 |
| 24 位 | 3 字节 | B, G, R |
| 32 位 | 4 字节 | B, G, R, A（或保留） |

**注意两种顺序**：`COLORREF` 是 `0x00BBGGRR`，32 位 DIB 的 DWORD 是 `0xAARRGGBB`。

```c
#define PIXEL(r,g,b) (((DWORD)(r) << 16) | ((DWORD)(g) << 8) | (DWORD)(b))

// 灰度化
for (int i = 0; i < w * h; i++) {
    DWORD c = pixels[i];
    int r = (c >> 16) & 0xFF, g = (c >> 8) & 0xFF, b = c & 0xFF;
    int gray = (r * 299 + g * 587 + b * 114) / 1000;
    pixels[i] = PIXEL(gray, gray, gray);
}
// 反色：pixels[i] ^= 0x00FFFFFF;
```

### 14.2.4 图像缩放

除了 `StretchBlt`，自己实现**最近邻插值**有助于理解原理：

```c
void ScaleNearest(const DWORD *src, int sw, int sh, DWORD *dst, int dw, int dh)
{
    for (int y = 0; y < dh; y++) {
        int sy = y * sh / dh;
        for (int x = 0; x < dw; x++)
            dst[y * dw + x] = src[sy * sw + x * sw / dw];
    }
}
```

保持宽高比地适应一个矩形：

```c
double sx = (double)boxW / imgW, sy = (double)boxH / imgH;
double s = sx < sy ? sx : sy;
int dw = (int)(imgW * s), dh = (int)(imgH * s);
int x = (boxW - dw) / 2, y = (boxH - dh) / 2;
```

### 14.2.5 图像裁剪

裁剪就是只传输源图的一部分：

```c
// 取源图 (50,40) 起 100×80 的区域，原尺寸显示在 (10,10)
BitBlt(dc, 10, 10, 100, 80, mem, 50, 40, SRCCOPY);
```

要得到一张新位图，就把目标换成另一个内存 DC。

### 14.2.6 透明绘制基础

**① 指定透明色** `TransparentBlt`（链接 `msimg32`）

```c
TransparentBlt(dc, x, y, w, h, mem, 0, 0, w, h, RGB(255, 0, 255));  // 洋红视为透明
```

**② 整体半透明** `AlphaBlend`

```c
BLENDFUNCTION bf = { AC_SRC_OVER, 0, 128, 0 };   // 约 50% 不透明
AlphaBlend(dc, x, y, w, h, mem, 0, 0, w, h, bf);
```

**③ 逐像素透明**：32 位位图，最后一项填 `AC_SRC_ALPHA`。像素必须是**预乘 Alpha** 格式：

```c
BYTE a = 128;
BYTE pr = r * a / 255, pg = g * a / 255, pb = b * a / 255;
pixel = ((DWORD)a << 24) | (pr << 16) | (pg << 8) | pb;
BLENDFUNCTION bf = { AC_SRC_OVER, 0, 255, AC_SRC_ALPHA };
```

---

## 14.3 绘图进阶

### 14.3.1 区域 Region

区域是任意形状的像素集合，可组合、填充、做命中测试和裁剪。

```c
HRGN a = CreateRectRgn(20, 20, 120, 120);
HRGN b = CreateEllipticRgn(70, 70, 180, 180);
HRGN r = CreateRectRgn(0, 0, 0, 0);         // 结果容器必须先存在
CombineRgn(r, a, b, RGN_XOR);               // RGN_OR / AND / DIFF / COPY

FillRgn(dc, r, (HBRUSH)GetStockObject(GRAY_BRUSH));
BOOL hit = PtInRegion(r, mouseX, mouseY);

DeleteObject(a); DeleteObject(b); DeleteObject(r);
```

**异形窗口**：

```c
RECT rc;
GetWindowRect(hwnd, &rc);
HRGN shape = CreateEllipticRgn(0, 0, rc.right - rc.left, rc.bottom - rc.top);
SetWindowRgn(hwnd, shape, TRUE);   // 之后区域归系统所有，不要再删除或使用
```

### 14.3.2 路径 Path

把一系列绘图命令记录下来，再统一描边、填充或裁剪。

```c
BeginPath(dc);
MoveToEx(dc, 50, 50, NULL);
LineTo(dc, 150, 50);
POINT bez[] = { {200, 100}, {100, 150}, {50, 120} };
PolyBezierTo(dc, bez, 3);        // 贝塞尔曲线
CloseFigure(dc);
EndPath(dc);
StrokeAndFillPath(dc);           // 或 StrokePath / FillPath
```

绘制/使用一次后路径即被丢弃。

**文字轮廓**（需要 TrueType 字体）：

```c
SetBkMode(dc, TRANSPARENT);
BeginPath(dc);
TextOutW(dc, 20, 20, L"镂空文字", 4);
EndPath(dc);
StrokePath(dc);                  // 或 SelectClipPath(dc, RGN_COPY) 做图案字
```

### 14.3.3 映射模式

映射模式决定**逻辑单位**如何换算成设备像素。

| 模式 | 1 逻辑单位 | y 方向 |
|---|---|---|
| `MM_TEXT`（默认） | 1 像素 | 向下 |
| `MM_LOMETRIC` | 0.1 mm | 向上 |
| `MM_HIMETRIC` | 0.01 mm | 向上 |
| `MM_LOENGLISH` | 0.01 英寸 | 向上 |
| `MM_TWIPS` | 1/1440 英寸 | 向上 |
| `MM_ISOTROPIC` | 自定义，x、y 比例相同 | 自定义 |
| `MM_ANISOTROPIC` | 自定义，x、y 独立 | 自定义 |

屏幕上的"毫米""英寸"是按系统报告的 DPI 换算的，**用尺子量不一定准**；打印机上更接近实际。

让图形随窗口缩放：

```c
SetMapMode(dc, MM_ISOTROPIC);
SetWindowExtEx(dc, 1000, 1000, NULL);          // 逻辑范围
SetViewportExtEx(dc, rc.right, rc.bottom, NULL);
Ellipse(dc, 100, 100, 900, 900);               // 总是正圆
```

鼠标坐标是设备坐标，命中测试前用 `DPtoLP` 转换，反向用 `LPtoDP`。

### 14.3.4 坐标变换

世界变换支持旋转、缩放、错切和平移。

```
x' = x*eM11 + y*eM21 + eDx
y' = x*eM12 + y*eM22 + eDy
```

```c
#include <math.h>

SetGraphicsMode(dc, GM_ADVANCED);              // 必须先开启
double rad = 30.0 * 3.14159265358979 / 180.0;
XFORM xf;
xf.eM11 = (FLOAT)cos(rad);  xf.eM12 = (FLOAT)sin(rad);
xf.eM21 = (FLOAT)-sin(rad); xf.eM22 = (FLOAT)cos(rad);
xf.eDx  = 200;              xf.eDy  = 150;     // 旋转中心
SetWorldTransform(dc, &xf);

Rectangle(dc, -50, -30, 50, 30);               // 以原点为中心画，结果是旋转后的矩形

ModifyWorldTransform(dc, NULL, MWT_IDENTITY);  // 复位
SetGraphicsMode(dc, GM_COMPATIBLE);
```

### 14.3.5 动画绘制基础

要素：

1. **定时驱动**（`SetTimer` 或 `PeekMessage` 循环）。
2. **按经过时间更新**，速度不受帧率影响。
3. **双缓冲**避免闪烁。
4. 后备缓冲只在窗口大小改变时重建。

```c
ULONGLONG now = GetTickCount64();
double dt = (now - last) / 1000.0;   // 秒
last = now;
x += speed * dt;                     // speed 单位：像素/秒
```

（`GetTickCount64` 的分辨率有限，要求更平滑时改用 `QueryPerformanceCounter`。）

---

## 本章综合示例

程序生成一张 DIB 图像，演示缩放、裁剪、透明、半透明和旋转动画。按 `G` 灰度化，按 `S` 保存为 `out.bmp`。

```c
// FILE: ch14_demo.c
#include <windows.h>
#include <math.h>

#define IW 128
#define IH 128

static HBITMAP g_img, g_back;
static HDC g_imgDC, g_backDC;
static HGDIOBJ g_oldImg, g_oldBack;
static DWORD *g_pix;
static int g_cw, g_ch;
static double g_angle;
static ULONGLONG g_last;

static void MakeImage(void)
{
    BITMAPINFO bi = {0};
    bi.bmiHeader.biSize = sizeof(BITMAPINFOHEADER);
    bi.bmiHeader.biWidth = IW;
    bi.bmiHeader.biHeight = -IH;
    bi.bmiHeader.biPlanes = 1;
    bi.bmiHeader.biBitCount = 32;
    g_img = CreateDIBSection(NULL, &bi, DIB_RGB_COLORS, (void **)&g_pix, NULL, 0);
    if (!g_img) return;
    for (int y = 0; y < IH; y++)
        for (int x = 0; x < IW; x++) {
            int dx = x - IW / 2, dy = y - IH / 2;
            g_pix[y * IW + x] = (dx * dx + dy * dy > 60 * 60)
                ? 0x00FF00FF                                   // 洋红：作透明色
                : (DWORD)((x * 2) << 16 | (y * 2) << 8 | 160);
        }
    g_imgDC = CreateCompatibleDC(NULL);
    g_oldImg = SelectObject(g_imgDC, g_img);
}

static void Gray(void)
{
    GdiFlush();
    for (int i = 0; i < IW * IH; i++) {
        DWORD c = g_pix[i];
        if (c == 0x00FF00FF) continue;
        int v = (((c >> 16) & 255) * 299 + ((c >> 8) & 255) * 587 + (c & 255) * 114) / 1000;
        g_pix[i] = (DWORD)(v << 16 | v << 8 | v);
    }
}

static BOOL Save(const wchar_t *path)
{
    BITMAPFILEHEADER fh = {0};
    BITMAPINFOHEADER ih = {0};
    DWORD size = IW * IH * 4, n;
    fh.bfType = 0x4D42;
    fh.bfOffBits = sizeof(fh) + sizeof(ih);
    fh.bfSize = fh.bfOffBits + size;
    ih.biSize = sizeof(ih);
    ih.biWidth = IW;
    ih.biHeight = -IH;
    ih.biPlanes = 1;
    ih.biBitCount = 32;
    HANDLE f = CreateFileW(path, GENERIC_WRITE, 0, NULL, CREATE_ALWAYS,
                           FILE_ATTRIBUTE_NORMAL, NULL);
    if (f == INVALID_HANDLE_VALUE) return FALSE;
    BOOL ok = WriteFile(f, &fh, sizeof(fh), &n, NULL)
           && WriteFile(f, &ih, sizeof(ih), &n, NULL)
           && WriteFile(f, g_pix, size, &n, NULL);
    CloseHandle(f);
    return ok;
}

static void FreeBack(void)
{
    if (g_backDC) {
        SelectObject(g_backDC, g_oldBack);
        DeleteObject(g_back);
        DeleteDC(g_backDC);
        g_backDC = NULL;
    }
}

static void Resize(HWND hwnd, int w, int h)
{
    FreeBack();
    if (w <= 0 || h <= 0) return;
    HDC dc = GetDC(hwnd);
    g_backDC = CreateCompatibleDC(dc);
    g_back = CreateCompatibleBitmap(dc, w, h);
    g_oldBack = SelectObject(g_backDC, g_back);
    ReleaseDC(hwnd, dc);
    g_cw = w;
    g_ch = h;
}

static void Label(HDC dc, int x, int y, const wchar_t *s)
{
    TextOutW(dc, x, y, s, lstrlenW(s));
}

static void Render(HDC dc)
{
    RECT rc = { 0, 0, g_cw, g_ch };
    FillRect(dc, &rc, (HBRUSH)GetStockObject(LTGRAY_BRUSH));
    SetBkMode(dc, TRANSPARENT);

    Label(dc, 20, 10, L"原图");
    BitBlt(dc, 20, 30, IW, IH, g_imgDC, 0, 0, SRCCOPY);

    Label(dc, 170, 10, L"缩放 50%");
    SetStretchBltMode(dc, HALFTONE);
    SetBrushOrgEx(dc, 0, 0, NULL);
    StretchBlt(dc, 170, 30, IW / 2, IH / 2, g_imgDC, 0, 0, IW, IH, SRCCOPY);

    Label(dc, 260, 10, L"裁剪中心");
    BitBlt(dc, 260, 30, 64, 64, g_imgDC, 32, 32, SRCCOPY);

    Label(dc, 350, 10, L"透明色");
    TransparentBlt(dc, 350, 30, IW, IH, g_imgDC, 0, 0, IW, IH, RGB(255, 0, 255));

    Label(dc, 20, 175, L"半透明");
    BLENDFUNCTION bf = { AC_SRC_OVER, 0, 110, 0 };
    AlphaBlend(dc, 20, 195, IW, IH, g_imgDC, 0, 0, IW, IH, bf);

    // 旋转动画
    SetGraphicsMode(dc, GM_ADVANCED);
    XFORM xf;
    xf.eM11 = (FLOAT)cos(g_angle);  xf.eM12 = (FLOAT)sin(g_angle);
    xf.eM21 = (FLOAT)-sin(g_angle); xf.eM22 = (FLOAT)cos(g_angle);
    xf.eDx = 330;
    xf.eDy = 270;
    SetWorldTransform(dc, &xf);
    RoundRect(dc, -60, -35, 60, 35, 16, 16);
    SetTextAlign(dc, TA_CENTER);
    Label(dc, 0, -8, L"旋转中");
    SetTextAlign(dc, TA_LEFT);
    ModifyWorldTransform(dc, NULL, MWT_IDENTITY);
    SetGraphicsMode(dc, GM_COMPATIBLE);
}

static LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wp, LPARAM lp)
{
    switch (msg) {
    case WM_CREATE:
        MakeImage();
        if (!g_img) return -1;
        g_last = GetTickCount64();
        SetTimer(hwnd, 1, 16, NULL);
        return 0;

    case WM_SIZE:
        Resize(hwnd, LOWORD(lp), HIWORD(lp));
        return 0;

    case WM_TIMER: {
        ULONGLONG now = GetTickCount64();
        g_angle += 1.5 * (now - g_last) / 1000.0;   // 弧度/秒
        g_last = now;
        InvalidateRect(hwnd, NULL, FALSE);
        return 0;
    }

    case WM_KEYDOWN:
        if (wp == 'G') Gray();
        if (wp == 'S')
            MessageBoxW(hwnd, Save(L"out.bmp") ? L"已保存 out.bmp" : L"保存失败",
                        L"提示", MB_OK);
        InvalidateRect(hwnd, NULL, FALSE);
        return 0;

    case WM_ERASEBKGND:
        return 1;

    case WM_PAINT: {
        PAINTSTRUCT ps;
        HDC dc = BeginPaint(hwnd, &ps);
        if (g_backDC) {
            Render(g_backDC);
            BitBlt(dc, 0, 0, g_cw, g_ch, g_backDC, 0, 0, SRCCOPY);
        }
        EndPaint(hwnd, &ps);
        return 0;
    }

    case WM_DESTROY:
        KillTimer(hwnd, 1);
        FreeBack();
        if (g_imgDC) {
            SelectObject(g_imgDC, g_oldImg);
            DeleteDC(g_imgDC);
            DeleteObject(g_img);
        }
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
    wc.lpszClassName = L"Ch14Demo";
    RegisterClassExW(&wc);
    HWND hwnd = CreateWindowExW(0, L"Ch14Demo", L"第 14 章示例  (G 灰度 / S 保存)",
        WS_OVERLAPPEDWINDOW, CW_USEDEFAULT, CW_USEDEFAULT, 540, 400,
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

## 练习

1. 增加按键 `N` 实现反色，按键 `H` 实现水平翻转。
2. 用 `LoadImageW` 把保存的 `out.bmp` 读回来显示。
3. 用区域做一个圆形无边框窗口，并支持拖动（结合 3.3.3）。
