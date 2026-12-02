# 第 10 章 CMake 语言

> **验证环境**:CMake 3.28.3(Linux)。本章几乎所有例子都用 **脚本模式** `cmake -P 文件.cmake` 运行(10.10 会讲这个模式),所以你可以把代码存成 `.cmake` 文件直接试,不需要编译器。
> 输出里的 `-- ` 前缀是 `message(STATUS ...)` 自动加的。
> **版本号的使用原则**:我只写我亲自用 `cmake --help-command` / `--help-policy` 查到、或在 3.28.3 上实测过的版本号;其余特性的"从哪个版本开始"我**没有逐项查证**,文中不写,需要时请用 `cmake --help-command <命令>` 查看对应的 `versionadded` 标记。

---

## 10.1 语法基础

CMake 的"语言"极其简单:**一个脚本就是一串命令调用**,没有表达式,没有运算符(`if` 的条件除外),所有东西本质上都是**字符串**。

```cmake
命令名(参数1 参数2 ...)
```

### 10.1.1 一个覆盖大部分语法的例子

```cmake
cmake_minimum_required(VERSION 3.16)
# 行注释
#[[ 括号注释,
    可以跨行 ]]
message(STATUS "quoted   arg  keeps   spaces")
message(STATUS unquoted_arg)
message(STATUS [=[bracket arg: "quotes", ${not_expanded}, \n and a;b stay literal]=])
set(NAME world)
message(STATUS "Hello, ${NAME}! tab[\t] backslash[\\] quote[\"] dollar[\$]")
MESSAGE(STATUS "commands are case-insensitive")
message(STATUS "multi
line quoted string")
message(STATUS "a" "b" "c")
message(STATUS "# inside quotes is not a comment")
message(STATUS "HOME=$ENV{HOME}")
message(STATUS "undefined variable expands to empty: [${UNDEFINED_XYZ}]")
```

输出:

```
-- quoted   arg  keeps   spaces
-- unquoted_arg
-- bracket arg: "quotes", ${not_expanded}, \n and a;b stay literal
-- Hello, world! tab[	] backslash[\] quote["] dollar[$]
-- commands are case-insensitive
-- multi
line quoted string
-- abc
-- # inside quotes is not a comment
-- HOME=/root
-- undefined variable expands to empty: []
```

逐条解释:

| 现象 | 规则 |
|------|------|
| `MESSAGE` 大写也行 | **命令名不区分大小写**(但**变量名区分**,惯例命令小写、变量大写) |
| `message(STATUS "a" "b" "c")` 输出 `abc` | `message` 把多个参数**直接拼起来**,没有空格 |
| 引号参数里的 `\t`、`\\`、`\"`、`\$` | 转义序列,分别得到制表符、反斜杠、双引号、美元符 |
| 引号参数可以直接换行 | 换行就是字符串的一部分 |
| 引号里的 `#` | 不是注释 |
| `$ENV{HOME}` | 读环境变量 |
| 未定义的 `${X}` | **展开成空字符串**,不报错(`--warn-uninitialized` 可以抓,见第 9 章 9.6.3) |

### 10.1.2 三种参数

1. **引号参数**(quoted argument):`"..."`。里面的 `${}` 会展开,转义有效,**空格和分号都保留**,**永远是一个参数**。
2. **非引号参数**(unquoted argument):`foo`、`${VAR}`。里面的 `${}` 展开后,结果里的**分号会把它拆成多个参数**(下一节)。
3. **括号参数**(bracket argument):`[[...]]`、`[=[...]=]`。**完全不展开、不转义**,原样保留,适合写正则、含 `$` 的文本。`=` 的个数必须前后一致(可以是 0 个):`[==[ ... ]==]`。

括号注释 `#[[ ... ]]` 和括号参数同形,只是前面多了 `#`。

### 10.1.3 参数怎么数:最容易出错的地方

写一个函数把收到的参数个数打印出来,然后用各种写法调用:

```cmake
function(argc)
  message(STATUS "  ARGC=${ARGC}  ARGV=[${ARGV}]")
endfunction()
set(LIST_VAR a;b;c)
argc(${LIST_VAR})
argc("${LIST_VAR}")
argc(a b c)
argc("a b c")
argc([[a b]] c)
argc(a\;b c)
argc("")
argc()
```

输出(为便于阅读,我把每个调用写在了前面):

| 调用 | `ARGC` | `ARGV` |
|------|--------|--------|
| `argc(${LIST_VAR})` | **3** | `a;b;c` |
| `argc("${LIST_VAR}")` | **1** | `a;b;c` |
| `argc(a b c)` | 3 | `a;b;c` |
| `argc("a b c")` | 1 | `a b c` |
| `argc([[a b]] c)` | 2 | `a b;c` |
| `argc(a\;b c)` | 2 | `a;b;c` |
| `argc("")` | **1** | (空) |
| `argc()` | 0 | (空) |

三个要点:

1. **非引号的 `${LIST_VAR}` 会被分号拆成 3 个参数,引号包起来的就是 1 个参数。** 这是 CMake 里"列表"概念的根源:**列表就是用分号分隔的字符串**。
2. **转义分号 `a\;b` 是一个参数**:`argc(a\;b c)` 的 `ARGC=2`(`a;b` 和 `c`),`argc(a\;b)` 单独调用时 `ARGC=1`(实测)。所以要传一个含分号的参数,用转义分号或引号。`ARGV` 打印出来都是 `a;b`,看不出区别,要看 `ARGC`。
3. **空字符串 `""` 是一个参数**(ARGC=1),不是没有参数(ARGC=0)。

### 10.1.4 嵌套与计算变量名

```cmake
set(NAME world)
set(NAME_VAR NAME)
message(STATUS "nested: ${${NAME_VAR}}")           # 内层先展开:${NAME},再取 ${world}?
set(PREFIX_world pw)
message(STATUS "computed name: ${PREFIX_${NAME}}")
```

输出:

```
-- nested: world
-- computed name: pw
```

`${${NAME_VAR}}`:里面的 `${NAME_VAR}` 先展开成 `NAME`,外层变成 `${NAME}`,值为 `world`。`${PREFIX_${NAME}}`:内层先得到 `PREFIX_world`,于是取到 `pw`。这种"计算变量名"是 CMake 里模拟数组、映射的常用手法。

### 10.1.5 `message()` 的各种模式

```cmake
message("plain, no mode")
message(NOTICE "notice")
message(STATUS "status")
message(VERBOSE "verbose (hidden by default)")
message(WARNING "warning text")
message(AUTHOR_WARNING "author warning")
message(DEPRECATION "deprecation (only if CMAKE_WARN_DEPRECATED)")
message(CHECK_START "Looking for thing")
message(CHECK_PASS "found")
message(SEND_ERROR "send error: processing continues")
message(STATUS "still running after SEND_ERROR")
message(FATAL_ERROR "fatal: stops here")
message(STATUS "never printed")
```

输出:

```
plain, no mode
notice
-- status
CMake Warning at t1b.cmake:8 (message):
  warning text

CMake Warning (dev) at t1b.cmake:9 (message):
  author warning
This warning is for project developers.  Use -Wno-dev to suppress it.

CMake Deprecation Warning at t1b.cmake:10 (message):
  deprecation (only if CMAKE_WARN_DEPRECATED)

-- Looking for thing
-- Looking for thing - found
CMake Error at t1b.cmake:13 (message):
  send error: processing continues

-- still running after SEND_ERROR
CMake Error at t1b.cmake:15 (message):
  fatal: stops here
```

| 模式 | 效果 |
|------|------|
| 无模式 / `NOTICE` | 直接输出,没有 `-- ` 前缀 |
| `STATUS` | 带 `-- ` 前缀的进度信息 |
| `VERBOSE`/`DEBUG`/`TRACE` | 默认隐藏,`--log-level` 打开(第 9 章) |
| `WARNING` | 警告,继续运行 |
| `AUTHOR_WARNING` | 开发者警告,`-Wno-dev` 可关闭 |
| `DEPRECATION` | 实测在我这里**照样打印了**(脚本模式下)。手册说它与 `CMAKE_WARN_DEPRECATED` 有关;我没有进一步研究为什么此处无条件出现,也**没有**验证 `-Wno-deprecated` 能否关闭它(我试过,没有效果,原因没查) |
| `CHECK_START` / `CHECK_PASS` | 成对使用,输出 `Looking for thing` 和 `Looking for thing - found` |
| `SEND_ERROR` | 报错,**但继续运行**,配置结束时失败(不生成) |
| `FATAL_ERROR` | 报错并**立刻停止** |

---

## 10.2 变量与作用域

### 10.2.1 `set` 与 `unset`

```cmake
set(X 1)              # 普通变量
set(X)                # 等价于 unset(X)
unset(X)
set(ENV{FOO} bar)     # 环境变量
unset(ENV{FOO})
set(C val CACHE STRING "说明")   # 缓存变量
unset(C CACHE)
```

### 10.2.2 函数作用域

```cmake
set(X 1)
function(f)
  message(STATUS "in f: X=${X}   (reads the caller's value)")
  set(X 2)
  set(Y local_only)
  set(Z from_f PARENT_SCOPE)
  message(STATUS "in f after set: X=${X}")
endfunction()
f()
message(STATUS "after f: X=${X}  Y=[${Y}]  Z=${Z}")
```

```
-- in f: X=1   (reads the caller's value)
-- in f after set: X=2
-- after f: X=1  Y=[]  Z=from_f
```

规则:

- 函数调用时**得到一份调用者变量的副本**:能读到 `X=1`。
- 函数里 `set` 的只作用于函数自己的作用域:返回后 `X` 还是 1,`Y` 不存在。
- 想"返回值给调用者",用 `set(... PARENT_SCOPE)`:`Z` 传出来了。注意 **`PARENT_SCOPE` 不改变函数里的这个变量**,只改上一层。

### 10.2.3 宏没有自己的作用域

```cmake
macro(m)
  set(X 3)
  set(W from_macro)
endmacro()
m()
message(STATUS "after m: X=${X}  W=${W}")
```

```
-- after m: X=3  W=from_macro
```

宏在**调用者的作用域**里直接执行,所以 `X` 被改成了 3,`W` 也留下了。10.7 详谈函数与宏的区别。

### 10.2.4 目录作用域

`add_subdirectory(sub)` 会为子目录创建一个**新的变量作用域**,它**继承**父目录当时的变量值;子目录里的修改不会回到父目录,除非 `PARENT_SCOPE`。实测(`proj10`):

```cmake
# 顶层
set(PARENT_VAR top)
add_subdirectory(sub)
message(STATUS "PARENT_VAR=${PARENT_VAR}  SUB_LOCAL=[${SUB_LOCAL}]  SUB_EXPORTED=${SUB_EXPORTED}")

# sub/CMakeLists.txt
message(STATUS "PARENT_VAR=${PARENT_VAR} (inherited from top)")
set(PARENT_VAR changed_in_sub)
set(SUB_LOCAL x)
set(SUB_EXPORTED y PARENT_SCOPE)
```

```
--   PARENT_VAR=top (inherited from top)           # 子目录里读到了父的值
--   PARENT_VAR=changed_in_sub                     # (sub/deeper 里读到 sub 的值)
--   PARENT_VAR=top  SUB_LOCAL=[]  SUB_EXPORTED=y  # 回到顶层:PARENT_VAR 没变,SUB_LOCAL 没有,SUB_EXPORTED=y
```

### 10.2.5 普通变量 vs 缓存变量:CMP0126 实验

两者同名时,**普通变量优先**,但 `set(... CACHE ...)` 对同名普通变量的处理受策略 CMP0126 影响(`--help-policy CMP0126` 显示 `versionadded 3.21`)。

```cmake
cmake_minimum_required(VERSION 3.16)
set(C normal)
set(C cached CACHE STRING "doc")
message(STATUS "C=${C}  \$CACHE{C}=$CACHE{C}")
```

- `cmake_minimum_required(VERSION 3.16)`:输出 `C=cached  $CACHE{C}=cached`——**`set(CACHE)` 把同名的普通变量删掉了**(旧行为)。
- 把版本改成 `3.21`:输出 `C=normal  $CACHE{C}=cached`——普通变量保留,两者共存(新行为)。

教训:**不要让同名的普通变量和缓存变量共存**。取缓存变量的专用写法是 `$CACHE{名}`。

接着在 `3.16` 版本的同一脚本里继续实验:

```cmake
unset(C)
message(STATUS "after unset(C): C=${C}")             # 缓存里的值露出来了
set(C override_cache CACHE STRING "doc")
message(STATUS "set(CACHE) w/o FORCE keeps old value: C=${C}")
set(C override_cache CACHE STRING "doc" FORCE)
message(STATUS "with FORCE: C=${C}")
unset(C CACHE)
message(STATUS "after unset(C CACHE): [${C}]")
```

```
-- after unset(C): C=cached
-- set(CACHE) w/o FORCE keeps old value: C=cached
-- with FORCE: C=override_cache
-- after unset(C CACHE): []
```

- `set(... CACHE ...)` **不带 `FORCE`,不会覆盖已有的缓存值**(第 9 章的缓存实验同理);
- 带 `FORCE` 才覆盖;
- 删除缓存条目要写 `unset(C CACHE)`。

### 10.2.6 环境变量

```cmake
set(ENV{MY_ENV} from_cmake)
message(STATUS "ENV: $ENV{MY_ENV}")
execute_process(COMMAND sh -c "echo child process sees MY_ENV=$MY_ENV")
unset(ENV{MY_ENV})
message(STATUS "after unset(ENV): [$ENV{MY_ENV}]")
```

```
-- ENV: from_cmake
child process sees MY_ENV=from_cmake
-- after unset(ENV): []
```

`set(ENV{...})` 只影响**当前 cmake 进程及其子进程**,不会改你的 shell。

### 10.2.7 "定义了"与"为真"是两回事

```cmake
set(EMPTYVAR "")
if(DEFINED EMPTYVAR)
  message(STATUS "DEFINED EMPTYVAR -> true")
endif()
if(EMPTYVAR)
  message(STATUS "if(EMPTYVAR) -> true")
else()
  message(STATUS "if(EMPTYVAR) -> false")
endif()
```

```
-- DEFINED EMPTYVAR -> true
-- if(EMPTYVAR) -> false
```

### 10.2.8 `option()`

```cmake
option(MYFLAG "demo flag" ON)
```

`option(<名> "<说明>" [初值])` 创建一个 `BOOL` 缓存变量;**省略初值时是 `OFF`**(实测:`option(NOINIT "x")` 之后 `NOINIT=OFF`)。与 `set(... CACHE BOOL ...)` 的区别主要在于对已有普通变量的处理,见第 9 章 9.2.2 的 CMP0077 演示:最低版本低于 3.13 时 `option()` 会清掉同名普通变量,3.13 及以上则尊重。

---

## 10.3 常用命令速览:list、string、math、file

### 10.3.1 `list`

```cmake
set(L a b c)
list(APPEND L d e)
list(LENGTH L n)               # APPEND/LENGTH : L=a;b;c;d;e len=5
list(GET L 0 -1 got)           # GET 0 -1      : a;e        (负数下标从末尾数)
list(FIND L c idx)             # FIND c        : 2          (找不到是 -1)
list(INSERT L 1 X)             # INSERT at 1   : a;X;b;c;d;e
list(REMOVE_ITEM L X)
list(REMOVE_AT L 0)            #               : b;c;d;e
list(PREPEND L z)
list(REVERSE L)                #               : e;d;c;b;z
list(SORT L)                   # SORT          : b;c;d;e;z
list(SORT L ORDER DESCENDING)  # SORT DESC     : z;e;d;c;b
list(JOIN L ", " joined)       # JOIN          : z, e, d, c, b
list(TRANSFORM L TOUPPER OUTPUT_VARIABLE UP)       # Z;E;D;C;B  (原列表不变)
list(TRANSFORM L PREPEND "lib" OUTPUT_VARIABLE LIBS)  # libz;libe;libd;libc;libb
list(FILTER L INCLUDE REGEX "^[b-d]$")             # d;c;b
list(POP_BACK L last)          # popped=b rest=d;c
list(SUBLIST UP 1 2 sub)       # E;D
set(D a b a c b)
list(REMOVE_DUPLICATES D)      # a;b;c
```

(行尾注释都是实测输出。)要点:`list(...)` 的大多数子命令是**原地修改**那个变量;`TRANSFORM` 默认也是原地,加 `OUTPUT_VARIABLE` 才不改原列表。**这些子命令各自是哪个版本引入的,我没逐个查证**(用 `cmake --help-command list` 看)。

### 10.3.2 `string`

```cmake
set(S "Hello, CMake World")
string(LENGTH "${S}" n)                       # 18
string(SUBSTRING "${S}" 7 5 r)                # CMake
string(FIND "${S}" "CMake" r)                 # 7
string(REPLACE "World" "Language" r "${S}")   # Hello, CMake Language
string(TOUPPER "${S}" r)                      # HELLO, CMAKE WORLD
string(STRIP "  padded  " r)                  # [padded]
string(APPEND S "!")                          # Hello, CMake World!
string(REGEX MATCH "[A-Z][a-z]+" r "${S}")    # Hello
string(REGEX MATCHALL "[A-Z][a-z]+" r "${S}") # Hello;Make;World
string(REGEX REPLACE "([A-Z])[a-z]+" "<\\1>" r "${S}")  # <H>, C<M> <W>!
string(REPEAT "ab" 3 r)                       # ababab
string(COMPARE EQUAL "a" "a" r)               # 1
string(MAKE_C_IDENTIFIER "my-lib 2.0" r)      # my_lib_2_0
string(JOIN "-" r a b c)                      # a-b-c
string(SHA256 r "abc")                        # ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
string(SUBSTRING "abc" 1 -1 r)                # bc    (长度 -1 = 到末尾)
string(TOLOWER "MiXeD" r)                     # mixed
```

注意:

- **`REGEX MATCH` 只取第一个匹配**,`MATCHALL` 取全部(用分号分隔成列表)。
- 正则替换里的捕获组引用要写 **`\\1`**(引号字符串里 `\\` 转义成一个反斜杠)。
- CMake 的正则是它自己的一套有限语法,不是完整的 PCRE。我只测了上面这些例子。
- `string(FIND ...)` 返回**从 0 开始的下标**,找不到是 -1(后者我没有专门测)。

### 10.3.3 `math`

```cmake
math(EXPR r "(1+2)*3")            # 9
math(EXPR r "17 / 5")             # 3       整数除法
math(EXPR r "17 % 5")             # 2
math(EXPR r "-7 / 2")             # -3      向零取整(不是 -4)
math(EXPR r "1 << 4")             # 16
math(EXPR r "255" OUTPUT_FORMAT HEXADECIMAL)   # 0xff
math(EXPR r "0xFF + 1")           # 256
```

`math(EXPR)` 只做**整数**运算,没有浮点。

### 10.3.4 `file`

```cmake
file(MAKE_DIRECTORY tmp/a/b)
file(WRITE tmp/a/one.txt "line1\n")
file(APPEND tmp/a/one.txt "line2\n")
file(READ tmp/a/one.txt content)        # content = "line1\nline2\n"
file(STRINGS tmp/a/one.txt lines)       # line1;line2   (按行拆成列表)
file(GLOB found "tmp/a/*.txt")          # 绝对路径
file(GLOB_RECURSE all RELATIVE "${CWD}" "${CWD}/tmp/*")   # tmp/a/b/two.c;tmp/a/one.txt
file(SIZE tmp/a/one.txt sz)             # 12
file(COPY tmp/a/one.txt DESTINATION tmp/copy)
file(RELATIVE_PATH rel /x/y/z /x/q)     # ../../q
file(REMOVE_RECURSE tmp)
```

特别说明:`file(GLOB ...)` 在 `CMakeLists.txt` 里收集源文件很方便,但**新增文件后不会自动重新运行 CMake**(CMake 官方文档也提醒这一点)。这条我没有在本章做实验,第 11 章讲 `CONFIGURE_DEPENDS` 时再谈。

### 10.3.5 `cmake_path`(路径处理)

我用 `cmake_minimum_required(VERSION 3.20)` 测试(`cmake --help-command cmake_path` 标注 `versionadded 3.20`):

```cmake
cmake_path(SET p "/a/b/../c/file.tar.gz")
cmake_path(GET p FILENAME v)             # file.tar.gz
cmake_path(GET p STEM v)                 # file            (第一个点之前)
cmake_path(GET p STEM LAST_ONLY v)       # file.tar        (最后一个点之前)
cmake_path(GET p EXTENSION v)            # .tar.gz
cmake_path(GET p EXTENSION LAST_ONLY v)  # .gz
cmake_path(GET p PARENT_PATH v)          # /a/b/../c
cmake_path(GET p ROOT_DIRECTORY v)       # /
cmake_path(NORMAL_PATH p OUTPUT_VARIABLE np)       # /a/c/file.tar.gz   (消掉 ..)
set(q "/x/y")
cmake_path(APPEND q "z" "w.txt")                   # /x/y/z/w.txt
cmake_path(REPLACE_EXTENSION q ".md")              # /x/y/z/w.md
cmake_path(REMOVE_FILENAME q)                      # /x/y/z/
cmake_path(RELATIVE_PATH np BASE_DIRECTORY /a OUTPUT_VARIABLE rel)   # c/file.tar.gz
cmake_path(ABSOLUTE_PATH rel BASE_DIRECTORY /base OUTPUT_VARIABLE abs)  # /base/c/file.tar.gz
cmake_path(IS_ABSOLUTE p r)              # ON
cmake_path(HAS_EXTENSION p r)            # ON
cmake_path(COMPARE "/a/b" EQUAL "/a//b" r)         # ON
cmake_path(CONVERT "/a/b:/c/d" TO_CMAKE_PATH_LIST out NORMALIZE)   # /a/b;/c/d
```

**`STEM` 与 `EXTENSION` 默认是"以第一个点为界",`LAST_ONLY` 才是最后一个点**——和很多人的直觉相反,这是一个典型陷阱。旧命令 `get_filename_component(... NAME_WE)` 也得到 `file`(上面实测)。

---

## 10.4 列表的陷阱

列表 = 分号分隔的字符串,所以:

### 10.4.1 空元素

```cmake
set(E "a;;b")                       # 长度 3
set(E2 a "" b)                      # 长度 3,值 a;;b
set(P "x\;y;z")                     # 长度 2 (转义分号不分割)
set(Q [[a;b]])                      # 括号参数里的分号仍然分割:长度 2
set(EMPTY "")                       # 空字符串 → 长度 0 (空列表!)
list(APPEND EMPTY "")               # 向空列表追加 "" → 长度仍是 0
set(M a b)
list(APPEND M "")                   # 长度 3,值 [a;b;]
```

全部为实测。要点:**空字符串变量的 `list(LENGTH)` 是 0**;但在一个非空列表末尾追加 `""` 会得到一个结尾的空元素。

### 10.4.2 不存在嵌套列表

```cmake
set(A1 "1;2")
set(OUT "${A1}" "3;4")
list(LENGTH OUT n)       # 4,不是 2
```

"列表的列表"会被拍平。需要二维结构时,常用做法是分号以外的分隔符(例如 `|` 或 `,`),再用 `string(REPLACE)` 转换——这只是常见做法,我没有专门实验。

### 10.4.3 含空格的元素

```cmake
set(PATHS "/with space/a" "/b")
foreach(p IN LISTS PATHS)        # [/with space/a]  [/b]
foreach(p ${PATHS})              # 同样 [/with space/a]  [/b]
foreach(p "${L}")                # 引号包起来:整个当成一个元素 [a;b;c]
```

元素里有空格本身没问题(分隔的是分号);**真正的陷阱是引号**:`"${L}"` 会把整个列表压成一个参数。

### 10.4.4 "编译选项"该是字符串还是列表

```cmake
set(CMAKE_CXX_FLAGS "-Wall;-Wextra")        # 错:这是列表,传给编译器会变成 -Wall;-Wextra
list(JOIN CMAKE_CXX_FLAGS " " CMAKE_CXX_FLAGS)   # 变成 "-Wall -Wextra"
```

`CMAKE_CXX_FLAGS` 这类变量是**一个以空格分隔的字符串**,不是列表(上面第一行展开后得到 `-Wall;-Wextra`,实测输出)。用 `list(JOIN)` 或 `string(REPLACE ";" " " ...)` 转换。

### 10.4.5 用 `string(REPLACE)` 做 join

```cmake
string(REPLACE ";" ", " joined "${L}")   # a, b, c
```

---

## 10.5 控制流

### 10.5.1 `if`

```cmake
set(A 5)
set(S "hello")
if(A GREATER 3 AND NOT A GREATER 10)       # 3 < A <= 10
if(S STREQUAL "hello")                     # 字符串比较
if(S MATCHES "^h(.*)o$")                   # 正则;捕获组在 CMAKE_MATCH_1 里,值为 ell
if(1.10.0 VERSION_GREATER 1.2)             # 按版本号逐段比较 → 真
if("1.10" STRGREATER "1.2")                # 按字符串比较 → 假
if("b" IN_LIST L)
if(EXISTS ${CMAKE_CURRENT_LIST_FILE})
if(IS_DIRECTORY /tmp)
if(COMMAND message AND NOT COMMAND no_such_cmd)
if(DEFINED ENV{HOME})
```

(以上全部为实测,结果均符合注释;`STRGREATER` 比较 `1.10` 和 `1.2` 得到"不大于",因为它按字符比较,`1` 与 `2` 比出的结果是 1.2 更大。)

`elseif` / `else` / `endif` 的用法与其他语言类似,这里 `MODE` 为 `release` 时匹配了 `elseif(MODE STREQUAL release)`。

### 10.5.2 `if` 里的真假判断

`if(<变量>)` 的真假规则(用 `foreach` 对每个值实测):

| 值 | 结果 |
|----|------|
| `0`、`OFF`、`NO`、`FALSE`、`N`、`IGNORE`、`NOTFOUND`、`foo-NOTFOUND`(以 `-NOTFOUND` 结尾)、空字符串 | **假** |
| `1`、`ON`、`YES`、`TRUE`、`Y`、其它任意非空字符串(如 `abc`)、`2`、`-1` | **真** |

(手册说这些常量不区分大小写——**这一点我没有测**,上表是用大写值测的。)注意 `-1` 是真,`abc` 也是真。

### 10.5.3 `if` 里的自动解引用——一个著名陷阱

`if()` 的参数如果是**一个已定义变量的名字**,会被自动当作变量取值,即使你没写 `${}`:

```cmake
set(X "Y")
if(X STREQUAL Y)       # Y 没定义 → 当作字面 "Y" → 真
set(Y "other")
if(X STREQUAL Y)       # Y 已定义,值为 other → 比较 "Y" 和 "other" → 假!
if(X STREQUAL "Y")     # 带引号:永远是字面 "Y" → 真
```

实测输出:前一个"true",第二个 **false**("unquoted Y was dereferenced"),带引号的 true。

结论:**`if` 里要比较字面字符串,就加引号**。这和策略 CMP0054 有关(`--help-policy CMP0054` 可以看细节),**我没有单独验证版本边界**。

### 10.5.4 `foreach`

```cmake
foreach(i RANGE 3)            # 0 1 2 3   (含 3)
foreach(i RANGE 1 10 4)       # 1 5 9     (起点 终点 步长)
foreach(f IN ITEMS x y)       # x y
set(LA 1 2 3)
set(LB a b)
foreach(n c IN ZIP_LISTS LA LB)       # (1,a) (2,b) (3,<空>)
foreach(i IN LISTS LA LB ITEMS tail)  # 1 2 3 a b tail
```

要点:

- `RANGE 3` 是 **0 到 3 共 4 个值**(和 Python 的 `range(3)` 不同);
- `ZIP_LISTS` 对齐两个列表,短的补空(上面第三轮 `c=[]`);
- `IN LISTS` 参数写**变量名**,不是展开后的值;
- 可以混用 `LISTS` 和 `ITEMS`。

### 10.5.5 `while`、`break`、`continue`

```cmake
set(i 0)
while(i LESS 6)
  math(EXPR i "${i}+1")
  if(i EQUAL 2)
    continue()
  endif()
  if(i EQUAL 5)
    break()
  endif()
  message(STATUS "while i=${i}")
endwhile()
message(STATUS "after loop i=${i}")
```

```
-- while i=1
-- while i=3
-- while i=4
-- after loop i=5
```

`i=2` 被 `continue` 跳过,`i=5` 触发 `break`。

---

## 10.6 `${}` 与生成器表达式 `$<>`

这是 CMake 里**最容易混淆的一对**:

| | `${VAR}` | `$<...>` |
|---|---|---|
| 何时求值 | **配置阶段**(CMake 读 CMakeLists.txt 时) | **生成阶段**(生成构建文件时),甚至更晚 |
| 能做什么 | 普通变量展开 | 依赖构建配置、目标属性等,配置阶段还不知道的信息 |

最典型的例子是**构建配置**(`Debug`/`Release`):在多配置生成器里,配置阶段**还不知道**用户将来构建哪个配置,所以不能用 `if(CMAKE_BUILD_TYPE STREQUAL Debug)`,要用 `$<CONFIG>`。

### 10.6.1 实验

```cmake
cmake_minimum_required(VERSION 3.16)
project(g LANGUAGES C)
add_executable(app main.c)

set(MSG "configure-time")
message(STATUS "genex is NOT expanded by message(): $<CONFIG>")
if("$<CONFIG>" STREQUAL "Debug")
  message(STATUS "never: if() sees the literal text $<CONFIG>")
else()
  message(STATUS "if(\"$<CONFIG>\" STREQUAL \"Debug\") is false at configure time")
endif()

file(GENERATE OUTPUT ${CMAKE_BINARY_DIR}/out-$<CONFIG>.txt
     CONTENT "config=$<CONFIG> msg=${MSG} file=$<TARGET_FILE_NAME:app> dbg=[$<$<CONFIG:Debug>:-DDEBUG>] if=$<IF:$<CONFIG:Release>,rel,notrel> bool=$<BOOL:${MSG}>\n")

target_compile_definitions(app PRIVATE
  $<$<CONFIG:Debug>:DEBUG_BUILD>
  $<IF:$<CONFIG:Release>,RELEASE_BUILD,OTHER_BUILD>)

add_custom_command(TARGET app POST_BUILD
  COMMAND ${CMAKE_COMMAND} -E echo "post-build: $<TARGET_FILE_NAME:app> built as $<CONFIG>")
```

**配置阶段的输出**:

```
-- genex is NOT expanded by message(): $<CONFIG>
-- if("$<CONFIG>" STREQUAL "Debug") is false at configure time
```

`message()` 和 `if()` 看到的是**字面文本** `$<CONFIG>`,永远不会等于 `Debug`。生成器表达式**不能**用在 `if()` 里做判断。

**单配置(`-DCMAKE_BUILD_TYPE=Debug`)的结果**:`file(GENERATE)` 写出的 `out-Debug.txt` 内容是:

```
config=Debug msg=configure-time file=app dbg=[-DDEBUG] if=notrel bool=1
```

编译命令里有 `-DDEBUG_BUILD -DOTHER_BUILD`,`POST_BUILD` 输出 `post-build: app built as Debug`。

**多配置(`Ninja Multi-Config`)**:同一份 CMakeLists 生成三个文件 `out-Debug.txt`、`out-Release.txt`、`out-RelWithDebInfo.txt`,`out-Release.txt` 内容:

```
config=Release msg=configure-time file=app dbg=[] if=rel bool=1
```

`cmake --build ... --config Release` 的编译命令里有 `-DRELEASE_BUILD`,并打印 `post-build: app built as Release`。

### 10.6.2 常见写法的含义

| 写法 | 含义 |
|------|------|
| `$<CONFIG>` | 当前构建配置的名字 |
| `$<CONFIG:Debug>` | 当前配置是 Debug 则为 `1`,否则 `0` |
| `$<1:foo>` / `$<0:foo>` | 条件为 1 展开成 `foo`,为 0 展开成空 |
| `$<$<CONFIG:Debug>:-DDEBUG>` | 上面两个嵌套:**仅 Debug 时**展开成 `-DDEBUG` |
| `$<IF:cond,a,b>` | 条件为真取 a,否则取 b |
| `$<BOOL:string>` | 把字符串按 `if` 的真假规则转成 `0/1` |
| `$<TARGET_FILE_NAME:app>` | 目标 `app` 产出文件的文件名 |

可以出现生成器表达式的地方(从上面的例子看):目标属性相关命令(`target_compile_definitions`)、`add_custom_command` 的参数、`file(GENERATE)`。**哪些命令支持、哪些不支持**,以官方手册(`cmake-generator-expressions`)为准,我没有逐个命令验证。

---

## 10.7 函数与宏

### 10.7.1 定义与参数变量

```cmake
function(f a b)
  message(STATUS "f: a=${a} b=${b} ARGC=${ARGC} ARGV=[${ARGV}] ARGN=[${ARGN}] ARGV2=${ARGV2}")
endfunction()
f(1 2 3 4)

macro(m a b)
  message(STATUS "m: a=${a} b=${b} ARGC=${ARGC} ARGV=[${ARGV}] ARGN=[${ARGN}]")
endmacro()
m(1 2 3 4)
```

```
-- f: a=1 b=2 ARGC=4 ARGV=[1;2;3;4] ARGN=[3;4] ARGV2=3
-- m: a=1 b=2 ARGC=4 ARGV=[1;2;3;4] ARGN=[3;4]
```

- 命名参数 `a`、`b` 之外的**多余参数**在 `ARGN` 里;`ARGV` 是全部参数;`ARGC` 是个数;`ARGV0`、`ARGV1`... 是第 N 个。
- 调用时命令名不区分大小写,函数名也一样。

### 10.7.2 三个本质区别

| | 函数 `function` | 宏 `macro` |
|---|---|---|
| 作用域 | **有自己的作用域**(10.2.2) | **没有**,在调用者作用域里执行(10.2.3) |
| 参数 | 真正的变量 | **文本替换** |
| `return()` | 只从函数本身返回 | 从**调用者**返回 |

**宏参数是文本替换,不是变量。** 实测:

```cmake
function(ftest x)
  if(x)    # x 是真正的变量,值 TRUE
    ...
macro(mtest x)
  if(x)    # 这里的 x 是字面名字,没有被替换(只有 ${x} 才会替换)
    ...
ftest(TRUE)    # function: if(x) -> true
mtest(TRUE)    # macro:    if(x) -> false
```

宏里 `if(x)` 的 `x` 不会被换成 `TRUE`(替换只发生在 `${x}` 形式),于是 `x` 作为变量名查不到,得到假。想在宏里读参数就写 `${x}`,但要小心参数值里含特殊字符时被文本替换带来的副作用。

**`return()` 在宏里返回的是外层调用者:**

```cmake
macro(mret)
  return()
endmacro()
function(caller)
  mret()
  message(STATUS "caller: after mret()  (NOT reached)")
endfunction()
caller()
message(STATUS "top level continues after caller()")
```

输出里**没有** "caller: after mret()" 那一行,只有 `top level continues after caller()`——宏里的 `return()` 让 `caller` 函数提前返回了。

**经验:优先用函数;只有明确需要"在调用者作用域里直接改东西"时才用宏。**

### 10.7.3 `return(PROPAGATE ...)`

函数要把多个值传回调用者,以前只能一个个 `set(... PARENT_SCOPE)`。新版本提供 `return(PROPAGATE <变量>...)`。我实测:

```cmake
function(g)
  set(R result)
  return(PROPAGATE R)
endfunction()
g()
message(STATUS "PROPAGATE: R=${R}")
```

- `cmake_minimum_required(VERSION 3.16)`:`PROPAGATE: R=`(**空**),并出现 CMP0140 的警告(`The return() command checks its arguments`);
- `cmake_minimum_required(VERSION 3.25)`:`R=result`,正常工作。

也就是说它要求最低版本 ≥ 3.25 才生效(`--help-command return` 标注 `versionadded 3.25`)。**只写了 `3.16` 却用了 `PROPAGATE`,结果是悄悄不起作用。**

### 10.7.4 `cmake_parse_arguments`:写自己的"命令"

CMake 的命令都有 `NAME 值 SOURCES a b c` 这种关键字风格的参数。自己的函数用 `cmake_parse_arguments` 解析:

```cmake
function(my_target name)
  cmake_parse_arguments(PARSE_ARGV 1 ARG "VERBOSE;QUIET" "OUTPUT;STD" "SOURCES;LIBS")
  message(STATUS "name=${name}")
  message(STATUS "  VERBOSE=${ARG_VERBOSE} QUIET=${ARG_QUIET} OUTPUT=[${ARG_OUTPUT}] STD=[${ARG_STD}]")
  message(STATUS "  SOURCES=[${ARG_SOURCES}] LIBS=[${ARG_LIBS}]")
  message(STATUS "  UNPARSED=[${ARG_UNPARSED_ARGUMENTS}] KEYWORDS_MISSING_VALUES=[${ARG_KEYWORDS_MISSING_VALUES}]")
endfunction()
my_target(foo VERBOSE OUTPUT out.txt SOURCES a.c b.c LIBS m extra)
my_target(foo SOURCES a.c OUTPUT)
my_target(foo stray VERBOSE)
```

三个关键字列表依次是:**布尔选项**(出现与否)、**单值关键字**、**多值关键字**。输出:

```
-- name=foo
--   VERBOSE=TRUE QUIET=FALSE OUTPUT=[out.txt] STD=[]
--   SOURCES=[a.c;b.c] LIBS=[m;extra]
--   UNPARSED=[] KEYWORDS_MISSING_VALUES=[]
-- name=foo
--   VERBOSE=FALSE QUIET=FALSE OUTPUT=[] STD=[]
--   SOURCES=[a.c] LIBS=[]
--   UNPARSED=[] KEYWORDS_MISSING_VALUES=[OUTPUT]
-- name=foo
--   VERBOSE=TRUE QUIET=FALSE OUTPUT=[] STD=[]
--   SOURCES=[] LIBS=[]
--   UNPARSED=[stray] KEYWORDS_MISSING_VALUES=[]
```

读法:

- 第一次:`LIBS m extra`——多值关键字吃掉后面所有参数,**直到下一个关键字**,所以 `extra` 归了 `LIBS`;
- 第二次:`OUTPUT` 后面没有值,它被记入 `KEYWORDS_MISSING_VALUES`;
- 第三次:不属于任何关键字的 `stray` 进了 `UNPARSED_ARGUMENTS`。

结果变量都带前缀 `ARG_`(第一个参数之后的那个名字决定前缀)。

`PARSE_ARGV <N>` 形式直接从函数的 `ARGV` 第 N 个开始解析,**只能在函数里用**。在宏里要用传统形式并传入 `${ARGN}`:

```cmake
macro(old_style)
  cmake_parse_arguments(P "FLAG" "ONE" "MULTI" ${ARGN})
  message(STATUS "old_style: FLAG=${P_FLAG} ONE=${P_ONE} MULTI=[${P_MULTI}]")
endmacro()
old_style(FLAG ONE 1 MULTI x y)
```

输出 `old_style: FLAG=TRUE ONE=1 MULTI=[x;y]`。

(`cmake_parse_arguments` 作为命令本身以及 `PARSE_ARGV` 形式各是哪个版本加的,我没有逐个确认。)

---

## 10.8 包含与模块:`include`、`include_guard`、`add_subdirectory`、`find_package`

### 10.8.1 实验工程

```
proj10/
├── CMakeLists.txt
├── cmake/helpers.cmake
└── sub/
    ├── CMakeLists.txt
    └── deeper/CMakeLists.txt
```

`cmake/helpers.cmake`:

```cmake
include_guard(GLOBAL)
message(STATUS "[helpers.cmake] loaded once.  LIST_DIR=${CMAKE_CURRENT_LIST_DIR}  CURRENT_SOURCE_DIR=${CMAKE_CURRENT_SOURCE_DIR}")
function(helper_hello)
  message(STATUS "[helper_hello] CMAKE_CURRENT_LIST_DIR at call time = ${CMAKE_CURRENT_LIST_DIR}")
endfunction()
```

顶层 `CMakeLists.txt`(节选):

```cmake
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_LIST_DIR}/cmake")
include(helpers)
include(helpers)
include(no_such_file OPTIONAL RESULT_VARIABLE inc_result)
message(STATUS "include(OPTIONAL) of a missing file: RESULT_VARIABLE=${inc_result}")
```

### 10.8.2 `include` 与 `include_guard`

`include(helpers)` 没写扩展名和路径:CMake 到 `CMAKE_MODULE_PATH` 里找 `helpers.cmake`(也会在 CMake 自带的模块目录里找)。实测:

- 调用了两次 `include(helpers)`,而 `[helpers.cmake] loaded once.` **只打印一次**——因为文件第一行是 `include_guard(GLOBAL)`(`--help-command include_guard` 标注 `versionadded 3.10`)。`GLOBAL` 表示整个构建树只处理一次,不加参数(或 `DIRECTORY`)是按目录范围。
- `include(no_such_file OPTIONAL RESULT_VARIABLE inc_result)`:找不到文件时**不报错**,`inc_result` 是 `NOTFOUND`。不写 `OPTIONAL`,找不到就是错误。

`include()` 的效果和 Makefile 的 `include` 类似:**文件内容在当前作用域里被执行**,所以里面定义的函数、变量立即可用。

### 10.8.3 `add_subdirectory`

和 `include` 不同:**进入子目录执行它的 `CMakeLists.txt`,并创建新的作用域**(10.2.4)。我的 `sub/CMakeLists.txt` 里自己又调用了 `project(sub ...)`,这时目录变量的值变成了:

| 变量 | 在顶层 | 在 `sub`(有 `project()`) | 在 `sub/deeper`(没有 `project()`) |
|------|--------|------|------|
| `CMAKE_SOURCE_DIR` | `.../proj10` | `.../proj10`(**不变**) | 同左 |
| `PROJECT_SOURCE_DIR` | `.../proj10` | `.../proj10/sub` | `.../proj10/sub`(沿用最近的 `project()`) |
| `CMAKE_CURRENT_SOURCE_DIR` | `.../proj10` | `.../proj10/sub` | `.../proj10/sub/deeper` |
| `CMAKE_BINARY_DIR` | `/tmp/pj` | `/tmp/pj` | 同左 |
| `PROJECT_BINARY_DIR` | `/tmp/pj` | `/tmp/pj/sub` | (沿用 sub) |
| `CMAKE_CURRENT_BINARY_DIR` | `/tmp/pj` | `/tmp/pj/sub` | `/tmp/pj/sub/deeper` |
| `PROJECT_NAME` | `top` | `sub` | `sub` |
| `CMAKE_PROJECT_NAME` | `top` | `top`(**始终是最顶层的工程名**) | `top` |

(`.../` 代表我的测试目录前缀。)总结:

- `CMAKE_SOURCE_DIR`/`CMAKE_BINARY_DIR`:**最顶层**的源码/构建目录,不随子目录改变;
- `PROJECT_SOURCE_DIR`:最近一次 `project()` 所在目录;
- `CMAKE_CURRENT_SOURCE_DIR`:**当前正在处理的 CMakeLists.txt 所在目录**;
- 如果你写的是会被别人 `add_subdirectory` 的子工程,**别用 `CMAKE_SOURCE_DIR`**——它指向别人的顶层。

回到作用域:顶层 `set(PARENT_VAR top)` 之后,子目录里读到了 `top`,子目录改成 `changed_in_sub` 后回到顶层仍是 `top`(10.2.4)。

### 10.8.4 `CMAKE_CURRENT_LIST_DIR` 是"调用时"还是"定义时"

`helpers.cmake` 里的 `helper_hello()` 函数打印 `CMAKE_CURRENT_LIST_DIR`。我在 `sub/CMakeLists.txt` 里调用它,输出:

```
[helper_hello] CMAKE_CURRENT_LIST_DIR at call time = .../proj10/sub
```

**是调用者所在文件的目录**,不是 `helpers.cmake` 所在的 `cmake/` 目录。这是因为 `CMAKE_CURRENT_LIST_DIR` 是随"当前正在被执行的列表文件"变化的变量,而函数体是在调用时才执行的。所以:**想在函数里引用本模块旁边的资源文件,要在文件顶层(函数外)把 `CMAKE_CURRENT_LIST_DIR` 存到别的变量里**(这是我基于上面实测得出的推论,模块加载时那行 `LIST_DIR=` 确实指向 `cmake/` 目录)。

### 10.8.5 `find_package`

```cmake
find_package(Threads REQUIRED)
message(STATUS "Threads_FOUND=${Threads_FOUND}  CMAKE_THREAD_LIBS_INIT=[${CMAKE_THREAD_LIBS_INIT}]")
if(TARGET Threads::Threads)
  message(STATUS "imported target Threads::Threads exists")
endif()
find_package(NoSuchPkg QUIET)
message(STATUS "NoSuchPkg_FOUND=[${NoSuchPkg_FOUND}]")
```

```
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Success
-- Found Threads: TRUE
-- Threads_FOUND=TRUE  CMAKE_THREAD_LIBS_INIT=[]
-- imported target Threads::Threads exists
-- NoSuchPkg_FOUND=[0]
```

- `find_package(Threads REQUIRED)` 找到后设置 `Threads_FOUND`,并创建**导入目标**(imported target)`Threads::Threads`——现代 CMake 链接库的推荐方式(第 11 章详解)。这台机器 glibc 自带 pthread,所以 `CMAKE_THREAD_LIBS_INIT` 是空。
- `QUIET` 找不到时不报错也不输出,只是 `NoSuchPkg_FOUND` 为假(这里打印出来是 `0`)。
- 加 `REQUIRED` 找不到,**会报错并停止**。实测报错的开头是:

  ```
  CMake Error at CMakeLists.txt:42 (find_package):
    By not providing "FindNoSuchPkg.cmake" in CMAKE_MODULE_PATH this project
    has asked CMake to find a package configuration file provided by
    "NoSuchPkg", but CMake did not find one.

    Could not find a package configuration file provided by "NoSuchPkg" with
    any of the following names:

      NoSuchPkgConfig.cmake
  ```

  这段报错同时透露了 `find_package` 的两种模式:先找 **`Find<名>.cmake`**(模块模式,CMake 自带或放在 `CMAKE_MODULE_PATH`),找不到再找 **`<名>Config.cmake`**(配置模式,由库自己安装)。报错里列的是配置模式搜索的文件名(我只截了前几行)。

---

## 10.9 常用内置变量

下面是我在 `proj10` 里实际打印出的值(Linux x86_64 + gcc 13.3 + Makefile 生成器):

**目录与工程**:

| 变量 | 含义 | 实测值 |
|------|------|-------|
| `PROJECT_NAME` | 最近一次 `project()` 的名字 | `top` |
| `CMAKE_PROJECT_NAME` | 最顶层的工程名 | `top` |
| `PROJECT_VERSION`、`PROJECT_VERSION_MAJOR` | 版本 | `2.0.1`、`2` |
| `top_VERSION_MINOR` | `<工程名>_VERSION_MINOR` | `0` |
| `top_SOURCE_DIR` | `<工程名>_SOURCE_DIR` | 同 `PROJECT_SOURCE_DIR` |
| `CMAKE_CURRENT_LIST_FILE` | 当前正在处理的文件的完整路径 | 例如 `.../proj10/CMakeLists.txt` |
| `CMAKE_CURRENT_LIST_LINE` | 当前行号(在 `t1` 实验里读到了准确的行号) | |

**系统与工具链**:

| 变量 | 实测值 |
|------|-------|
| `CMAKE_VERSION` | `3.28.3` |
| `CMAKE_SYSTEM_NAME` | `Linux` |
| `CMAKE_SYSTEM_PROCESSOR` | `x86_64` |
| `CMAKE_HOST_SYSTEM_NAME` | `Linux` |
| `CMAKE_SIZEOF_VOID_P` | `8` |
| `CMAKE_GENERATOR` | `Unix Makefiles` |
| `CMAKE_C_COMPILER` | `/usr/bin/cc` |
| `CMAKE_C_COMPILER_ID` | `GNU` |
| `CMAKE_C_COMPILER_VERSION` | `13.3.0` |
| `CMAKE_INSTALL_PREFIX` | `/usr/local` |
| `CMAKE_COMMAND` | `/usr/bin/cmake` |
| `UNIX` | `1` |
| `WIN32`、`APPLE`、`MSVC` | (空) |
| `CMAKE_BUILD_TYPE` | (空:没设,见第 9 章) |
| `CMAKE_CONFIGURATION_TYPES` | (空:单配置生成器) |
| `CMAKE_C_STANDARD` | (空:没设) |

要点:

- `UNIX`、`WIN32`、`APPLE`、`MSVC` 是平台/编译器判断用的布尔变量;**用它们写平台判断,比比较 `CMAKE_SYSTEM_NAME` 简洁**。我只在 Linux 上测,其他平台上的值我没验证。
- 脚本模式里 `CMAKE_SYSTEM_NAME` 是**空的**(实测:`CMAKE_SYSTEM_NAME=`),而 `CMAKE_HOST_SYSTEM_NAME=Linux` 有值。在脚本里判断系统请用 `CMAKE_HOST_SYSTEM_NAME` 或 `UNIX`/`WIN32`。
- 想知道某个变量的含义,`cmake --help-variable <名>`。

---

## 10.10 脚本模式 `cmake -P`

整章实验用的就是它:

```
cmake -P script.cmake
cmake -DNAME=bob -P script.cmake -- a b
```

脚本模式下:

- **没有构建系统、没有编译器探测**(`CMAKE_C_COMPILER` 是空);
- **不能使用构建目标相关命令**,比如 `add_executable` 会直接报错:

  ```
  CMake Error at t8.cmake:19 (add_executable):
    add_executable command is not scriptable
  ```
- 可以用 `-D变量=值` 预置变量(**必须写在 `-P` 之前**):`-DNAME=bob` 之后脚本里 `${NAME}` 就是 `bob`(实测)。

实测的变量:

```
CMAKE_SCRIPT_MODE_FILE=.../t8.cmake        # 脚本自己的路径
CMAKE_ARGC=3                               # 命令行参数个数
CMAKE_ARGV0 = cmake
CMAKE_ARGV1 = -P
CMAKE_ARGV2 = t8.cmake
```

带参数运行 `cmake -DNAME=bob -P t8.cmake -- a b` 时,`CMAKE_ARGC=7`,`CMAKE_ARGV1..6` 依次是 `-DNAME=bob`、`-P`、`t8.cmake`、`--`、`a`、`b`。也就是说**传给脚本的自定义参数要从命令行里自己数着取**(在 `--` 之后)。

脚本模式下的"主程序"惯用法:

```cmake
if(CMAKE_SCRIPT_MODE_FILE STREQUAL CMAKE_CURRENT_LIST_FILE)
  message(STATUS "running as a script (not include()d)")
endif()
```

(实测:直接运行时条件为真。被别的文件 `include` 时,`CMAKE_CURRENT_LIST_FILE` 是被包含文件自己的路径,条件应为假——**这半句是我从变量含义推出来的,没有专门实验**。)

脚本模式常用在:构建过程中的辅助步骤(`add_custom_command` 里 `COMMAND ${CMAKE_COMMAND} -P xxx.cmake`)、生成文件、安装脚本。

---

## 10.11 小结

| 主题 | 要点 |
|------|------|
| 语法 | 一切是命令调用;三种参数;**非引号展开会被分号拆分**;`""` 是一个参数 |
| 变量 | 函数/目录有作用域,宏没有;`PARENT_SCOPE`;普通变量遮盖缓存变量;`set(CACHE)` 无 `FORCE` 不覆盖 |
| 列表 | 分号分隔的字符串;不能嵌套;空串长度 0;`"${L}"` 压成一个参数 |
| 控制流 | `if` 的真假规则;**`if` 里未加引号的名字会被当变量**;`foreach RANGE n` 含 n |
| `${}` vs `$<>` | 配置阶段 vs 生成阶段;**genex 不能用在 `if()` 里** |
| 函数 vs 宏 | 作用域、参数是变量还是文本、`return` 返回到哪;用 `cmake_parse_arguments` 解析关键字参数 |
| 模块 | `include`/`include_guard`/`add_subdirectory`/`find_package`;`CMAKE_SOURCE_DIR` vs `PROJECT_SOURCE_DIR` vs `CMAKE_CURRENT_SOURCE_DIR` |
| 脚本模式 | `cmake -P`,可以拿来做实验和辅助脚本;没有构建命令 |

### 练习

1. 重现 10.1.3 的参数计数表,再加两个调用:`argc(a;b)` 和 `argc("a;b")`,先预测 `ARGC` 再运行验证。
2. 用 `cmake -P` 写一个脚本:读取一个文本文件,按行拆分成列表,用 `foreach` + `string(REGEX MATCH)` 筛出含数字的行。
3. 把 10.2.5 里 CMP0126 的实验分别在 `3.16`、`3.21` 下运行,验证输出差异。
4. 写一个函数 `add_greeting(<name> [LOUD] [TIMES n])`,用 `cmake_parse_arguments` 解析并打印。对缺少值、多余参数的情况分别跑一遍。
5. 做一个两层 `add_subdirectory` 的工程,在每层打印 `CMAKE_SOURCE_DIR`、`PROJECT_SOURCE_DIR`、`CMAKE_CURRENT_SOURCE_DIR`,并对照 10.8.3 的表。
6. 修改 10.6.1 的例子,在 `add_executable` 后面再加一个只在 `Release` 下出现的编译选项,在两种生成器上验证。

---

**Sources:**

- 本机 `cmake --help-command`、`--help-variable`、`--help-policy` 输出(CMake 3.28.3):`add_subdirectory`、`cmake_path`、`foreach`、`include_guard`、`return`、`list`、CMP0077、CMP0126、CMP0140 等
- [CMake 4.0 Release Notes](https://cmake.org/cmake/help/latest/release/4.0.html)(仅用于第 9 章的最低版本变化)
