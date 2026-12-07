# 第 16 章 Meson 入门与语言

> 本章目标:能独立用 Meson 建一个 C 项目,读懂 `meson.build`,会用选项系统和命令行管理构建配置。
> 说明:本章示例均为常规写法,但我没有在本环境实际运行;版本号相关的"自 X.Y 起支持"我只写了有把握的,不确定处会标注。动手前请先 `meson --version` 确认你的版本,并以官方文档(mesonbuild.com)为准。

---

## 16.1 设计理念

Meson 的几个核心取向:

| 取向 | 含义 |
|---|---|
| **快速** | 默认生成 Ninja 构建文件,增量构建快;配置阶段本身也很轻 |
| **用户友好** | 语法简单、报错信息相对清晰、默认值合理 |
| **声明式为主** | 描述"有哪些目标、依赖什么",而不是"怎么一步步编译" |
| **强制源码树/构建树分离** | 必须有独立的 build 目录,源码目录保持干净 |
| **非图灵完备** | DSL 故意做得受限(见 16.5),让构建脚本易读、易分析 |

和 CMake 对比的直观感受(主观理解,非严格结论):

- CMake:功能极多、历史包袱重、同一件事有多种写法。
- Meson:写法更统一,代价是灵活性被刻意限制(没有自定义函数、没有 while 等)。

---

## 16.2 安装与第一个项目

安装(常见方式,具体以你的系统为准):

```bash
# 方式 1:pip(通常能拿到较新版本)
pip install meson ninja

# 方式 2:系统包管理器(版本可能偏旧)
sudo apt install meson ninja-build      # Debian/Ubuntu
```

最小项目:

```
hello/
├── meson.build
└── main.c
```

`main.c`:

```c
#include <stdio.h>

int main(void) {
    puts("Hello, Meson!");
    return 0;
}
```

`meson.build`:

```meson
project('hello', 'c',
  version : '0.1.0',
  default_options : ['warning_level=3', 'c_std=c11'])

executable('hello', 'main.c', install : true)
```

构建并运行:

```bash
meson setup builddir        # 配置:生成 build.ninja 等
meson compile -C builddir   # 编译
./builddir/hello            # 运行
```

要点:

- `project()` 必须是 `meson.build` 的第一个调用。
- `'c'` 是语言列表,可写多个,如 `'c', 'cpp'`。
- `-C builddir` 的意思是"在 builddir 里执行",和 `make -C` 类似。

---

## 16.3 常用命令工作流

| 命令 | 作用 |
|---|---|
| `meson setup builddir` | 创建/配置构建目录(首次必做) |
| `meson compile [-C builddir] [target]` | 编译全部或指定目标;`-v` 显示完整命令行 |
| `meson test [-C builddir]` | 运行测试 |
| `meson install [-C builddir]` | 安装到 `prefix`;可用 `--destdir` 做打包暂存 |
| `meson configure builddir` | 查看当前所有选项;加 `-Dxxx=yyy` 则修改选项 |
| `meson introspect builddir --xxx` | 以 JSON 输出构建信息(目标、依赖、选项等) |
| `meson dist` | 打源码发布包(基于 git/hg 的干净源码) |
| `meson subprojects ...` | 管理 `subprojects/` 下的子项目(下载、更新等) |
| `meson wrap ...` | 搜索/安装 WrapDB 里的 wrap 文件 |

`meson setup` 的常见变体:

```bash
meson setup build --buildtype=release --prefix=/usr/local
meson setup build --reconfigure   # 保持目录,重新配置
meson setup build --wipe          # 清空 build 目录后重新配置
```

> 提示:在已存在的 build 目录上再次执行 `meson setup builddir` 通常会报错,需要 `--reconfigure` 或 `--wipe`;日常修改选项用 `meson configure` 更自然。

---

## 16.4 后端(Backend)

Meson 本身只负责"生成",真正执行构建的是后端:

| 后端 | 选择方式 | 适用 |
|---|---|---|
| **Ninja**(默认) | 不用指定 | Linux/macOS/Windows 通用,最常用 |
| **Visual Studio** | `--backend=vs`(或具体 vs 版本名) | 想在 VS 里打开工程 |
| **Xcode** | `--backend=xcode` | 想在 Xcode 里打开工程 |

> 我不确定各 Meson 版本下 `--backend` 的全部可选值写法(如 `vs2022`),请用 `meson setup --help` 核对。

绝大多数场景直接用 Ninja 即可。

---

## 16.5 `meson.build` 语法

### 16.5.1 一个核心事实:它不是 Python

语法看起来像 Python,但它是一门**独立的、受限的 DSL**:

- 没有用户自定义函数(据我所知,截至目前仍是刻意的设计选择)。
- 没有 `while`、没有递归。
- 因此脚本总会终止、可被静态分析(IDE 支持、`meson rewrite` 等工具依赖这一点)。

### 16.5.2 类型

```meson
# 字符串(单引号;三单引号可多行)
name = 'meson'
text = '''line1
line2'''

# 整数
n = 42
half = n / 2          # 整数除法
s = n.to_string()     # '42'

# 布尔
debug = true

# 数组(可混合类型)
srcs = ['a.c', 'b.c']
srcs += ['c.c']       # 追加(+=)
first = srcs[0]
srcs.length()         # 3

# 字典(key 必须是字符串)
opts = {'level': 3, 'name': 'x'}
opts['level']
opts.has_key('name')
```

### 16.5.3 对象

很多东西不是基本类型,而是"对象",通过方法调用:

```meson
cc = meson.get_compiler('c')        # 编译器对象
cc.get_id()                         # 'gcc' / 'clang' / 'msvc' ...
dep = dependency('zlib')            # 依赖对象
dep.found()                         # 布尔
exe = executable('app', 'main.c')   # 构建目标对象
meson.project_version()             # meson 内置对象
host_machine.system()               # 'linux' / 'windows' / 'darwin' ...
```

常见内置对象:`meson`、`build_machine`、`host_machine`、`target_machine`。

### 16.5.4 条件、循环、字符串格式化

```meson
# if / elif / else
if host_machine.system() == 'windows'
  platform_src = 'win.c'
elif host_machine.system() == 'darwin'
  platform_src = 'mac.c'
else
  platform_src = 'posix.c'
endif

# 三元表达式
suffix = get_option('debug') ? '-dbg' : ''

# foreach(可 break / continue)
foreach f : ['a.c', 'b.c']
  message('source:', f)
endforeach

# 遍历字典
foreach key, value : {'a': 1, 'b': 2}
  message(key, '=', value.to_string())
endforeach

# 字符串格式化
msg1 = 'Building @0@ version @1@'.format(meson.project_name(), meson.project_version())
```

关于 f-string:

- Meson 的 `f'...'` 只支持**变量名**插值,写法是 `f'hello @name@'`(`@` 包住变量名),不能在里面写方法调用。
- 我记得它是 0.58 起加入,版本号请你核对。

```meson
who = 'world'
msg = f'hello @who@'
```

### 16.5.5 常用的"打印/断言"函数

```meson
message('just info')                 # 普通信息(配置阶段输出)
warning('something is odd')          # 警告
error('stop here')                   # 报错并终止配置
assert(cond, 'explain why')          # 条件不满足则终止
```

### 16.5.6 `files()` 与路径

```meson
srcs = files('main.c', 'util.c')     # 得到"文件对象",路径相对当前 meson.build
subdir('src')                         # 进入子目录,执行其中的 meson.build
```

---

## 16.6 `project()` 详解

```meson
project('myapp', 'c',
  version : '1.2.3',
  license : 'MIT',
  meson_version : '>=0.60.0',
  default_options : [
    'c_std=c11',
    'warning_level=3',
    'werror=false',
    'buildtype=debugoptimized',
  ])
```

| 参数 | 说明 |
|---|---|
| 第 1 个位置参数 | 项目名 |
| 后续位置参数 | 语言列表(`'c'`、`'cpp'` 等) |
| `version` | 项目版本,`meson.project_version()` 可取 |
| `meson_version` | 要求最低 Meson 版本,低于则直接报错——**强烈建议写**,避免用到新特性却在旧环境里报神秘错误 |
| `default_options` | 设置各选项的默认值,可被命令行覆盖 |
| `license` | 许可证标识 |

---

## 16.7 核心选项(Built-in options)

这些选项 Meson 自带,可在 `default_options`、`-D`、`meson configure` 中设置。

### 16.7.1 构建类型相关

| 选项 | 取值 | 说明 |
|---|---|---|
| `buildtype` | `plain` / `debug` / `debugoptimized` / `release` / `minsize` / `custom` | 预设组合,会联动 `debug` 和 `optimization` |
| `debug` | `true`/`false` | 是否生成调试信息 |
| `optimization` | `0` / `g` / `1` / `2` / `3` / `s` | 优化等级 |

`buildtype` 的大致对应关系(我的记忆,建议用 `meson configure` 实测确认):

| buildtype | debug | optimization |
|---|---|---|
| `debug` | true | 0 |
| `debugoptimized` | true | 2 |
| `release` | false | 3 |
| `minsize` | true | s |
| `plain` | — | — (不自动加任何标志,常用于发行版打包) |

### 16.7.2 警告相关

| 选项 | 说明 |
|---|---|
| `warning_level` | `0`~`3`(新版本还有 `everything`),对应 gcc 的 `-Wall -Wextra -Wpedantic` 等梯度 |
| `werror` | 把警告当错误 |

### 16.7.3 "b_" 系列(与编译器行为相关)

| 选项 | 说明 |
|---|---|
| `b_sanitize` | `none` / `address` / `thread` / `undefined` / `memory` / `leak` / `address,undefined` |
| `b_lto` | 链接时优化 |
| `b_pie` | 生成位置无关可执行文件 |
| `b_ndebug` | `true` / `false` / `if-release`——是否定义 `NDEBUG`(影响 `assert`) |
| `b_coverage` | 覆盖率 |
| `b_staticpic` | 静态库是否用 `-fPIC` |

### 16.7.4 库与安装目录

| 选项 | 说明 |
|---|---|
| `default_library` | `shared` / `static` / `both`,影响 `library()` 的行为 |
| `prefix` | 安装前缀,默认 `/usr/local`(Unix) |
| `bindir` / `libdir` / `includedir` / `datadir` ... | 相对 prefix 的各目录 |

### 16.7.5 语言相关

| 选项 | 说明 |
|---|---|
| `c_std` | 如 `c11`、`gnu11`、`c17` |
| `cpp_std` | 如 `c++17` |
| `c_args` / `c_link_args` | 额外的编译/链接参数(通常留给用户或打包者设置) |

> 重要习惯:**项目自己的必要编译参数用 `add_project_arguments()` 或目标的 `c_args`**;`c_args` 这个"选项"是留给用户的,不要在 `default_options` 里随意占用。

---

## 16.8 自定义选项:`meson.options`

在源码根目录创建选项文件:

- 新文件名 `meson.options`(我记得是 1.1 起支持,请核对);
- 旧文件名 `meson_options.txt` 仍然有效(据我所知)。

### 16.8.1 六种类型

```meson
# meson.options

option('enable_logging', type : 'boolean', value : true,
       description : 'Enable runtime logging')

option('log_level', type : 'combo',
       choices : ['error', 'warn', 'info', 'debug'], value : 'info',
       description : 'Default log level')

option('max_clients', type : 'integer', min : 1, max : 1024, value : 64,
       description : 'Maximum concurrent clients')

option('app_name', type : 'string', value : 'myapp',
       description : 'Application display name')

option('plugins', type : 'array',
       choices : ['alpha', 'beta', 'gamma'],
       value : ['alpha'],
       description : 'Plugins to build')

option('zlib', type : 'feature', value : 'auto',
       description : 'Use zlib for compression')
```

### 16.8.2 在 `meson.build` 里读取

```meson
if get_option('enable_logging')
  add_project_arguments('-DENABLE_LOGGING', language : 'c')
endif

level = get_option('log_level')            # 字符串
max_c = get_option('max_clients')          # 整数
plugins = get_option('plugins')            # 数组

if 'beta' in plugins
  message('beta plugin enabled')
endif
```

### 16.8.3 `feature` 类型

取值三种:`enabled` / `disabled` / `auto`。常与 `dependency(required : ...)` 配合:

```meson
zlib_opt = get_option('zlib')
zlib_dep = dependency('zlib', required : zlib_opt)

if zlib_dep.found()
  add_project_arguments('-DHAVE_ZLIB', language : 'c')
endif
```

语义:

- `enabled`:必须找到,找不到就报错;
- `disabled`:不去找(依赖对象 `found()` 为 false);
- `auto`:找得到就用,找不到就算了。

feature 对象还有 `.enabled()` / `.disabled()` / `.auto()` 方法可用于判断。

---

## 16.9 命令行覆盖选项

```bash
# 配置时设置
meson setup build -Dbuildtype=release -Dlog_level=debug -Dplugins=alpha,beta

# 配置后修改(build 目录已存在)
meson configure build -Dmax_clients=128

# 查看当前所有选项及值
meson configure build

# 子项目选项:子项目名:选项名
meson configure build -Dzlib:default_library=static
```

优先级(从高到低,大致):命令行 `-D` > 已保存在 build 目录的值 > `default_options` > 选项默认值。
(这是我的理解,细节如有出入以官方文档为准。)

---

## 16.10 综合示例:带选项和测试的小项目

目录:

```
calc/
├── meson.build
├── meson.options
├── src/
│   ├── meson.build
│   ├── calc.c
│   ├── calc.h
│   └── main.c
└── tests/
    ├── meson.build
    └── test_calc.c
```

`meson.options`:

```meson
option('enable_logging', type : 'boolean', value : false,
       description : 'Print debug logs')
```

`meson.build`(根):

```meson
project('calc', 'c',
  version : '0.1.0',
  meson_version : '>=0.60.0',
  default_options : ['c_std=c11', 'warning_level=3'])

if get_option('enable_logging')
  add_project_arguments('-DENABLE_LOGGING', language : 'c')
endif

subdir('src')
subdir('tests')
```

`src/calc.h`:

```c
#ifndef CALC_H
#define CALC_H
int calc_add(int a, int b);
int calc_div(int a, int b, int *out);   /* 除零返回 -1 */
#endif
```

`src/calc.c`:

```c
#include "calc.h"
#include <stdio.h>

int calc_add(int a, int b) {
#ifdef ENABLE_LOGGING
    fprintf(stderr, "[log] add(%d,%d)\n", a, b);
#endif
    return a + b;
}

int calc_div(int a, int b, int *out) {
    if (b == 0) return -1;
    *out = a / b;
    return 0;
}
```

`src/main.c`:

```c
#include <stdio.h>
#include "calc.h"

int main(void) {
    int q;
    printf("1+2=%d\n", calc_add(1, 2));
    if (calc_div(7, 2, &q) == 0) printf("7/2=%d\n", q);
    return 0;
}
```

`src/meson.build`:

```meson
calc_lib = static_library('calc', 'calc.c')

# 让其他目录也能 #include "calc.h"
calc_inc = include_directories('.')

executable('calc-cli', 'main.c',
  link_with : calc_lib,
  include_directories : calc_inc,
  install : true)
```

`tests/test_calc.c`:

```c
#include <assert.h>
#include "calc.h"

int main(void) {
    int q = 0;
    assert(calc_add(2, 3) == 5);
    assert(calc_div(8, 2, &q) == 0 && q == 4);
    assert(calc_div(1, 0, &q) == -1);
    return 0;
}
```

`tests/meson.build`:

```meson
t = executable('test_calc', 'test_calc.c',
  link_with : calc_lib,
  include_directories : calc_inc)

test('calc basic', t)
```

> 注意:`assert` 在定义了 `NDEBUG` 时会失效。若你用 `-Db_ndebug=true`(或 release 且 `if-release`),测试里的 `assert` 就不会检查——写测试时这是个常见坑。

运行:

```bash
meson setup build
meson compile -C build
meson test -C build -v
./build/src/calc-cli

# 打开日志选项
meson configure build -Denable_logging=true
meson compile -C build
```

---

## 16.11 常见坑与建议

1. **一定要写 `meson_version`**,否则别人用旧版本会得到莫名报错。
2. **不要在源码目录里构建**,Meson 本就要求独立 build 目录。
3. **修改 `meson.build` 后无需手动重新配置**,下一次 `meson compile` 会自动触发重新配置。
4. **选项 `-D` 的覆盖是持久的**:保存在 build 目录里,下次还在,直到你改掉或 `--wipe`。
5. **别指望写函数/复杂逻辑**:需要复杂逻辑时,考虑 `run_command`、脚本 + `custom_target`,或拆成多个 `subdir`。
6. **`buildtype` 与 `debug`/`optimization` 联动**:同时设置多个时,注意最终值,可用 `meson configure` 查看。

---

## 16.12 本章练习

1. 把 16.2 的 hello 项目改成:`buildtype=release` 配置,用 `meson configure` 查看 `debug`、`optimization` 的值。
2. 给 `calc` 增加一个 `combo` 选项 `log_level`,并通过 `add_project_arguments('-DLOG_LEVEL=@0@'.format(...))` 传给 C 代码。
3. 增加一个 `feature` 选项 `zlib`,配合 `dependency('zlib', required : ...)`,并在 `found()` 时定义宏。
4. 用 `-Db_sanitize=address,undefined` 重新配置,故意写一个越界访问,观察测试失败信息。
5. 阅读 `meson introspect build --targets` 的输出,找出可执行文件的输出路径。

---

## 16.13 小结

- Meson = 受限 DSL + Ninja 后端 + 强制 out-of-tree 构建。
- 熟悉六个命令:`setup`、`compile`、`test`、`install`、`configure`、`introspect`。
- 选项系统分两层:**内置选项**(`buildtype`、`b_sanitize`…)和**项目自定义选项**(`meson.options`)。
- `feature` 选项 + `dependency(required: ...)` 是可选依赖的标准写法。
