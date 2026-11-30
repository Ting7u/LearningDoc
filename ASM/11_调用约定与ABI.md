# 第 11 章　调用约定与 ABI

> 本章把第 10 章"栈与过程调用"的细节标准化：**不同编译器、不同语言、不同模块之间，凭什么能互相调用？** 答案就是 ABI。

---

## 11.0 本章导读

### API 与 ABI

| | API（应用编程接口） | ABI（应用二进制接口） |
|---|---|---|
| 层次 | 源代码级 | 二进制级 |
| 约定内容 | 函数名、参数类型、语义 | 参数放哪个寄存器/栈位置、谁清栈、哪些寄存器要保存、结构体布局、名字符号、异常展开信息…… |
| 不一致的后果 | 编译错误 | **编译通过，运行时崩溃或结果错乱** |

**调用约定（calling convention）** 是 ABI 中专门规定"函数怎么被调用"的部分，包括：

1. 参数如何传递（寄存器？栈？顺序？）
2. 返回值放哪里
3. 谁负责清理栈（调用者 / 被调用者）
4. 哪些寄存器必须保存（调用者保存 / 被调用者保存）
5. 栈对齐、red zone、shadow space 等细节

---

## 11.1 32 位 x86 调用约定

### 11.1.1 总览

| 约定 | 参数传递 | 清栈者 | 返回值 | 常见平台 |
|------|----------|--------|--------|----------|
| **cdecl** | 全部栈，**从右到左** | 调用者 | `eax`（浮点 `st0`） | C 的默认约定（Linux/Windows） |
| **stdcall** | 全部栈，从右到左 | **被调用者**（`ret n`） | `eax` | Win32 API（`WINAPI`） |
| **fastcall** | 前 2 个 DWORD 参数 `ecx`、`edx`，其余栈 | 被调用者 | `eax` | MSVC/GCC（`__fastcall`），各编译器细节有差异 |
| **thiscall** | `this` 放 `ecx`，其余栈，从右到左 | 被调用者（MSVC） | `eax` | MSVC 的 C++ 成员函数；GCC 则把 `this` 当作第一个栈参数（等同 cdecl） |

**通用规则（32 位）**：`eax ecx edx` 为调用者保存（可被随意改写），`ebx esi edi ebp` 为被调用者保存（必须保留）。

### 11.1.2 cdecl

```c
int add3(int a, int b, int c);
add3(1, 2, 3);
```

```nasm
; 调用者
    push 3
    push 2
    push 1
    call add3
    add  esp, 12          ; ★ 调用者清栈

; 被调用者
add3:
    mov  eax, [esp + 4]   ; a
    add  eax, [esp + 8]   ; b
    add  eax, [esp + 12]  ; c
    ret                   ; ★ 普通 ret
```

特点：因为由调用者清栈，所以**支持变长参数**（`printf`）；每个调用点都带一条 `add esp, N`，代码略大。

### 11.1.3 stdcall

```nasm
; 调用者（不清栈）
    push 3
    push 2
    push 1
    call _add3@12

; 被调用者
_add3@12:
    mov  eax, [esp + 4]
    add  eax, [esp + 8]
    add  eax, [esp + 12]
    ret  12               ; ★ 被调用者清栈：ret 弹出返回地址后再 esp += 12
```

特点：代码紧凑（清栈代码只在被调用者里出现一次）；**不支持变长参数**。若调用者与被调用者对约定理解不一致（例如函数指针类型声明错），栈会被"清多了"或"没清"，程序在稍后某处崩溃——这是 Win32 回调函数最常见的 bug。

### 11.1.4 fastcall（MSVC 版）

```nasm
; int __fastcall f(int a, int b, int c, int d)
; a → ecx, b → edx, c, d → 栈（从右到左），被调用者清栈
    push d
    push c
    mov  edx, b
    mov  ecx, a
    call @f@16
```

注意：不同编译器对 `fastcall` 的细节不完全一致（例如 GCC 也用 ecx/edx，但对结构体、小于 DWORD 的参数处理有差异），跨编译器时要小心。

### 11.1.5 thiscall

MSVC：

```cpp
class A { public: int add(int x, int y); };
a.add(1, 2);
```

```nasm
    push 2
    push 1
    lea  ecx, [a]         ; this → ecx
    call A::add           ; 被调用者 ret 8
```

GCC/Clang 在 32 位 Linux 下：`this` 作为"隐藏的第一个参数"压栈，等同 cdecl，调用者清栈。因此 MSVC 与 GCC 编译的 C++ 目标文件**不能直接互相链接**。

### 11.1.6 32 位约定对比示例

调用 `f(1, 2, 3)`，各约定下的入栈情况：

```
cdecl / stdcall :  栈 [esp+4]=1  [esp+8]=2  [esp+12]=3
fastcall (MSVC) :  ecx=1  edx=2  栈 [esp+4]=3
thiscall (MSVC) :  ecx=this  栈 [esp+4]=1  [esp+8]=2  [esp+12]=3
```

---

## 11.2 64 位：System V AMD64 ABI（Linux / macOS / BSD）

### 11.2.1 规则一览

| 项目 | 规则 |
|------|------|
| **整数/指针参数** | 前 6 个：`rdi, rsi, rdx, rcx, r8, r9` |
| **浮点参数**（`float/double`） | 前 8 个：`xmm0 ~ xmm7`（与整数寄存器**独立计数**） |
| **多余参数** | 压栈，**从右到左**，每个占 8 字节（至少）；调用者清栈 |
| **返回值** | 整数/指针：`rax`；128 位整数：`rdx:rax`；浮点：`xmm0`；`long double`：`st(0)`；两个浮点的小结构体：`xmm0:xmm1` |
| **调用者保存（caller-saved，可被破坏）** | `rax, rcx, rdx, rsi, rdi, r8, r9, r10, r11`，全部 `xmm0-15`，`st0-7`，标志位（`DF` 除外） |
| **被调用者保存（callee-saved，必须保留）** | `rbx, rbp, r12, r13, r14, r15`，`rsp`；`MXCSR` 控制位、x87 控制字 |
| **栈对齐** | `call` 前 `rsp` 16 字节对齐 |
| **red zone** | `rsp` 以下 128 字节可被叶子函数使用 |
| **`DF`** | 调用与返回时必须为 0 |
| **变长参数** | `al` = 使用的 `xmm` 寄存器数（上限） |
| **静态链/特殊寄存器** | `r10`：静态链指针（嵌套函数）；`r11`：scratch，PLT/动态链接器常用 |

> **口诀（整数参数顺序）：Diana, Silly, Dance, Chasing, 8 9**（`rDi, rSi, rDx, rCx, r8, r9`）。

### 11.2.2 示例：混合参数

```c
double f(int a, double x, long b, double y, char *s, int c, int d, int e, int g);
```

| 参数 | 位置 |
|------|------|
| `a` | `edi` |
| `x` | `xmm0` |
| `b` | `rsi` |
| `y` | `xmm1` |
| `s` | `rdx` |
| `c` | `ecx` |
| `d` | `r8d` |
| `e` | `r9d` |
| `g` | 栈 `[rsp + 8]`（进入函数时，`[rsp]` 是返回地址） |
| 返回 | `xmm0` |

### 11.2.3 调用者保存 vs 被调用者保存

**设计目的**：在"调用者多做一点"和"被调用者多做一点"之间取平衡。

- **调用者保存**寄存器：适合存放**短命的临时值**。如果调用者在 `call` 之后还要用这个值，它自己负责在 `call` 之前把值保存到栈或被调用者保存寄存器里。
- **被调用者保存**寄存器：适合存放**跨越函数调用仍要使用的值**（如循环变量、对象指针）。被调用者如果要用，就必须在序言保存、尾声恢复。

#### 例：调用者必须保存 `rcx`

```nasm
; 错误：call 之后 rcx 可能被破坏
    mov  rcx, 10
    call foo
    add  rax, rcx            ; ✘ rcx 是 caller-saved，foo 可能已经改了它

; 正确方式 A：用 callee-saved 寄存器跨越调用
    mov  rbx, 10             ; rbx 是 callee-saved
    call foo
    add  rax, rbx            ; ✔ foo 若使用 rbx，必须保存并恢复

; 正确方式 B：自行把值存栈
    push rcx                 ; 注意对齐
    call foo
    pop  rcx
```

#### 例：被调用者使用 `rbx` 必须保存

```nasm
; long weird(long a, long b) { return helper(a) + helper(b); }
weird:
    push rbx                 ; 保存 callee-saved 寄存器
    push r12
    sub  rsp, 8              ; 进入时 rsp≡8；push×2 后 ≡8；再 sub 8 → ≡0 ✔ 对齐
    mov  r12, rsi            ; 把 b 存到 callee-saved 寄存器
    call helper              ; rdi 已经是 a
    mov  rbx, rax            ; 保存 helper(a) 的结果
    mov  rdi, r12
    call helper
    add  rax, rbx
    add  rsp, 8
    pop  r12                 ; 按相反顺序恢复
    pop  rbx
    ret
```

### 11.2.4 结构体、浮点数、大对象的传递和返回

System V 的分类算法：把参数按**每 8 字节（eightbyte）**分类，然后决定放进哪里。

#### 分类

| 类别 | 含义 |
|------|------|
| `INTEGER` | 整数、指针、`bool` 等 → 通用寄存器 |
| `SSE` | `float/double` → `xmm` 的低 64 位 |
| `SSEUP` | 配合 `SSE`，表示更宽向量（如 `__m128` 的高 64 位） |
| `X87 / X87UP` | `long double` |
| `MEMORY` | 通过栈传递（参数）/ 通过隐藏指针返回（返回值） |

#### 基本规则

1. **大小 > 16 字节**（且不是向量类型）→ `MEMORY`；
2. 含未对齐字段、`long double`（作为参数）等 → `MEMORY`；
3. 否则，对每个 eightbyte：只要其中**有一个字段是 INTEGER，整个 eightbyte 就是 INTEGER**；全部是浮点才是 SSE；
4. 如果寄存器**不够放下整个结构体**，整个结构体都走栈（不会"一半寄存器一半栈"）。

#### 例子

```c
struct S1 { int a; int b; };           // 8 字节
struct S2 { long a; long b; };         // 16 字节
struct S3 { double x; double y; };     // 16 字节
struct S4 { long a; double d; };       // 16 字节
struct S5 { float x; float y; };       // 8 字节
struct S6 { char buf[24]; };           // 24 字节 > 16 → MEMORY
struct S7 { int a; double d; };        // 16 字节：第1个 eightbyte(int+填充)=INTEGER，第2个=SSE
```

| 结构体 | 参数传递 | 返回 |
|--------|---------|------|
| `S1` | **一个** eightbyte INTEGER → 打包在 `rdi`（`a` 在低 32 位，`b` 在高 32 位） | `rax` |
| `S2` | `rdi`, `rsi` | `rax:rdx` |
| `S3` | `xmm0`, `xmm1` | `xmm0:xmm1` |
| `S4` | `rdi`（a）, `xmm0`（d） | `rax`（a）, `xmm0`（d） |
| `S5` | **一个** eightbyte SSE → 两个 float 打包在 `xmm0` 低 64 位 | `xmm0` |
| `S6` | 复制到栈上（参数区） | **隐藏指针**：调用者在 `rdi` 传目标地址，返回时 `rax` = 该地址 |
| `S7` | `rdi`（a）, `xmm0`（d） | `rax`, `xmm0` |

#### 例：S1 打包进一个寄存器

```c
struct S1 { int a; int b; };
int sum(struct S1 s) { return s.a + s.b; }
```

```nasm
; rdi: 低32位 = s.a，高32位 = s.b
sum:
    mov  rax, rdi
    shr  rax, 32           ; rax = s.b
    add  eax, edi          ; eax = s.b + s.a
    ret
```

#### 例：返回大结构体（隐藏指针）

```c
struct Big { long a, b, c; };           // 24 字节 → MEMORY
struct Big make(long x) {
    struct Big r = { x, x + 1, x + 2 };
    return r;
}
```

调用约定：**调用者**在栈上预留 `Big` 的空间，把地址放进 `rdi`；真正的第一个参数 `x` 变成 `rsi`。

```nasm
; struct Big make(long x)    隐藏参数 rdi = 返回缓冲区，rsi = x
make:
    mov  rax, rdi            ; 返回时 rax = 缓冲区地址（ABI 要求）
    mov  [rdi],      rsi
    lea  rdx, [rsi + 1]
    mov  [rdi + 8],  rdx
    add  rsi, 2
    mov  [rdi + 16], rsi
    ret

; 调用者
    sub  rsp, 24 + 8         ; 缓冲区 + 补齐对齐
    mov  rdi, rsp            ; 隐藏指针
    mov  esi, 5              ; x
    call make
```

#### 其他类型

| 类型 | 参数 | 返回 |
|------|------|------|
| `float / double` | `xmm0..7` | `xmm0` |
| `long double`（80 位） | **栈**（16 字节槽） | `st(0)` |
| `__int128` | 一对整数寄存器（对齐到偶数序号），如 `rdi:rsi` | `rdx:rax` |
| `__m128 / __m256` | `xmm / ymm` | `xmm0 / ymm0` |
| 窄整数（`char/short`） | 低位有效；System V 实际约定：clang 会依赖调用者做符号/零扩展到 32 位，GCC 不依赖——编写汇编被 C 调用时，建议自己扩展 | `al/ax`，高位不保证 |
| `bool` | 低 8 位 0/1 | `al` |

### 11.2.5 完整示例：asm 实现被 C 调用的函数（涉及结构体）

```c
// point.h
typedef struct { double x, y; } Vec2;
Vec2 vec2_add(Vec2 a, Vec2 b);
```

`Vec2` 是两个 double → 两个 SSE eightbyte：`a` 在 `xmm0, xmm1`，`b` 在 `xmm2, xmm3`；返回值在 `xmm0, xmm1`。

```nasm
global vec2_add
section .text
vec2_add:
    addsd xmm0, xmm2         ; x = a.x + b.x
    addsd xmm1, xmm3         ; y = a.y + b.y
    ret
```

### 11.2.6 调用系统调用的约定（顺带）

Linux x86-64 **系统调用**与函数调用约定不同：

| 项目 | 函数调用 | Linux 系统调用 |
|------|----------|----------------|
| 编号 | — | `rax` |
| 参数 | `rdi rsi rdx rcx r8 r9` | `rdi rsi rdx r10 r8 r9`（**用 `r10` 替代 `rcx`**，因为 `syscall` 会把返回地址存进 `rcx`） |
| 被破坏 | caller-saved 全部 | `rcx`、`r11`、`rax` |
| 指令 | `call` | `syscall` |

---

## 11.3 64 位：Microsoft x64（Windows）

### 11.3.1 规则一览

| 项目 | 规则 |
|------|------|
| **前 4 个参数** | 整数/指针：`rcx, rdx, r8, r9`；浮点：`xmm0, xmm1, xmm2, xmm3`。**按位置共用**，不是独立计数 |
| **多余参数** | 栈，从右到左 |
| **返回值** | 整数/指针：`rax`；浮点：`xmm0` |
| **shadow space（影子空间/home space）** | 调用者**必须**在栈上预留 **32 字节**（4 个槽），紧接在返回地址之上 |
| **调用者保存** | `rax rcx rdx r8 r9 r10 r11`，`xmm0-5` |
| **被调用者保存** | `rbx rbp rdi rsi rsp r12-r15`，`xmm6-15` |
| **栈对齐** | `call` 前 `rsp` 16 字节对齐 |
| **red zone** | **无** |
| **变长参数** | 前 4 个槽既传寄存器，浮点值也要同时复制到对应的整数寄存器（供 `va_arg` 使用） |

### 11.3.2 位置共用规则

```c
void f(int a, double b, int c, double d);
// a → ecx, b → xmm1, c → r8d, d → xmm3    （不是 rcx, xmm0, rdx, xmm1）
```

```
参数位置：      1      2      3      4
整数槽：       rcx    rdx    r8     r9
浮点槽：       xmm0   xmm1   xmm2   xmm3
```

第 `i` 个参数用第 `i` 个槽对应的寄存器：整数用上一行，浮点用下一行。

### 11.3.3 Shadow space

调用者无论被调用者有几个参数，都要在栈顶预留 32 字节。被调用者可以把 `rcx rdx r8 r9` 保存到这里（"home"），方便调试和变长参数处理：

```
高地址
        ┌─────────────────────┐
        │ 第 5 个及后续栈参数 │ ← [rsp + 40] (进入被调用者后 [rsp+40])
        ├─────────────────────┤
        │ shadow: r9 的 home  │ ← [rsp + 32]
        │ shadow: r8 的 home  │ ← [rsp + 24]
        │ shadow: rdx 的 home │ ← [rsp + 16]
        │ shadow: rcx 的 home │ ← [rsp +  8]
        ├─────────────────────┤
rsp ──► │ 返回地址            │ ← [rsp]
        └─────────────────────┘
```

调用者代码：

```nasm
; Windows x64：调用 MessageBoxA(NULL, "text", "title", MB_OK)
    sub  rsp, 40              ; 32 字节 shadow + 8 字节对齐补丁
    xor  ecx, ecx             ; hWnd = NULL
    lea  rdx, [rel text]
    lea  r8,  [rel title]
    xor  r9d, r9d             ; MB_OK = 0
    call MessageBoxA
    add  rsp, 40
```

### 11.3.4 结构体、浮点与大对象

- 结构体大小为 **1、2、4、8 字节**：像整数一样放入寄存器（`rcx` 等）；
- **其他大小**（3、5、6、7 字节或 > 8 字节）：调用者复制一份到临时空间，**传指针**；
- 返回：≤ 8 字节且大小为 1/2/4/8 → `rax`；否则通过隐藏指针（`rcx`），返回时 `rax` = 该指针。
- `__m128` 以指针传递；返回 `xmm0`。

对比 System V：Microsoft x64 **不会**把 16 字节结构体拆成两个寄存器，而是传指针，更简单但更多内存访问。

### 11.3.5 与 System V 的主要差别

| 项目 | System V | Microsoft x64 |
|------|----------|---------------|
| 整数参数寄存器 | 6 个：`rdi rsi rdx rcx r8 r9` | 4 个：`rcx rdx r8 r9` |
| 浮点参数寄存器 | 8 个，独立计数 | 4 个，按位置与整数共用 |
| 影子空间 | 无 | 32 字节 |
| red zone | 128 字节 | 无 |
| callee-saved `xmm` | 无 | `xmm6-15` |
| callee-saved 整数 | `rbx rbp r12-r15` | 另外加 `rdi rsi` |
| 小结构体 | 拆分到多个寄存器 | 1/2/4/8 字节进寄存器，其他传指针 |

> **提示**：最常见的跨平台坑是 `rdi/rsi`——在 Windows 上它们是 callee-saved，而在 Linux 上它们是参数寄存器。移植汇编时必须检查。

### 11.3.6 `vectorcall`

Microsoft 还提供 `__vectorcall`：向量参数（`__m128/__m256`）以及 HVA（同质向量聚合）可用 `xmm0~xmm5` 传递，需要时才使用。

---

## 11.4 名字修饰（name mangling）

编译器把源码里的函数名转换成**链接器看到的符号名**。目的：

1. 让 C++ 的重载、命名空间、类成员在符号层面区分开；
2. 在符号里编码调用约定与参数大小（Windows 32 位），让链接期就能发现部分不匹配。

### 11.4.1 C 语言

| 平台 | 函数 `foo` 的符号名 |
|------|---------------------|
| Linux / BSD（ELF） | `foo` |
| macOS（Mach-O） | `_foo`（前导下划线） |
| Windows x86 cdecl | `_foo` |
| Windows x86 stdcall | `_foo@8`（`@` 后是参数总字节数） |
| Windows x86 fastcall | `@foo@8` |
| Windows x64 | `foo`（不修饰） |

因此写汇编时要特别注意：

```nasm
%ifidn __OUTPUT_FORMAT__, macho64
  %define SYM(x) _ %+ x
%else
  %define SYM(x) x
%endif
global SYM(add3)
SYM(add3):
    ...
```

### 11.4.2 C++（Itanium ABI：GCC / Clang / Linux / macOS）

格式：`_Z` + 实体编码 + 参数类型编码。

| C++ 声明 | 符号名 | 说明 |
|----------|--------|------|
| `int add(int, int)` | `_Z3addii` | `3add`：长度前缀+名字；`ii`：两个 int |
| `void f(double)` | `_Z1fd` | `d` = double |
| `void f(const char*)` | `_Z1fPKc` | `P`=指针，`K`=const，`c`=char |
| `void ns::g()` | `_ZN2ns1gEv` | `N...E` 嵌套名；`v` 表示无参数（void） |
| `int Foo::bar(int)` | `_ZN3Foo3barEi` | 成员函数 |
| `Foo::Foo()` | `_ZN3FooC1Ev` | `C1`：完整对象构造器，`C2`：基对象构造器 |
| `Foo::~Foo()` | `_ZN3FooD1Ev` | 析构函数 |
| 虚表 | `_ZTV3Foo` | `TV`=vtable |
| `typeinfo` | `_ZTI3Foo` | `TI` |

工具：

```text
$ echo _ZN3Foo3barEi | c++filt
Foo::bar(int)
$ nm -C a.out            # -C 自动反修饰
```

### 11.4.3 C++（MSVC）

MSVC 的修饰更复杂，且包含调用约定、返回类型：

```
int add(int, int)   →  ?add@@YAHHH@Z
                          │   │││││
                          │   ││││└─ Z：参数列表结束
                          │   │││└── H：int（第二个参数）
                          │   ││└─── H：int（第一个参数）
                          │   │└──── H：返回类型 int
                          │   └───── YA：全局函数 + __cdecl
                          └───────── 名字 add，@@ 结束作用域
```

工具：`undname`。

### 11.4.4 `extern "C"`

在 C++ 中让函数使用 C 链接（不修饰），用于被汇编、C 或其他语言调用：

```cpp
extern "C" long asm_add(long a, long b);   // 符号就是 asm_add
```

汇编语言的函数想被 C++ 调用，要么声明为 `extern "C"`，要么在汇编中手写修饰后的符号名（`global _Z3addii`）。

---

## 11.5 异常展开（Unwind）信息

### 11.5.1 为什么需要

在函数调用链上，程序需要"倒着走回去"的场景：

- **C++ 异常**：`throw` 之后，沿调用链向上找 `catch`，并对途经的栈帧执行析构（"栈展开 stack unwinding"）；
- **栈回溯**：调试器 `bt`、崩溃报告、`backtrace()`、性能分析器；
- **`longjmp` / 线程取消 / `pthread_exit`** 等；
- 垃圾回收器扫描栈。

问题：如果函数**没有**使用 `rbp` 帧指针（`-fomit-frame-pointer`），或者在函数中途 `rsp` 发生变化，要怎么知道"此刻的返回地址在哪里、上一帧的寄存器怎么恢复"？

答案：编译器生成**描述性元数据**，不影响执行速度（**零开销模型**：只在抛异常时才用）。

### 11.5.2 System V：CFI 与 `.eh_frame`

**CFI（Call Frame Information）** 用汇编伪指令描述"在每条指令之后，如何计算 CFA 与恢复寄存器"。

- **CFA**（Canonical Frame Address）：调用该函数之前的 `rsp` 值，即"返回地址之上"的地址。x86-64 上，进入函数时 `CFA = rsp + 8`。
- 描述规则：CFA = 某寄存器 + 偏移；某寄存器的保存位置 = CFA + 偏移。

#### 带 CFI 的汇编示例（GAS，Intel 语法）

```asm
    .intel_syntax noprefix
    .text
    .globl  demo
    .type   demo, @function
demo:
    .cfi_startproc                    # 函数开始
    push    rbp
    .cfi_def_cfa_offset 16            # push 后：CFA = rsp + 16
    .cfi_offset rbp, -16              # 旧 rbp 保存在 [CFA - 16]
    mov     rbp, rsp
    .cfi_def_cfa_register rbp         # 现在 CFA = rbp + 16（以后 rsp 变化也无所谓）
    push    rbx
    .cfi_offset rbx, -24              # 旧 rbx 保存在 [CFA - 24]
    sub     rsp, 24
    # ......
    add     rsp, 24
    pop     rbx
    .cfi_restore rbx
    pop     rbp
    .cfi_def_cfa rsp, 8               # 回到进入时：CFA = rsp + 8
    ret
    .cfi_endproc
    .size   demo, .-demo
```

时序（每条指令之后展开器所见的规则）：

| 位置 | CFA 公式 | 已保存寄存器 |
|------|----------|--------------|
| 函数入口 | `rsp + 8` | 返回地址 @ `CFA-8` |
| `push rbp` 后 | `rsp + 16` | `rbp` @ `CFA-16` |
| `mov rbp, rsp` 后 | `rbp + 16` | 同上 |
| `push rbx` 后 | `rbp + 16` | + `rbx` @ `CFA-24` |
| `pop rbp` 后 | `rsp + 8` | 无 |

#### 数据在文件里

| 节（section） | 内容 |
|---------------|------|
| `.eh_frame` | 展开信息本体：一个或多个 **CIE**（公共信息条目，包含初始规则、返回地址寄存器）+ 每个函数一个 **FDE**（帧描述条目，包含函数地址范围与 CFI 指令序列） |
| `.eh_frame_hdr` | 二分查找表：由 `pc` 快速定位 FDE |
| `.gcc_except_table` | **LSDA**（语言相关数据区）：C++ 的 `try/catch` 范围表、异常类型匹配表、清理（landing pad）位置 |
| `.debug_frame` | 与 `.eh_frame` 类似，但属于调试信息，可被 `strip` |

`.eh_frame` 是**运行时需要的**（异常展开），不能随便 `strip`。

#### 查看

```text
$ gcc -O2 -c a.c
$ readelf --debug-dump=frames a.o      # 查看 CIE/FDE 与 CFI 指令
$ objdump --dwarf=frames a.o
$ gcc -S -O2 a.c                       # 汇编里直接看到 .cfi_* 指令
```

#### C++ 异常的两阶段展开（Itanium ABI）

```
throw X
  └─ __cxa_allocate_exception / __cxa_throw
        └─ _Unwind_RaiseException
             阶段 1（搜索）：自底向上遍历栈，利用 .eh_frame 逐帧回溯，
                             询问每帧的 personality 例程（__gxx_personality_v0）
                             "这里有没有能处理 X 的 catch？"
             阶段 2（清理）：再次回溯，到达每帧时跳进该帧的 landing pad，
                             执行析构（cleanup），最终进入匹配的 catch
```

要点：**调用链上每个函数的展开信息必须正确**。手写汇编函数如果可能被异常穿过（例如从 C++ 调用汇编、汇编再回调 C++ 并抛异常），就必须写 `.cfi_*`，否则展开器无法越过它，程序 `std::terminate`。

### 11.5.3 Windows x64：SEH 与 `.pdata/.xdata`

Windows x64 使用**基于表**的结构化异常处理：

| 节 | 内容 |
|----|------|
| `.pdata` | `RUNTIME_FUNCTION` 数组：`BeginAddress, EndAddress, UnwindInfoAddress`（按地址排序，二分查找） |
| `.xdata` | `UNWIND_INFO`：版本、标志、序言大小、**UNWIND_CODE 数组**、可选的异常处理器地址 |

`UNWIND_CODE` 记录序言中每个修改栈/保存寄存器的动作，展开器**反向执行**它们来还原现场：

| 操作码 | 含义 |
|--------|------|
| `UWOP_PUSH_NONVOL` | 序言中有 `push reg`（反向执行就是 `pop reg`） |
| `UWOP_ALLOC_SMALL / ALLOC_LARGE` | `sub rsp, N` |
| `UWOP_SET_FPREG` | 建立帧指针 `lea rbp, [rsp+offset]` |
| `UWOP_SAVE_NONVOL` | `mov [rsp+off], reg`（保存 callee-saved 到栈） |
| `UWOP_SAVE_XMM128` | 保存 `xmm6-15` |

**要求**：Windows x64 下，所有**非叶子**函数都必须有展开信息；序言必须符合规定的**形状**（便于描述）；尾声必须是固定模式（`add rsp, N; pop ...; ret`），以便展开器识别。

手写汇编（MASM）：

```asm
; MASM x64
PUBLIC demo
_TEXT SEGMENT
demo PROC FRAME                ; FRAME：生成展开信息
    push    rbp
    .pushreg rbp
    sub     rsp, 32
    .allocstack 32
    mov     rbp, rsp
    .setframe rbp, 0
    .endprolog                 ; 序言结束
    ; ...... 函数体 ......
    add     rsp, 32
    pop     rbp
    ret
demo ENDP
_TEXT ENDS
END
```

> 与 Itanium CFI 的差异：CFI 描述"每条指令后的状态"（可以任意位置展开），SEH 的 UNWIND_INFO 只描述**序言**，函数体内 `rsp` 不得再改变（除固定尾声）。

C/C++ 层面：`__try / __except / __finally` 编译器扩展直接对应 SEH；MSVC C++ 异常（`throw`）也建立在 SEH 之上。

### 11.5.4 Windows x86（32 位）SEH：基于链表

32 位 Windows 不使用元数据表，而用**栈上的链表**：

```
fs:[0] ──► EXCEPTION_REGISTRATION  ┌───────────────┐
           (在栈上，每个 try 块一个) │ next  ──────► 上一个注册记录
                                    │ handler       │
                                    └───────────────┘
```

函数入口把一个记录压栈并把 `fs:[0]` 指向它，退出时再摘除。缺点：**每次进入/离开 try 块都有运行时开销**，并且该链表在栈上，容易被溢出攻击篡改（所以后来引入了 SafeSEH、SEHOP）。x64 的表驱动设计正是为了解决这些问题。

### 11.5.5 不同平台的展开机制对比

| | System V / Itanium ABI | Windows x64 | Windows x86 |
|---|---|---|---|
| 元数据 | `.eh_frame`（DWARF CFI） | `.pdata` + `.xdata` | 无（运行时链表） |
| 描述粒度 | 每条指令 | 仅序言 | — |
| 运行时开销 | 零（不抛异常时） | 零 | 有（入栈/出栈注册记录） |
| 异常处理器查找 | LSDA + personality 例程 | `__C_specific_handler` + 作用域表 | 遍历 `fs:[0]` 链 |

---

## 11.6 综合实战

### 11.6.1 用汇编写一个可被 C 和 C++ 安全调用的函数

需求：`int64_t clamp(int64_t x, int64_t lo, int64_t hi)`。

```nasm
; clamp.asm
default rel
global clamp
section .text
; rdi = x, rsi = lo, rdx = hi
clamp:
    mov   rax, rdi
    cmp   rax, rsi
    cmovl rax, rsi            ; x < lo → lo
    cmp   rax, rdx
    cmovg rax, rdx            ; x > hi → hi
    ret
```

```cpp
// main.cpp
#include <cstdint>
#include <cstdio>
extern "C" int64_t clamp(int64_t x, int64_t lo, int64_t hi);   // ★ extern "C" 避免名字修饰
int main() { std::printf("%ld %ld %ld\n", clamp(-5, 0, 10), clamp(5, 0, 10), clamp(50, 0, 10)); }
```

输出：`0 5 10`。

### 11.6.2 汇编函数保存 callee-saved 寄存器并回调 C

```nasm
; void each(const long *arr, long n, void (*cb)(long))
global each
section .text
each:
    push rbx
    push r12
    push r13
    ; 现在 rsp ≡ 8 (进入) → push×3 → 8 + 24 = 32 ≡ 0 ✔ 满足对齐
    mov  rbx, rdi              ; arr
    mov  r12, rsi              ; n
    mov  r13, rdx              ; cb
.l:
    test r12, r12
    jz   .done
    mov  rdi, [rbx]            ; 参数：*arr
    call r13                   ; 调用 cb
    add  rbx, 8
    dec  r12
    jmp  .l
.done:
    pop  r13
    pop  r12
    pop  rbx
    ret
```

如果 `cb` 是 C++ 函数且**可能抛异常**，那么 `each` 也必须有 `.cfi_*`，才能让异常穿过——这是手写汇编中最容易被忽略的一点。

### 11.6.3 反汇编验证编译器遵守的约定

```c
// t.c
struct P { long a; double b; };
struct P mk(long x, double y) { struct P p = { x, y }; return p; }
```

```text
$ gcc -O2 -S -masm=intel t.c -o -
mk:
    mov  rax, rdi        # a → 返回的 INTEGER eightbyte = rax
    ret                  # b 本来就在 xmm0（第 1 个 SSE 参数），也是返回的 SSE eightbyte
```

可以看到：`x` 在 `rdi`、`y` 在 `xmm0`，返回 `{rax, xmm0}`，整个函数几乎是空操作——这正是 System V 结构体分类的效果。

---

## 11.7 常见错误速查

| 现象 | 原因 | 对策 |
|------|------|------|
| 调用后栈指针/程序崩溃（32 位） | 约定不一致（stdcall 与 cdecl 混用，清栈两次或漏清） | 统一声明；回调函数使用 `WINAPI/CALLBACK` |
| 参数全部错位 | 平台不同（System V vs Microsoft x64）寄存器顺序不同 | 针对目标平台重写；用 `%ifdef` 区分 |
| Windows 下汇编崩溃 | 忘了 shadow space 或对齐 | `sub rsp, 32+8` 起步 |
| Windows 下 `rsi/rdi` 被破坏 | 它们是 callee-saved | 使用前保存、返回前恢复 |
| 链接时 `undefined reference` | 名字修饰不匹配（`_foo` / C++ 修饰） | `nm` 查看符号；用 `extern "C"` |
| 浮点参数丢失（可变参） | 未设置 `al` | `mov eax, <xmm 数>` |
| 结构体传参结果错 | 误以为按成员逐个传，而实际按 eightbyte 打包 | 按 11.2.4 分类 |
| 返回大结构体崩溃 | 没处理隐藏指针（`rdi`），参数整体后移 | 第一个真实参数是 `rsi` |
| 抛出异常时 `terminate` | 手写汇编没有 CFI/UNWIND 信息 | 加 `.cfi_*`（System V）或 `.pushreg` 等（Windows） |
| 栈回溯断在某函数 | 缺展开信息或未保存帧指针 | 加 CFI；`-fno-omit-frame-pointer` |

---

## 11.8 练习

1. **对照表**：同一个函数 `long f(long a, long b, long c, long d, long e)`，分别写出在 32 位 cdecl、System V x64、Microsoft x64 下**调用点**的完整汇编（含栈清理/shadow space）。
2. **结构体分类**：判断下列结构体在 System V 下的传参位置与返回方式：`{char a; double b;}`、`{float x,y,z;}`、`{long a; long b; long c;}`、`{double d; float f;}`。再用 `gcc -S` 验证。
3. **汇编实现**：编写 `Vec3 vec3_cross(Vec3 a, Vec3 b)`（`Vec3 = {double x,y,z}`，24 字节 → MEMORY）的汇编，注意隐藏指针与栈上参数偏移。
4. **展开信息**：为你在第 10 章写的递归 `fact` 补全 `.cfi_*` 指令，用 `readelf --debug-dump=frames` 验证；再从 C++ 调用并在回调中抛异常，验证能被正确捕获。
5. **名字**：用 `nm` 查看一个包含重载、命名空间、类的 C++ 目标文件，手工还原其符号，再用 `c++filt` 验证；写汇编实现 `int add(int,int)` 并以 `_Z3addii` 命名，供 C++ 调用。
6. **移植**：把 11.6.2 的 `each` 移植到 Windows x64（含 shadow space、`rdi/rsi` 保存规则、UNWIND 指令）。
7. **思考**：为什么 System V 把 `rbx, rbp, r12-r15` 定为 callee-saved，而 Microsoft x64 还要加 `rdi, rsi, xmm6-15`？这对频繁调用的小函数各有什么利弊？

---

## 本章小结

- **ABI** 是二进制级的契约；**调用约定**规定参数、返回值、清栈、寄存器保存、对齐等细节。
- 32 位：`cdecl`（调用者清栈，支持变参）、`stdcall`（被调用者清栈，Win32）、`fastcall`（`ecx/edx`）、`thiscall`（`ecx=this`）。
- 64 位：**System V** 用 `rdi rsi rdx rcx r8 r9` + `xmm0-7`，有 red zone，结构体按 eightbyte 分类；**Microsoft x64** 用 `rcx rdx r8 r9`（与 `xmm0-3` 位置共用），要求 32 字节 shadow space，无 red zone，`rdi/rsi/xmm6-15` 为 callee-saved。
- 调用者保存寄存器用于临时值；被调用者保存寄存器用于跨调用的值，使用必须保存/恢复。
- **名字修饰**让链接器区分重载与调用约定：C++ Itanium 以 `_Z...` 编码，MSVC 以 `?...@@...` 编码；`extern "C"` 关闭修饰。
- **展开信息**（System V 的 CFI/`.eh_frame`，Windows x64 的 `.pdata/.xdata`，32 位的 `fs:[0]` 链）是异常、回溯和调试的基础；手写汇编若可能被异常穿过，必须提供它。
