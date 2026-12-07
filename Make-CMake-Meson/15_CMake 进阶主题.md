# 第 15 章 CMake 进阶主题

> 前面的章节让你能写出"正确、现代"的 CMake 工程。本章是"工程实战"的收尾:交叉编译、多语言、特性探测、工具集成、工程组织、排障,以及写自己的 CMake 函数/模块。
> 内容多而杂,建议把它当作**手册**:先通读建立印象,遇到具体需求再回来查。

**阅读说明**

- 示例以 C 为主,涉及 C++/Qt/Python/Protobuf 的会标明。
- "CMake x.y+"为我记忆中的引入版本,**可能有误**,以官方文档为准。
- 本章涉及大量**外部工具与第三方库**(Android NDK、Xcode、Qt、Protobuf、gcovr、clang-tidy 等),它们自己的选项和版本差异很大。凡是我没法确认的地方,都会明确写"不确定/请查文档",不会假装知道。
- 本章没有一个覆盖全部内容的综合工程,而是每节自带可单独试验的小例子。

---

## 15.1 跨平台与交叉编译

### 15.1.1 几个必须分清的概念

| 术语 | 含义 | 例子 |
|---|---|---|
| **Host(宿主机)** | 运行 CMake 和编译器的机器 | 你的 x86-64 Linux 开发机 |
| **Target(目标平台)** | 编译产物将来运行的平台 | ARM64 开发板、Android、裸机 MCU |
| **本地编译** | Host = Target | 一般开发 |
| **交叉编译** | Host ≠ Target | x86-64 上编 ARM |

CMake 里对应的变量:

| 变量 | 含义 |
|---|---|
| `CMAKE_HOST_SYSTEM_NAME` | 宿主机系统名(`Linux`/`Windows`/`Darwin`) |
| `CMAKE_SYSTEM_NAME` | **目标**系统名(交叉编译时你必须手动设置) |
| `CMAKE_SYSTEM_PROCESSOR` | 目标处理器(`aarch64`、`arm`、`x86_64`) |
| `CMAKE_CROSSCOMPILING` | 交叉编译时为真(设置了 `CMAKE_SYSTEM_NAME` 后 CMake 自动判断) |

写 CMakeLists 时的判断要用对:想知道"**产物**运行在哪里"用 `CMAKE_SYSTEM_NAME`(或 `WIN32`、`APPLE`、`UNIX` 等便捷变量);想知道"**构建**在哪里进行"才用 `CMAKE_HOST_SYSTEM_NAME`。

### 15.1.2 工具链文件(Toolchain File)

交叉编译的标准做法:把"目标平台描述 + 工具链位置"写进一个独立的 `.cmake` 文件,构建时用 `CMAKE_TOOLCHAIN_FILE` 传入,**项目的 CMakeLists.txt 不用改**。

**示例:x86-64 Linux 上交叉编译到 AArch64 Linux**

`toolchains/aarch64-linux.cmake`:

```cmake
set(CMAKE_SYSTEM_NAME      Linux)
set(CMAKE_SYSTEM_PROCESSOR aarch64)

# 编译器(交叉编译器需要在 PATH 里,或写绝对路径)
set(CMAKE_C_COMPILER   aarch64-linux-gnu-gcc)
set(CMAKE_CXX_COMPILER aarch64-linux-gnu-g++)

# 目标平台的根文件系统(含目标架构的头文件与库),按需设置
set(CMAKE_SYSROOT /opt/sysroots/aarch64-linux)

# find_* 命令的搜索规则:
set(CMAKE_FIND_ROOT_PATH /opt/sysroots/aarch64-linux)
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)   # 程序:在宿主机找(如 python、protoc)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)    # 库:只在目标根里找
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)    # 头文件:只在目标根里找
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)    # find_package:只在目标根里找

# 可选:用 QEMU 运行目标程序,让 add_test / try_run 在宿主机上也能工作
set(CMAKE_CROSSCOMPILING_EMULATOR qemu-aarch64;-L;/opt/sysroots/aarch64-linux)
```

使用:

```bash
cmake -S . -B build-arm64 -G Ninja \
      -DCMAKE_TOOLCHAIN_FILE=$PWD/toolchains/aarch64-linux.cmake \
      -DCMAKE_BUILD_TYPE=Release
cmake --build build-arm64
file build-arm64/app            # 应显示 ELF 64-bit ... ARM aarch64
```

或写进 `CMakePresets.json`(第 12 章):`"toolchainFile": "${sourceDir}/toolchains/aarch64-linux.cmake"`。

**要点**

1. 工具链文件必须在**第一次 `project()` 之前**生效,所以只能通过 `-DCMAKE_TOOLCHAIN_FILE` 或预设的 `toolchainFile` 传入,不能在 CMakeLists 中途设置;
2. 工具链文件可能被**多次读取**(比如在 `try_compile` 子项目里),写成幂等的;
3. 工具链文件里**不要**写与具体项目相关的东西。

### 15.1.3 `CMAKE_FIND_ROOT_PATH_MODE_*` 的含义

| 取值 | 含义 |
|---|---|
| `ONLY` | 只在 `CMAKE_FIND_ROOT_PATH`(及 `CMAKE_SYSROOT`)下找 |
| `NEVER` | 完全不用 root path,只在宿主机目录找 |
| `BOTH` | 先 root path,再宿主机 |

经验配置:**程序 `NEVER`,库/头文件/包 `ONLY`**。因为构建过程里要运行的工具(代码生成器、`protoc`、`python`)必须是宿主机能执行的,而链接进产物的库必须是目标架构的。

### 15.1.4 "宿主工具"问题

经典难题:项目里有一个代码生成器(第 11 章 `gen_table`),它在构建时要**被运行**。交叉编译时,CMake 会把它编译成**目标架构**的可执行文件,宿主机运行不了。

常见方案:

| 方案 | 说明 |
|---|---|
| 使用已安装的宿主工具 | `find_program(PROTOC protoc)`(此时 `MODE_PROGRAM NEVER` 就有用了) |
| `CMAKE_CROSSCOMPILING_EMULATOR` | 用 QEMU 等运行目标程序;`add_custom_command` 里以目标名引用的可执行文件会自动套用该模拟器(详情请查文档) |
| 两遍构建(superbuild) | 第一遍用宿主编译器只构建工具并导出(`export(TARGETS ... FILE ...)`),第二遍交叉编译时 `include()` 导入的工具目标;可用 `ExternalProject` 编排 |
| 预生成并提交生成物 | 简单粗暴但有效 |

### 15.1.5 Android(NDK)

NDK 自带了一个 CMake 工具链文件,通常直接使用它:

```bash
cmake -S . -B build-android -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK/build/cmake/android.toolchain.cmake \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-24 \
  -DCMAKE_BUILD_TYPE=Release
cmake --build build-android
```

- `ANDROID_ABI`:`arm64-v8a`、`armeabi-v7a`、`x86_64`、`x86`;
- `ANDROID_PLATFORM`:最低 API 级别;
- 一个 ABI 一个构建目录;
- 通过 Gradle 集成时(`externalNativeBuild`),Android Gradle 插件会替你传这些参数,具体写法随 AGP 版本变化。

> NDK 的工具链文件选项(如 `ANDROID_STL`、`ANDROID_ARM_NEON`)在不同 NDK 版本间有增减;CMake 本身也有"内置 Android 支持"(`CMAKE_SYSTEM_NAME=Android`),**两种方式的细节我不能保证记得准确**,以 NDK 官方文档为准。

### 15.1.6 iOS

```bash
cmake -S . -B build-ios -G Xcode \
  -DCMAKE_SYSTEM_NAME=iOS \
  -DCMAKE_OSX_DEPLOYMENT_TARGET=13.0 \
  -DCMAKE_OSX_ARCHITECTURES=arm64
```

- iOS 构建通常使用 **Xcode 生成器**;
- 真机/模拟器用 `CMAKE_OSX_SYSROOT`(`iphoneos` / `iphonesimulator`)区分;
- 签名、描述文件等通过 `CMAKE_XCODE_ATTRIBUTE_*` 变量传给 Xcode,变量名不少,具体请查文档。

macOS 通用二进制(同时含 arm64 与 x86_64):

```cmake
set(CMAKE_OSX_ARCHITECTURES "arm64;x86_64")     # 必须在 project() 之前(或命令行 -D)
```

### 15.1.7 嵌入式裸机(Bare-metal MCU)

特点:没有操作系统,没有标准的"可执行文件"概念,常用 `arm-none-eabi-gcc`,需要启动文件、链接脚本,产物是 `.elf`/`.bin`/`.hex`。

`toolchains/arm-none-eabi.cmake`:

```cmake
set(CMAKE_SYSTEM_NAME      Generic)          # 没有操作系统
set(CMAKE_SYSTEM_PROCESSOR arm)

# 关键:让 CMake 的编译器探测只编译静态库,不尝试链接可执行文件
# (裸机环境没有链接脚本/启动代码时,链接会失败,导致 "compiler broken")
set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)

set(CMAKE_C_COMPILER   arm-none-eabi-gcc)
set(CMAKE_CXX_COMPILER arm-none-eabi-g++)
set(CMAKE_ASM_COMPILER arm-none-eabi-gcc)

set(CPU_FLAGS "-mcpu=cortex-m4 -mthumb -mfloat-abi=hard -mfpu=fpv4-sp-d16")
set(CMAKE_C_FLAGS_INIT          "${CPU_FLAGS} -ffunction-sections -fdata-sections")
set(CMAKE_ASM_FLAGS_INIT        "${CPU_FLAGS}")
set(CMAKE_EXE_LINKER_FLAGS_INIT "${CPU_FLAGS} -specs=nano.specs -Wl,--gc-sections")

set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
```

(`CPU_FLAGS` 里的架构参数仅为示意,请按你的芯片调整。)

项目 `CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.20)
project(firmware C ASM)                     # 启用 ASM 语言以编译启动汇编

add_executable(firmware.elf src/main.c src/startup.s)

target_link_options(firmware.elf PRIVATE
  -T${CMAKE_SOURCE_DIR}/link/stm32.ld       # 链接脚本
  -Wl,-Map=${CMAKE_BINARY_DIR}/firmware.map # 生成 map 文件
)

# 构建后:转换为 .bin,并打印大小
add_custom_command(TARGET firmware.elf POST_BUILD
  COMMAND ${CMAKE_OBJCOPY} -O binary $<TARGET_FILE:firmware.elf> firmware.bin
  COMMAND ${CMAKE_SIZE}    $<TARGET_FILE:firmware.elf>
  VERBATIM)
```

说明:

- `CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY` 是裸机工具链文件最关键的一行;
- `CMAKE_OBJCOPY`、`CMAKE_SIZE` 由 CMake 在探测 binutils 时填充,**我记得对 GNU 工具链是这样**;若为空,改用 `find_program(OBJCOPY arm-none-eabi-objcopy)`;
- `.s`(小写)文件按汇编处理,`.S`(大写)会先经过 C 预处理器;
- 可以用 OpenOCD/J-Link 等工具烧写,可通过 `add_custom_target(flash COMMAND ...)` 封装。

### 15.1.8 Windows/macOS/Linux 可移植性备忘

| 问题 | 建议 |
|---|---|
| 平台判断 | `if(WIN32)`、`if(APPLE)`、`if(UNIX)`(注意:macOS 上 `UNIX` 也为真);较新版本有 `LINUX` 变量(我记得 3.25+) |
| 路径 | 一律用正斜杠 `/`;拼接用 `${CMAKE_CURRENT_LIST_DIR}/...`,不要硬编码 |
| 系统库 | `Threads::Threads`、`${CMAKE_DL_LIBS}`(dlopen),不要手写 `-lpthread -ldl` |
| 可执行文件后缀 | `${CMAKE_EXECUTABLE_SUFFIX}` |
| 动态库命名 | `${CMAKE_SHARED_LIBRARY_PREFIX}` / `${CMAKE_SHARED_LIBRARY_SUFFIX}` |
| MSVC 运行库 | `CMAKE_MSVC_RUNTIME_LIBRARY`(CMake 3.15+) |
| 符号导出 | 第 11 章 `GenerateExportHeader` |
| 编译选项 | 用 genex 区分 MSVC 与 GCC/Clang(第 12 章) |
| 换行/编码 | 源码里 UTF-8;MSVC 需要 `/utf-8` 才能正确处理无 BOM 的 UTF-8 源码 |

---

## 15.2 语言支持

### 15.2.1 启用语言

```cmake
project(demo LANGUAGES C CXX ASM)         # 在 project 里声明
enable_language(Fortran)                  # 或之后追加(要在使用前)
```

声明但编译器不存在会在配置阶段失败。只写 `project(demo)` 不带 `LANGUAGES` 时默认启用 C 和 CXX,**纯 C 项目要显式写 `LANGUAGES C`**,否则可能因为找不到 C++ 编译器而报错。

支持的语言(随版本而不同):

| 语言标识 | 说明 |
|---|---|
| `C`、`CXX` | 最常用 |
| `ASM`(以及 `ASM_NASM`、`ASM_MASM` 等) | 汇编 |
| `Fortran` | |
| `CUDA` | NVIDIA CUDA,一等公民支持从 CMake 3.8 起(我记得) |
| `OBJC`、`OBJCXX` | Objective-C/C++(CMake 3.16+) |
| `Swift` | 较新版本支持,要求特定生成器(Ninja/Xcode),限制较多 |
| `HIP`、`ISPC`、`CSharp`、`Java` 等 | 视版本而定 |

### 15.2.2 C + 汇编混合示例

`add.S`(x86-64,System V ABI,GNU 汇编语法):

```asm
    .text
    .globl asm_add
    .type  asm_add, @function
asm_add:
    leal (%rdi,%rsi), %eax    # return a + b
    ret
```

`main.c`:

```c
#include <stdio.h>
int asm_add(int a, int b);
int main(void) { printf("%d\n", asm_add(2, 3)); return 0; }
```

`CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.20)
project(asm_demo LANGUAGES C ASM)
add_executable(app main.c add.S)
```

汇编文件也可以有自己的编译选项:`target_compile_options(app PRIVATE $<$<COMPILE_LANGUAGE:ASM>:-Wa,--noexecstack>)`。
(`.S` 大写表示要过 C 预处理器,可以使用 `#include`、`#define`。)

### 15.2.3 混合语言的链接器语言

可执行文件链接时用哪个语言的驱动程序(`gcc` 还是 `g++`)由 CMake 自动决定,规则大致是"取所有源文件及依赖库语言里优先级最高的"(C++ > C)。需要强制时:

```cmake
set_target_properties(app PROPERTIES LINKER_LANGUAGE CXX)
```

典型场景:纯 C 的 `main` 链接了 C++ 静态库,而 C++ 静态库没有在 CMake 里以目标方式声明依赖,导致用 `gcc` 链接缺少 libstdc++。**用 `target_link_libraries` 链接真正的 C++ 库目标,CMake 会自动推导,比手动设 `LINKER_LANGUAGE` 更好。**

### 15.2.4 CUDA(了解)

```cmake
cmake_minimum_required(VERSION 3.20)
project(cuda_demo LANGUAGES CXX CUDA)

set(CMAKE_CUDA_STANDARD 17)
set(CMAKE_CUDA_ARCHITECTURES native)   # CMake 3.24+ 支持 native;更早版本写具体数字如 "75;86"

add_executable(vecadd vecadd.cu)
set_target_properties(vecadd PROPERTIES CUDA_SEPARABLE_COMPILATION ON)
target_link_libraries(vecadd PRIVATE CUDA::cudart)   # find_package(CUDAToolkit) 提供
```

- `CUDA_ARCHITECTURES` 目标属性与 `CMAKE_CUDA_ARCHITECTURES` 变量(CMake 3.18+)控制生成哪些 GPU 架构的代码;
- 使用 CUDA 库时用 `find_package(CUDAToolkit)`(3.17+),得到 `CUDA::cudart` 等目标;
- 我只熟悉到这个程度,具体的架构取值与环境配置请参考 NVIDIA/CMake 文档。

### 15.2.5 C++20 Modules 与 `FILE_SET`

**`FILE_SET`**(目标的"文件集合"概念):

```cmake
# 头文件集合(CMake 3.23+)
target_sources(mathx
  PUBLIC
    FILE_SET HEADERS
    BASE_DIRS include
    FILES include/mathx/mathx.h
)
install(TARGETS mathx EXPORT mathxTargets FILE_SET HEADERS)   # 自动安装头文件并设置 include 路径
```

好处:声明一次,同时解决"构建时 include 路径""安装哪些头文件""导出时 include 路径"三件事。

**C++20 Modules**(`FILE_SET CXX_MODULES`,CMake 3.28+,我记得):

```cmake
cmake_minimum_required(VERSION 3.28)
project(modules_demo LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)

add_library(greet)
target_sources(greet
  PUBLIC
    FILE_SET CXX_MODULES FILES greet.cppm)
add_executable(app main.cpp)
target_link_libraries(app PRIVATE greet)
```

**需要的条件(我记得但请核对)**:较新的 CMake、`Ninja` 生成器(通常要求 1.11+)、支持模块的编译器(GCC 14+/Clang 16+/MSVC 较新版本)。模块支持长期在演进中,**生态尚不稳定,请以你所用工具版本的文档为准**,此处只展示基本形态。

---

## 15.3 检查与探测

### 15.3.1 为什么需要

C 世界里"这个平台有没有 `strlcpy`?""编译器支不支持 `__builtin_expect`?"这类问题,传统用 autoconf 的 `configure` 脚本解决。CMake 的对应手段:**试着编译一小段代码,看成不成功**,把结果变成变量,再通过 `configure_file`(第 14 章)写进 `config.h`。

### 15.3.2 常用检查模块

```cmake
include(CheckIncludeFile)
include(CheckSymbolExists)
include(CheckFunctionExists)
include(CheckTypeSize)
include(CheckStructHasMember)
include(CheckCSourceCompiles)
include(CheckCSourceRuns)
include(CheckCCompilerFlag)
include(CheckLibraryExists)
include(CMakePushCheckState)
```

| 命令 | 检查什么 |
|---|---|
| `check_include_file(unistd.h HAVE_UNISTD_H)` | 头文件是否存在且可用 |
| `check_symbol_exists(pipe2 "unistd.h" HAVE_PIPE2)` | **某头文件里**是否声明了符号(函数、宏、变量) |
| `check_function_exists(pipe2 HAVE_PIPE2_LINK)` | 能否**链接**到该函数(不检查头文件声明,较弱,不推荐) |
| `check_type_size("long" SIZEOF_LONG)` | 类型大小;得到 `SIZEOF_LONG` 与 `HAVE_SIZEOF_LONG` |
| `check_struct_has_member("struct stat" st_mtim sys/stat.h HAVE_ST_MTIM LANGUAGE C)` | 结构体是否有某成员 |
| `check_c_source_compiles("代码" VAR)` | 一段 C 代码能否编译链接通过 |
| `check_c_source_runs("代码" VAR)` | 能否编译**并且运行成功**(返回 0);交叉编译时会有问题(见 15.3.5) |
| `check_c_compiler_flag(-fstack-protector-strong HAVE_FSP)` | 编译器是否接受某选项 |
| `check_library_exists(m cos "" HAVE_LIBM)` | 库里是否有某函数 |

C++ 对应 `CheckCXXSourceCompiles`、`CheckCXXCompilerFlag` 等。较新的 CMake(我记得 3.19+)还提供语言无关的 `CheckCompilerFlag`、`CheckSourceCompiles`。

### 15.3.3 例子:根据探测结果生成 `config.h`

`cmake/config.h.in`:

```c
#ifndef CONFIG_H
#define CONFIG_H
#cmakedefine01 HAVE_UNISTD_H
#cmakedefine01 HAVE_PIPE2
#cmakedefine01 HAVE_BUILTIN_EXPECT
#cmakedefine01 HAVE_BIG_ENDIAN
#define SIZEOF_LONG @SIZEOF_LONG@
#endif
```

`CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.20)
project(probe_demo LANGUAGES C)

include(CheckIncludeFile)
include(CheckSymbolExists)
include(CheckTypeSize)
include(CheckCSourceCompiles)
include(CMakePushCheckState)

check_include_file(unistd.h HAVE_UNISTD_H)

# pipe2 在 glibc 里需要 _GNU_SOURCE;用 push/pop 保证临时设置不污染后续检查
cmake_push_check_state(RESET)
  set(CMAKE_REQUIRED_DEFINITIONS -D_GNU_SOURCE)
  check_symbol_exists(pipe2 "unistd.h" HAVE_PIPE2)
cmake_pop_check_state()

check_type_size("long" SIZEOF_LONG)

check_c_source_compiles("
  int main(int argc, char** argv) {
    (void)argv;
    return __builtin_expect(argc, 1);
  }" HAVE_BUILTIN_EXPECT)

# 字节序:CMake 3.20+ 提供变量 CMAKE_<LANG>_BYTE_ORDER(取值 BIG_ENDIAN / LITTLE_ENDIAN)
if(CMAKE_C_BYTE_ORDER STREQUAL "BIG_ENDIAN")
  set(HAVE_BIG_ENDIAN 1)
else()
  set(HAVE_BIG_ENDIAN 0)
endif()

configure_file(cmake/config.h.in ${CMAKE_BINARY_DIR}/config.h @ONLY)

add_executable(app main.c)
target_include_directories(app PRIVATE ${CMAKE_BINARY_DIR})
```

(老版本用 `TestBigEndian` 模块,新版本已不再推荐。)

`main.c` 里:

```c
#include <stdio.h>
#include "config.h"

#if HAVE_BUILTIN_EXPECT
#  define LIKELY(x) __builtin_expect(!!(x), 1)
#else
#  define LIKELY(x) (x)
#endif

int main(void) {
    printf("long=%d bytes, pipe2=%d, big_endian=%d\n",
           SIZEOF_LONG, HAVE_PIPE2, HAVE_BIG_ENDIAN);
    return LIKELY(1) ? 0 : 1;
}
```

### 15.3.4 控制检查的变量

| 变量 | 作用 |
|---|---|
| `CMAKE_REQUIRED_DEFINITIONS` | 检查时额外的 `-D` |
| `CMAKE_REQUIRED_INCLUDES` | 额外的 include 目录 |
| `CMAKE_REQUIRED_LIBRARIES` | 额外链接的库 |
| `CMAKE_REQUIRED_FLAGS` | 额外编译选项 |
| `CMAKE_REQUIRED_QUIET` | 静默输出 |

用完要恢复,否则会影响后面的检查——`cmake_push_check_state()`/`cmake_pop_check_state()` 就是为此设计的。

**检查结果会被缓存**:修改了检查代码、需要重新检测时,要删除对应的缓存变量(如 `cmake -UHAVE_PIPE2 ...`)或清缓存。

### 15.3.5 `try_compile` 与 `try_run`

底层机制,上面所有 `Check*` 模块都是基于它们。

```cmake
try_compile(HAS_C11_ATOMICS
  ${CMAKE_BINARY_DIR}/try_atomics               # 临时构建目录
  SOURCES ${CMAKE_SOURCE_DIR}/cmake/checks/atomics.c
  C_STANDARD 11
  LINK_LIBRARIES Threads::Threads
  OUTPUT_VARIABLE try_out                        # 编译输出,失败时用于诊断
)
if(NOT HAS_C11_ATOMICS)
  message(STATUS "no C11 atomics:\n${try_out}")
endif()
```

- 使用 `SOURCES` 的签名(CMake 3.2+)较为简洁;结果会存入缓存;
- 新版本(我记得 3.25+)允许省略临时目录参数,并支持 `NO_CACHE`;
- 编译失败的详细信息:查看 `build/CMakeFiles/CMakeError.log`(CMake 3.26 起日志改为 `CMakeConfigureLog.yaml`,我不确定细节)。

```cmake
try_run(RUN_RESULT COMPILE_RESULT
  ${CMAKE_BINARY_DIR}/try_run
  SOURCES ${CMAKE_SOURCE_DIR}/cmake/checks/sizeof_ptr.c
  RUN_OUTPUT_VARIABLE run_out
)
```

**交叉编译时 `try_run` 的问题**:程序是目标架构的,宿主机无法运行。CMake 的处理:

- 如果设置了 `CMAKE_CROSSCOMPILING_EMULATOR`,会用它来运行;
- 否则需要你**预先在缓存里提供结果变量**(如 `RUN_RESULT` 与 `RUN_RESULT__TRYRUN_OUTPUT`,变量名和格式很容易写错,需要参考 CMake 报错时生成的提示文件 `TryRunResults.cmake`);
- 所以:**能用 `check_*_compiles`(只编译)就别用 `*_runs`**;大小/字节序等信息尽量用 `check_type_size`、`CMAKE_<LANG>_BYTE_ORDER`。

### 15.3.6 使用原则

- 优先依赖**语言标准**与**编译器特性**机制(`target_compile_features`),而不是什么都探测;
- 探测只用于**可选优化与平台差异**,并且给每个探测提供"回退实现";
- 探测代码要**最小**、对编译器警告不敏感(否则 `-Werror` 之类会让探测失败)。

---

## 15.4 常用内置模块

### 15.4.1 `GNUInstallDirs`

第 14 章已讲。

### 15.4.2 `CMakeDependentOption`:有依赖关系的选项

场景:"GUI 前端"这个选项只有在"找到了 Qt"并且"没有选 HEADLESS"时才有意义。

```cmake
include(CMakeDependentOption)

option(MYAPP_HEADLESS "Build without GUI" OFF)
find_package(Qt6 COMPONENTS Widgets)

cmake_dependent_option(
  MYAPP_BUILD_GUI          # 选项名
  "Build the GUI frontend" # 说明
  ON                       # 条件满足时的默认值
  "Qt6_FOUND;NOT MYAPP_HEADLESS"   # 条件(分号分隔的多个条件,全部为真才可见/生效)
  OFF                      # 条件不满足时的值
)
```

条件不满足时,该选项被强制为"不满足时的值"并在 GUI 里隐藏。

### 15.4.3 `FeatureSummary`:配置结束时打印"特性/依赖汇总"

```cmake
include(FeatureSummary)             # 要在 find_package 之前包含,才能记录它们

find_package(ZLIB)
find_package(OpenSSL)

set_package_properties(ZLIB    PROPERTIES TYPE RECOMMENDED PURPOSE "Compression support")
set_package_properties(OpenSSL PROPERTIES TYPE OPTIONAL    PURPOSE "TLS support")

option(MYAPP_FAST_PATH "Use SIMD fast path" ON)
add_feature_info(FastPath MYAPP_FAST_PATH "SIMD optimized implementation")

feature_summary(WHAT ALL)           # 在顶层 CMakeLists 末尾调用
```

输出(示意):

```
-- The following RECOMMENDED packages have been found:
 * ZLIB, Compression support
-- The following OPTIONAL packages have not been found:
 * OpenSSL, TLS support
-- Enabled features:
 * FastPath, SIMD optimized implementation
```

`TYPE` 取值:`REQUIRED`/`RECOMMENDED`/`OPTIONAL`/`RUNTIME`。如果 `REQUIRED` 的包没找到,会提示(并在 `FATAL_ON_MISSING_REQUIRED_PACKAGES` 时报错)。该模块自动记录 `find_package` 结果的具体机制随版本有变化,**以官方文档为准**。

### 15.4.4 其他值得认识的模块

| 模块 | 作用 |
|---|---|
| `CMakePrintHelpers` | `cmake_print_variables(VAR)`、`cmake_print_properties(...)` 调试输出 |
| `CMakePushCheckState` | 保存/恢复 `CMAKE_REQUIRED_*`(15.3) |
| `CheckIPOSupported` | 检测 LTO 支持(第 12 章) |
| `ProcessorCount` | 取 CPU 核数,如给 `ctest -j` 用 |
| `GenerateExportHeader` | 符号导出(第 11 章) |
| `FetchContent` / `ExternalProject` | 依赖获取(第 13 章) |
| `CTest` / `CPack` / `CMakePackageConfigHelpers` | 测试、打包、导出(第 14 章) |
| `InstallRequiredSystemLibraries` | 安装 MSVC 运行时 DLL 等系统库(Windows) |
| `GoogleTest` | `gtest_discover_tests`(第 14 章) |
| `FindPackageHandleStandardArgs` | 写 Find 模块必备(第 13 章) |

查看某模块文档:

```bash
cmake --help-module-list
cmake --help-module CheckSymbolExists
cmake --help-command target_link_libraries
cmake --help-variable CMAKE_BUILD_TYPE
cmake --help-property INTERPROCEDURAL_OPTIMIZATION
```

这是离线查文档最快的方式。

---

## 15.5 静态分析与工具集成

### 15.5.1 clang-tidy:`CMAKE_<LANG>_CLANG_TIDY`

```cmake
option(ENABLE_CLANG_TIDY "Run clang-tidy during build" OFF)
if(ENABLE_CLANG_TIDY)
  find_program(CLANG_TIDY_EXE NAMES clang-tidy REQUIRED)
  set(CMAKE_C_CLANG_TIDY
      ${CLANG_TIDY_EXE}
      -checks=-*,bugprone-*,clang-analyzer-*,readability-*
      --warnings-as-errors=bugprone-*
  )
  set(CMAKE_CXX_CLANG_TIDY ${CMAKE_C_CLANG_TIDY})
endif()
```

- 变量必须在**目标创建之前**设置(它初始化目标属性 `C_CLANG_TIDY`/`CXX_CLANG_TIDY`);
- 每编译一个源文件就运行一次 clang-tidy,**构建会明显变慢**,因此做成可选项或只在 CI 中开启;
- 只想检查自己的目标、不检查第三方代码:不设全局变量,改为逐目标设置:
  ```cmake
  set_target_properties(mathx PROPERTIES C_CLANG_TIDY "${CLANG_TIDY_EXE};-checks=...")
  ```
- 也可以不通过 CMake 集成,直接用 `compile_commands.json`(第 11 章)运行 `run-clang-tidy`,速度与灵活性更好。
- 受支持的生成器范围:此机制适用于 Makefile/Ninja 系列,在 Visual Studio/Xcode 生成器下行为有差异,我不确定细节。

### 15.5.2 include-what-you-use

```cmake
find_program(IWYU_EXE NAMES include-what-you-use iwyu)
if(IWYU_EXE)
  set(CMAKE_C_INCLUDE_WHAT_YOU_USE ${IWYU_EXE})    # C 的支持需要较新的 CMake(我记得 3.10+)
endif()
```

### 15.5.3 cppcheck 与 cpplint

```cmake
find_program(CPPCHECK_EXE NAMES cppcheck)
if(CPPCHECK_EXE)
  set(CMAKE_C_CPPCHECK ${CPPCHECK_EXE}
      --enable=warning,style --inline-suppr --suppress=missingIncludeSystem)
endif()
```

(`CMAKE_<LANG>_CPPCHECK` 约在 3.10 引入;`CMAKE_<LANG>_CPPLINT` 类似。)

### 15.5.4 ccache:`CMAKE_<LANG>_COMPILER_LAUNCHER`

```cmake
find_program(CCACHE_EXE ccache)
if(CCACHE_EXE)
  set(CMAKE_C_COMPILER_LAUNCHER   ${CCACHE_EXE})
  set(CMAKE_CXX_COMPILER_LAUNCHER ${CCACHE_EXE})
endif()
```

- CMake 3.4+ 提供;只对 Makefile 与 Ninja 系列生成器有效;
- 或者不改 CMakeLists:`cmake -DCMAKE_C_COMPILER_LAUNCHER=ccache ...` 或写进预设/环境,更灵活;
- 与 PCH、Unity build 搭配时要注意 ccache 的配置(是否缓存 PCH),这部分我不确定细节;
- Windows/MSVC 下常见替代是 `sccache`,请查其文档。

### 15.5.5 代码覆盖率(GCC/Clang)

```cmake
option(ENABLE_COVERAGE "Enable coverage" OFF)

add_library(project_coverage INTERFACE)
if(ENABLE_COVERAGE)
  target_compile_options(project_coverage INTERFACE --coverage -O0 -g)
  target_link_options(project_coverage    INTERFACE --coverage)
endif()
target_link_libraries(mathx PRIVATE project_coverage)
target_link_libraries(test_mathx PRIVATE project_coverage)
```

流程:

```bash
cmake -S . -B build -DENABLE_COVERAGE=ON -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build
# 生成报告(任选其一,需自行安装工具):
gcovr -r . --html --html-details -o coverage.html     # gcovr
# 或 lcov + genhtml
```

- 编译与链接都要 `--coverage`;
- 覆盖率分析最好关闭优化(`-O0`);
- 报告工具(`gcovr`/`lcov`)的参数请查各自文档,我给的命令是常见形式,具体选项以工具版本为准;
- Clang 的 source-based coverage 用 `-fprofile-instr-generate -fcoverage-mapping`,配合 `llvm-profdata`/`llvm-cov`,流程不同。

可以封装成目标:

```cmake
if(ENABLE_COVERAGE)
  add_custom_target(coverage
    COMMAND ${CMAKE_CTEST_COMMAND} --output-on-failure
    COMMAND gcovr -r ${CMAKE_SOURCE_DIR} --html -o ${CMAKE_BINARY_DIR}/coverage.html
    WORKING_DIRECTORY ${CMAKE_BINARY_DIR}
    COMMENT "Generating coverage report"
    VERBATIM)
endif()
```

### 15.5.6 其他常见封装

**clang-format**:

```cmake
find_program(CLANG_FORMAT_EXE clang-format)
if(CLANG_FORMAT_EXE)
  file(GLOB_RECURSE ALL_SRC CONFIGURE_DEPENDS src/*.c include/*.h)
  add_custom_target(format
    COMMAND ${CLANG_FORMAT_EXE} -i ${ALL_SRC}
    COMMENT "Formatting sources" VERBATIM)
endif()
```

(这里用 `GLOB` 是因为列表只用于格式化工具,不影响构建正确性,这是少数可以接受的场景。)

**valgrind**(配合 CTest):

```cmake
find_program(MEMORYCHECK_COMMAND valgrind)
include(CTest)      # 之后可以:ctest -T memcheck
```

**Sanitizer**:第 12 章。

---

## 15.6 常见第三方集成

> 这一节每个库都是"一个大话题",我只给**最小可用骨架**,并标出我不确定的地方。务必参考各自官方文档和你所用的版本。

### 15.6.1 Qt(6)

```cmake
cmake_minimum_required(VERSION 3.21)
project(qt_demo LANGUAGES CXX)

find_package(Qt6 REQUIRED COMPONENTS Core Widgets)
qt_standard_project_setup()                    # Qt 6.3+:开启 AUTOMOC/AUTOUIC/AUTORCC 等推荐设置

qt_add_executable(gui main.cpp mainwindow.cpp mainwindow.h)
target_link_libraries(gui PRIVATE Qt6::Core Qt6::Widgets)
```

- 老写法:`set(CMAKE_AUTOMOC ON)` + `add_executable`;
- `AUTOMOC` 让 CMake 自动对含 `Q_OBJECT` 的头文件运行 moc;
- 非标准安装位置:`-DCMAKE_PREFIX_PATH=<Qt 安装目录>`(第 13 章);
- 部署(`windeployqt`/`macdeployqt`、`qt_generate_deploy_app_script` 等)很复杂,请查 Qt 文档。

### 15.6.2 Boost

```cmake
find_package(Boost 1.74 REQUIRED COMPONENTS filesystem program_options)
target_link_libraries(app PRIVATE Boost::filesystem Boost::program_options)
```

只用头文件的 Boost 库:`Boost::headers`(较新)或 `Boost::boost`(旧)。CMake 3.30 起对 `FindBoost` 有策略变化(CMP0167,我记得);遇到找不到时请查这一点,详见第 13 章。

### 15.6.3 Python 扩展模块(C API)

```cmake
cmake_minimum_required(VERSION 3.18)
project(pyext LANGUAGES C)

find_package(Python 3.8 REQUIRED COMPONENTS Interpreter Development.Module)

Python_add_library(fastmath MODULE WITH_SOABI fastmath.c)   # 产出带 ABI 标签的 .so/.pyd
# 如需链接其他库:target_link_libraries(fastmath PRIVATE mathx)

install(TARGETS fastmath LIBRARY DESTINATION .)   # 目的地视打包方式而定(wheel/site-packages)
```

- `Development.Module` 组件(CMake 3.18+)只要求能编译扩展模块,不要求完整的嵌入式 Python 库;
- 想嵌入 Python:`Development.Embed`;
- C++ 绑定常用 `pybind11`:`find_package(pybind11 CONFIG REQUIRED)` + `pybind11_add_module(name src.cpp)`;
- 发布 wheel 时通常搭配 `scikit-build-core` 等构建后端,具体配置请查其文档。

### 15.6.4 Protobuf

经典写法(C++):

```cmake
find_package(Protobuf REQUIRED)

protobuf_generate_cpp(PROTO_SRCS PROTO_HDRS proto/message.proto)

add_library(msg ${PROTO_SRCS} ${PROTO_HDRS})
target_include_directories(msg PUBLIC ${CMAKE_CURRENT_BINARY_DIR})     # 生成的头文件在这里
target_link_libraries(msg PUBLIC protobuf::libprotobuf)
```

- 较新版本的 Protobuf 提供 `protobuf_generate(TARGET msg ...)` 以目标为中心的方式;不同 Protobuf/CMake 版本之间的接口与目标名(`protobuf::libprotobuf`、`protobuf::protoc`)有出入,**请以你所装版本的文档为准**;
- 交叉编译时 `protoc` 要用宿主机版本(15.1.3 的 `MODE_PROGRAM NEVER`);
- **纯 C** 项目通常用 `protobuf-c`,它的 CMake 集成方式与上面不同,我不展开。

### 15.6.5 Doxygen

```cmake
find_package(Doxygen OPTIONAL_COMPONENTS dot)
if(DOXYGEN_FOUND)
  set(DOXYGEN_GENERATE_HTML YES)
  set(DOXYGEN_EXTRACT_ALL   YES)
  set(DOXYGEN_PROJECT_NAME  "mathx")
  doxygen_add_docs(docs
    ${PROJECT_SOURCE_DIR}/include
    ${PROJECT_SOURCE_DIR}/README.md
    COMMENT "Generate API docs")
endif()
```

`doxygen_add_docs`(CMake 3.9+)根据 `DOXYGEN_*` 变量自动生成 Doxyfile;运行 `cmake --build build --target docs`。

---

## 15.7 工程结构最佳实践

### 15.7.1 推荐目录

```
project/
├── CMakeLists.txt              # 顶层:project、全局选项、add_subdirectory
├── CMakePresets.json
├── cmake/                      # 自己的 .cmake 模块、Find 模块、模板
│   ├── ProjectOptions.cmake
│   ├── FindFoo.cmake
│   └── config.h.in
├── include/mathx/              # 公开头文件(带项目名子目录,避免与别人冲突)
│   └── mathx.h
├── src/                        # 实现与私有头文件
│   ├── CMakeLists.txt
│   └── mathx.c
├── apps/                       # 可执行程序
│   ├── CMakeLists.txt
│   └── main.c
├── tests/
│   ├── CMakeLists.txt
│   └── test_mathx.c
├── third_party/                # 引入的第三方源码
├── docs/
└── LICENSE, README.md
```

### 15.7.2 顶层 CMakeLists 模板

```cmake
cmake_minimum_required(VERSION 3.21)
project(mathx VERSION 1.2.0 LANGUAGES C)

# 禁止源内构建
if(CMAKE_SOURCE_DIR STREQUAL CMAKE_BINARY_DIR)
  message(FATAL_ERROR "In-source builds are not allowed. Use: cmake -S . -B build")
endif()

# 作为顶层项目时才做的事(被别人引入时不做)
if(PROJECT_IS_TOP_LEVEL)
  set(CMAKE_C_STANDARD 99)
  set(CMAKE_C_STANDARD_REQUIRED ON)
  set(CMAKE_C_EXTENSIONS OFF)
  set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
  include(CTest)
endif()

# 选项统一加项目前缀
option(MATHX_BUILD_APPS  "Build apps"  ${PROJECT_IS_TOP_LEVEL})
option(MATHX_BUILD_TESTS "Build tests" ${PROJECT_IS_TOP_LEVEL})

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")
include(ProjectOptions)

add_subdirectory(src)
if(MATHX_BUILD_APPS)
  add_subdirectory(apps)
endif()
if(MATHX_BUILD_TESTS AND BUILD_TESTING)
  add_subdirectory(tests)
endif()
```

### 15.7.3 原则清单

| 原则 | 说明 |
|---|---|
| **库与可执行分离** | 把核心逻辑做成库,`main` 所在的程序和测试都链接这个库,测试才方便 |
| **公开头文件放 `include/<项目名>/`** | `#include <mathx/mathx.h>`,避免与第三方头文件重名 |
| **私有头文件跟实现放一起** | `src/` 下,`PRIVATE` include |
| **一个目录一个 CMakeLists** | 每个子目录管理自己的目标 |
| **使用命名空间别名** | `add_library(mathx::mathx ALIAS mathx)`,无论内部还是 `find_package` 都叫同一个名字 |
| **显式列出源文件,避免 `file(GLOB)`** | 见 15.7.4 |
| **被引入友好** | 用 `PROJECT_IS_TOP_LEVEL` 守卫;不污染全局;选项加前缀;不改 `CMAKE_C_FLAGS` |
| **目录变量用对** | 子项目里用 `PROJECT_SOURCE_DIR`/`CMAKE_CURRENT_SOURCE_DIR`,避免 `CMAKE_SOURCE_DIR`(被别人引入时它指向**别人**的根) |
| **全部用 `target_*`** | 第 11 章 |
| **版本号写一处** | 第 14 章 |
| **用 `cmake_minimum_required(VERSION 3.x...3.y)` 范围写法** | 表示"最低需要 3.x,并按 3.y 的策略行为工作",如 `3.21...3.28` |
| **提供预设** | 第 12 章 |
| **保持可读** | 缩进、空行、注释、适当拆成函数 |

### 15.7.4 为什么避免 `file(GLOB)`

```cmake
file(GLOB SRC src/*.c)            # 反模式
add_library(mathx ${SRC})
```

问题:新增/删除源文件后,**构建系统不知道**需要重新配置,必须手动再运行 `cmake`。CMake 官方文档也不推荐用它收集源文件。

折中方案 `CONFIGURE_DEPENDS`(CMake 3.12+):

```cmake
file(GLOB SRC CONFIGURE_DEPENDS src/*.c)
```

每次构建时会重新检查文件列表,但仍有性能开销,且并非所有生成器都能可靠地支持。**推荐做法:老老实实列出文件**,版本控制里能清楚看到谁加了什么文件,代码评审时也容易发现遗漏。

### 15.7.5 顶层 vs 子目录职责对照

| 内容 | 放哪里 |
|---|---|
| `project()`、`cmake_minimum_required`、全局选项、默认语言标准 | 顶层 |
| `add_library`、`target_*`、`install` 规则 | 对应子目录 |
| 复用的函数/宏 | `cmake/*.cmake` |
| 依赖查找 | 优先放在**真正用到它**的子目录(局部化),或顶层集中(便于一目了然),保持一致即可 |
| 测试 | `tests/` |

---

## 15.8 调试与排障

### 15.8.1 工具箱速查

| 需求 | 做法 |
|---|---|
| 打印变量 | `message(STATUS "var=[${var}]")`;或 `include(CMakePrintHelpers)` + `cmake_print_variables(var)` |
| 分级日志 | `message(VERBOSE "...")`、`message(DEBUG "...")`,运行时 `cmake --log-level=VERBOSE`(CMake 3.16+) |
| 看每一步执行了什么 | `cmake --trace` / `--trace-expand`(展开变量)/ `--trace-source=CMakeLists.txt`(只跟踪某文件)/ `--trace-format=json-v1` |
| 看警告/调试输出 | `--debug-output`、`--warn-uninitialized` |
| 查找过程 | `--debug-find`、`-DCMAKE_FIND_DEBUG_MODE=ON`(第 13 章) |
| 看真实编译命令 | `cmake --build build --verbose`(或 `-v`);Makefile:`make VERBOSE=1`;Ninja:`ninja -v`;或配置时 `-DCMAKE_VERBOSE_MAKEFILE=ON` |
| 看目标依赖图 | `cmake --graphviz=graph.dot .`,然后 `dot -Tpng graph.dot -o graph.png` |
| 看缓存变量 | `cmake -N -L build`(只列出);`cmake -LAH build`(含高级项与帮助文字);或用 `ccmake`/`cmake-gui` |
| 重新配置 | `cmake --fresh -S . -B build`(CMake 3.24+,忽略旧缓存);或直接 `rm -rf build` |
| 删除单个缓存变量 | `cmake -UVAR build` |
| 看系统信息 | `cmake --system-information` |
| 看 try_compile 失败原因 | `build/CMakeFiles/CMakeError.log`(新版本日志文件可能变化,见 15.3.5) |
| 看可用文档 | `cmake --help-command/--help-module/--help-variable/--help-property` |
| 看生成器/平台能力 | `cmake --help`(底部列出可用生成器) |

### 15.8.2 一个排错流程示例:"链接时找不到 `-lfoo`"

1. `cmake --build build --verbose` 看到真实的链接命令,确认 `-lfoo` 和 `-L` 路径是什么;
2. `cmake -LAH build | grep -i foo` 查看 `find_library` 的缓存结果,是不是 `FOO_LIBRARY-NOTFOUND`;
3. `cmake --debug-find` 重新配置,看搜索过程;
4. 用 `cmake --graphviz` 看依赖关系是否符合预期;
5. 用 `cmake_print_properties(TARGETS app PROPERTIES LINK_LIBRARIES INTERFACE_LINK_LIBRARIES)` 看目标属性;
6. 改了环境后配置仍不对 → `--fresh` 或清 build 目录。

### 15.8.3 `--trace-expand` 的用法

```bash
cmake -S . -B build --trace-expand 2>&1 | less
# 只跟踪自己的文件,减少噪音:
cmake -S . -B build --trace-source=CMakeLists.txt --trace-source=cmake/ProjectOptions.cmake
```

输出里每一行是 `文件(行号): 命令(展开后的参数)`,能看清楚变量实际值与 `if` 分支走向。

### 15.8.4 经典"变量作用域"排错

- 子目录里 `set(X 1)`,父目录看不到 → 用 `set(X 1 PARENT_SCOPE)` 或缓存变量;
- 函数里 `set` 只在函数内可见;宏则会直接影响调用者(宏是文本替换);
- `option()` 与普通变量的优先级问题:策略 CMP0077;
- `if(VAR)` 与 `if(${VAR})`:前者当变量名处理,后者先展开成值再当变量名,可能出奇怪结果;字符串比较用 `STREQUAL`,并给变量加引号。

---

## 15.9 常见反模式与坑

| 反模式 | 问题 | 改正 |
|---|---|---|
| `include_directories`/`add_definitions`/`link_libraries` | 全局污染,无传递控制 | `target_*` + 关键字 |
| `set(CMAKE_C_FLAGS "... -Wall")` | 覆盖用户传入的 flags,作用于一切 | `target_compile_options` 或 INTERFACE 库 |
| `file(GLOB ...)` 收集源文件 | 加文件后不重新配置 | 显式列出(15.7.4) |
| 在多配置生成器里判断 `CMAKE_BUILD_TYPE` | 恒为空 | 用 `$<CONFIG:...>` |
| 目标创建后才设 `CMAKE_C_STANDARD` 等变量 | 不影响已创建目标 | 先设再建 |
| 在 `project()` 后才设 `CMAKE_C_COMPILER` | 不生效或引起重新配置混乱 | 命令行/预设/工具链文件设置 |
| 硬编码绝对路径、`/usr/local/...` | 换机器失效 | `find_package`/`find_library`/变量 |
| 手写 `-lpthread -ldl -lm` | 平台不可移植 | `Threads::Threads`、`${CMAKE_DL_LIBS}`、条件链接 `m` |
| 子项目里用 `CMAKE_SOURCE_DIR` | 被别人引入后路径错 | `PROJECT_SOURCE_DIR`/`CMAKE_CURRENT_SOURCE_DIR` |
| 在库里无条件 `include(CTest)`/设全局标准/开警告 | 污染使用者 | `PROJECT_IS_TOP_LEVEL` 守卫 |
| `find_package` 没 `REQUIRED` 也不检查 `_FOUND` | 后面报"目标不存在" | 加 `REQUIRED` 或显式判断 |
| 在 `CMakeLists.txt` 里 `set(CMAKE_INSTALL_PREFIX ...)` 写死 | 用户无法覆盖 | 让用户通过命令行指定 |
| 全局 `-Werror` 并包含第三方代码 | 第三方警告导致失败 | 只对自己的目标启用 |
| 在 genex 外用 `if()` 判断配置 | 逻辑失效 | genex 或 `file(GENERATE)` |
| 自定义命令没有 `DEPENDS`/输出没被使用 | 永远不执行或永远不更新 | 第 11 章 |
| 把生成文件写进源码目录 | 污染版本库、并行构建冲突 | 写到 `CMAKE_CURRENT_BINARY_DIR` |
| 同一目标混用有/无关键字的 `target_link_libraries` | 报错 | 统一加关键字 |
| `cmake_minimum_required` 写得过低 | 许多新行为(策略)关闭,出现旧语义 | 至少 3.20 附近,按团队最低版本定 |
| 随手 `FORCE` 覆盖用户缓存变量 | 用户设置被无声篡改 | 只在确有必要且文档说明时使用 |

---

## 15.10 可选:编写 CMake 函数、模块与脚本

### 15.10.1 `function` 与 `macro`

| | `function` | `macro` |
|---|---|---|
| 作用域 | **新建作用域**(内部 `set` 默认不影响外部) | 无新作用域,像文本替换 |
| 参数 | 是真正的变量 `${arg}` | 是字符串替换,`${ARGN}` 等行为有特殊性 |
| 返回值 | 通过 `set(<var> ... PARENT_SCOPE)` 或约定的输出变量名 | 直接修改调用者变量 |
| `return()` | 退出函数 | **退出调用者**(因为是文本替换),容易踩坑 |

> **默认写 `function`,只有确实需要修改调用者变量/做文本替换时才写 `macro`。**

```cmake
function(add_prefix_to_list out_var prefix)
  set(result "")
  foreach(item IN LISTS ARGN)          # ARGN:超出命名参数的剩余参数
    list(APPEND result "${prefix}${item}")
  endforeach()
  set(${out_var} "${result}" PARENT_SCOPE)    # 向外返回
endfunction()

add_prefix_to_list(OUT "src/" a.c b.c c.c)
message(STATUS "${OUT}")                       # src/a.c;src/b.c;src/c.c
```

### 15.10.2 参数解析:`cmake_parse_arguments`

写一个"一行添加 C 测试"的封装函数:

`cmake/TestHelpers.cmake`:

```cmake
include_guard(GLOBAL)          # 防止被重复包含

# add_c_test(NAME <name> SOURCES <src...> [LIBS <libs...>] [LABELS <labels...>] [TIMEOUT <sec>] [DISABLED])
function(add_c_test)
  cmake_parse_arguments(PARSE_ARGV 0
    ARG                         # 解析结果变量前缀
    "DISABLED"                  # 布尔开关
    "NAME;TIMEOUT"              # 单值参数
    "SOURCES;LIBS;LABELS")      # 多值参数

  if(NOT ARG_NAME)
    message(FATAL_ERROR "add_c_test: NAME is required")
  endif()
  if(NOT ARG_SOURCES)
    message(FATAL_ERROR "add_c_test(${ARG_NAME}): SOURCES is required")
  endif()
  if(ARG_UNPARSED_ARGUMENTS)
    message(FATAL_ERROR "add_c_test: unknown arguments: ${ARG_UNPARSED_ARGUMENTS}")
  endif()

  add_executable(${ARG_NAME} ${ARG_SOURCES})
  target_link_libraries(${ARG_NAME} PRIVATE ${ARG_LIBS})
  add_test(NAME ${ARG_NAME} COMMAND ${ARG_NAME})

  if(NOT ARG_TIMEOUT)
    set(ARG_TIMEOUT 30)
  endif()
  set_tests_properties(${ARG_NAME} PROPERTIES TIMEOUT ${ARG_TIMEOUT})

  if(ARG_LABELS)
    set_tests_properties(${ARG_NAME} PROPERTIES LABELS "${ARG_LABELS}")
  endif()
  if(ARG_DISABLED)
    set_tests_properties(${ARG_NAME} PROPERTIES DISABLED TRUE)
  endif()
endfunction()
```

使用:

```cmake
include(TestHelpers)       # 前提:cmake/ 已加入 CMAKE_MODULE_PATH
add_c_test(NAME test_mathx SOURCES test_mathx.c LIBS mathx::mathx LABELS unit fast TIMEOUT 5)
```

- `PARSE_ARGV <N>` 形式(CMake 3.7+)直接从函数自己的参数列表第 N 个开始解析,比用 `${ARGN}` 的旧形式能更好地保留空参数与分号,**写函数时推荐使用**;
- 前缀 `ARG` 对应产生 `ARG_NAME`、`ARG_SOURCES`、`ARG_UNPARSED_ARGUMENTS`、`ARG_KEYWORDS_MISSING_VALUES` 等变量;
- 新版本(我记得 3.25+)提供 `block()`/`endblock()`,可以在任意位置创建作用域,不过是否使用取决于你的最低 CMake 版本。

### 15.10.3 模块(Module)的写法与约定

- 一个模块就是一个 `.cmake` 文件,通过 `include(Name)` 加载(CMake 在 `CMAKE_MODULE_PATH` 和自带目录里找 `Name.cmake`);
- 开头用 `include_guard()`,避免重复包含时重复定义;
- 函数/宏名称加项目前缀,避免冲突;
- 文件头注释写清用法,像官方模块那样;
- 命名约定:`FindXxx.cmake`(查找包)、`XxxConfig.cmake`(包配置)、其余随意;
- **对外变量/选项加前缀**(如 `MATHX_`),内部变量用 `_` 开头;
- 需要被 `install()` 安装给使用者(例如作为包的一部分提供工具函数)时,放进 Config 目录并由 `XxxConfig.cmake` `include()`。

### 15.10.4 脚本模式:`cmake -P`

CMake 也可以当脚本语言用,没有项目、没有目标、没有生成器:

`hello.cmake`:

```cmake
message(STATUS "Hello from script mode")
message(STATUS "Script file: ${CMAKE_CURRENT_LIST_FILE}")

# 命令行参数:cmake -DNAME=world -P hello.cmake
if(NOT DEFINED NAME)
  set(NAME "anonymous")
endif()
message(STATUS "Hello, ${NAME}!")

file(GLOB files "*.cmake")
foreach(f IN LISTS files)
  message(STATUS "found: ${f}")
endforeach()
```

```bash
cmake -DNAME=world -P hello.cmake
```

脚本模式下**不能使用**与项目/目标/生成相关的命令(`add_executable`、`target_*`、`project`、`find_package` 的部分功能等,具体范围请查各命令文档开头"Scripting Commands"标注),可用的是 `set`/`if`/`foreach`/`string`/`list`/`file`/`execute_process`/`configure_file` 等脚本命令。常用于:

- 14.6.3 里的 Git 版本头生成;
- `install(SCRIPT ...)` 安装时脚本;
- CTest 的 `-S` 仪表盘脚本;
- 简单的跨平台构建辅助脚本。

### 15.10.5 `cmake -E`:跨平台命令行工具

不要在 `add_custom_command` 里直接写 `cp`、`mkdir`、`rm`(Windows 没有或语义不同)。用:

```cmake
${CMAKE_COMMAND} -E copy_if_different <src> <dst>
${CMAKE_COMMAND} -E make_directory <dir>
${CMAKE_COMMAND} -E remove_directory <dir>
${CMAKE_COMMAND} -E echo "message"
${CMAKE_COMMAND} -E env VAR=value <command>
${CMAKE_COMMAND} -E tar cf out.tar.gz --format=gnutar <files>
${CMAKE_COMMAND} -E sha256sum <file>
```

运行 `cmake -E` 不带参数可看到完整列表。

### 15.10.6 常用语言特性速查

```cmake
# 列表
set(L a b c)
list(APPEND L d)
list(LENGTH L n)
list(GET L 0 first)
list(FILTER L EXCLUDE REGEX "^b")
list(TRANSFORM L PREPEND "src/")        # CMake 3.12+

# 字符串
string(TOUPPER "abc" UP)
string(REPLACE "a" "b" out "banana")
string(REGEX MATCH "[0-9]+" num "ver123")
string(CONCAT s "a" "b")
string(APPEND s "c")                    # CMake 3.4+

# 条件
if(WIN32 AND NOT MSVC)
elseif(VAR STREQUAL "x")
elseif(VERSION VERSION_GREATER_EQUAL 3.0)
elseif(DEFINED ENV{HOME})
elseif(TARGET mathx)
elseif(EXISTS "${path}")
endif()

# 循环
foreach(i RANGE 0 3)
foreach(item IN LISTS L)
while(cond)

# 文件
file(READ f content)
file(WRITE f "text")
file(APPEND f "more")
file(MAKE_DIRECTORY d)
file(STRINGS f lines REGEX "...")
get_filename_component / cmake_path(...)   # cmake_path:CMake 3.20+,更现代的路径处理
```

---

## 15.11 本章小结

- **交叉编译** = 工具链文件 + `CMAKE_SYSTEM_NAME` + `find_*` 的 root path 策略;裸机别忘 `CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY`;宿主工具与 `try_run` 是主要难点。
- **多语言**:`project(LANGUAGES ...)`;汇编、CUDA、Fortran 等通过 `enable_language`;`FILE_SET` 是新一代的头文件/模块声明方式。
- **探测**:`Check*` 模块 + `configure_file`;结果被缓存;优先编译型检查,少用 `*_runs`。
- **内置模块**:`CMakeDependentOption`、`FeatureSummary`、`CMakePrintHelpers`、`CMakePushCheckState` 等能显著提升工程质量。
- **工具集成**:clang-tidy / cppcheck / IWYU / ccache / 覆盖率;都建议做成可选项,在 CI 中启用。
- **工程结构**:库与可执行分离、公开头文件带项目名子目录、命名空间别名、不用 GLOB、被引入友好。
- **排障**:`--verbose`、`--trace-expand`、`--debug-find`、`--graphviz`、`-LAH`、`--fresh`。
- **自己的 CMake 代码**:默认写 `function`,用 `cmake_parse_arguments(PARSE_ARGV ...)` 解析参数,`include_guard`,必要时用 `cmake -P` 脚本。

## 15.12 练习

1. 在 x86-64 Linux 上安装 `aarch64-linux-gnu-gcc` 与 `qemu-user`,写一个工具链文件,交叉编译第 14 章的 `mathx` + 测试,并通过 `CMAKE_CROSSCOMPILING_EMULATOR` 让 `ctest` 在 QEMU 下通过。
2. 写一个汇编函数(如 `asm_add`),分别在 x86-64 与 AArch64 版本之间用 `if(CMAKE_SYSTEM_PROCESSOR MATCHES ...)` 选择不同的汇编文件。
3. 仿照 15.3.3 为你的项目探测 3 个特性(例如 `strlcpy`、`<stdatomic.h>`、`-fstack-protector-strong`),并给出缺失时的回退实现。
4. 为你的项目加上可选的 clang-tidy、覆盖率两个开关,并在 `CMakePresets.json` 里提供 `ci-tidy`、`ci-coverage` 两个预设。
5. 把前面练习中重复出现的 CMake 片段抽成 `cmake/ProjectHelpers.cmake`:至少包含 `add_c_test(...)` 与一个创建 `project_warnings` INTERFACE 库的函数,并用 `cmake_parse_arguments(PARSE_ARGV ...)` 解析参数。
6. 故意制造 3 个错误(拼错目标名、忘记 `PUBLIC` 的 include、`find_package` 找不到),分别用 `--trace-expand`、`--verbose`、`--debug-find` 定位,写一页排障笔记。
7. 用 `cmake --graphviz` 画出你的工程的依赖图,检查是否存在不该有的依赖(比如应用直接依赖了第三方库的内部目标)。

---

## 15.13 全教程回顾(第 11–15 章)

| 章 | 关键词 | 一句话 |
|---|---|---|
| 11 | Target、PUBLIC/PRIVATE/INTERFACE | 目标即对象,属性即依赖 |
| 12 | 生成器表达式、build type、presets | 把"配置期未知"的东西推迟到生成期,并固化团队的构建配置 |
| 13 | find_package、FetchContent、pkg-config | 依赖统一成导入目标,来源可替换 |
| 14 | CTest、install/export、CPack | 构建之后:测试、安装、被别人使用、打包 |
| 15 | 交叉编译、探测、工具集成、工程结构、排障 | 把工程做大做稳 |

**下一步建议**:挑一个你自己的 C 项目,用本教程的方法从零写一遍 CMake(目标 → 选项/预设 → 依赖 → 测试 → 安装导出 → CI),比反复读文档更有效。第 18 章(包管理器集成)可在你有了稳定的 `find_package` 习惯后再看。

---

*上一章:第 14 章 测试、安装、打包 | 相关:第 18 章 包管理器集成*
