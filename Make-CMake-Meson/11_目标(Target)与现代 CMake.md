# 第 11 章 目标(Target)与现代 CMake

> 本章是整个 CMake 教程里**最重要**的一章。现代 CMake 的核心一句话:
> **"目标即对象,属性即依赖。"** 把每个可执行文件/库当作一个对象,用 `target_*` 命令给它设置属性,并声明它和其他目标的依赖关系。

**阅读说明**

- 示例以 **C 项目**为主(你正在学 C),涉及 C++ 的地方会单独标明。
- 文中标注的"CMake x.y+"是我记忆中引入该特性的版本,**不保证 100% 准确**,实际使用前请以官方文档(`cmake.org/cmake/help/latest`)为准。
- 所有示例默认以 `cmake_minimum_required(VERSION 3.20)` 起步。

---

## 11.1 为什么要 Target-based:从"全局变量"到"对象"

### 旧式(Classic CMake)的写法

```cmake
include_directories(${CMAKE_SOURCE_DIR}/include)   # 对整个目录下所有目标生效
add_definitions(-DUSE_FAST=1)                      # 全局宏
link_directories(/opt/foo/lib)                     # 全局库搜索路径
add_executable(app main.c)
target_link_libraries(app foo)
```

问题:**一切都是全局的**。目录下每个目标都被污染;依赖不会传递;看不出某个宏/路径到底是谁需要的。

### 现代(Modern CMake)的写法

```cmake
add_executable(app main.c)
target_include_directories(app PRIVATE include)
target_compile_definitions(app PRIVATE USE_FAST=1)
target_link_libraries(app PRIVATE foo)
```

每个设置都**挂在某个目标上**,并且用 `PUBLIC/PRIVATE/INTERFACE` 明确说明"这个设置只给我自己用,还是也要传给使用我的人"。

### 一个心智模型

把 target 想象成面向对象里的对象:

| OOP 概念 | CMake 对应 |
|---|---|
| 对象 | target(`add_executable` / `add_library` 创建) |
| 成员变量 | target 的属性(property) |
| 方法 | `target_*` 命令、`set_target_properties` |
| 公有成员 / 私有成员 | `PUBLIC` / `PRIVATE` / `INTERFACE` |
| 依赖/继承 | `target_link_libraries` |

---

## 11.2 目标类型

### 11.2.1 可执行文件

```cmake
add_executable(app main.c util.c)
```

### 11.2.2 库的几种类型

```cmake
add_library(mathx STATIC src/mathx.c)   # 静态库 libmathx.a / mathx.lib
add_library(mathx SHARED src/mathx.c)   # 动态库 libmathx.so / mathx.dll / libmathx.dylib
add_library(plugin MODULE src/plugin.c) # 运行时 dlopen 加载的插件,不能被直接链接
add_library(objs  OBJECT src/a.c src/b.c) # 只编译出 .o,不打包
add_library(vec   INTERFACE)              # 没有编译产物,只是一组"使用要求"
add_library(mathx src/mathx.c)            # 不写类型 → 由 BUILD_SHARED_LIBS 决定
```

**不写类型**时:`BUILD_SHARED_LIBS` 为 ON 就是 SHARED,否则 STATIC。库作者常这样写,把选择权留给使用者:

```bash
cmake -S . -B build -DBUILD_SHARED_LIBS=ON
```

### 11.2.3 OBJECT 库:共享编译结果

```cmake
add_library(core_objs OBJECT a.c b.c)
target_include_directories(core_objs PUBLIC include)

# 同一批 .o 同时打成静态库和动态库,只编译一次
add_library(core_static STATIC $<TARGET_OBJECTS:core_objs>)
add_library(core_shared SHARED $<TARGET_OBJECTS:core_objs>)
```

注意:要做成 SHARED 的话,OBJECT 库需要 `POSITION_INDEPENDENT_CODE ON`(见第 12 章)。
CMake 3.12+ 起,OBJECT 库也可以直接出现在 `target_link_libraries` 里,具体语义请查文档。

### 11.2.4 INTERFACE 库:头文件库与"配置包"

用途一:**header-only 库**

```cmake
add_library(vec INTERFACE)
target_include_directories(vec INTERFACE include)   # 注意只能用 INTERFACE 关键字
target_compile_features(vec INTERFACE c_std_99)
```

使用者:

```cmake
target_link_libraries(app PRIVATE vec)   # 自动获得 include 路径和 C99 要求
```

用途二:**把一组编译选项打包成一个"配置目标"**(第 12 章会大量使用)

```cmake
add_library(project_warnings INTERFACE)
target_compile_options(project_warnings INTERFACE -Wall -Wextra)
# 谁想要这套警告,谁链接它
target_link_libraries(app PRIVATE project_warnings)
```

### 11.2.5 IMPORTED 目标:把"别人已经构建好的库"描述成目标

```cmake
add_library(foo SHARED IMPORTED)
set_target_properties(foo PROPERTIES
  IMPORTED_LOCATION             "/opt/foo/lib/libfoo.so"
  INTERFACE_INCLUDE_DIRECTORIES "/opt/foo/include"
)
# Windows 动态库还需要 IMPORTED_IMPLIB 指向 .lib 导入库

target_link_libraries(app PRIVATE foo)
```

`find_package` 找到的 `ZLIB::ZLIB`、`OpenSSL::SSL` 等本质上都是 IMPORTED 目标(第 13 章详述)。

> IMPORTED 目标默认只在**创建它的目录及子目录**可见。需要全局可见时加 `GLOBAL`:
> `add_library(foo SHARED IMPORTED GLOBAL)`。

### 11.2.6 ALIAS 目标:取别名

```cmake
add_library(mathx STATIC src/mathx.c)
add_library(Mathx::mathx ALIAS mathx)
```

作用:让**项目内部**用的名字和**安装后被 `find_package` 导入**的名字保持一致,使用者代码不用改:

```cmake
# 无论是 add_subdirectory 引入,还是 find_package 引入,都这样写
target_link_libraries(app PRIVATE Mathx::mathx)
```

另一个好处:名字里带 `::` 时,CMake 会把它**一定当成目标**,拼错了会在生成阶段报错,而不是悄悄当成一个普通库文件名去链接。ALIAS 是只读的,不能再对它 `set_target_properties`。

### 类型速查表

| 类型 | 产出物 | 典型用途 |
|---|---|---|
| executable | 可执行文件 | 程序 |
| STATIC | `.a` / `.lib` | 普通静态库 |
| SHARED | `.so` / `.dll` / `.dylib` | 动态库 |
| MODULE | 同上但不可被链接 | 插件 |
| OBJECT | `.o` 集合 | 共享编译结果 |
| INTERFACE | 无 | 头文件库、选项集合 |
| IMPORTED | 无(指向已有文件) | 描述外部预编译库 |
| ALIAS | 无 | 统一命名 |

---

## 11.3 `target_*` 命令详解

先搭一个贯穿本章的示例工程:

```
demo/
├── CMakeLists.txt
├── lib/
│   ├── CMakeLists.txt
│   ├── include/mathx/mathx.h      # 公开头文件
│   └── src/
│       ├── mathx.c
│       └── internal.h             # 私有头文件
└── app/
    ├── CMakeLists.txt
    └── main.c
```

`lib/include/mathx/mathx.h`:

```c
#ifndef MATHX_H
#define MATHX_H
int mathx_add(int a, int b);
#endif
```

`lib/src/internal.h`:

```c
#ifndef INTERNAL_H
#define INTERNAL_H
static inline int clamp_nonneg(int x) { return x < 0 ? 0 : x; }
#endif
```

`lib/src/mathx.c`:

```c
#include "mathx/mathx.h"
#include "internal.h"
#ifdef MATHX_FAST
#  define IMPL_NAME "fast"
#else
#  define IMPL_NAME "plain"
#endif
int mathx_add(int a, int b) { return clamp_nonneg(a) + clamp_nonneg(b); }
```

### 11.3.1 `target_include_directories`

```cmake
target_include_directories(<target> [SYSTEM] [BEFORE]
  <INTERFACE|PUBLIC|PRIVATE> dir1 [dir2 ...]
  ...)
```

```cmake
# lib/CMakeLists.txt
add_library(mathx STATIC src/mathx.c)

target_include_directories(mathx
  PUBLIC  include        # 使用 mathx 的人也要 #include <mathx/mathx.h>
  PRIVATE src            # internal.h 只给 mathx 自己用
)
```

- **相对路径**会被解释为相对于**当前 CMakeLists.txt 所在目录**。
- `SYSTEM`:把目录当作系统头文件目录,编译器不会对其中的头文件报告警告(`-isystem`)。适合第三方库。
- `BEFORE`:放到搜索路径最前面。

### 11.3.2 `target_compile_definitions`

```cmake
target_compile_definitions(mathx
  PRIVATE MATHX_BUILDING=1      # 仅编译 mathx 自己时有
  PUBLIC  MATHX_FAST            # 使用者也会带上 -DMATHX_FAST
)
```

- 不要写 `-D` 前缀(写了 CMake 也会帮你去掉,但最好别写)。
- 带值:`NAME=VALUE`;字符串值要小心引号,见 11.12 常见坑。

### 11.3.3 `target_compile_options`

```cmake
target_compile_options(mathx PRIVATE -Wall -Wextra)
```

- 直接传给编译器的选项,**不可移植**(GCC/Clang 和 MSVC 选项不同)。
- 区分编译器要用生成器表达式(第 12 章)。
- 能用更高级的抽象就别用它:标准用 `target_compile_features`,优化级别用 build type,PIC 用 `POSITION_INDEPENDENT_CODE`。

### 11.3.3.1 `target_compile_features`

```cmake
target_compile_features(mathx PUBLIC c_std_99)
```

声明"我需要编译器支持某某语言特性",CMake 会自动加上合适的 `-std=...`。详见 11.7。

### 11.3.4 `target_link_libraries`

```cmake
# app/CMakeLists.txt
add_executable(app main.c)
target_link_libraries(app PRIVATE mathx)
```

`app/main.c`:

```c
#include <stdio.h>
#include <mathx/mathx.h>
int main(void) {
    printf("%d\n", mathx_add(3, 4));
    return 0;
}
```

这一句同时完成了:

1. 链接 `libmathx.a`;
2. 自动拿到 `mathx` 的 `PUBLIC/INTERFACE` 的 include 路径、宏、编译选项、特性要求;
3. 建立构建顺序依赖(先构建 mathx,再构建 app)。

这就是"**属性即依赖**":你不用在 app 里重复写 `include/` 路径。

链接对象可以是:

- 目标名(最推荐);
- 库文件的绝对路径;
- 链接器标志(`-lm`、`-pthread`,不推荐,不可移植);
- 带 `::` 的导入目标名。

```cmake
if(UNIX)
  target_link_libraries(mathx PRIVATE m)   # libm;Windows 上没有这个库
endif()
```

> **不要混用两种签名**:同一个目标上,要么全部带 `PUBLIC/PRIVATE/INTERFACE` 关键字,要么全部不带,混用会报错。
> 旧的 `debug`/`optimized`/`general` 关键字也不推荐,改用生成器表达式。

### 11.3.5 `target_link_options`(CMake 3.13+)

```cmake
target_link_options(app PRIVATE -Wl,--as-needed)
```

传给**链接器**的选项,不会被当成库。以前人们常用 `target_link_libraries(app -Wl,...)` 或设置 `LINK_FLAGS`,现在用这个。

### 11.3.6 `target_sources`

```cmake
add_executable(app main.c)
target_sources(app PRIVATE util.c extra.c)
```

用途:在子目录里往父目录定义的目标上追加源文件,或者按条件追加:

```cmake
if(WIN32)
  target_sources(app PRIVATE platform_win.c)
else()
  target_sources(app PRIVATE platform_posix.c)
endif()
```

- 相对路径在 CMake 3.13+(策略 CMP0076 为 NEW)下相对于**当前目录**,之前是相对于目标创建目录,容易踩坑。
- CMake 3.23+ 起还有 `FILE_SET HEADERS`,用来把头文件作为"文件集合"管理和安装,本章不展开。

### 小结表

| 命令 | 作用于 | 关键字语义 |
|---|---|---|
| `target_include_directories` | 头文件搜索路径 | 见 11.4 |
| `target_compile_definitions` | 预处理宏 | 同上 |
| `target_compile_options` | 编译选项 | 同上 |
| `target_compile_features` | 语言特性要求 | 同上 |
| `target_link_libraries` | 依赖库(并传递属性) | 同上 |
| `target_link_options` | 链接选项 | 同上 |
| `target_sources` | 源文件 | 同上 |

---

## 11.4 `PUBLIC / PRIVATE / INTERFACE`:传递性

这是现代 CMake 最容易搞混、也最值得搞懂的地方。

| 关键字 | 对**目标自己**编译 | 对**使用者**(链接了它的目标) |
|---|---|---|
| `PRIVATE` | ✅ | ❌ |
| `INTERFACE` | ❌ | ✅ |
| `PUBLIC` | ✅ | ✅ |

**怎么选?问两个问题:**

1. 我自己编译 `.c` 时需要它吗? → 需要则带 PRIVATE 成分
2. 别人 `#include` 我的**公开头文件**时需要它吗? → 需要则带 INTERFACE 成分

两者都"是" → `PUBLIC`。

### 例:头文件决定了传递性

```c
/* mathx.h(公开头文件) */
#include <stdint.h>          /* 系统头,不用管 */
#include "mathx_config.h"    /* 自己生成的头,位于 build 目录 */
```

→ 公开头文件包含了 `mathx_config.h`,所以它所在目录必须 `PUBLIC`;
→ 而 `internal.h` 只在 `.c` 里被包含,`src/` 目录就是 `PRIVATE`。

**经验法则**:出现在**公开头文件**里的依赖 → `PUBLIC`;只出现在 `.c` 里的依赖 → `PRIVATE`。

### 传递链示例

```cmake
add_library(A STATIC a.c)
target_compile_definitions(A PUBLIC   FROM_A_PUBLIC)
target_compile_definitions(A PRIVATE  FROM_A_PRIVATE)
target_compile_definitions(A INTERFACE FROM_A_INTERFACE)

add_library(B STATIC b.c)
target_link_libraries(B PUBLIC A)

add_executable(C c.c)
target_link_libraries(C PRIVATE B)
```

| 目标 | 编译时能看到的宏 |
|---|---|
| A | `FROM_A_PUBLIC`、`FROM_A_PRIVATE` |
| B | `FROM_A_PUBLIC`、`FROM_A_INTERFACE`(因为 B 链接了 A) |
| C | `FROM_A_PUBLIC`、`FROM_A_INTERFACE`(B 对 A 是 PUBLIC,所以传到 C) |

如果把 `B` 对 `A` 的链接改成 `PRIVATE`:

- B 自己仍能看到 A 的公开属性;
- 但 C **看不到** A 的头文件和宏(传递被截断);
- 对**静态库**,链接依赖仍会传递(C 最终还是要链接 A 才能成功,CMake 内部用 `$<LINK_ONLY:A>` 处理),只是编译属性不传。

### 在 `target_link_libraries` 上的含义

```cmake
target_link_libraries(B PUBLIC A)    # B 的公开头文件用到了 A → 使用者也需要 A
target_link_libraries(B PRIVATE A)   # 只在 b.c 内部用 A
target_link_libraries(B INTERFACE A) # B 自己不用 A,但使用者需要(常见于 INTERFACE 库)
```

---

## 11.5 属性系统

CMake 里几乎一切配置都是**属性**,有五种作用域:Global、Directory、Target、Source、Test(以及 Cache、Install 等)。我们主要关注 **Target 属性**。

### 11.5.1 读写

```cmake
# 设置(覆盖)
set_target_properties(mathx PROPERTIES
  C_STANDARD 99
  C_STANDARD_REQUIRED ON
  OUTPUT_NAME mathx_core        # 产物叫 libmathx_core.a
  VERSION 1.2.3
  SOVERSION 1
)

# 通用接口(可以追加)
set_property(TARGET mathx APPEND PROPERTY COMPILE_DEFINITIONS EXTRA=1)

# 读取
get_target_property(std mathx C_STANDARD)
message(STATUS "mathx C_STANDARD = ${std}")
```

注意:

- 属性不存在时,`get_target_property` 得到 `std-NOTFOUND`,用 `if(std)` 判断即可。
- `set_target_properties` 是覆盖;要追加请用 `set_property(... APPEND ...)` 或者直接用对应的 `target_*` 命令。
- `get_property(var TARGET t PROPERTY P)` 是更通用的读取写法。

### 11.5.2 `INTERFACE_` 前缀属性

`target_*` 命令的背后其实就是在改属性:

| 命令 | 影响的属性 |
|---|---|
| `target_include_directories(... PRIVATE)` | `INCLUDE_DIRECTORIES` |
| `target_include_directories(... INTERFACE)` | `INTERFACE_INCLUDE_DIRECTORIES` |
| `target_compile_definitions` | `COMPILE_DEFINITIONS` / `INTERFACE_COMPILE_DEFINITIONS` |
| `target_compile_options` | `COMPILE_OPTIONS` / `INTERFACE_COMPILE_OPTIONS` |
| `target_link_libraries` | `LINK_LIBRARIES` / `INTERFACE_LINK_LIBRARIES` |

所以前面的 IMPORTED 例子里直接给 `INTERFACE_INCLUDE_DIRECTORIES` 赋值,效果等同于 `target_include_directories(foo INTERFACE ...)`。

### 11.5.3 用 `CMAKE_<PROP>` 变量批量设置默认值

目标创建时,CMake 会用同名的 `CMAKE_<PROP>` 变量初始化属性:

```cmake
set(CMAKE_C_STANDARD 99)               # 之后创建的所有目标的 C_STANDARD 默认为 99
set(CMAKE_POSITION_INDEPENDENT_CODE ON)
add_library(mathx ...)                 # 创建时继承
```

> 关键点:变量必须在**目标创建之前**设置才生效。

### 11.5.4 调试辅助

```cmake
include(CMakePrintHelpers)
cmake_print_properties(TARGETS mathx PROPERTIES
  INCLUDE_DIRECTORIES INTERFACE_INCLUDE_DIRECTORIES C_STANDARD)
```

命令行也可以看生成后的结果:`cmake --build build --verbose`(或 Makefile 生成器下 `make VERBOSE=1`)能看到真实编译命令。

---

## 11.6 旧式命令及其弊端

| 旧式命令 | 问题 | 现代替代 |
|---|---|---|
| `include_directories(dir)` | 目录级,所有目标都带;无法区分 PUBLIC/PRIVATE | `target_include_directories` |
| `link_directories(dir)` | 全局库搜索路径,脆弱,且不会表达依赖关系 | 链接目标 / 绝对路径 / `find_library` |
| `add_definitions(-DX)` | 全局;把宏和编译选项混为一谈 | `target_compile_definitions` |
| `link_libraries(...)` | 全局链接 | `target_link_libraries` |
| `set(CMAKE_C_FLAGS "... -Wall")` | 全局,无法按目标/按语言/按配置区分,容易覆盖用户传入的 flags | `target_compile_options` |
| `target_link_libraries(app foo bar)`(不带关键字) | 无法表达传递性,默认行为偏向 PUBLIC | 总是写关键字 |

两个典型踩坑:

1. **全局 `-Wall -Werror`** 被子项目(第三方库)继承,导致第三方代码无法编译。
2. **`link_directories` 让链接器去某个目录找 `foo`**,结果找到系统里另一个版本的 `libfoo`,换机器就坏。

> 原则:**只要 `target_*` 版本存在,就不要用目录级/全局命令**。

---

## 11.7 语言标准设置

### 11.7.1 三种方式(由推荐到不推荐)

**方式 A:`target_compile_features`(推荐,尤其是库)**

```cmake
target_compile_features(mathx PUBLIC c_std_99)     # C
target_compile_features(greeter PUBLIC cxx_std_17) # C++
```

- 表达"我**至少**需要 C++17",如果依赖者要求更高(如 20),CMake 会取更高者;
- 与 `PUBLIC` 搭配可以向使用者传递最低标准要求;
- `cxx_std_NN` 在较新版本 CMake 中支持更多取值(如 20、23),具体可用值请看你所用版本的文档。

**方式 B:目标属性**

```cmake
set_target_properties(app PROPERTIES
  C_STANDARD 11
  C_STANDARD_REQUIRED ON
  C_EXTENSIONS OFF
)
# C++ 对应:
set_target_properties(app PROPERTIES
  CXX_STANDARD 17
  CXX_STANDARD_REQUIRED ON
  CXX_EXTENSIONS OFF
)
```

- `*_STANDARD`:想要的标准;
- `*_STANDARD_REQUIRED ON`:编译器不支持就报错(否则可能静默降级!);
- `*_EXTENSIONS OFF`:用 `-std=c17` 而非 `-std=gnu17`,避免 GNU 扩展,代码更可移植。

**方式 C:全局变量(适合应用工程顶层)**

```cmake
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)        # 注意:默认是 ON,即 gnu++17
```

> 手写 `target_compile_options(app PRIVATE -std=c++17)` 不推荐:MSVC 不认识,而且和上面的机制冲突。

### 11.7.2 选哪个?

- 写**库**:用 `target_compile_features(... PUBLIC ...)` 声明最低要求;
- 写**应用**:顶层用方式 C,再配合 `CMAKE_CXX_EXTENSIONS OFF`;
- 需要"精确到某个标准,不能更高":用方式 B 的属性。

---

## 11.8 导出符号:`GenerateExportHeader` 与可见性

### 11.8.1 背景

| 平台 | 默认行为 |
|---|---|
| Linux/macOS (GCC/Clang) | 动态库里所有非 static 符号默认**导出** |
| Windows (MSVC) | 动态库里**什么都不导出**,必须用 `__declspec(dllexport)` 标记 |

要写出跨平台的库,通常采用:**默认隐藏所有符号(`-fvisibility=hidden`),只显式导出公共 API**。好处:减小体积、加快加载、避免符号冲突、在三个平台上行为一致。

### 11.8.2 完整示例(C++ 版)

> 注:`generate_export_header` 历史上主要围绕 C++ 设计。在**纯 C 项目**里是否完全可用,我不确定各版本的行为;纯 C 时更稳妥的做法是自己写一个导出宏头文件。下面用 C++ 演示。

```cmake
# CMakeLists.txt
cmake_minimum_required(VERSION 3.20)
project(greeter_demo LANGUAGES CXX)

add_library(greeter SHARED src/greeter.cpp)

# 1) 默认隐藏所有符号
set_target_properties(greeter PROPERTIES
  CXX_VISIBILITY_PRESET hidden
  VISIBILITY_INLINES_HIDDEN ON
)

# 2) 生成 greeter_export.h
include(GenerateExportHeader)
generate_export_header(greeter)       # 默认生成 ${CMAKE_CURRENT_BINARY_DIR}/greeter_export.h

# 3) 让使用者能找到生成的头文件
target_include_directories(greeter PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
)
```

`include/greeter/greeter.h`:

```cpp
#pragma once
#include "greeter_export.h"          // 由 CMake 生成

GREETER_EXPORT void greet(const char* name);   // 对外导出

class GREETER_EXPORT Greeter {                   // 整个类导出
public:
    void hello() const;
};

void internal_helper();                          // 没标记 → 被隐藏
```

`generate_export_header(greeter)` 会生成:

| 宏 | 含义 |
|---|---|
| `GREETER_EXPORT` | 构建 DLL 时展开为 dllexport/visibility("default"),使用 DLL 时为 dllimport |
| `GREETER_NO_EXPORT` | 显式隐藏 |
| `GREETER_DEPRECATED` | 标记弃用 |
| `GREETER_STATIC_DEFINE` | 编译**静态库**版本时定义,令上述宏为空 |

CMake 会在构建 SHARED 库时自动给该目标定义 `greeter_EXPORTS`(`<target>_EXPORTS`),生成的头文件靠它区分"现在是在编译库本身(导出)"还是"在使用库(导入)"。

对于**同一套代码既可构建 STATIC 又可构建 SHARED**的库,静态构建时通常要手动加:

```cmake
get_target_property(type greeter TYPE)
if(type STREQUAL "STATIC_LIBRARY")
  target_compile_definitions(greeter PUBLIC GREETER_STATIC_DEFINE)
endif()
```

### 11.8.3 常用选项

```cmake
generate_export_header(greeter
  BASE_NAME GREETER                       # 宏前缀
  EXPORT_FILE_NAME ${CMAKE_CURRENT_BINARY_DIR}/include/greeter/export.h
  EXPORT_MACRO_NAME GREETER_API           # 宏名改成 GREETER_API
)
```

### 11.8.4 快捷但粗糙的办法

```cmake
set(CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS ON)   # Windows 上自动导出所有符号
```

只能解决函数导出,**不能导出全局变量**,而且会让动态库导出表膨胀,属于权宜之计。

---

## 11.9 自定义目标与自定义命令

### 11.9.1 `add_custom_target`:一个总是"要执行"的目标

```cmake
add_custom_target(docs
  COMMAND doxygen ${CMAKE_SOURCE_DIR}/Doxyfile
  WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
  COMMENT "Generating API docs"
  VERBATIM
)
```

运行:`cmake --build build --target docs`。

要点:

- **默认不属于 `all`**,不会随 `cmake --build` 默认执行;想让它每次都跑,加 `ALL`。
- 自定义目标**没有输出文件**,所以每次被构建时都会执行(没有"最新"概念);如果希望"输出没变就跳过",要用 `add_custom_command(OUTPUT ...)`。
- 可用 `DEPENDS` 指定依赖的目标或文件;`BYPRODUCTS` 声明副产物(Ninja 生成器需要)。

```cmake
add_custom_target(format
  COMMAND clang-format -i ${ALL_SOURCES}
  VERBATIM
)
```

### 11.9.2 `add_custom_command` 的两种形式

#### 形式一:`OUTPUT`(生成文件,典型"代码生成")

```cmake
add_custom_command(
  OUTPUT  ${CMAKE_CURRENT_BINARY_DIR}/table.c
  COMMAND gen_table ${CMAKE_CURRENT_BINARY_DIR}/table.c
  DEPENDS gen_table table_spec.txt
  COMMENT "Generating table.c"
  VERBATIM
)
```

关键规则:

1. **只有被某个目标"消费"了这个 OUTPUT,命令才会被触发**——也就是把它列入某个目标的源文件。
2. 同一目录里的目标才能自动触发;**跨目录**想让别的目录的目标使用,需要通过 `add_custom_target(... DEPENDS ${output})` 建立一个目标来承载。
3. `COMMAND` 里如果写的是**目标名**(如 `gen_table`),CMake 会自动替换成该可执行文件的真实路径,并自动建立构建依赖。

#### 完整的"先编译生成器,再用它生成代码"示例

```
gen/
├── CMakeLists.txt
├── gen_table.c        # 生成器程序
└── main.c
```

`gen_table.c`:

```c
#include <stdio.h>
int main(int argc, char** argv) {
    if (argc < 2) return 1;
    FILE* f = fopen(argv[1], "w");
    if (!f) return 1;
    fputs("int table[] = {", f);
    for (int i = 0; i < 8; ++i) fprintf(f, "%d,", i * i);
    fputs("};\nint table_len = 8;\n", f);
    fclose(f);
    return 0;
}
```

`main.c`:

```c
#include <stdio.h>
extern int table[]; extern int table_len;
int main(void) {
    for (int i = 0; i < table_len; ++i) printf("%d ", table[i]);
    puts("");
}
```

`CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.20)
project(gen_demo C)

add_executable(gen_table gen_table.c)               # ① 生成器

set(TABLE_C ${CMAKE_CURRENT_BINARY_DIR}/table.c)
add_custom_command(                                  # ② 用生成器生成源文件
  OUTPUT  ${TABLE_C}
  COMMAND gen_table ${TABLE_C}                       #   目标名 → 自动展开路径并建依赖
  DEPENDS gen_table
  COMMENT "Generating table.c"
  VERBATIM
)

add_executable(app main.c ${TABLE_C})               # ③ 消费者,触发命令
```

构建顺序:`gen_table` → 运行它生成 `table.c` → 编译 `app`。

> 交叉编译时,`gen_table` 是为目标平台编译的,在构建机上无法运行,这是 CMake 里的经典难题(通常需要"宿主构建 + 目标构建"两遍),本章不展开。

#### 形式二:`TARGET`(给已有目标挂钩子)

```cmake
add_custom_command(TARGET app POST_BUILD
  COMMAND ${CMAKE_COMMAND} -E copy_if_different
          $<TARGET_FILE:foo> $<TARGET_FILE_DIR:app>
  COMMENT "Copy foo next to app"
  VERBATIM
)
```

三个时机:

| 关键字 | 时机 |
|---|---|
| `PRE_BUILD` | 构建该目标其他规则前(仅 Visual Studio 生成器严格支持,其他生成器下行为类似 PRE_LINK,具体请查文档) |
| `PRE_LINK` | 编译完成、链接前 |
| `POST_BUILD` | 链接完成后(最常用:拷贝依赖库、签名、生成 `.bin`) |

- 用 `${CMAKE_COMMAND} -E ...`(copy、make_directory、echo、touch、rename……)代替 `cp/mkdir`,保证跨平台。
- CMake 3.21+ 有 `$<TARGET_RUNTIME_DLLS:app>`,可用于在 Windows 上把依赖的 DLL 拷贝到 exe 旁边,细节请看文档。
- **一定写 `VERBATIM`**,让 CMake 正确处理引号、空格、特殊字符。

### 11.9.3 `OUTPUT` vs `TARGET` vs `add_custom_target` 对比

| | `add_custom_command(OUTPUT)` | `add_custom_command(TARGET)` | `add_custom_target` |
|---|---|---|---|
| 目的 | 生成文件 | 构建某目标时附带动作 | 独立的"动作"目标 |
| 触发条件 | 输出被某目标使用 | 所属目标被构建 | 手动指定 / `ALL` |
| 增量构建 | 输出比依赖新则跳过 | 每次所属目标重新链接就执行 | 每次都执行 |

---

## 11.10 预编译头、Unity Build、compile_commands.json

### 11.10.1 预编译头 `target_precompile_headers`(CMake 3.16+)

```cmake
target_precompile_headers(app PRIVATE
  <stdio.h>
  <stdlib.h>
  "common.h"
)
```

多个目标共享同一份 PCH:

```cmake
target_precompile_headers(app2 REUSE_FROM app)
```

注意事项:

- 尖括号 = 系统头;双引号 = 项目内头文件;
- PCH 对 **C++ 项目**(模板、STL 很重)收益通常更大,纯 C 项目收益有限;
- 不要把经常修改的头放进 PCH,否则每次改动都全量重编译。

### 11.10.2 Unity Build / Jumbo Build(CMake 3.16+)

把多个 `.c` 合并成一个翻译单元编译,减少重复解析头文件的开销:

```cmake
set_target_properties(app PROPERTIES
  UNITY_BUILD ON
  UNITY_BUILD_BATCH_SIZE 8        # 每 8 个源文件合并一次
)
# 或全局:cmake -DCMAKE_UNITY_BUILD=ON ...
```

**风险**:文件级 `static` 函数/变量、宏定义会在合并后发生冲突。个别冲突文件可排除:

```cmake
set_source_files_properties(legacy.c PROPERTIES SKIP_UNITY_BUILD_INCLUSION ON)
```

> 建议:作为**可选加速手段**,不要作为默认;CI 里分别跑一遍 Unity / 非 Unity,确保代码两种模式都能编译。

### 11.10.3 `CMAKE_EXPORT_COMPILE_COMMANDS`

```bash
cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

在 `build/` 下生成 `compile_commands.json`,供 `clangd`、`clang-tidy`、`cppcheck`、IDE 使用。

- 仅 **Makefile** 和 **Ninja** 系列生成器支持(Visual Studio/Xcode 生成器不支持);
- 常见做法是在源码根目录建软链接,让 clangd 自动找到:

```bash
ln -sf build/compile_commands.json compile_commands.json
```

- 也可以写进 `CMakePresets.json` 的 `cacheVariables`(第 12 章)。

---

## 11.11 综合示例:一个完整的现代 CMake 工程

目录结构见 11.3。

**顶层 `CMakeLists.txt`**

```cmake
cmake_minimum_required(VERSION 3.20)
project(demo VERSION 1.0.0 LANGUAGES C)

# 全局默认(只影响之后创建的目标)
set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_subdirectory(lib)
add_subdirectory(app)
```

**`lib/CMakeLists.txt`**

```cmake
add_library(mathx src/mathx.c)             # STATIC/SHARED 由 BUILD_SHARED_LIBS 决定
add_library(Mathx::mathx ALIAS mathx)

target_include_directories(mathx
  PUBLIC  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  PRIVATE src
)
target_compile_definitions(mathx
  PRIVATE MATHX_BUILDING=1
  PUBLIC  MATHX_FAST
)
if(UNIX)
  target_link_libraries(mathx PRIVATE m)
endif()
```

**`app/CMakeLists.txt`**

```cmake
add_executable(app main.c)
target_link_libraries(app PRIVATE Mathx::mathx)

# 构建后顺便打印大小(演示 POST_BUILD)
add_custom_command(TARGET app POST_BUILD
  COMMAND ${CMAKE_COMMAND} -E echo "built: $<TARGET_FILE:app>"
  VERBATIM
)
```

**构建**

```bash
cmake -S . -B build
cmake --build build
./build/app/app        # 输出 7
```

注意:`app` 的 CMake 里**没有**写任何 include 路径或宏,它们全部通过 `Mathx::mathx` 传递而来。

---

## 11.12 常见坑

1. **忘了 `PUBLIC/PRIVATE/INTERFACE` 关键字**:老写法 `target_link_libraries(app foo)` 能工作但语义模糊,一旦和带关键字的写法混用就报错。
2. **`INTERFACE` 库只能使用 `INTERFACE` 关键字**(它本身不编译东西;CMake 3.19+ 允许 INTERFACE 库有源文件,具体规则请查文档)。
3. **把源码绝对路径写进 `PUBLIC` include**:将来做 `install(EXPORT)` 时报错,应使用 `$<BUILD_INTERFACE:...>` 和 `$<INSTALL_INTERFACE:...>`(第 12 章)。
4. **宏值带引号**:
   ```cmake
   target_compile_definitions(app PRIVATE VERSION_STR="1.0")   # 可能被转义吃掉
   ```
   更稳的做法是用 `configure_file` 生成头文件,而不是命令行塞字符串宏。
5. **在目标创建之后才 `set(CMAKE_..._STANDARD ...)`**:不会影响已创建的目标。
6. **`add_custom_command(OUTPUT)` 没人用它的输出**:命令永远不会执行。检查输出文件是否被某个目标列为源文件,或是否需要 `add_custom_target(... DEPENDS ...)`。
7. **自定义命令不写 `VERBATIM`**:路径含空格或特殊字符时行为不可预测。
8. **库不写类型又忘了导出符号**:`BUILD_SHARED_LIBS=ON` 时在 Windows 上链接失败。

---

## 11.13 本章小结

- 现代 CMake = **目标 + 属性 + 传递性**。
- 每个设置都用 `target_*` 绑到目标上;用 `PRIVATE/PUBLIC/INTERFACE` 表达"给谁用"。
- 公开头文件里用到的东西 → `PUBLIC`;仅 `.c` 里用到的 → `PRIVATE`。
- 库用 `target_compile_features` 声明语言标准;动态库用 `GenerateExportHeader` + 默认隐藏符号。
- 代码生成用 `add_custom_command(OUTPUT)`;构建后动作用 `POST_BUILD`;独立任务用 `add_custom_target`。
- 避免 `include_directories / link_directories / add_definitions` 等全局命令。

## 11.14 练习

1. 把 11.11 的 `mathx` 拆成"`mathx_core`(OBJECT)+ `mathx`(STATIC)+ `mathx_shared`(SHARED)",共享编译结果。
2. 写一个 `header-only` 的 INTERFACE 库 `vec`,并让 `app` 通过它自动获得 C99 要求。
3. 参考 11.9,写一个生成器程序,生成包含版本号和编译时间字符串的 `version.c`,并链接进 `app`。
4. 给 `mathx` 加一个 `PRIVATE` 的依赖库,观察 `app` 编译命令里是否出现该库的头文件路径(用 `cmake --build build --verbose`)。
5. 改成 `-DBUILD_SHARED_LIBS=ON` 构建,思考:如果在 Windows 上,你还需要补什么?

---

*下一章:第 12 章 生成器表达式与配置管理*
