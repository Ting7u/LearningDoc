# 第 9 章 CMake 入门

> **验证环境**:CMake 3.28.3、GNU Make 4.3、Ninja 1.11.1、gcc 13.3(Linux)。本章所有输出都是在这个环境里实际运行得到的。
> **本机验证不了的**:`ccmake` / `cmake-gui`、Visual Studio / Xcode 生成器、CMake 4.x 的实际行为(只引用了 4.0 发布说明)。文中遇到会明确标注"未验证"。

---

## 9.1 CMake 是什么、工作流程是什么

CMake **不是构建工具**,而是**构建系统的生成器**:你写 `CMakeLists.txt`,CMake 据此生成 Makefile / `build.ninja` / VS 工程,再由那些工具去真正编译。

```
CMakeLists.txt ──(configure + generate)──> Makefile 或 build.ninja ──(build)──> 可执行文件
```

所以一次完整的使用分成几步,每一步对应一个命令:

| 阶段 | 命令 | 作用 |
|------|------|------|
| 配置 + 生成 | `cmake -S <源码目录> -B <构建目录>` | 读 CMakeLists.txt,探测编译器,生成构建文件 |
| 构建 | `cmake --build <构建目录>` | 调用底层工具(make/ninja)编译 |
| 测试 | `ctest --test-dir <构建目录>` | 运行 `add_test` 登记的测试 |
| 安装 | `cmake --install <构建目录>` | 执行 `install()` 规则 |
| 打包 | `cpack`(在构建目录里运行) | 生成 tar.gz / deb / zip 等安装包 |

### 9.1.1 最小工程

目录:

```
hello/
├── CMakeLists.txt
└── main.c
```

`main.c`:

```c
#include <stdio.h>
int main(void) { puts("hello cmake"); return 0; }
```

`CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.16)
project(hello LANGUAGES C)
add_executable(hello main.c)
```

三行:声明最低版本、声明工程、声明一个可执行文件目标。运行:

```
$ cmake -S hello -B /tmp/h1
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/cc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Configuring done (0.3s)
-- Generating done (0.0s)
-- Build files have been written to: /tmp/h1

$ cmake --build /tmp/h1
[ 50%] Building C object CMakeFiles/hello.dir/main.c.o
[100%] Linking C executable hello
[100%] Built target hello

$ /tmp/h1/hello
hello cmake
```

(上面省略了输出开头几行编译器识别信息,具体内容随你的机器而异。)

**源码目录**(放 `CMakeLists.txt` 的地方)和**构建目录**(放生成物的地方)是分开的,这叫 **out-of-source build(源码外构建)**。好处:源码树保持干净,删除构建目录就是彻底的 clean,同一份源码可以同时有多个构建目录(Debug、Release、不同编译器)。**不要**在源码目录里直接运行 `cmake .`。

### 9.1.2 `cmake -S -B` 与旧写法

`-S`、`-B` 选项让"源码在哪、构建目录在哪"一目了然,不依赖当前目录。你会在老教程里看到:

```
mkdir build && cd build && cmake ..
```

两者效果相同。`-B` 指定的目录不存在时 CMake 会自动创建。

### 9.1.3 构建目录里有什么

用默认生成器(Linux 上是 Unix Makefiles)配置后,构建目录里是:

```
CMakeCache.txt   CMakeFiles/   Makefile   cmake_install.cmake
```

- `CMakeCache.txt`:缓存变量(9.5 详解);
- `Makefile`:生成的构建文件(CMake 生成的 Makefile,你一般不手改);
- `CMakeFiles/`:内部文件,包括每个目标的 `flags.make`、依赖信息等。

### 9.1.4 `cmake --build` 的常用选项

`cmake --build` 的好处是**不管底层是 make 还是 ninja,用法一样**:

```
cmake --build build                  # 构建全部
cmake --build build -j4              # 并行(把 -j 传给底层工具)
cmake --build build --target hello   # 只构建某个目标(简写 -t)
cmake --build build -t clean         # 清理
cmake --build build --verbose        # 显示完整命令行
cmake --build build --config Release # 多配置生成器用(9.4)
```

我实测 `--verbose` 的输出:它实际上是用 `cmake -E env VERBOSE=1 /usr/bin/gmake -f Makefile` 运行底层工具,编译命令全文显示:

```
/usr/bin/cc    -MD -MT CMakeFiles/full.dir/src/main.c.o -MF CMakeFiles/full.dir/src/main.c.o.d -o CMakeFiles/full.dir/src/main.c.o -c .../src/main.c
/usr/bin/cc CMakeFiles/full.dir/src/main.c.o -o full
```

(这里的 `-MD -MT -MF` 是 CMake 自己加的自动头文件依赖——第 6 章的内容 CMake 替你做了。)

也可以在配置时加 `-DCMAKE_VERBOSE_MAKEFILE=ON`,效果是之后每次构建都显示完整命令。

`cmake --build <dir> --target help` 会列出可用目标。我在 Makefile 生成器下看到:

```
... all (the default if no target is provided)
... clean
... depend
... edit_cache
... install
... install/local
... install/strip
... list_install_components
... package
... package_source
... rebuild_cache
... (以及你自己的目标)
```

### 9.1.5 测试、安装、打包

一个把四件事都带上的工程(`full/CMakeLists.txt`,源码是 `src/main.c`,内容同前面的 hello):

```cmake
cmake_minimum_required(VERSION 3.16)
project(full VERSION 1.2.3 LANGUAGES C)
add_executable(full src/main.c)
install(TARGETS full RUNTIME DESTINATION bin)

enable_testing()
add_test(NAME runs  COMMAND full)
add_test(NAME fails COMMAND ${CMAKE_COMMAND} -E false)

set(CPACK_GENERATOR "TGZ")
include(CPack)
```

要点:

- `project(full VERSION 1.2.3 ...)` 同时定义了 `PROJECT_VERSION`、`full_VERSION` 等变量(第 10 章)。
- `enable_testing()` + `add_test()` 登记测试;测试的"通过"标准是**命令退出码为 0**。
- 这里第二个测试用 `${CMAKE_COMMAND} -E false`(CMake 自带的跨平台"总是失败"命令)故意制造失败。

**运行测试**:

```
$ ctest --test-dir /tmp/f1
...
The following tests FAILED:
	  2 - fails (Failed)
Errors while running CTest
Output from these tests are in: /tmp/f1/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
```

(摘录最后几行。)`-R runs` 按名字正则筛选测试,只跑 `runs` 时输出 `100% tests passed, 0 tests failed out of 1`。`--output-on-failure` 会在失败的测试后面打印它自己的输出。

**安装**:

```
$ cmake --install /tmp/f1 --prefix /tmp/st
-- Install configuration: ""
-- Installing: /tmp/st/bin/full

$ DESTDIR=/tmp/st2 cmake --install /tmp/f1
-- Installing: /tmp/st2/usr/local/bin/full
```

- `--prefix` 覆盖安装前缀(默认 `CMAKE_INSTALL_PREFIX`,我这里缓存里是 `/usr/local`)。
- 环境变量 `DESTDIR` 的语义和第 8 章 Make 里的完全一样:加在最前面,用于暂存安装。
- 注意 `Install configuration: ""`:单配置生成器下我没设置 `CMAKE_BUILD_TYPE`,所以是空字符串。

**打包**:在构建目录运行 `cpack`:

```
$ cd /tmp/f1 && cpack
CPack: - Run preinstall target for: full
CPack: - Install project: full []
CPack: Create package
CPack: - package: /tmp/f1/full-1.2.3-Linux.tar.gz generated.

$ tar tzf full-1.2.3-Linux.tar.gz
full-1.2.3-Linux/bin/
full-1.2.3-Linux/bin/full
```

包名由工程名、版本、系统名拼成,包内有统一的顶层目录。`CPACK_GENERATOR` 还可以是别的格式(deb、rpm、zip 等),**我只测了 `TGZ`**,其他生成器依赖本机是否有 `dpkg`/`rpmbuild` 等,没有验证。

---

## 9.2 `cmake_minimum_required` 与策略(policy)

### 9.2.1 它做两件事

```cmake
cmake_minimum_required(VERSION 3.16)
```

1. **检查**:运行的 CMake 低于 3.16 就报错停止。我用一个要求 `99.0` 的工程试了:

   ```
   CMake Error at CMakeLists.txt:1 (cmake_minimum_required):
     CMake 99.0 or higher is required.  You are running version 3.28.3
   -- Configuring incomplete, errors occurred!
   ```

2. **设定策略版本**:告诉 CMake"我这个工程是按 3.16 的行为写的,后来 CMake 改了的行为请对我保持旧样子"。这就是**策略(policy)**机制。

### 9.2.2 策略是什么

CMake 升级时,有些命令的行为会为了修 bug 或更合理而改变,但这可能弄坏老工程。于是每个行为变更对应一个**策略**,编号 `CMPxxxx`,状态是 `OLD`(保持旧行为)或 `NEW`(新行为)。`cmake_minimum_required(VERSION x)` 会把**所有 ≤ x 版本引入的策略设为 NEW**,更新的策略保持未设置(按旧行为,并可能发警告)。

我用 CMP0077(`option()` honors normal variables,`--help-policy CMP0077` 显示它 `versionadded 3.13`)实验:

```cmake
cmake_minimum_required(VERSION 3.10)
project(p LANGUAGES NONE)
set(MYOPT ON)
option(MYOPT "doc" OFF)
message(STATUS "MYOPT=${MYOPT}")
```

策略 0077 未设置时运行,得到警告并且结果是 `MYOPT=OFF`:

```
CMake Warning (dev) at CMakeLists.txt:4 (option):
  Policy CMP0077 is not set: option() honors normal variables.  Run "cmake
  --help-policy CMP0077" for policy details.  Use the cmake_policy command to
  set the policy and suppress this warning.

  For compatibility with older versions of CMake, option is clearing the
  normal variable 'MYOPT'.
This warning is for project developers.  Use -Wno-dev to suppress it.

-- MYOPT=OFF
```

也就是旧行为:`option()` **清掉了**你先 `set` 的普通变量。把最低版本改成 3.13 后,策略为 NEW,`option()` 尊重已有的普通变量,没有警告(第 10 章 10.2 也会遇到这个行为)。

查询策略状态:

```cmake
cmake_policy(GET CMP0077 v)
message(STATUS "CMP0077=${v}")
```

三种写法的实测结果(CMake 3.28.3):

| `cmake_minimum_required(VERSION ...)` | `CMP0077` |
|-----|-----|
| `3.10` | 空(未设置) |
| `3.13` | `NEW` |
| `3.10...3.28` | `NEW` |

### 9.2.3 范围写法 `<min>...<max>`

```cmake
cmake_minimum_required(VERSION 3.10...3.28)
```

含义:**至少要 3.10**(低于就报错);运行的 CMake 如果比 3.28 新或等于 3.28,就把策略设到 3.28(上表第三行);如果介于之间,设到它自己的版本。这样既不抬高最低要求,又能在新 CMake 上享受新行为。语法本身从哪个版本起被支持我没有查证,但低于它的 CMake 会把 `...` 当成普通字符而忽略,所以是向后兼容的写法(这是手册的设计意图,我没在老版本上实测)。

### 9.2.4 选哪个版本

这是**你的工程要求用户至少装哪个 CMake** 的承诺。实用原则:

- 写你**真正用到的特性所需的最低版本**,别无脑写最新。
- 想在新版本上自动受益,用范围写法。
- 想看某个特性是哪个版本加的,查官方手册:每条命令的参数后面常有 `versionadded` 标记(上面的 `--help-policy` 输出里就有)。**我在本章里只引用了我亲自从 `--help` 里看到的版本号**。

### 9.2.5 与 CMake 4.0 相关的变化(来源:官方 4.0 发布说明)

我本机只有 3.28.3,**没有运行过 4.x**;下面内容来自 CMake 4.0 发布说明页的抓取:

- 原文:"Calls to cmake_minimum_required() or cmake_policy() that set the policy version to an older value now issue an error."(这里"older"指**低于 3.5**,这一点从同一页的标题"Compatibility with CMake versions older than 3.5"可以看出)。
- 在我的 3.28.3 上,`cmake_minimum_required(VERSION 2.8)` 还只是一条**弃用警告**:

  ```
  CMake Deprecation Warning at CMakeLists.txt:1 (cmake_minimum_required):
    Compatibility with CMake < 3.5 will be removed from a future version of
    CMake.

    Update the VERSION argument <min> value or use a ...<max> suffix to tell
    CMake that the project does not need compatibility with older versions.
  ```

  也就是说**3.28 已经预告了 4.0 的变化**。如果你的 `cmake_minimum_required` 写得很老(`2.8`、`3.0`),用 4.x 配置会直接失败。
- 解决办法有两种:把 `<min>` 抬到至少 3.5,或者用 `3.5...3.28` 这类范围写法(发布说明明确说"仍可通过 `<min>...<max>` 语法支持老版本")。
- 4.0 还加了变量 `CMAKE_POLICY_VERSION_MINIMUM`(以及初始化它的同名环境变量),供**打包者和用户**去尝试配置没跟上的老工程。**具体怎么用、取值怎么设,我没有测过**,请查官方手册。

4.0 发布说明里还列了其他不兼容变化(macOS 的编译器映射和 `CMAKE_OSX_SYSROOT` 默认值、Windows 路径大小写不再自动转换、VS 2015/2017 生成器平台写法、CTest 的无文档脚本模式被移除等),这些和本章的 Linux 示例关系不大,这里不展开。**如果你用 CMake ≥ 4.0,以官方 4.0 发布说明为准。**

---

## 9.3 `project()` 与 `add_executable`

### 9.3.1 `project()`

```cmake
project(full VERSION 1.2.3 LANGUAGES C)
```

- `LANGUAGES`:启用哪些语言(`C`、`CXX`、`NONE` 等)。只启用你用到的语言,可以省掉探测其他编译器的时间。`LANGUAGES NONE` 在写纯脚本类 CMakeLists 做实验时很有用(第 10 章)。
- `VERSION`:同时设置 `PROJECT_VERSION`、`<名>_VERSION`、`PROJECT_VERSION_MAJOR/MINOR/PATCH` 等。
- 之后可以用 `PROJECT_NAME`、`PROJECT_SOURCE_DIR`、`PROJECT_BINARY_DIR` 等变量(10.9 汇总)。

`project()` 执行时会**探测编译器**,这就是配置阶段那几行 `Detecting C compiler ABI info` 的来源。

### 9.3.2 `add_executable`

```cmake
add_executable(hello main.c util.c)
```

`hello` 是**目标(target)**的名字,同时默认也是产物文件名(Windows 上自动加 `.exe`)。目标是 CMake 的核心概念:后面的 `target_link_libraries`、`target_include_directories` 等命令都是"对某个目标做某事"。本章只用到一个目标,第 11 章起会深入讲目标。

### 9.3.3 构建类型与编译选项

单配置生成器(Makefile、Ninja)在**配置时**就固定了构建类型,由 `CMAKE_BUILD_TYPE` 决定。我对同一个 hello 工程分别配置,读生成出来的 `CMakeFiles/hello.dir/flags.make`,得到:

| `CMAKE_BUILD_TYPE` | 实际的 `C_FLAGS` |
|-----|-----|
| (不设) | 空 |
| `Debug` | `-g` |
| `Release` | `-O3 -DNDEBUG` |
| `RelWithDebInfo` | `-O2 -g -DNDEBUG` |
| `MinSizeRel` | `-Os -DNDEBUG` |

要点:

- **不设就是没有任何优化/调试选项**,这是新手最常见的疏漏。
- `Debug` 在这台机器上**只有 `-g`,没有 `-O0`**(gcc 默认就是不优化)。这些默认值来自 CMake 的 `CMAKE_C_FLAGS_<CONFIG>` 变量,在别的编译器(比如 MSVC)上完全不同,所以上表只代表我这台 gcc 的结果。
- 切换构建类型:`cmake -S . -B build -DCMAKE_BUILD_TYPE=Release`。
- 如果你想让工程"默认是 Release",常见做法是在 CMakeLists 里检查并设置缓存变量;这个写法涉及缓存与条件,放到 9.5 和第 10 章里。

---

## 9.4 生成器(generator)

### 9.4.1 选择生成器

```
cmake -S hello -B build               # 用默认生成器
cmake -S hello -B build -G Ninja      # 指定
```

默认生成器取决于平台。我这台 Linux 上默认是 `Unix Makefiles`(`CMakeCache.txt` 里 `CMAKE_GENERATOR:INTERNAL=Unix Makefiles`)。可用生成器列表:`cmake --help` 末尾有"Generators"一节(我这里没有逐个测试)。

两种生成器的构建目录内容:

| | Unix Makefiles | Ninja |
|---|---|---|
| 生成的文件 | `Makefile` | `build.ninja` |
| 构建输出 | `[ 50%] Building C object ...` | `[1/2] Building C object ...` |

`cmake --build` 对两者的用法一样。

**一个构建目录只能对应一个生成器**。在已用 Ninja Multi-Config 配置过的目录上改用 `-G Ninja`:

```
CMake Error: Error: generator : Ninja
Does not match the generator used previously: Ninja Multi-Config
Either remove the CMakeCache.txt file and CMakeFiles directory or choose a different binary directory.
```

换生成器就换构建目录,或者删掉缓存。

### 9.4.2 单配置与多配置

- **单配置生成器**(Makefile、Ninja):一个构建目录对应一种构建类型,配置时用 `CMAKE_BUILD_TYPE`。
- **多配置生成器**(Visual Studio、Xcode、Ninja Multi-Config):一个构建目录同时支持多种配置,**构建时**再选:`cmake --build build --config Release`。

我用 `Ninja Multi-Config`(本机可测的多配置生成器)验证:

```
$ cmake -S hello -B /tmp/gm -G "Ninja Multi-Config"
$ ls /tmp/gm
CMakeCache.txt  CMakeFiles  Debug  RelWithDebInfo  Release
build-Debug.ninja  build-RelWithDebInfo.ninja  build-Release.ninja
build.ninja  cmake_install.cmake

$ cmake --build /tmp/gm --config Release
[1/2] Building C object CMakeFiles/hello.dir/Release/main.c.o
[2/2] Linking C executable Release/hello

$ ls /tmp/gm/Release
hello
```

三种配置各有一份 `build-<配置>.ninja`;产物放在以配置命名的子目录里。对多配置生成器,`CMAKE_BUILD_TYPE` **没有意义**(应当用 `--config`,以及相关变量 `CMAKE_CONFIGURATION_TYPES`;后者我没有在这里实验)。

**Visual Studio、Xcode 生成器我没法在 Linux 上测试**,所以只能告诉你它们是多配置的(这是 CMake 文档的一般描述),具体的 `-G "Visual Studio 17 2022"`、`-A x64`(平台)、`-T`(工具集)用法请查官方手册 `cmake --help` 里的 Generators 和 `-A`/`-T` 说明。

### 9.4.3 其他和生成器相关的选项

- 环境变量 `CMAKE_GENERATOR` 可以设置默认生成器。实测:`CMAKE_GENERATOR=Ninja cmake -S hello -B build` 之后,`CMakeCache.txt` 里是 `CMAKE_GENERATOR:INTERNAL=Ninja`。
- `-A <平台>`、`-T <工具集>`:仅对部分生成器(如 Visual Studio)有意义。

---

## 9.5 缓存(cache)

### 9.5.1 为什么需要缓存

`CMakeCache.txt` 是构建目录里的一个文本文件,保存**跨多次配置持久存在的变量**:用户在命令行给的选项、探测到的编译器路径、`option()` 的值等。再次运行 `cmake` 时,它们不会被重新计算,这既让重复配置变快,也让"用户的选择"保持不变。

### 9.5.2 实验

`CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.16)
project(cachedemo LANGUAGES NONE)
set(GREETING "default" CACHE STRING "Greeting text")
option(USE_FANCY "Use fancy mode" OFF)
message(STATUS "GREETING=${GREETING}  USE_FANCY=${USE_FANCY}")
```

- `set(... CACHE <类型> "<说明>")`:定义缓存变量。**只有这个变量在缓存里还不存在时,才会设置默认值**。
- `option(<名> "<说明>" <默认>)`:相当于类型为 `BOOL` 的缓存变量。

按顺序执行下面的命令(都用同一个构建目录 `b`),每一步的输出:

| 步骤 | 命令 | 输出 |
|-----|------|------|
| 1 | `cmake -S . -B b` | `GREETING=default  USE_FANCY=OFF` |
| 2 | `... -DGREETING=hi -DUSE_FANCY=ON` | `GREETING=hi  USE_FANCY=ON` |
| 3 | `cmake -S . -B b`(不再带 `-D`) | `GREETING=hi  USE_FANCY=ON`(**缓存记住了**) |
| 4 | 把 CMakeLists 里的默认值改成 `"newdefault"`,再 `cmake -S . -B b` | 还是 `GREETING=hi`(**改默认值无效**,因为缓存里已有) |
| 5 | `cmake -S . -B b -UGREETING` | `GREETING=newdefault`(`-U` 把这一项从缓存里删了,于是重新取默认值) |
| 6 | `cmake -S . -B b --fresh` | `GREETING=newdefault  USE_FANCY=OFF`(`--fresh` 清空整个缓存重来) |

第 4 步是缓存最常见的"坑":**你在 CMakeLists 里改了默认值,但对已经配置过的构建目录没有效果**。要么 `-U` 清掉单个变量,要么 `--fresh`,要么删构建目录。

### 9.5.3 `-D`、`-U`、`-C`、`--fresh`

| 选项 | 作用 |
|------|------|
| `-D<名>=<值>` | 设置缓存变量;`-D<名>:<类型>=<值>` 指定类型 |
| `-U<通配>` | 从缓存中删除匹配的变量 |
| `-C <文件>` | 先运行一个脚本来预填充缓存(`initial cache`) |
| `--fresh` | 忽略并清空现有缓存和 CMakeFiles |

`-C init.cmake`(文件内容 `set(GREETING "from-init" CACHE STRING "")`)的实测:

- 新目录里 `cmake -C init.cmake`:`GREETING=from-init`;
- 同时给 `-C init.cmake -DGREETING=cli`:`GREETING=cli`——**`-D` 优先于 `-C`**。

### 9.5.4 `-D` 一个没人用的变量

```
$ cmake -S . -B b -DTYPO=1
CMake Warning:
  Manually-specified variables were not used by the project:

    TYPO
```

CMake 会警告"你手动指定的变量没被工程用到",这是抓拼写错误的好办法。

### 9.5.5 查看缓存

```
$ cmake -L -N b           # -N:只看不跑;-L:列出缓存变量
-- Cache values
CMAKE_INSTALL_PREFIX:PATH=/usr/local
GREETING:STRING=cli
USE_FANCY:BOOL=OFF
```

- `-L`:只列出非高级(non-advanced)变量;
- `-LH`:同时显示每个变量的说明文字(`set(... CACHE ... "说明")` 的最后一个参数);
- `-LA`:包含高级变量。

`CMakeCache.txt` 里每一项的格式是 `名字:类型=值`,前面一行 `//` 开头的是说明:

```
// Greeting text
GREETING:STRING=cli
```

常见类型:`BOOL`、`STRING`、`PATH`、`FILEPATH`、`INTERNAL`(不给用户看)。

**ccmake 和 cmake-gui** 是编辑缓存的交互式界面,本机没装,我没有验证它们的具体表现。

### 9.5.6 缓存变量 vs 普通变量

同名时,普通变量**遮盖**缓存变量。这个行为和 CMP0077、CMP0126 等策略有关,细节放在第 10 章 10.2。

---

## 9.6 工具模式、帮助、日志和预设

### 9.6.1 `cmake -E`:跨平台命令

`cmake -E <命令>` 是 CMake 自带的一组跨平台小工具,用来在构建规则里代替 `cp`、`mkdir` 等 shell 命令(这些命令在 Windows 上不存在)。实测过的:

```
$ cmake -E echo hi
hi
$ cmake -E make_directory /tmp/e/a/b
$ cmake -E touch /tmp/e/a/b/x
$ cmake -E md5sum /tmp/e/a/b/x
d41d8cd98f00b204e9800998ecf8427e  /tmp/e/a/b/x
$ cmake -E sha256sum /tmp/e/a/b/x      # 空文件的 sha256 以 e3b0c442... 开头
$ cmake -E copy /tmp/e/a/b/x /tmp/e/y
$ cmake -E compare_files /tmp/e/y /tmp/e/a/b/x && echo same
same
$ cmake -E env FOO=1 sh -c 'echo $FOO'
1
$ cmake -E remove_directory /tmp/e
```

另外还有 `tar`、`false`(上面测试里用过)等。完整列表运行 `cmake -E` 不带参数即可查看。`cmake -E capabilities` 以 JSON 输出本机 CMake 的能力信息(版本、支持的生成器等),**适合写脚本做特性检测**;输出很长,我这里只看了开头(含 `"debugger":true` 和 `fileApi` 的信息)。

### 9.6.2 内置帮助

CMake 的手册可以直接在命令行里查,**而且是和你安装的版本一致的**,这是我最推荐的查证方式:

```
cmake --help-command add_executable    # 命令
cmake --help-variable CMAKE_BUILD_TYPE # 变量
cmake --help-policy CMP0077            # 策略
cmake --help-module-list               # 所有模块
cmake --help-property-list             # 所有属性
```

`--help-policy CMP0077` 的输出里就有 `.. versionadded:: 3.13`,这就是我在 9.2 里引用版本号的依据。

### 9.6.3 日志级别与调试

`message()` 有多种模式(第 10 章详述)。`message(VERBOSE ...)`、`message(DEBUG ...)`、`message(TRACE ...)` 默认**不显示**,用 `--log-level` 打开:

```cmake
message(VERBOSE "this is a VERBOSE message")
message(DEBUG   "this is a DEBUG message")
message(TRACE   "this is a TRACE message")
message(STATUS  "A=${A}  UNSET=${NOT_DEFINED_ANYWHERE}")
```

| 命令 | 显示什么 |
|-----|--------|
| (默认) | 只显示 STATUS 及以上 |
| `--log-level=VERBOSE` | 多出 VERBOSE 行 |
| `--log-level=DEBUG` | 多出 VERBOSE、DEBUG 行 |

(我对 VERBOSE 和 DEBUG 做了实测;TRACE 级别的输出我没有单独核对。)

另外两个对调试 CMakeLists 极有用的选项:

- **`--trace-expand`**:逐行打印**每条被执行的命令**以及变量展开后的参数:

  ```
  .../CMakeLists.txt(4):  message(VERBOSE this is a VERBOSE message )
  .../CMakeLists.txt(5):  message(DEBUG this is a DEBUG message )
  .../CMakeLists.txt(6):  message(TRACE this is a TRACE message )
  ```

- **`--warn-uninitialized`**:引用了从未定义的变量时警告:

  ```
    uninitialized variable 'NOT_DEFINED_ANYWHERE'
  ```

### 9.6.4 预设(presets)速览

`CMakePresets.json` 把"生成器、构建目录、缓存变量"这些常用选项固化下来,团队共用:

```json
{
  "version": 3,
  "configurePresets": [
    { "name": "dev", "generator": "Ninja", "binaryDir": "${sourceDir}/build/dev",
      "cacheVariables": { "CMAKE_BUILD_TYPE": "Debug", "GREETING": "from-preset" } }
  ],
  "buildPresets": [ { "name": "dev", "configurePreset": "dev" } ]
}
```

```
$ cmake --list-presets
Available configure presets:

  "dev"

$ cmake --preset dev
-- Configuring done (0.2s)
-- Build files have been written to: .../build/dev

$ cmake --build --preset dev
[1/2] Building C object CMakeFiles/pr.dir/main.c.o
[2/2] Linking C executable pr
```

这里 `"version": 3` 是我测试时用的预设格式版本,在 3.28.3 上可以工作。不同预设版本支持的字段不同,**我没有逐个版本验证**,请以 `cmake --help-manual cmake-presets`(或官方文档)为准。

---

## 9.7 小结

| 主题 | 要点 |
|------|------|
| 流程 | `cmake -S -B` → `cmake --build` → `ctest` → `cmake --install` → `cpack` |
| 源码外构建 | 构建目录和源码分开;删构建目录 = 彻底 clean |
| 最低版本与策略 | `cmake_minimum_required` 检查版本并设定策略;范围写法 `a...b`;**别写 < 3.5(4.0 起报错)** |
| 构建类型 | 单配置生成器用 `CMAKE_BUILD_TYPE`;**不设就没有优化选项** |
| 生成器 | Makefile / Ninja 是单配置;Ninja Multi-Config / VS / Xcode 是多配置(用 `--config`) |
| 缓存 | `-D` 设、`-U` 删、`--fresh` 清;**改默认值对已配置目录无效** |
| 工具 | `cmake -E`、`--help-*`、`--log-level`、`--trace-expand`、`--warn-uninitialized` |

### 练习

1. 用 `cmake --build ... --verbose` 看实际编译命令。分别用 `Debug` 和 `Release` 配置,比较命令行里的选项,并对照 9.3.3 的表。
2. 重现 9.5.2 的第 4 步,然后分别用 `-U`、`--fresh`、删除构建目录三种方式让新默认值生效。
3. 把 `cmake_minimum_required` 改成 `2.8`,观察弃用警告;再改成 `2.8...3.28`。(我在 3.28.3 上测了后者:弃用警告**消失了**,配置正常完成。)
4. 同一份源码,配置 Makefile 和 Ninja 两个构建目录;分别 `touch main.c` 后构建,比较输出风格。
5. 给 `full` 工程再加一个会失败的测试,用 `ctest --output-on-failure` 查看失败输出。

---

**Sources:**

- [CMake 4.0 Release Notes](https://cmake.org/cmake/help/latest/release/4.0.html)
- 本机 `cmake --help-command`、`--help-variable`、`--help-policy` 输出(CMake 3.28.3)
