# 第 17 章 Meson 构建目标与依赖

> 本章目标:掌握各种构建目标、依赖管理(系统依赖 / 子项目 / Wrap)、配置头文件、测试、安装、交叉编译,以及排障方法。
> 说明:示例均为常规写法,我没有在本环境实际运行。凡标注"(请核对)"的地方是我对版本或细节不确定,请以你机器上的 `meson --version` 和官方文档为准。

---

## 17.1 构建目标(Targets)总览

| 函数 | 产物 | 典型用途 |
|---|---|---|
| `executable()` | 可执行文件 | 应用、测试程序 |
| `static_library()` | `.a` / `.lib` | 内部库、被静态链接 |
| `shared_library()` | `.so` / `.dll` / `.dylib` | 动态库 |
| `library()` | 由 `default_library` 选项决定 | 同时想让用户选静态/动态 |
| `both_libraries()` | 静态 + 动态两个都生成 | 一次生成两种 |
| `shared_module()` | 插件(`dlopen` 用) | 不被链接,运行时加载 |
| `custom_target()` | 任意命令生成的文件 | 代码生成、打包 |
| `run_target()` | 不产生文件,只是运行命令 | 格式化、部署、文档 |
| `alias_target()` | 给一组目标起别名 | `meson compile all-tools` |

### 17.1.1 通用参数

| 参数 | 说明 |
|---|---|
| `sources`(位置参数) | 源文件列表 |
| `include_directories` | 头文件目录(用 `include_directories()` 创建) |
| `dependencies` | 依赖对象列表 |
| `link_with` | 要链接的本项目内库 |
| `c_args` / `cpp_args` | 仅对该目标的编译参数 |
| `link_args` | 仅对该目标的链接参数 |
| `install` | 是否安装 |
| `install_dir` | 安装目录(覆盖默认) |

### 17.1.2 一个基础示例

```meson
project('demo', 'c', meson_version : '>=0.60.0')

inc = include_directories('include')

util = static_library('util', ['src/util.c', 'src/str.c'],
  include_directories : inc)

executable('demo', 'src/main.c',
  include_directories : inc,
  link_with : util,
  c_args : ['-DDEMO_VERSION="1.0"'],
  install : true)
```

### 17.1.3 动态库的版本

```meson
shared_library('foo', 'foo.c',
  version : '1.2.3',      # 实际文件名 libfoo.so.1.2.3
  soversion : '1',        # soname libfoo.so.1
  install : true)
```

### 17.1.4 `library()` vs `both_libraries()`

```meson
# 看用户的 -Ddefault_library=...
lib = library('mylib', 'mylib.c', install : true)

# 无论选项如何,两种都生成
libs = both_libraries('mylib', 'mylib.c', install : true)
```

> 对 `both_libraries` 返回的对象,我记得有 `get_shared_lib()` / `get_static_lib()` 方法(请核对)。

### 17.1.5 `shared_module`(插件)

```meson
shared_module('plugin_hello', 'plugin_hello.c',
  name_prefix : '',        # 去掉默认的 "lib" 前缀
  install : true,
  install_dir : get_option('libdir') / 'myapp' / 'plugins')
```

主程序里用 `dlopen()` 加载;注意 Linux 上通常需要链接 `dl`(见 17.4.2)。

### 17.1.6 `custom_target`:自定义命令

占位符:`@INPUT@`、`@OUTPUT@`、`@BASENAME@`、`@PLAINNAME@`、`@OUTDIR@` 等。

```meson
# 用 Python 脚本生成头文件
gen_header = custom_target('gen_table',
  input : 'table.txt',
  output : 'table.h',
  command : [find_program('python3'), files('gen_table.py'), '@INPUT@', '@OUTPUT@'])

executable('app', ['main.c', gen_header])   # 把生成物当"源"传入,自动建立依赖
```

要点:

- `output` 里列出所有产物;
- 命令把结果写到 `@OUTPUT@`,或者用 `capture : true` 把标准输出捕获成输出文件;
- 想让产物被安装:`install : true` + `install_dir`;
- 默认只有被别的目标用到时才会构建,想"总是构建"加 `build_by_default : true`。

### 17.1.7 `run_target`:运行命令

```meson
run_target('format',
  command : ['clang-format', '-i', files('src/main.c', 'src/util.c')])
```

运行:

```bash
meson compile -C build format
# 或 ninja -C build format
```

### 17.1.8 `alias_target`

```meson
alias_target('all-tools', tool_a, tool_b)
```

```bash
meson compile -C build all-tools
```

---

## 17.2 源码列表:显式列出,不用 glob

Meson **没有内置的 glob**,官方也不推荐用脚本模拟:

```meson
# 推荐
srcs = files(
  'a.c',
  'b.c',
  'c.c',
)
```

理由(我的理解,也是官方 FAQ 的大意):新增/删除文件时,构建系统需要知道"源码列表变了",这样才能自动触发重新配置;显式列出能保证这一点。代价是你需要手动维护列表。

多目录项目的惯用结构:

```meson
# 根 meson.build
subdir('src')

# src/meson.build
srcs = files('main.c', 'util.c')
# 子目录里定义的变量,在父目录之后的代码中可见(同一个全局作用域)
```

---

## 17.3 `declare_dependency` 与依赖传递

### 17.3.1 把"库 + 头文件目录"打包成依赖

```meson
# libs/meson.build
mylib = static_library('mylib', 'mylib.c',
  include_directories : include_directories('.'))

mylib_dep = declare_dependency(
  link_with : mylib,
  include_directories : include_directories('.'),
  compile_args : ['-DMYLIB_FEATURE=1'])
```

使用方:

```meson
executable('app', 'main.c', dependencies : mylib_dep)
```

好处:使用方一行 `dependencies : mylib_dep` 就同时拿到链接、头文件路径、编译参数,不必分别写。

### 17.3.2 依赖之间的传递

```meson
# 依赖里还可以带别的依赖
base_dep = declare_dependency(include_directories : include_directories('base'))

net_dep = declare_dependency(
  link_with : net_lib,
  dependencies : base_dep)       # 使用 net_dep 的目标会连带获得 base_dep
```

对静态库链接,Meson 通常会把静态库所需的依赖继续往上传;但细节(尤其 `link_with` 的传递规则和 `link_whole`)比较微妙。我对所有边界情况没有把握,遇到链接错误时,优先检查:

- 是否该用 `dependencies:` 而不是 `link_with:`;
- 静态库是否需要 `link_whole`(例如库里有"只靠静态构造/注册"而没被引用的符号)。

---

## 17.4 `dependency()`:查找外部依赖

### 17.4.1 基本用法

```meson
zlib = dependency('zlib')                              # 默认 required: true
zlib = dependency('zlib', version : '>=1.2.11')
png  = dependency('libpng', required : false)
if png.found()
  # ...
endif
```

### 17.4.2 常见参数

| 参数 | 说明 |
|---|---|
| `required` | `true` / `false` / feature 选项 |
| `version` | 版本约束,如 `'>=1.2'`、`['>=1.2', '<2']` |
| `method` | `'auto'`(默认)/ `'pkg-config'` / `'cmake'` / `'config-tool'` / `'system'` 等 |
| `static` | `true` 则偏向静态库 |
| `modules` | CMake 后端时指定组件 |
| `allow_fallback` | 是否允许回退到子项目(见 17.5) |
| `default_options` | 回退到子项目时传给子项目的选项 |
| `native` | `true` 表示查"构建机"的依赖(交叉编译时) |

### 17.4.3 查找顺序(`method : 'auto'`)

大致顺序:`pkg-config` → `CMake` → 各依赖自带的特殊查找(如 `config-tool`)。具体因依赖而异。

### 17.4.4 几个常见的特殊依赖

```meson
thread_dep = dependency('threads')              # pthread
dl_dep     = dependency('dl')                   # dlopen
m_dep      = meson.get_compiler('c').find_library('m', required : false)  # 数学库 -lm
```

### 17.4.5 依赖版本与条件编译

```meson
sqlite = dependency('sqlite3', version : '>=3.35', required : false)
if sqlite.found()
  add_project_arguments('-DHAVE_SQLITE=1', language : 'c')
endif
executable('app', 'main.c', dependencies : [sqlite])   # 未找到的依赖会被安全忽略
```

---

## 17.5 子项目与 Wrap

### 17.5.1 目录约定

```
myproj/
├── meson.build
├── subprojects/
│   ├── zlib.wrap          # wrap 文件(描述怎么获取)
│   └── cjson/             # 或直接放源码(自带 meson.build)
└── src/...
```

### 17.5.2 Wrap 文件的几种类型

**wrap-file**(下载压缩包):

```ini
[wrap-file]
directory = zlib-1.3.1
source_url = https://example.org/zlib-1.3.1.tar.gz
source_filename = zlib-1.3.1.tar.gz
source_hash = <sha256>

# 若上游没有 meson.build,通常还需要一个"补丁包"提供:
patch_url = https://example.org/zlib_1.3.1-1_patch.zip
patch_filename = zlib_1.3.1-1_patch.zip
patch_hash = <sha256>

[provide]
dependency_names = zlib
```

**wrap-git**:

```ini
[wrap-git]
url = https://github.com/example/foo.git
revision = v1.2.3
depth = 1

[provide]
foo = foo_dep
```

**wrap-redirect**:指向另一个已存在的 wrap 文件(常用于嵌套子项目共享):

```ini
[wrap-redirect]
filename = sub/subprojects/foo.wrap
```

> 以上的字段名是我记忆中的主要字段,不保证完整;`source_hash` 的值需要你自己填真实哈希,上面只是占位。

`[provide]` 的作用:告诉 Meson "这个子项目提供了哪个依赖",这样 `dependency('zlib')` 在系统没找到时,会自动回退到该子项目,无需你手写分支。

### 17.5.3 在 meson.build 里使用子项目

方式 A:通过 `dependency()` 自动回退(推荐):

```meson
zlib_dep = dependency('zlib', allow_fallback : true)
```

方式 B:显式调用:

```meson
zlib_proj = subproject('zlib', default_options : ['default_library=static'])
zlib_dep  = zlib_proj.get_variable('zlib_dep')
```

旧写法 `fallback : ['zlib', 'zlib_dep']` 仍在文档里出现过,新版本更推荐 `[provide]` + `allow_fallback`;具体弃用情况请核对。

### 17.5.4 `--wrap-mode`

```bash
meson setup build --wrap-mode=nodownload     # 不联网下载,适合离线/打包
meson setup build --wrap-mode=nofallback     # 不回退到子项目,只用系统库
meson setup build --wrap-mode=forcefallback  # 强制使用子项目
```

我记得还有 `default` 和 `nopromote` 等取值(请核对)。

### 17.5.5 `meson wrap` 命令

```bash
meson wrap search zlib      # 在 WrapDB 搜索
meson wrap install zlib     # 把 zlib.wrap 下载到 subprojects/
meson wrap status           # 查看哪些 wrap 有更新(请核对子命令)
```

> 还有 `meson subprojects download` / `update` 等管理命令(请核对具体用法)。

### 17.5.6 子项目的好处与注意点

- 好处:用户机器没有的库可以自动拉取;打包者可以选择走系统库。
- 注意:子项目的选项默认是"隔离"的,通过 `default_options` 或 `-Dsub:opt=...` 传递;子项目里不应该假设自己在顶层。

---

## 17.6 编译器检查

```meson
cc = meson.get_compiler('c')

# 头文件
if cc.has_header('stdint.h')
  add_project_arguments('-DHAVE_STDINT_H', language : 'c')
endif

# 函数是否可用(prefix 提供需要的头文件)
if cc.has_function('strlcpy', prefix : '#include <string.h>')
  add_project_arguments('-DHAVE_STRLCPY', language : 'c')
endif

# 编译器是否支持某个参数
if cc.has_argument('-Wextra')
  add_project_arguments('-Wextra', language : 'c')
endif

# 批量过滤出受支持的参数
add_project_arguments(
  cc.get_supported_arguments(['-Wshadow', '-Wconversion', '-Wformat=2']),
  language : 'c')

# 能否编译 / 链接一段代码
ok = cc.compiles('int main(void){return 0;}', name : 'basic compile')

has_atomic = cc.links('''
#include <stdatomic.h>
int main(void){ atomic_int x = 0; atomic_fetch_add(&x, 1); return 0; }
''', name : 'C11 atomics')

# sizeof(注意:交叉编译友好,因为它不需要运行程序)
long_size = cc.sizeof('long')

# 运行一段程序(交叉编译时需要 exe_wrapper,否则不可用)
r = cc.run('int main(void){return 0;}', name : 'run test')
```

提示:

- `has_*`、`compiles`、`links`、`sizeof` 在交叉编译中安全;`run` 不一定。
- `name :` 参数只用于配置输出信息,建议写上,日志更好读。

---

## 17.7 `configure_file` 与 `configuration_data`

### 17.7.1 不用输入模板,直接生成

```meson
conf = configuration_data()
conf.set_quoted('APP_VERSION', meson.project_version())   # #define APP_VERSION "1.0.0"
conf.set('MAX_CLIENTS', 64)                               # #define MAX_CLIENTS 64
conf.set10('HAVE_ZLIB', zlib_dep.found())                 # #define HAVE_ZLIB 1 或 0

configure_file(output : 'config.h', configuration : conf)
```

生成的 `config.h` 位于 build 目录里。

### 17.7.2 用模板 `config.h.in`

`config.h.in`:

```c
#pragma once
#mesondefine HAVE_STDINT_H
#define APP_NAME "@APP_NAME@"
```

`meson.build`:

```meson
conf = configuration_data()
conf.set('HAVE_STDINT_H', cc.has_header('stdint.h'))   # true 则 #define,false 则 #undef
conf.set('APP_NAME', 'myapp')

configure_file(
  input : 'config.h.in',
  output : 'config.h',
  configuration : conf)
```

- `#mesondefine X`:根据值生成 `#define X` / `#undef X`;
- `@VAR@`:文本替换。

### 17.7.3 在代码中使用

```c
#include "config.h"    /* 需要 include_directories 指向 build 目录(见下) */
```

```meson
# 让目标能找到 build 目录里的 config.h
inc_build = include_directories('.')    # 在放 configure_file 的那个 meson.build 里
executable('app', 'main.c', include_directories : inc_build)
```

> `include_directories('.')` 同时包含源目录和对应的构建目录(据我所知),所以对生成的头文件也适用。

### 17.7.4 与"直接命令行 `-D`"的取舍

- 少量宏:`add_project_arguments('-DX')` 就够了;
- 宏很多、且需要平台检测:用 `config.h`,避免超长命令行。

---

## 17.8 模块系统

用法:`mod = import('名称')`,再 `mod.函数(...)`。

| 模块 | 用途(简述) |
|---|---|
| `pkgconfig` | 为你的库生成 `.pc` 文件 |
| `fs` | 文件系统操作:判断存在、取文件名/扩展名、读文件等 |
| `python` | 查找 Python、安装 Python 扩展 |
| `gnome` | GLib/GTK 相关:资源编译、gdbus、gtk-doc 等 |
| `qt5` / `qt6` | Qt:moc、uic、rcc 等 |
| `rust` | Rust 相关(绑定生成、测试等) |
| `cmake` | 读取 CMake 子项目,或生成供 CMake 用户使用的包配置文件 |
| `i18n` | gettext 国际化 |
| `windows` | Windows 资源文件(.rc)等 |
| `cuda` | CUDA 辅助 |

> 模块列表和稳定程度随版本变化,有些模块曾标为 experimental。具体函数请查文档。

### 17.8.1 `pkgconfig` 示例

```meson
pkg = import('pkgconfig')

mylib = shared_library('mylib', 'mylib.c', version : '1.0.0', install : true)
install_headers('mylib.h')

pkg.generate(mylib,
  name : 'mylib',
  description : 'My example library',
  version : meson.project_version())
```

安装后,别的项目可 `dependency('mylib')` 找到它。

### 17.8.2 `fs` 示例

```meson
fs = import('fs')

if fs.exists('local_config.h')
  message('found local override')
endif

name = fs.name('src/main.c')    # 'main.c'
```

---

## 17.9 测试

### 17.9.1 `test()`

```meson
t = executable('test_util', 'test_util.c', link_with : util)

test('util basic', t,
  args : ['--fast'],
  env : {'MY_ENV' : '1'},
  timeout : 30,
  suite : ['unit', 'util'],
  workdir : meson.current_source_dir())
```

常用参数:

| 参数 | 说明 |
|---|---|
| `args` | 命令行参数 |
| `env` | 环境变量 |
| `timeout` | 超时秒数(默认 30,据我所知) |
| `suite` | 分组,便于筛选 |
| `workdir` | 工作目录 |
| `should_fail` | 期望失败(返回非零才算通过) |
| `is_parallel` | 是否可并行 |
| `protocol` | `'exitcode'`(默认)/ `'tap'` / `'gtest'` / `'rust'` |

约定:退出码 **77** 表示"跳过"(skip),**99** 表示"硬错误"(hard error)——这是 Meson 沿用 Automake 的约定。

### 17.9.2 运行

```bash
meson test -C build                    # 全部
meson test -C build -v                 # 显示输出
meson test -C build --suite unit       # 只跑 unit 套件
meson test -C build --list             # 列出测试
meson test -C build 'util basic'       # 只跑指定名
meson test -C build --repeat 10        # 重复(查偶发失败)
meson test -C build --gdb 'util basic' # 在 gdb 下运行(请核对用法)
```

### 17.9.3 `add_test_setup` 与 valgrind

注意:大纲里写的 "test_setup",实际函数名是 **`add_test_setup()`**。

```meson
valgrind = find_program('valgrind', required : false)
if valgrind.found()
  add_test_setup('valgrind',
    exe_wrapper : [valgrind, '--error-exitcode=1', '--leak-check=full'],
    timeout_multiplier : 5)
endif
```

```bash
meson test -C build --setup=valgrind
# 或临时指定 wrapper:
meson test -C build --wrapper='valgrind --leak-check=full'
```

### 17.9.4 `benchmark()`

```meson
benchmark('sort bench', bench_exe)
```

```bash
meson test -C build --benchmark
```

benchmark 默认不会在普通的 `meson test` 里运行,并且是串行执行(请核对)。

### 17.9.5 TAP / GTest

```meson
test('tap suite', tap_exe, protocol : 'tap')
test('gtest suite', gtest_exe, protocol : 'gtest')
```

使用 `protocol` 后,Meson 能解析其中的子用例结果。

---

## 17.10 安装

```meson
install_headers('include/mylib.h', subdir : 'mylib')   # → <prefix>/include/mylib/mylib.h
install_data('config/default.conf',
  install_dir : get_option('sysconfdir') / 'myapp')
install_subdir('assets', install_dir : get_option('datadir') / 'myapp')
install_man('docs/myapp.1')
install_emptydir(get_option('localstatedir') / 'lib' / 'myapp')   # 创建空目录(较新版本,请核对)
```

验证安装结果不污染系统:

```bash
meson install -C build --destdir /tmp/stage
find /tmp/stage -type f
```

要点:

- `executable(..., install : true)` 的默认目标是 `bindir`;库是 `libdir`;
- `install_dir` 用 `get_option(...)` 拼接,不要硬写绝对路径,尊重 `prefix`。

---

## 17.11 生成代码

### 17.11.1 `generator()`:对每个输入文件批量处理

```meson
# 例:用某工具把 .proto 或 .def 转成 .c
gen = generator(find_program('mygen'),
  output : '@BASENAME@.c',
  arguments : ['@INPUT@', '@OUTPUT@'])

generated = gen.process('a.def', 'b.def')

executable('app', ['main.c', generated])
```

`generator` 适合"一个输入 → 一个/多个输出"的模式;更一次性的场景用 `custom_target`。

### 17.11.2 `vcs_tag()`:把 git 版本写入文件

```meson
version_h = vcs_tag(
  input : 'version.h.in',
  output : 'version.h',
  fallback : meson.project_version())    # 没有 git 时的后备值
```

`version.h.in` 中使用 `@VCS_TAG@` 作为占位。

---

## 17.12 其他语言

```meson
project('mixed', ['c', 'cpp'])
# 或者晚一点再加
add_languages('rust', required : false)

executable('cpp_app', 'main.cpp', 'helper.c')   # C 与 C++ 混合
```

Meson 支持的语言(按大纲):C、C++、Rust、Fortran、Vala、Cython、CUDA、Java、D、Objective-C。每种语言的细节差别较大,我不逐一展开,也不保证每种语言的功能完整度一致;使用前请查对应文档。

---

## 17.13 交叉编译

### 17.13.1 概念

- **build machine**:你现在这台机器(编译器运行的地方);
- **host machine**:生成的程序将要运行的地方;
- Meson 用两个文件描述:`--cross-file`(目标平台)和 `--native-file`(本机特殊配置)。

### 17.13.2 cross file 示例(ARM Linux,常见写法)

`arm-linux.ini`:

```ini
[binaries]
c = 'arm-linux-gnueabihf-gcc'
cpp = 'arm-linux-gnueabihf-g++'
ar = 'arm-linux-gnueabihf-ar'
strip = 'arm-linux-gnueabihf-strip'
pkg-config = 'arm-linux-gnueabihf-pkg-config'
exe_wrapper = 'qemu-arm'      # 可选:用 qemu 运行目标程序,便于跑测试

[host_machine]
system = 'linux'
cpu_family = 'arm'
cpu = 'armv7'
endian = 'little'

[built-in options]
c_args = ['-march=armv7-a']

[properties]
sys_root = '/opt/arm-sysroot'
needs_exe_wrapper = true
```

使用:

```bash
meson setup build-arm --cross-file arm-linux.ini
meson compile -C build-arm
```

说明:

- `[binaries]`:工具链;
- `[host_machine]`:目标机器信息;
- `[built-in options]`:内置选项(较新版本支持;老版本把 `c_args` 等放在 `[properties]`,请核对你的版本);
- `[properties]`:自定义属性,如 `sys_root`。

### 17.13.3 native file

```ini
# native.ini
[binaries]
c = 'clang'
```

```bash
meson setup build --native-file native.ini
```

用于"本机编译,但想换编译器/工具"的场景。

### 17.13.4 交叉编译时的依赖陷阱

- 目标平台的库,要让 `pkg-config` 指向目标 sysroot;
- 需要在**本机**运行的工具(如代码生成器),依赖要写 `native : true`,`find_program` 也要注意 `native` 参数;
- `cc.run()` 在交叉编译时通常不可用,优先用 `compiles` / `links` / `sizeof`。

---

## 17.14 其他实用特性

| 特性 | 用法 / 说明 |
|---|---|
| **unity 构建** | `-Dunity=on`(或 `subprojects`),把多个源文件合并成一个翻译单元,通常能加快编译;`unity_size` 控制每组大小。代价:static 同名符号可能冲突 |
| **预编译头** | 目标参数 `c_pch : 'pch/pch.h'`,由 `b_pch` 选项控制开关 |
| **`meson devenv`** | 进入一个设置好环境变量的 shell,方便直接运行 build 目录里的程序(较新版本,请核对) |
| **编译数据库** | build 目录会生成 `compile_commands.json`,供 clangd / clang-tidy 使用 |
| **覆盖率** | `-Db_coverage=true`,然后 `ninja -C build coverage-html`(需要 gcovr 或 lcov 等工具) |
| **Sanitizer** | `-Db_sanitize=address,undefined` |
| **`meson rewrite`** | 命令行修改 `meson.build`(增删源文件、改选项等) |
| **`meson format`** | 格式化 `meson.build`(我记得是较新版本才有,请核对) |

示例:

```bash
meson setup build -Db_sanitize=address,undefined -Dbuildtype=debug
ln -sf build/compile_commands.json .        # 让 clangd 在源码根目录找到它
```

---

## 17.15 调试与排障

### 17.15.1 日志在哪

```
build/meson-logs/meson-log.txt        # 配置阶段的详细日志(包含每个检测命令)
build/meson-logs/testlog.txt          # 测试日志
```

遇到"找不到依赖"之类的问题,第一步看 `meson-log.txt`,里面会记录实际调用了什么命令。

### 17.15.2 自省

```bash
meson introspect build --targets        # 所有目标
meson introspect build --buildoptions   # 所有选项
meson introspect build --dependencies   # 依赖
meson introspect build --tests          # 测试
```

输出是 JSON,可用 `jq` 查看。

### 17.15.3 编译细节

```bash
meson compile -C build -v     # 显示完整编译命令行
```

### 17.15.4 重新配置 / 清空

```bash
meson setup build --reconfigure
meson setup build --wipe       # 清除后重新配置(丢弃已保存的选项)
```

### 17.15.5 常见问题清单

| 现象 | 可能原因 / 处理 |
|---|---|
| `Dependency "xxx" not found` | 检查 `pkg-config --modversion xxx`;设 `PKG_CONFIG_PATH`;看 `meson-log.txt` |
| 链接找不到符号 | 缺少 `link_with` / `dependencies`;静态库需要 `link_whole` |
| `config.h` 找不到 | 目标没有 `include_directories('.')`(build 目录) |
| 改了选项没生效 | 选项已被缓存;用 `meson configure` 或 `--wipe` |
| 新增源文件没被编译 | 没有加到 `files()` 列表里 |
| 测试 `assert` 不起作用 | `b_ndebug` 导致 `NDEBUG` 被定义 |

---

## 17.16 综合示例:一个"小库 + 命令行 + 测试 + pkg-config"项目

目录:

```
textkit/
├── meson.build
├── meson.options
├── include/
│   └── textkit.h
├── src/
│   ├── meson.build
│   ├── textkit.c
│   └── main.c
├── tests/
│   ├── meson.build
│   └── test_textkit.c
└── config.h.in
```

`meson.options`:

```meson
option('zlib', type : 'feature', value : 'auto', description : 'Enable compression')
```

`config.h.in`:

```c
#pragma once
#define TEXTKIT_VERSION "@VERSION@"
#mesondefine HAVE_ZLIB
```

`meson.build`(根):

```meson
project('textkit', 'c',
  version : '0.2.0',
  meson_version : '>=0.60.0',
  default_options : ['c_std=c11', 'warning_level=3', 'default_library=both'])

cc = meson.get_compiler('c')

# 可选依赖
zlib_dep = dependency('zlib', required : get_option('zlib'))

# 配置头文件
conf = configuration_data()
conf.set('VERSION', meson.project_version())          # 模板里用 "@VERSION@" 做文本替换
conf.set('HAVE_ZLIB', zlib_dep.found())
configure_file(input : 'config.h.in', output : 'config.h', configuration : conf)

inc = include_directories('include', '.')    # '.' 同时覆盖 build 目录里的 config.h

subdir('src')
subdir('tests')

install_headers('include/textkit.h')
```

> 小提醒:`conf.set_quoted()` 会自动给值加引号,而模板里 `"@VERSION@"` 已经带了引号,二者混用会出现双层引号,所以这里用 `conf.set()`。建议你跑一遍后查看生成的 `config.h` 确认。

`src/meson.build`:

```meson
textkit_lib = library('textkit', 'textkit.c',
  include_directories : inc,
  dependencies : zlib_dep,
  version : meson.project_version(),
  soversion : '0',
  install : true)

textkit_dep = declare_dependency(
  link_with : textkit_lib,
  include_directories : inc)

executable('textkit-cli', 'main.c',
  dependencies : textkit_dep,
  install : true)

pkg = import('pkgconfig')
pkg.generate(textkit_lib,
  name : 'textkit',
  description : 'Tiny text utilities',
  version : meson.project_version())
```

`tests/meson.build`:

```meson
t = executable('test_textkit', 'test_textkit.c', dependencies : textkit_dep)
test('textkit unit', t, suite : 'unit')

valgrind = find_program('valgrind', required : false)
if valgrind.found()
  add_test_setup('valgrind',
    exe_wrapper : [valgrind, '--error-exitcode=1', '--leak-check=full'])
endif
```

构建、测试、安装:

```bash
meson setup build
meson compile -C build
meson test -C build -v
meson install -C build --destdir /tmp/stage
```

(`textkit.c`、`main.c`、`test_textkit.c` 的具体内容这里不展开,可以自行写一个简单的字符串函数来练习。)

---

## 17.17 开源项目参考

大纲中提到的使用 Meson 的项目:GNOME(大量组件)、systemd、Mesa、GStreamer、QEMU、X.Org。

建议阅读方式:

1. 先看其根 `meson.build` 和 `meson.options` / `meson_options.txt`,了解"怎么组织选项"。
2. 再看某个子目录的 `meson.build`,了解"目标怎么定义"。
3. 看 `subprojects/*.wrap`,了解依赖回退的设计。

> 我对这些项目目前的具体构建配置没有逐一核实(例如 QEMU 是否仍保留 configure 脚本包装层、X.Org 各组件的迁移进度),这些属于我不确定的信息,请直接查看它们当前的仓库。

---

## 17.18 本章练习

1. 把第 16 章的 `calc` 项目改造成:`library()` 生成库 + `declare_dependency` + `pkgconfig` 模块生成 `.pc` 文件。
2. 为 `calc` 增加 `config.h`:用 `cc.has_header`、`cc.has_function` 检测并写入宏。
3. 写一个 `custom_target`:用 Python 脚本生成 `version.h`,并让可执行文件依赖它。
4. 配置 `add_test_setup('valgrind', ...)`,故意制造一个内存泄漏,观察测试失败。
5. 为 `zlib` 写一个 `subprojects/zlib.wrap`(wrap-file 或 wrap-git),分别用 `--wrap-mode=nofallback` 与 `--wrap-mode=forcefallback` 配置,对比结果。
6. 写一份 cross file,用 `qemu-user` 做 `exe_wrapper`,在 x86 主机上跑 ARM 测试。(依赖你本机有交叉工具链。)

---

## 17.19 小结

- **目标**:`executable` / `static_library` / `shared_library` / `library` / `custom_target` / `run_target` 构成主干。
- **依赖**:内部用 `declare_dependency`,外部用 `dependency()`,缺失时用子项目与 Wrap 回退。
- **检测**:`meson.get_compiler()` 系列方法 + `configure_file` 生成 `config.h`。
- **质量**:`test()` + `add_test_setup()`(valgrind)+ sanitizer + 覆盖率。
- **分发**:`install_*`、`pkgconfig` 模块、`--destdir` 暂存。
- **进阶**:交叉编译文件、unity 构建、`introspect`、`meson-log.txt` 排障。
