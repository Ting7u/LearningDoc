# 第 16 章　浮点与 SIMD

> **环境约定**：x86-64 Linux，NASM 语法，System V 调用约定。16.3、16.4、16.5、16.7、16.8 中的完整函数已在支持 AVX-512 的机器上编译运行；零散指令片段未单独测试。
>运行 AVX/AVX2/FMA/AVX-512 代码前要确认 CPU 支持（`lscpu` 或 `__builtin_cpu_supports`），否则会触发非法指令异常。

---

## 16.0 浮点数基础（IEEE 754）

| 类型 | 总位数 | 符号 | 指数 | 尾数 |
|---|---|---|---|---|
| single（float） | 32 | 1 | 8 | 23 |
| double | 64 | 1 | 11 | 52 |
| x87 扩展精度 | 80 | 1 | 15 | 64（含显式整数位） |

特殊值：±0、±∞、NaN、非规格化数。两条常见结论：
- `0.1 + 0.2 != 0.3`；
- 浮点加法**不满足结合律**，这直接影响自动向量化（见 16.9）。

---

## 16.1 x87 FPU

### 16.1.1 寄存器栈

8 个 80 位寄存器组成环形栈，用 `st0`（栈顶）到 `st7` 访问。`fld` 压栈，带 `p` 后缀的指令执行后弹栈。

| 指令 | 作用 |
|---|---|
| `fld qword [m]` | 压入 double |
| `fild dword [m]` | 压入整数（转浮点） |
| `fst` / `fstp qword [m]` | 存 st0 / 存后弹栈 |
| `fadd` `fsub` `fmul` `fdiv` | 四则运算 |
| `faddp st1, st0` | st1 += st0，然后弹栈 |
| `fsqrt` `fabs` `fchs` `fsin` | 单目运算 |
| `fxch st1` | 交换 st0 和 st1 |
| `fcomip st0, st1` | 比较并直接设置 EFLAGS |

### 16.1.2 示例：计算 √(a² + b²)

x86-64 下 double 参数在 `xmm0`/`xmm1`，要经内存中转到 x87 栈（这里用红区）。

```nasm
global hypot_x87
section .text
; double hypot_x87(double a, double b);
hypot_x87:
    movsd   [rsp-8],  xmm0
    movsd   [rsp-16], xmm1
    fld     qword [rsp-8]       ; st0=a
    fmul    st0, st0            ; st0=a²
    fld     qword [rsp-16]      ; st0=b,  st1=a²
    fmul    st0, st0            ; st0=b², st1=a²
    faddp   st1, st0            ; st0=a²+b²（弹栈）
    fsqrt
    fstp    qword [rsp-8]       ; 结束时 x87 栈必须清空
    movsd   xmm0, [rsp-8]
    ret
```

`hypot_x87(3, 4)` 返回 `5.0`。

### 16.1.3 控制字与状态字

**控制字（默认 `0x037F`）**

| 位 | 含义 |
|---|---|
| 0–5 | 异常屏蔽：无效、非规格化、除零、上溢、下溢、精度 |
| 8–9 | 精度控制：00 单精度，10 双精度，11 扩展 |
| 10–11 | 舍入：00 最近偶数，01 向 −∞，10 向 +∞，11 向零 |

**状态字**

| 位 | 含义 |
|---|---|
| 0–5 | 异常标志（对应上表六种） |
| 6 / 7 | 栈故障 SF / 异常汇总 ES |
| 8, 9, 10, 14 | 条件码 C0, C1, C2, C3 |
| 11–13 | 栈顶指针 TOP |
| 15 | 忙位 B |

示例：临时改为向零舍入，把 double 转成整数。

```nasm
global trunc_x87
section .text
; long trunc_x87(double x);
trunc_x87:
    movsd   [rsp-8], xmm0
    fnstcw  [rsp-10]            ; 保存原控制字
    mov     ax, [rsp-10]
    or      ax, 0x0C00          ; RC=11
    mov     [rsp-12], ax
    fldcw   [rsp-12]
    fld     qword [rsp-8]
    fistp   qword [rsp-24]
    fldcw   [rsp-10]            ; 恢复
    mov     rax, [rsp-24]
    ret
```

旧式比较写法（常见于 32 位程序的反汇编）：

```nasm
fcom    st1
fnstsw  ax      ; 状态字 → ax
sahf            ; C0→CF, C2→PF, C3→ZF
ja      greater
```

> 在 x86-64 上 `float`/`double` 默认用 SSE，x87 主要见于 `long double`（GCC/Linux）和旧代码。

---

## 16.2 MMX（了解）

- 8 个 64 位寄存器 `mm0`–`mm7`，只做打包整数运算。
- 它们**复用 x87 寄存器**，用完必须执行 `emms`，否则之后的 x87 运算会出错。
- 新代码应使用 SSE2 及以上。

```nasm
movq    mm0, [rdi]
paddb   mm0, [rsi]      ; 8 个字节并行相加
movq    [rdi], mm0
emms
```

---

## 16.3 SSE/SSE2

### 16.3.1 寄存器与命名规则

x86-64 有 16 个 128 位寄存器 `xmm0`–`xmm15`。

| 后缀 | 含义 | 一个 XMM 处理 |
|---|---|---|
| `ss` | scalar single | 1 个 float（最低位） |
| `sd` | scalar double | 1 个 double |
| `ps` | packed single | 4 个 float |
| `pd` | packed double | 2 个 double |

整数指令以 `p` 开头：`paddb/w/d/q`、`pcmpeqb`、`pand` 等。

```
addss:  [ a3 | a2 | a1 | a0+b0 ]      高位保持不变
addps:  [a3+b3|a2+b2|a1+b1|a0+b0]
```

### 16.3.2 数据传送

| 指令 | 说明 |
|---|---|
| `movss` / `movsd` | 传一个 float / double。从内存加载时高位清零；寄存器到寄存器时高位保留 |
| `movaps` / `movapd` / `movdqa` | 128 位对齐传送，地址须为 16 的倍数 |
| `movups` / `movupd` / `movdqu` | 不要求对齐 |
| `movd` / `movq` | 与通用寄存器互传 |

### 16.3.3 算术

```nasm
addps   xmm0, xmm1      ; 还有 subps mulps divps
sqrtps  xmm0, xmm1      ; 4 个平方根
minps   xmm0, xmm1
maxps   xmm0, xmm1
rcpps   xmm0, xmm1      ; 近似倒数（低精度、快）
```

示例：4 个 float 的点积。

```nasm
global dot4
section .text
; float dot4(const float *a, const float *b);
dot4:
    movups  xmm0, [rdi]
    movups  xmm1, [rsi]
    mulps   xmm0, xmm1          ; [p3 p2 p1 p0]
    movaps  xmm1, xmm0
    shufps  xmm1, xmm0, 0xB1    ; [p2 p3 p0 p1]
    addps   xmm0, xmm1          ; 低位: p0+p1，第 2 槽: p2+p3
    movhlps xmm1, xmm0          ; 把 p2+p3 移到最低位
    addss   xmm0, xmm1
    ret
```

`a={1,2,3,4}`、`b={5,6,7,8}` 时返回 70。

### 16.3.4 比较

**标量比较并设置 EFLAGS**：`comiss/ucomiss`、`comisd/ucomisd`。

| 结果 | ZF | PF | CF |
|---|---|---|---|
| a > b | 0 | 0 | 0 |
| a < b | 0 | 0 | 1 |
| a = b | 1 | 0 | 0 |
| 无序（有 NaN） | 1 | 1 | 1 |

因此浮点比较后用**无符号**条件跳转（`ja`/`jb`/`je`），并注意用 `jp` 处理 NaN。

**打包比较生成掩码**：`cmpps xmm0, xmm1, imm8`，每个槽结果为全 1 或全 0。imm8：0 `eq`、1 `lt`、2 `le`、3 `unord`、4 `neq`、5 `nlt`、6 `nle`、7 `ord`。

无分支选择（把负数清零）：

```nasm
xorps   xmm1, xmm1
cmpps   xmm1, xmm0, 1   ; xmm1 = (0 < x) ? 全1 : 0
andps   xmm0, xmm1
movmskps eax, xmm1      ; 提取 4 个符号位到 eax，便于分支判断
```

### 16.3.5 类型转换

| 指令 | 转换 |
|---|---|
| `cvtsi2ss` / `cvtsi2sd` | 整数 → float / double |
| `cvtss2si` / `cvtsd2si` | → 整数（按 MXCSR 舍入模式） |
| `cvttss2si` / `cvttsd2si` | → 整数（**截断**，对应 C 的强制转换） |
| `cvtss2sd` / `cvtsd2ss` | float ↔ double |
| `cvtdq2ps` / `cvttps2dq` | 4 × int32 ↔ 4 × float |

SSE 的控制/状态寄存器是 **MXCSR**（默认 `0x1F80`）：用 `ldmxcsr`/`stmxcsr` 读写。位 13–14 控制舍入，位 15 是 FTZ，位 6 是 DAZ。

### 16.3.6 混洗：`shufps` 与 `pshufb`

`shufps dst, src, imm8`：imm8 分成 4 个 2 位选择子。**结果的低两个槽取自 dst，高两个槽取自 src。**

```
imm8 = [s3 s2 s1 s0]
结果 = [ src[s3], src[s2], dst[s1], dst[s0] ]
```

常用写法：

```nasm
shufps  xmm0, xmm0, 0x00    ; 广播第 0 个元素
shufps  xmm0, xmm0, 0x1B    ; 4 个元素反序
```

`pshufb dst, mask`（SSSE3）：按字节查表重排。对每个字节 i，若 `mask[i]` 最高位为 1 则结果为 0，否则取 `dst[mask[i] & 15]`。

```nasm
global reverse16
section .rodata
align 16
revmask: db 15,14,13,12,11,10,9,8,7,6,5,4,3,2,1,0

section .text
; void reverse16(unsigned char *p);   原地反转 16 字节
reverse16:
    movdqu  xmm0, [rdi]
    pshufb  xmm0, [rel revmask]
    movdqu  [rdi], xmm0
    ret
```

---

## 16.4 AVX / AVX2

### 16.4.1 主要变化

- 16 个 256 位寄存器 `ymm0`–`ymm15`，低 128 位就是 `xmm`。
- **VEX 编码**，指令加 `v` 前缀，**三操作数**、不破坏源：

```nasm
vaddps  ymm0, ymm1, ymm2    ; ymm0 = ymm1 + ymm2，8 个 float
```

- AVX 提供 256 位浮点运算；**AVX2** 才把大部分整数指令扩展到 256 位。
- 很多 256 位指令按两个独立的 128 位“通道（lane）”工作（如 `vshufps`、`vpshufb`），跨通道要用 `vperm2f128`、`vpermps`、`vpermd` 等。
- VEX 编码的 128 位指令会把寄存器高位清零。
- 混用 256 位 AVX 和传统 SSE 前执行 **`vzeroupper`**，避免性能惩罚。

### 16.4.2 FMA

融合乘加：一条指令算 `a*b+c`，只舍入一次。FMA 是独立的 CPU 特性标志。

| 形式 | 计算 |
|---|---|
| `vfmadd132ps a, b, c` | a = a*c + b |
| `vfmadd213ps a, b, c` | a = b*a + c |
| `vfmadd231ps a, b, c` | a = b*c + a（适合累加） |

数字表示“第几个操作数乘第几个，再加第几个”。

---

## 16.5 AVX-512

- 32 个 512 位寄存器 `zmm0`–`zmm31`（64 位模式），一次 16 个 float。
- 8 个**掩码寄存器** `k0`–`k7`（`k0` 作写掩码时表示“不掩码”）。
- 分成多个子集（F、BW、DQ、VL 等），要分别检测。

```nasm
vaddps  zmm0{k1},    zmm1, zmm2   ; 合并掩码：k1 为 0 的槽保持原值
vaddps  zmm0{k1}{z}, zmm1, zmm2   ; 清零掩码：k1 为 0 的槽置 0
vaddps  zmm0, zmm1, [rsi]{1to16}  ; 内存广播
```

掩码最实用的场景是处理循环尾部，不需要单独的标量收尾（完整例子见 16.7.3）。

---

## 16.6 对齐与性能

| 指令宽度 | 对齐版本要求 |
|---|---|
| SSE `movaps` | 16 字节 |
| AVX `vmovaps ymm` | 32 字节 |
| AVX-512 `vmovaps zmm` | 64 字节 |

- 对齐版指令遇到未对齐地址会触发异常（Linux 上表现为段错误）。
- 传统 SSE 算术指令的内存操作数通常也要求 16 字节对齐；VEX 编码的算术指令一般不要求。
- 较新的 CPU 上，**数据本身对齐时** `movups` 与 `movaps` 速度基本相同；开销主要来自跨缓存行（64 字节）或跨页访问。

分配对齐内存：

```c
float *p = aligned_alloc(32, 1024 * sizeof(float));  /* 大小须是对齐值的整数倍 */
_Alignas(32) float buf[8];
```

```nasm
section .data
align 32
vec: times 8 dd 1.0
```

性能要点：多用几个累加器打破依赖链；数据布局优先用 SoA（结构数组化）；先用 `perf` 等工具测量再下结论。

---

## 16.7 手写向量化示例

### 16.7.1 数组求和：标量、SSE、AVX

`sum.asm`：

```nasm
default rel
global sum_scalar, sum_sse, sum_avx
section .text

; float sum_xxx(const float *a, size_t n);   a=rdi n=rsi
sum_scalar:
    xorps   xmm0, xmm0
    test    rsi, rsi
    jz      .done
.l: addss   xmm0, [rdi]
    add     rdi, 4
    dec     rsi
    jnz     .l
.done:
    ret

sum_sse:
    xorps   xmm0, xmm0
    mov     rcx, rsi
    shr     rcx, 2              ; 4 个一组
    jz      .reduce
.v: movups  xmm1, [rdi]
    addps   xmm0, xmm1
    add     rdi, 16
    dec     rcx
    jnz     .v
.reduce:                        ; 水平求和
    movhlps xmm1, xmm0
    addps   xmm0, xmm1
    movaps  xmm1, xmm0
    shufps  xmm1, xmm1, 0x55
    addss   xmm0, xmm1
    and     rsi, 3              ; 收尾
    jz      .done
.t: addss   xmm0, [rdi]
    add     rdi, 4
    dec     rsi
    jnz     .t
.done:
    ret

sum_avx:
    vxorps  xmm0, xmm0, xmm0    ; 同时清零 ymm0 高位
    mov     rcx, rsi
    shr     rcx, 3
    jz      .reduce
.v: vaddps  ymm0, ymm0, [rdi]
    add     rdi, 32
    dec     rcx
    jnz     .v
.reduce:
    vextractf128 xmm1, ymm0, 1
    vaddps  xmm0, xmm0, xmm1
    vmovhlps xmm1, xmm1, xmm0
    vaddps  xmm0, xmm0, xmm1
    vshufps xmm1, xmm0, xmm0, 0x55
    vaddss  xmm0, xmm0, xmm1
    and     rsi, 7
    jz      .done
.t: vaddss  xmm0, xmm0, [rdi]
    add     rdi, 4
    dec     rsi
    jnz     .t
.done:
    vzeroupper
    ret

section .note.GNU-stack noalloc noexec nowrite progbits
```

`sum_main.c`：

```c
#include <stdio.h>
#include <stddef.h>
float sum_scalar(const float *, size_t);
float sum_sse(const float *, size_t);
float sum_avx(const float *, size_t);

int main(void) {
    float a[1003];
    for (int i = 0; i < 1003; i++) a[i] = (float)(i + 1);
    printf("%.0f %.0f\n", sum_scalar(a, 1003), sum_sse(a, 1003));
    if (__builtin_cpu_supports("avx"))
        printf("%.0f\n", sum_avx(a, 1003));
    return 0;
}
```

```bash
nasm -f elf64 sum.asm && gcc -O2 sum_main.c sum.o -o sum && ./sum
```

三者都输出 `503506`。注意：一般数据下，向量版与标量版结果可能有微小差异，因为**累加顺序不同**。

### 16.7.2 4×4 矩阵乘（AVX + FMA）

行主序，`C = A × B`。思路：C 的第 i 行 = Σₖ A[i][k] × (B 的第 k 行)。

```nasm
global mat4_mul
section .text
; void mat4_mul(float *C, const float *A, const float *B);
; rdi=C rsi=A rdx=B
mat4_mul:
    vmovups xmm0, [rdx]         ; B 行 0
    vmovups xmm1, [rdx+16]      ; B 行 1
    vmovups xmm2, [rdx+32]      ; B 行 2
    vmovups xmm3, [rdx+48]      ; B 行 3
    xor     eax, eax
.row:
    vbroadcastss xmm4, [rsi+rax]        ; A[i][0]
    vmulps       xmm4, xmm4, xmm0
    vbroadcastss xmm5, [rsi+rax+4]      ; A[i][1]
    vfmadd231ps  xmm4, xmm5, xmm1
    vbroadcastss xmm5, [rsi+rax+8]      ; A[i][2]
    vfmadd231ps  xmm4, xmm5, xmm2
    vbroadcastss xmm5, [rsi+rax+12]     ; A[i][3]
    vfmadd231ps  xmm4, xmm5, xmm3
    vmovups      [rdi+rax], xmm4
    add     eax, 16
    cmp     eax, 64
    jne     .row
    ret
```

### 16.7.3 AVX-512 掩码处理尾部

```nasm
global add_arr512
section .text
; void add_arr512(float *d, const float *a, const float *b, size_t n);
; rdi=d rsi=a rdx=b rcx=n        需要 AVX-512F
add_arr512:
    xor     eax, eax            ; i = 0
.loop:
    mov     r8, rcx
    sub     r8, rax             ; 剩余个数
    jz      .done
    cmp     r8, 16
    jae     .full
    mov     r9d, 1
    shlx    r9d, r9d, r8d       ; 1 << rem   （shlx 属于 BMI2）
    dec     r9d                 ; 低 rem 位为 1
    kmovw   k1, r9d
    vmovups zmm0{k1}{z}, [rsi+rax*4]    ; 掩掉的元素不会访问内存出错
    vaddps  zmm0{k1}, zmm0, [rdx+rax*4]
    vmovups [rdi+rax*4]{k1}, zmm0
    jmp     .done
.full:
    vmovups zmm0, [rsi+rax*4]
    vaddps  zmm0, zmm0, [rdx+rax*4]
    vmovups [rdi+rax*4], zmm0
    add     rax, 16
    jmp     .loop
.done:
    vzeroupper
    ret
```

### 16.7.4 字符串处理：SSE2 版 strlen

每次比较 16 字节。关键技巧：**只做 16 字节对齐的读取**，对齐的 16 字节块不会跨页，所以即使读过了字符串末尾也不会触发缺页。

```nasm
global strlen_sse2
section .text
; size_t strlen_sse2(const char *s);
strlen_sse2:
    pxor    xmm0, xmm0
    mov     rax, rdi
    and     rax, -16            ; 向下对齐
    mov     ecx, edi
    and     ecx, 15             ; 起点在块内的偏移
    movdqa  xmm1, [rax]
    pcmpeqb xmm1, xmm0          ; 等于 0 的字节 → 0xFF
    pmovmskb edx, xmm1          ; 16 个最高位 → 16 位掩码
    shr     edx, cl             ; 丢掉字符串起点之前的结果
    test    edx, edx
    jnz     .first
.loop:
    add     rax, 16
    movdqa  xmm1, [rax]
    pcmpeqb xmm1, xmm0
    pmovmskb edx, xmm1
    test    edx, edx
    jz      .loop
    bsf     edx, edx
    add     rax, rdx
    sub     rax, rdi
    ret
.first:
    bsf     eax, edx
    ret
```

> 这种“读过界但不跨页”的写法在汇编层面可行，但 Valgrind、AddressSanitizer 等工具可能报告越界；在纯 C 代码里这样做属于未定义行为。

### 16.7.5 字符串处理：小写转大写

```nasm
global upper16
section .rodata
align 16
lo:    times 16 db 'a'-1
hi:    times 16 db 'z'+1
delta: times 16 db 0x20

section .text
; void upper16(char *p);   处理恰好 16 字节的 ASCII
upper16:
    movdqu  xmm0, [rdi]
    movdqa  xmm1, xmm0
    pcmpgtb xmm1, [rel lo]      ; c > 'a'-1   （有符号比较）
    movdqa  xmm2, [rel hi]
    pcmpgtb xmm2, xmm0          ; 'z'+1 > c
    pand    xmm1, xmm2          ; 是小写字母
    pand    xmm1, [rel delta]
    psubb   xmm0, xmm1          ; 只对小写字母减 0x20
    movdqu  [rdi], xmm0
    ret
```

---

## 16.8 intrinsics

intrinsics 是与指令近似一一对应的 C 函数，寄存器分配交给编译器。

| 类型 | 含义 |
|---|---|
| `__m128` / `__m128d` / `__m128i` | 4×float / 2×double / 整数 |
| `__m256…`、`__m512…` | 256 / 512 位 |

命名规则：`_mm<宽度>_<操作>_<类型>`，如 `_mm256_add_ps`。

```c
#include <immintrin.h>
#include <stdio.h>
#include <stddef.h>

__attribute__((target("avx2,fma")))
float dot_avx2(const float *a, const float *b, size_t n) {
    __m256 s0 = _mm256_setzero_ps(), s1 = _mm256_setzero_ps();
    size_t i = 0;
    for (; i + 16 <= n; i += 16) {          /* 两个累加器 */
        s0 = _mm256_fmadd_ps(_mm256_loadu_ps(a + i),
                             _mm256_loadu_ps(b + i), s0);
        s1 = _mm256_fmadd_ps(_mm256_loadu_ps(a + i + 8),
                             _mm256_loadu_ps(b + i + 8), s1);
    }
    s0 = _mm256_add_ps(s0, s1);
    __m128 x = _mm_add_ps(_mm256_castps256_ps128(s0),
                          _mm256_extractf128_ps(s0, 1));
    x = _mm_add_ps(x, _mm_movehl_ps(x, x));
    x = _mm_add_ss(x, _mm_shuffle_ps(x, x, 0x55));
    float r = _mm_cvtss_f32(x);
    for (; i < n; i++) r += a[i] * b[i];
    return r;
}

int main(void) {
    float a[35], b[35];
    for (int i = 0; i < 35; i++) { a[i] = 1.0f; b[i] = 2.0f; }
    if (__builtin_cpu_supports("avx2") && __builtin_cpu_supports("fma"))
        printf("%.0f\n", dot_avx2(a, b, 35));   /* 70 */
    return 0;
}
```

---

## 16.9 自动向量化与 intrinsics 对比

```c
void saxpy(float *restrict y, const float *restrict x, float a, int n) {
    for (int i = 0; i < n; i++) y[i] += a * x[i];
}
float total(const float *a, int n) {
    float s = 0;
    for (int i = 0; i < n; i++) s += a[i];
    return s;
}
```

```bash
gcc -O3 -mavx2 -mfma -fopt-info-vec -c vec.c
gcc -O3 -mavx2 -mfma -fopt-info-vec-missed -c vec.c   # 查看没向量化的原因
```

- `saxpy`：可以自动向量化。`restrict` 告诉编译器两个指针不重叠。
- `total`：浮点归约默认**不会**重排成并行累加，因为会改变结果。注意 GCC 13.3 `-O3` 的报告仍会写 “loop vectorized”，但汇编里是一串**按原顺序执行的标量 `vaddss`**，所以判断效果要看汇编。要得到并行累加，需要 `-ffast-math`（或更窄的 `-fassociative-math` 及配套选项），也可用 `#pragma omp simd reduction(+:s)` 配合 `-fopenmp-simd`。

| 方式 | 优点 | 缺点 |
|---|---|---|
| 自动向量化 | 代码可移植、易维护 | 结果依赖编译器，复杂模式常失败 |
| intrinsics | 控制力强，仍能享受寄存器分配与调度 | 绑定指令集，代码冗长 |
| 手写汇编 | 完全控制 | 难维护，不能内联进 C 代码 |

建议顺序：先写清晰的 C 代码 → 看向量化报告 → 热点不满足时用 intrinsics → 最后才考虑手写汇编。

---

## 练习

1. 用 `maxps` 实现数组最大值（思考 `n<4` 和 NaN）。
2. 把 `upper16` 扩展成处理任意长度字符串。
3. 给 `sum_avx` 改用 4 个累加器，用 `rdtsc` 或 `perf stat` 对比。
4. 对比 `total` 加与不加 `-ffast-math` 的汇编。
