# Windows 动态库（DLL）完整模拟：从编译、链接到运行

> 本文用一组**假想地址、简化内存布局和伪代码**，完整模拟 Windows PE
> 动态链接过程。
>
> 示例以 Windows x64、MSVC、普通隐式 DLL 导入（非 Delay
> Load）为主要讲解模型。地址均为虚构值，不代表真实程序的固定布局。真实细节会受到编译器、链接器、Windows
> 版本、加载方式和 PE 结构布局影响。

## 1. 先明确目标：程序调用 DLL 中的函数

我们准备两个源文件。

`main.c`：

``` c
#include <stdio.h>

__declspec(dllimport)
int add(int a, int b);

int main(void) {
    int result = add(10, 20);

    printf("result = %d\n", result);

    return 0;
}
```

`math.c`：

``` c
__declspec(dllexport)
int add(int a, int b) {
    return a + b;
}
```

两个关键声明：

-   `__declspec(dllexport)`：告诉 MSVC
    将函数导出，使其他模块能够导入它。
-   `__declspec(dllimport)`：告诉 MSVC 该函数来自外部
    DLL，按导入函数的方式生成引用。

目标是：

-   `add()` 的实现放在 `math.dll` 中。
-   `app.exe` 不复制 `add()` 的完整实现。
-   程序运行时加载 `math.dll`，并调用其中的 `add()`。

## 2. 编译阶段：生成 OBJ

分别编译两个源文件：

``` bat
cl /c main.c
cl /c math.c
```

得到：

``` text
main.obj
math.obj
```

### 2.1 main.obj

主程序目标文件中有 `main()` 的代码，并且需要引用外部函数 `add()`。

简化示意：

``` text
main.obj
┌────────────────────────────────────┐
│ main() 的机器码                     │
│                                    │
│   调用 add(10, 20)                  │
│   调用 printf()                     │
├────────────────────────────────────┤
│ 符号 / 外部引用                     │
│   __imp_add 等导入相关引用           │
├────────────────────────────────────┤
│ 重定位信息                          │
│   等待链接器处理的引用位置            │
└────────────────────────────────────┘
```

具体符号名、调用序列和重定位形式由目标架构与编译器决定。这里用
`__imp_add` 表示常见的导入地址引用概念。

### 2.2 math.obj

``` text
math.obj
┌────────────────────────────────────┐
│ add() 的机器码                      │
│                                    │
│   return a + b                      │
├────────────────────────────────────┤
│ 导出相关信息                        │
│   add                               │
└────────────────────────────────────┘
```

此时 `add()` 还没有最终运行时虚拟地址，因为 DLL
还没有映射到进程地址空间。

## 3. 生成 DLL：math.dll 和 math.lib

使用 MSVC：

``` bat
cl /LD math.c /link /OUT:math.dll
```

通常会生成：

``` text
math.dll
math.lib
math.exp
```

它们的作用：

  文件         作用
  ------------ --------------------------------------------
  `math.dll`   真正的动态链接库，包含函数实现
  `math.lib`   此例中是导入库，供链接 EXE 时使用
  `math.exp`   链接导出信息文件，通常是构建过程的辅助产物

### 3.1 math.dll 内部有什么？

简化示意：

``` text
math.dll
┌────────────────────────────────────┐
│ DOS Header / PE Signature           │
├────────────────────────────────────┤
│ COFF File Header / Optional Header  │
├────────────────────────────────────┤
│ Section Table                       │
├────────────────────────────────────┤
│ .text                               │
│   add() 的机器码                     │
├────────────────────────────────────┤
│ .rdata                              │
│   导出目录等只读数据                  │
├────────────────────────────────────┤
│ Export Directory                    │
│   导出函数 add                       │
└────────────────────────────────────┘
```

假设 `add()` 的 RVA 是：

``` text
RVA(add) = 0x2000
```

RVA 是 Relative Virtual Address（相对虚拟地址），表示相对于 DLL
实际加载基址的偏移。

它不是运行时绝对地址。

### 3.2 math.lib 内部有什么？

这里的 `math.lib` 是**导入库**，不是包含 `add()` 完整实现的静态库。

它向链接器提供信息，使链接器知道：

``` text
add 来自 math.dll。

程序需要 add 时，
应建立对 math.dll 的导入关系。
```

因此：

``` text
math.dll：真正的函数实现
math.lib：帮助链接器建立导入关系
```

注意：Windows 的 `.lib`
扩展名既可能表示静态库，也可能表示导入库，不能只凭扩展名判断内容。

## 4. 链接阶段：生成 app.exe

执行：

``` bat
cl main.obj math.lib /Fe:app.exe
```

链接器拿到：

``` text
main.obj
math.lib
```

它知道：

-   `main.obj` 需要 `add`。
-   `math.lib` 表明 `add` 从 `math.dll` 导入。

因此，链接器生成 EXE，并建立 PE 导入信息。

**链接器不会把 `math.dll` 中 `add()` 的完整机器码复制进 `app.exe`。**

## 5. app.exe 内部：导入表和 IAT

简化示意：

``` text
app.exe
┌────────────────────────────────────┐
│ PE Header                           │
├────────────────────────────────────┤
│ .text                               │
│   main() 的机器码                    │
├────────────────────────────────────┤
│ Import Directory                   │
│   DLL 名称：math.dll                 │
│   导入函数：add                      │
├────────────────────────────────────┤
│ Import Lookup / Name 信息           │
│   用于识别要导入的函数                │
├────────────────────────────────────┤
│ IAT（Import Address Table）         │
│   add 对应的地址表项                 │
└────────────────────────────────────┘
```

实际 PE 文件中，导入目录、导入名称表（INT / ILT）和 IAT
的布局更具体，可能位于 `.idata`
等节区；链接器也可能把不同数据放在其他节区。上图只是逻辑结构。

### 5.1 Import Directory：依赖哪个 DLL？

假设导入信息记录：

``` text
DLL 名称：
    math.dll

导入函数：
    add
```

它告诉 Windows 加载器：

``` text
需要加载 math.dll，
并从中找到 add。
```

与 ELF 中 `DT_NEEDED` 的作用有相似之处，但 PE
导入信息还包含具体导入函数的名称或序号等信息。

### 5.2 IAT：导入地址表

IAT 全称 Import Address Table。

假设 EXE 加载后，IAT 中 `add` 对应的表项位于：

``` text
IAT 表项地址：0x00403000
```

在磁盘上的 PE 文件中，IAT
保存的是导入解析所需的初始信息布局；加载器处理导入时，会把实际函数地址写入相应
IAT 表项。

因此，不要把"文件中的初始 IAT 内容"和"程序加载后已经修复的 IAT
内容"混为一谈。

## 6. 启动阶段：Windows 加载器工作

用户运行：

``` bat
app.exe
```

Windows 创建进程，并把 EXE 映射到进程虚拟地址空间。

### 6.1 映射 EXE

假设：

``` text
app.exe 实际加载基址：0x00400000
main() 的 RVA：       0x00001000
```

则：

``` text
main() 实际地址
= EXE 实际加载基址 + main() RVA
= 0x00400000 + 0x1000
= 0x00401000
```

这里是虚构地址。启用 ASLR 时，实际加载基址可能变化。

### 6.2 读取导入表，寻找 math.dll

加载器读取 EXE 的导入信息：

``` text
Import Directory

DLL：math.dll

导入函数：
    add
```

然后按照 Windows DLL 搜索规则寻找 `math.dll`。

本例假设目录结构：

``` text
C:\WindowsDemo\
├── app.exe
└── math.dll
```

假设加载器成功找到：

``` text
C:\WindowsDemo\math.dll
```

DLL 搜索规则受到应用目录、系统目录、当前目录、PATH、Safe DLL Search
Mode、Known DLLs、加载 API
和进程配置等因素影响。不能简单概括成所有情况下固定的一条搜索顺序。

如果找不到所需 DLL，普通隐式导入通常会导致程序启动失败。

### 6.3 映射 math.dll

假设 DLL 的实际加载基址：

``` text
math.dll 实际加载基址：0x70000000
```

之前假设：

``` text
add() 的 RVA：0x00002000
```

那么：

``` text
add() 实际地址
= DLL 实际加载基址 + add() 的 RVA
= 0x70000000 + 0x2000
= 0x70002000
```

这就是 `add()` 在本次进程中的假想运行时地址。

## 7. 进程虚拟地址空间

现在两个模块都已经映射：

``` text
较高地址
┌────────────────────────────────────┐
│ math.dll                           │
│                                    │
│ 加载基址：0x70000000               │
│                                    │
│ add()：0x70002000                  │
├────────────────────────────────────┤
│                                    │
│        其他映射区域                 │
│                                    │
├────────────────────────────────────┤
│ app.exe                            │
│                                    │
│ 加载基址：0x00400000               │
│                                    │
│ main()：0x00401000                 │
│ IAT：0x00403000                    │
└────────────────────────────────────┘
较低地址
```

这是同一进程的虚拟地址空间中的两个独立映射模块。DLL 不是被整体复制进
EXE。

## 8. 核心步骤：加载器修复 IAT

Windows 加载器已经知道：

``` text
DLL：math.dll
导入函数：add
add() 实际地址：0x70002000
```

于是它把实际函数地址写入 EXE 的 IAT 表项。

假设：

``` text
IAT[add] 表项地址：0x00403000
```

概念性伪代码：

``` c
// 仅为理解 IAT 修复的伪代码，不是真实加载器实现

IAT[add] = 0x70002000;
```

修复前后：

``` text
IAT[add] 表项地址：0x00403000

修复前：
    尚未填入最终的 add() 运行时地址

修复后：
    IAT[add] = 0x70002000
```

现在 IAT 中保存了 `add()` 的实际地址。

普通隐式 DLL 导入通常在程序进入 `main()` 之前完成导入解析。Windows
也支持 Delay Load，可以把部分解析推迟到第一次调用。

## 9. 执行阶段：通过 IAT 调用 add()

在使用 `__declspec(dllimport)` 的典型 MSVC x64
编译方式下，调用可以表现为类似：

``` asm
call qword ptr [__imp_add]
```

概念上：

1.  读取 `__imp_add` 对应的 IAT 表项地址。
2.  从 IAT 表项读取其中保存的函数地址。
3.  间接跳转到该地址执行函数。

假设：

``` text
IAT 表项地址：0x00403000
IAT 表项内容：0x70002000
```

执行过程：

``` text
main()
  │
  ▼
call [__imp_add]
  │
  ▼
读取 IAT 表项（0x00403000）
  │
  ▼
取出其中的值（0x70002000）
  │
  ▼
跳转到 math.dll 中的 add()
  │
  ▼
执行 a + b
  │
  ▼
返回 main()
```

可以把这次调用画成：

``` text
app.exe
┌────────────────────────────┐
│ main()                     │
│                            │
│ call [__imp_add]           │
└──────────────┬─────────────┘
               │
               ▼
┌────────────────────────────┐
│ IAT                        │
│                            │
│ 0x00403000                 │
│       │                    │
│       └──> 0x70002000      │
└──────────────┬─────────────┘
               │
               ▼
┌────────────────────────────┐
│ math.dll                   │
│                            │
│ add()：0x70002000          │
│                            │
│ return a + b               │
└────────────────────────────┘
```

在 Windows x64 ABI 下，整数参数通常通过寄存器传递，整数返回值通常通过
`RAX` 返回。这里不展开具体寄存器传参细节。

因此：

``` c
add(10, 20)
```

返回：

``` text
30
```

## 10. 第二次调用

再次调用：

``` c
add(30, 40);
```

普通导入方式下，IAT 已经修复，不需要每次重新搜索 DLL 和函数名称。

``` text
调用 add
   │
   ▼
读取 IAT[add]
   │
   ▼
得到 0x70002000
   │
   ▼
跳转到 add()
   │
   ▼
返回 70
```

## 11. Windows 为什么使用 IAT？

如果每个调用点都直接写入 DLL
函数的绝对地址，那么加载基址变化时就需要处理这些调用点。

使用 IAT 的方式：

``` text
调用点 A ──┐
调用点 B ──┼──> IAT[add] ──> add()
调用点 C ──┘
```

多个调用点可以通过导入地址表中的同一个表项取得函数地址。

优势包括：

-   调用指令不必直接包含 DLL 函数的最终绝对地址。
-   加载器可以集中修复导入地址表。
-   DLL 实际加载地址变化时，可以更新 IAT 中的地址。
-   不需要逐个修改所有调用点。

## 12. Base Relocation 和 IAT 修复不是一回事

这两个概念很容易混淆。

### 12.1 Base Relocation（基址重定位）

假设 DLL 的首选 Image Base 是：

``` text
0x10000000
```

但这个地址被占用，实际加载到了：

``` text
0x70000000
```

DLL
内部某些需要绝对地址的引用可能需要根据新的加载基址调整。这是基址重定位。

### 12.2 IAT 修复

IAT 修复解决的是：

``` text
EXE 需要调用 DLL 中的 add()

加载器找到 add()

把 add() 的实际运行时地址写入 IAT
```

对比：

  机制              解决的问题
  ----------------- ----------------------------------------------
  Base Relocation   DLL 换了加载基址，内部需要调整的地址怎么办？
  IAT 修复          EXE 要调用 DLL 函数，实际函数地址在哪里？

## 13. 显式动态加载：LoadLibrary / GetProcAddress

除了在 EXE 的导入表中声明 DLL，还可以由程序在运行过程中主动加载 DLL。

示例：

``` c
#include <windows.h>

typedef int (*AddFunc)(int, int);

int main(void) {
    HMODULE dll = LoadLibraryA("math.dll");

    if (dll == NULL) {
        return 1;
    }

    AddFunc add = (AddFunc)GetProcAddress(dll, "add");

    if (add == NULL) {
        FreeLibrary(dll);
        return 1;
    }

    int result = add(10, 20);

    FreeLibrary(dll);

    return result;
}
```

三个重要函数：

  函数                 作用
  -------------------- --------------------------------------
  `LoadLibraryA()`     加载 DLL，或增加已加载模块的引用计数
  `GetProcAddress()`   根据导出名称或序号获取函数地址
  `FreeLibrary()`      减少模块引用计数，满足条件时允许卸载

这叫显式动态加载，与前面的隐式导入不同。

## 14. DLL 版本与并行版本

Windows PE 导入表通常记录 DLL 模块名，例如：

``` text
math.dll
```

它不像 ELF SONAME 那样，普遍使用一个由 DLL 内部声明的 ABI
主版本名称作为统一机制。

常见版本管理方式包括：

### 14.1 使用不同文件名

``` text
math.dll
math2.dll
```

旧程序导入 `math.dll`，新程序导入 `math2.dll`，两个版本可以并存。

### 14.2 Side-by-Side（SxS）

Windows 还提供 Side-by-Side
程序集机制。通过程序集清单（Manifest）等信息，可以让不同应用使用不同版本的组件。

但并非所有 DLL 都使用 SxS。普通 DLL
仍然广泛依赖模块名、加载搜索规则和应用部署方式。

## 15. Linux SO 与 Windows DLL 的关键对照

  对比                 Linux ELF                Windows PE
  -------------------- ------------------------ ----------------------------
  动态库               `.so`                    `.dll`
  目标文件             `.o`                     `.obj`
  静态库               `.a`                     `.lib`
  动态导入辅助文件     开发链接名通常为 `.so`   导入库通常为 `.lib`
  可执行文件依赖信息   `DT_NEEDED`              PE Import Directory
  函数地址表           GOT / GOTPLT             IAT
  传统调用入口         PLT                      通常通过 IAT 间接调用
  常见绑定时机         可采用延迟绑定           普通隐式导入通常启动时解析
  运行时加载器         ELF 动态链接器           Windows 加载器

两者的共同思想：

``` text
程序不必把动态库函数的最终运行时地址
写死在每一条调用指令中。

而是：

记录依赖
   ↓
加载动态库
   ↓
查找函数
   ↓
填入地址表
   ↓
通过地址表调用函数
```

## 16. 全流程总图

``` text
                  编译阶段
                     │
         ┌───────────┴───────────┐
         ▼                       ▼
       main.c                  math.c
         │                       │
         ▼                       ▼
      main.obj                math.obj
         │                       │
         │                       ▼
         │                 math.dll
         │                       │
         │                 math.lib
         │                       │
         └───────────┬───────────┘
                     │
                     ▼
                   链接器
                     │
                     ▼
                  app.exe
                     │
             PE 导入目录 + IAT
                     │
                     ▼
                 程序启动
                     │
                     ▼
               Windows 加载器
                     │
                     ▼
                映射 app.exe
                     │
                     ▼
              读取 DLL 导入信息
                     │
                     ▼
               查找 math.dll
                     │
                     ▼
                映射 math.dll
                     │
                     ▼
                查找 add()
                     │
                     ▼
                 修复 IAT
                     │
                     ▼
                 执行 main()
                     │
                     ▼
              call [__imp_add]
                     │
                     ▼
                 读取 IAT
                     │
                     ▼
               跳转到 add()
                     │
                     ▼
                 返回结果
```

## 17. 核心概念速记

  ------------------------------------------------------------------------------------------
  概念                                一句话理解
  ----------------------------------- ------------------------------------------------------
  `.obj`                              Windows 编译器生成的目标文件

  `.dll`                              Windows 动态链接库，包含可导出的函数等内容

  `.lib`（导入库）                    帮助链接器建立 DLL 导入关系，不等于 DLL 的函数实现

  Export Directory                    DLL 的导出信息，描述可供外部使用的导出项

  Import Directory                    EXE 记录的 DLL 和导入函数信息

  IAT                                 导入地址表，加载器会把导入函数的实际地址写入对应表项

  RVA                                 相对于模块实际加载基址的地址偏移

  Image Base                          PE 文件的首选映像基址；实际加载地址可能不同

  Base Relocation                     模块实际加载基址变化时，对需要调整的内部地址进行修正

  `LoadLibrary`                       显式加载 DLL

  `GetProcAddress`                    查找 DLL 导出的函数地址

  `FreeLibrary`                       减少 DLL 引用计数
  ------------------------------------------------------------------------------------------

**最重要的关系：**

``` text
EXE 的导入表记录 DLL 和函数
        ↓
Windows 加载器映射 DLL
        ↓
找到导出的函数
        ↓
把函数地址写入 IAT
        ↓
程序通过 IAT 间接调用函数
```
