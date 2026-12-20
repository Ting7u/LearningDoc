
> 本章目标:掌握 Makefile 的基本语法与运行方式,理解"规则三要素"、伪目标、增量构建原理、命令前缀、注释续行,以及"每行命令一个独立 shell"这一关键特性。本章结束时,你应能为小型 C 项目写出可用的 Makefile。
>
> 本教程以 *GNU Make* 为准(`make --version` 查看,建议 4.x;macOS 自带的是 3.81,较旧,可 `brew install make` 得到 `gmake`)。

---
## 1 规则三要素:目标、依赖、命令
你先记住一个核心思想：

> Makefile 不是简单地按照顺序执行命令，而是通过「目标、依赖、命令」建立一张依赖关系图，然后 make 根据这张图决定哪些命令需要执行。
### 1.1 规则的三个组成部分 
先看一条最简单的规则：
```Makefile
app: main.o mathutils.o
	gcc main.o mathutils.o -o app
```

它包含三个部分：

| 部分  | 内容                   | 含义           |
| :-- | :------------------- | :----------- |
| 目标  | `app`                | 最终要生成的文件     |
| 依赖  | `main.o mathutils.o` | 生成 app 需要的文件 |
| 命令  | `gcc ...`            | 实际执行的编译命令    |
可以把它理解成一个生产过程：
![[Pasted image 20261216154705.png]]
这里需要特别注意：*依赖不等于命令的参数。*

依赖告诉 make：
- 哪些文件影响目标。
- 哪些文件需要先准备好。
- 哪些文件发生变化后，目标可能需要重新生成。

命令才是真正告诉 make 怎么生成目标。
#### 1.1.1 为什么命令必须使用 Tab 缩进？
例如：
```Makefile
app: main.o
	gcc main.o -o app
```

这里第二行开头必须是真正的 Tab 字符。

为什么？

因为 Makefile 有两种不同的行：
```Makefile
app: main.o           # 规则定义行

	gcc main.o -o app  # 命令行
```

make 需要区分：
- 这是在定义一条规则？
- 还是在定义这条规则要执行的命令？

GNU Make 默认使用 Tab 作为命令行的标识。

如果写成空格：
```Makefile
app: main.o
    gcc main.o -o app
```

make 就无法按照默认语法识别命令行，因此报错：
```
Makefile:2: *** missing separator. Stop.
```

可以用下面的命令查看：
```bash
cat -A Makefile
```

例如：
```
app: main.o$
^Igcc main.o -o app$
```

其中：
- `^I`：Tab。
- `$`：行结束标记。

这里有一个容易混淆的地方：*Tab 是 Makefile 语法的一部分，不只是为了代码排版好看。*
#### 1.1.2 一条规则到底是什么意思？
看这个例子：

```Makefile
main.o: src/main.c include/mathutils.h
	gcc -Iinclude -c src/main.c -o main.o
```

我们把它拆成两部分。
##### 1.1.2.1 依赖关系
```Makefile
main.o: src/main.c include/mathutils.h
```

意思是：
`main.o` 依赖于：
1. `src/main.c`
2. `include/mathutils.h`
![[Pasted image 20261216155101.png]]
这表示：只要源文件或者头文件发生变化，`main.o` 就可能需要重新编译。

##### 1.1.2.2 make 如何判断是否需要执行命令？
假设现在有三个文件：

| 文件                    | 修改时间  |
| :-------------------- | :---- |
| `src/main.c`          | 10:00 |
| `include/mathutils.h` | 10:10 |
| `main.o`              | 10:05 |

make 检查：
- `main.o` 是否存在？
- `main.o` 是否比所有依赖都新？

显然，`mathutils.h` 比 `main.o` 更新。

所以需要重新执行：
```bash
gcc -Iinclude -c src/main.c -o main.o
```

再看另一种情况：

|文件|修改时间|
|---|---|
|`src/main.c`|10:00|
|`include/mathutils.h`|10:05|
|`main.o`|10:10|

这次 `main.o` 比所有依赖都新。

因此 make 认为它不需要重新生成，可以跳过命令。

还有一种情况：`main.o` 根本不存在。

即使所有依赖都存在，也必须执行命令生成它。

记住判断逻辑：
![[Pasted image 20261216155253.png]]
这里说的是普通文件目标的基本时间戳判断，后面还会遇到伪目标等特殊情况。
#### 1.1.3 一个目标为什么可以有多条规则？
看下面的例子：
```Makefile
main.o: src/main.c
	gcc -Iinclude -c $< -o $@

main.o: include/mathutils.h
```

你可能会疑惑：第一条规则已经定义了 `main.o`，为什么还要再写一条？

实际上，这里使用了 Makefile 的一个特性：*同一个普通目标，可以通过多条规则追加依赖。*
##### 1.1.3.1 第一条规则
```Makefile
main.o: src/main.c
	gcc -Iinclude -c $< -o $@
```

它告诉 make：`main.o` 依赖 `src/main.c`，并且使用下面的命令生成。
##### 1.1.3.2 第二条规则

```Makefile
main.o: include/mathutils.h
```

它告诉 make：`main.o` 还依赖 `include/mathutils.h`。

*注意：第二条规则没有命令。*

它只是在追加依赖，并没有重新定义生成方式。
##### 1.1.3.3 两条规则合并后的效果
相当于：
```Makefile
main.o: src/main.c include/mathutils.h
	gcc -Iinclude -c src/main.c -o main.o
```
![[Pasted image 20261216155557.png]]
##### 1.1.3.4 为什么只能有一条命令？
这里要稍微纠正一下你笔记中的说法：
*对于普通目标，同一个目标不能随意定义多套命令。*

例如：
```Makefile
main.o: src/main.c
	gcc -c src/main.c -o main.o

main.o: include/mathutils.h
	gcc something_else
```

这就产生了命令冲突。

GNU Make 通常会给出：

```
warning: overriding recipe for target 'main.o'
warning: ignoring old recipe for target 'main.o'
```

也就是说，后面的命令覆盖了前面的命令。

所以通常采用这种写法：

```Makefile
main.o: src/main.c
	gcc -c src/main.c -o main.o

main.o: include/mathutils.h
```

一条规则负责定义命令，其他规则负责追加依赖。

>[!NOTE]
>补充：这里说的是普通目标规则。GNU Make 还有双冒号规则`::`，它允许不同规则拥有各自的命令，属于后续的特殊语法。
### 1.2 `$<` 和 `$@` 是什么？
```Makefile
main.o: src/main.c
	gcc -Iinclude -c $< -o $@
```

这里的 `$<` 和 `$@` 是 Makefile 的自动变量。

它们不是 Shell 变量，而是 make 在执行命令时自动替换的。

| 自动变量 | 含义      |
| ---- | ------- |
| `$@` | 当前规则的目标 |
| `$<` | 第一个依赖   |
| `$^` | 所有依赖，去重 |
| `$?` | 比目标新的依赖 |

例如：
```Makefile
main.o: src/main.c include/mathutils.h
	gcc -Iinclude -c $< -o $@
```

make 展开之后，相当于：
```bash
gcc -Iinclude -c src/main.c -o main.o
```
![[Pasted image 20261216160051.png]]
>[!NOTICE]
>注意：`$<` 的含义与规则类型有关。对于这里讨论的普通显式规则，它表示第一个依赖。
### 1.3 多个目标、多个依赖是什么意思？
看这条规则：
```Makefile
a.o b.o: common.h
```

它表示：
`a.o` 依赖 `common.h`。
`b.o` 也依赖 `common.h`。

相当于：
```Makefile
a.o: common.h

b.o: common.h
```
![[Pasted image 20261216160353.png]]
这表示 `common.h` 发生变化时，`a.o` 和 `b.o` 都需要重新检查。
#### 1.3.1 多目标规则不等于同时生成多个文件
例如：
```Makefile
a.o b.o: common.h
	gcc -c a.c -o a.o
```

你可能认为这条命令会生成 `a.o` 和 `b.o`。

实际上不是！

这是普通的多目标规则，make 会把它理解为两个独立目标，各自关联同一条命令。

因此，当需要分别生成 `a.o` 和 `b.o` 时，这种写法是不合适的。

正确写法：
```Makefile
a.o: a.c common.h
	gcc -c a.c -o a.o

b.o: b.c common.h
	gcc -c b.c -o b.o
```

>[!NOTE]
>另外，GNU Make 还有一种特殊规则叫*独立多目标规则（Grouped Targets）*，使用 `&:`，可以表达多个目标由同一次命令共同生成。这属于更深入的内容。
### 1.4 把这一节放回 MiniShop 之外的 C 项目中理解
假设你有这样一个 C 项目：

```
project/
├── Makefile
├── include/
│   └── mathutils.h
└── src/
    ├── main.c
    └── mathutils.c
```

对应的 Makefile：
```Makefile
app: main.o mathutils.o
	gcc main.o mathutils.o -o app

main.o: src/main.c include/mathutils.h
	gcc -Iinclude -c src/main.c -o main.o

mathutils.o: src/mathutils.c include/mathutils.h
	gcc -Iinclude -c src/mathutils.c -o mathutils.o
```

整个依赖关系：
![[Pasted image 20261216160640.png]]
实际依赖关系是：
```
main.c ──────────────┐
                     ├── main.o ──────┐
mathutils.h ─────────┤                │
                     │                ├── app
mathutils.c ─────────┤                │
                     ├── mathutils.o ─┘
mathutils.h ─────────┘
```

当 `mathutils.h` 修改时：
1. `main.o` 需要重新编译。
2. `mathutils.o` 也需要重新编译。
3. `app` 因为依赖这两个 `.o`，也需要重新链接。

这就是 Makefile 的核心价值：*你只描述依赖关系和生成规则，make 自动推导应该执行哪些步骤。*

## 2 第一个 Makefile:从 v1 到 v3
这一节非常重要，因为它把前面学到的*目标、依赖、命令、依赖图*真正组合成一个可以使用的 Makefile。

这里的 v1、v2、v3 不是三个不同的 Makefile 语法版本，而是同一个项目逐步改进的三个阶段。

我们先看整个演进过程：
![[Pasted image 20261216162320.png]]
### 2.1 v1：最直白的写法
#### 2.1.1 先看项目结构
```
demo/
├── include/
│   └── mathutils.h
├── src/
│   ├── main.c
│   └── mathutils.c
└── Makefile
```

假设：`main.c` 调用了 `mathutils.c` 中实现的函数。

例如：
```c
// src/main.c
#include <stdio.h>
#include "mathutils.h"

int main(void)
{
    printf("%d\n", add(10, 20));
    return 0;
}
```

```c
// src/mathutils.c
#include "mathutils.h"

int add(int a, int b)
{
    return a + b;
}
```

```c
// include/mathutils.h
#ifndef MATHUTILS_H
#define MATHUTILS_H

int add(int a, int b);

#endif
```

现在我们希望生成一个可执行文件 `app`。
#### 2.1.2 v1 的 Makefile
```Makefile
app: src/main.c src/mathutils.c include/mathutils.h
	gcc -Iinclude src/main.c src/mathutils.c -o app
```

这条规则有三个部分：

| 要素  | 内容                                   |
| :-- | :----------------------------------- |
| 目标  | `app`                                |
| 依赖  | `main.c`、`mathutils.c`、`mathutils.h` |
| 命令  | gcc 编译并链接                            |
这里重点解释两个参数：`-Iinclude`

告诉 GCC：寻找头文件时，把 `include` 目录也加入搜索路径。

因此：
```c
#include "mathutils.h"
```

就能够找到：
```
include/mathutils.h
```

`-o app` 指定输出文件名为 `app`。
#### 2.1.3 为什么第一次执行 make 会编译？
执行：
```bash
make
```

make 检查：
```
app 是否存在？
```

第一次不存在，因此执行：
```bash
gcc -Iinclude src/main.c src/mathutils.c -o app
```

生成：
```
demo/
├── app
├── include/
└── src/
```

再次执行：
```bash
make
```

此时：
- `app` 存在。
- `main.c` 没有比 `app` 新。
- `mathutils.c` 没有比 `app` 新。
- `mathutils.h` 没有比 `app` 新。

所以：
```
make: 'app' is up to date.
```

make 不需要执行命令。
#### 2.1.4 v1 的真正问题
假设我们只修改：
```
src/main.c
```

然后再次执行：
```bash
make
```

会发生什么？

虽然只有 `main.c` 修改了，但是命令仍然是：
```bash
gcc -Iinclude src/main.c src/mathutils.c -o app
```

GCC 会重新编译两个 `.c` 文件，并完成链接。
![[Pasted image 20261216162848.png]]
问题在于：*make 只能根据规则判断是否需要执行命令，并不知道 GCC 命令内部可以把哪些编译工作拆开。*

v1 把编译和链接放在同一条命令中，因此无法针对单个源文件实现增量编译。
### 2.2 v2：分离编译与链接
要解决 v1 的问题，就需要回到 C 语言的编译流程。

你之前学过：
```
.c 源文件
   ↓ 编译
.o 目标文件
   ↓ 链接
可执行文件
```

我们把这个过程拆开。
#### 2.2.1 先理解新的构建过程
原来：
```
main.c ────────────┐
                   ├── gcc ──→ app
mathutils.c ───────┘
```

现在：
![[Pasted image 20261216163005.png]]
现在我们有三个独立的构建目标：
1. `main.o`
2. `mathutils.o`
3. `app`

这正好可以用 Makefile 的多条规则描述。
#### 2.2.2 v2 的 Makefile
```Makefile
app: main.o mathutils.o
	gcc main.o mathutils.o -o app

main.o: src/main.c include/mathutils.h
	gcc -Iinclude -c src/main.c -o main.o

mathutils.o: src/mathutils.c include/mathutils.h
	gcc -Iinclude -c src/mathutils.c -o mathutils.o

clean:
	rm -f main.o mathutils.o app
```

*第一条规则：生成 app*
```
app: main.o mathutils.o
	gcc main.o mathutils.o -o app
```

意思是：
- `app` 依赖 `main.o` 和 `mathutils.o`。
- 两个 `.o` 文件准备好之后，执行链接命令。
- 最终生成 `app`。

注意，这里没有 `-c`，因为这一步不再编译 `.c`，而是链接已经编译好的 `.o`。

*第二条规则：生成 main.o*
```Makefile
main.o: src/main.c include/mathutils.h
	gcc -Iinclude -c src/main.c -o main.o
```

这里：
- `-c`：只编译，不进行链接。
- `-Iinclude`：指定头文件搜索目录。
- `-o main.o`：指定输出文件。

*第三条规则：生成 mathutils.o*
```Makefile
mathutils.o: src/mathutils.c include/mathutils.h
	gcc -Iinclude -c src/mathutils.c -o mathutils.o
```
#### 2.2.3 make 是怎么执行这些规则的？
这里有一个很重要的概念：*make 不会简单地从 Makefile 第一行执行到最后一行。*

它会从目标开始，沿着依赖关系向下检查，再按照依赖顺序执行命令。

例如：
```bash
make
```

默认目标是第一条普通目标 `app`。

make 首先看到：
```Makefile
app: main.o mathutils.o
```

于是发现，要生成 `app`，必须先准备好：
```
main.o
mathutils.o
```

接着继续检查这两个目标。

完整的依赖图：
![[Pasted image 20261216163339.png]]
第一次执行：
```bash
make
```

因为所有生成文件都不存在，所以执行：
```
gcc -Iinclude -c src/main.c -o main.o
gcc -Iinclude -c src/mathutils.c -o mathutils.o
gcc main.o mathutils.o -o app
```

最终生成：
```
demo/
├── app
├── main.o
├── mathutils.o
├── include/
│   └── mathutils.h
└── src/
    ├── main.c
    └── mathutils.c
```
#### 2.2.4 v2 最重要的地方：增量构建
现在才是 v2 真正的价值。

假设第一次构建已经完成：
```
main.c ───────→ main.o ───────┐
                              ├──→ app
mathutils.c ──→ mathutils.o ──┘
```

现在只修改：
```
src/main.c
```

执行：
```bash
touch src/main.c
make
```

`touch` 在这里的作用是更新文件的修改时间，方便模拟源文件发生变化。

make 会怎么判断？

*第一步：检查 main.o。*
```
main.o 依赖 main.c 和 mathutils.h
```

发现：
```
main.c 比 main.o 新
```

因此重新编译：
```bash
gcc -Iinclude -c src/main.c -o main.o
```
*第二步：检查 mathutils.o。*
```
mathutils.o 依赖 mathutils.c 和 mathutils.h
```

发现这两个依赖都没有比 `mathutils.o` 新。

因此跳过。

第三步：检查 `app`。
```
app 依赖 main.o 和 mathutils.o
```

刚才重新生成了 `main.o`，所以它比 `app` 新。

因此需要重新链接：
```bash
gcc main.o mathutils.o -o app
```

最终执行结果：
```bash
$ touch src/main.c

$ make
gcc -Iinclude -c src/main.c -o main.o
gcc main.o mathutils.o -o app
```
![[Pasted image 20261216163605.png]]
这就是增量构建（Incremental Build）。

*增量构建的核心思想：只重新执行受变化影响的构建步骤。*

再考虑另外两种情况：

|修改内容|重新编译|重新链接|
|---|---|---|
|`main.c`|`main.o`|`app`|
|`mathutils.c`|`mathutils.o`|`app`|
|`mathutils.h`|两个 `.o`|`app`|

为什么修改头文件会导致两个 `.o` 都重新编译？

因为我们明确写了：

```Makefile
main.o: src/main.c include/mathutils.h

mathutils.o: src/mathutils.c include/mathutils.h
```

两个目标都依赖这个头文件。

这也是为什么依赖关系必须准确描述。
#### 2.2.5 clean 规则是干什么的？
```Makefile
clean:
	rm -f main.o mathutils.o app
```

它不是编译规则，而是一个清理规则。

执行：
```bash
make clean
```

就会运行：
```bash
rm -f main.o mathutils.o app
```

其中：
- `rm`：删除文件。
- `-f`：文件不存在也不报错，不询问是否确认。

执行前：
```
demo/
├── app
├── main.o
└── mathutils.o
```

执行后：
```
demo/
├── include/
├── src/
└── Makefile
```

为什么需要 clean？

因为 `.o` 和 `app` 都是构建产生的中间产物或最终产物。

当你想从头重新构建时，可以：

```
make clean
make
```

但是这里有一个隐藏问题。

假设项目目录中恰好存在一个名为 `clean` 的普通文件：
```
demo/
├── clean
├── app
├── main.o
└── mathutils.o
```

再执行：
```bash
make clean
```

会发生什么？

make 发现：
- 目标 `clean` 已经存在。
- `clean` 没有依赖。
- 没有任何依赖需要触发它重新生成。

因此 make 可能直接认为：

```
make: 'clean' is up to date.
```

结果就是：*清理命令根本没有执行。*

这就引出了 v3。
### 2.3 v3：加入 .PHONY 和 all
```Makefile
.PHONY: all clean

all: app

app: main.o mathutils.o
	gcc main.o mathutils.o -o app

main.o: src/main.c include/mathutils.h
	gcc -Iinclude -c src/main.c -o main.o

mathutils.o: src/mathutils.c include/mathutils.h
	gcc -Iinclude -c src/mathutils.c -o mathutils.o

clean:
	rm -f main.o mathutils.o app
```

这里增加了两个东西：
1. `.PHONY`
2. `all`

它们解决的是两个不同的问题。
#### 2.3.1 .PHONY：声明伪目标
先看：
```Makefile
.PHONY: all clean
```

`.PHONY` 是 GNU Make 的一个特殊目标。

它告诉 make：
```
all 和 clean 都是伪目标（Phony Targets）。
```

伪目标可以理解为：*它们不是为了生成一个同名文件，而是为了执行某种动作。*

例如：

|目标|作用|
|---|---|
|`clean`|清理构建产物|
|`all`|构建整个项目|
|`test`|执行测试|
|`install`|安装程序|

这些名字代表的是操作，而不是要生成的文件。

*没有 .PHONY 会怎样？*

例如：
```Makefile
clean:
	rm -f main.o mathutils.o app
```

如果目录中存在：

```
clean
```

make 可能认为目标已经存在，不需要执行命令。

*加上 .PHONY 之后*
```Makefile
.PHONY: clean

clean:
	rm -f main.o mathutils.o app
```

即使目录中存在一个叫 `clean` 的文件：

```
demo/
├── clean
├── app
├── main.o
└── mathutils.o
```

执行：
```bash
make clean
```

仍然会执行：
```bash
rm -f main.o mathutils.o app
```

因为 make 不再把 `clean` 当成一个需要根据文件时间戳判断是否更新的普通文件目标。
![[Snipaste_2026-12-16_22-04-20 1.png]]
>[!TOTICE]
>注意：`.PHONY` 本身不会自动执行命令，它只是声明目标的性质。
### 2.4 all：默认构建入口
再看：
```Makefile
all: app
```

这条规则没有命令，只有依赖。

它的意思是：*all 这个目标依赖 app，也就是说，构建 all 就意味着构建 app。*

你可能会问：
为什么不直接执行 `make app`？
当然可以：

```bash
make app
```

但很多项目会提供一个统一入口 `all`，用于表示构建整个项目。
#### 2.4.1 make 为什么会自动执行 all？
先回忆 v2：
```Makefile
app: main.o mathutils.o
	...
```

执行：
```bash
make
```

make 默认选择 Makefile 中的第一个普通目标，也就是 `app`。

现在 v3：
```Makefile
.PHONY: all clean

all: app

app: main.o mathutils.o
	...
```

第一个普通目标变成了：
```Makefile
all: app
```

所以执行：
```bash
make
```

实际上相当于：
```bash
make all
```

而 `all` 又依赖 `app`，因此 make 会继续构建 `app`。

整个过程：
![[Pasted image 20261216220710.png]]
这里有一个细节：虽然 `all` 被声明为伪目标，但它依赖的 `app` 仍然是普通文件目标。

因此：
```bash
make
```

每次都会检查 `app`，但不会强制重新编译和链接 `app`。

这正是我们想要的效果。
#### 2.4.2 为什么 all 也要声明为 PHONY？
```Makefile
.PHONY: all clean
```

因为 `all` 也是一个动作入口，不是要生成一个名为 `all` 的文件。

假设目录中存在一个叫 `all` 的文件：
```
demo/
├── all
├── app
└── Makefile
```

如果没有声明 `.PHONY`，make 可能认为 `all` 已经存在，不需要执行它的规则。

声明之后就不会有这个问题。
### 2.5 v3 中的三种使用方式
现在这个 Makefile 已经比较规范了。

我们可以通过不同命令实现不同操作。

|命令|作用|
|---|---|
|`make`|执行默认目标 all，构建项目|
|`make all`|构建整个项目|
|`make app`|直接构建 app|
|`make main.o`|只构建 main.o|
|`make mathutils.o`|只构建 mathutils.o|
|`make clean`|清理构建产物|

例如：
#### 2.5.1 场景一：正常开发
```bash
make
```

如果源码没有变化，可能什么都不做。
#### 2.5.2 场景二：只想重新生成 main.o
```bash
make main.o
```
只检查并构建 `main.o`，不要求构建最终的 `app`。
#### 2.5.3 场景三：清理所有构建产物
```bash
make clean
```
#### 2.5.4 场景四：从头构建
```bash
make clean
make
```
### 2.6 三个版本的最终对比
| 对比项目       | v1  | v2     | v3         |
| :--------- | :-- | :----- | :--------- |
| 分离编译与链接    | 没有  | 有      | 有          |
| 增量编译       | 不充分 | 支持     | 支持         |
| 单独构建 `.o`  | 不支持 | 支持     | 支持         |
| clean 清理目标 | 没有  | 有，但不安全 | 有，使用 PHONY |
| 默认构建入口     | app | app    | all        |
| 项目组织       | 简单  | 基本完整   | 更规范        |

---

## 3 运行 make:命令行选项
这一节讲的是：*Makefile 写好了之后，如何通过命令行控制 make 的行为。*
前面学习的内容主要是告诉 make：
- 有哪些目标？
- 目标依赖什么？
- 应该执行什么命令？

而这一节学习的是：我们可以通过命令行选项改变 make 的执行方式。

例如：
```bash
make          # 正常构建
make -n       # 只查看准备执行的命令
make -j4      # 并行构建
make -B       # 强制重建
make -k       # 出错后继续构建其他目标
```

先建立一个整体认识：
![[Pasted image 20261216223235.png]]
### 3.1 基本用法：make 到底执行什么？
先回忆 v3 的 Makefile：

```Makefile
.PHONY: all clean

all: app

app: main.o mathutils.o
	gcc main.o mathutils.o -o app

main.o: src/main.c include/mathutils.h
	gcc -Iinclude -c src/main.c -o main.o

mathutils.o: src/mathutils.c include/mathutils.h
	gcc -Iinclude -c src/mathutils.c -o mathutils.o

clean:
	rm -f main.o mathutils.o app
```
#### 3.1.1 不指定目标
```bash
make
```

等价于：
```bash
make all
```

因为 `all` 是第一个普通目标。
#### 3.1.2 指定一个目标
```bash
make app
```

只要求 make 构建 `app`。

*注意：* 不是只执行 app 这一条规则，而是会递归检查它的依赖。

```
make app
   │
   ├── 检查 main.o
   │
   ├── 检查 mathutils.o
   │
   └── 链接生成 app
```
#### 3.1.3 一次指定多个目标
```bash
make main.o mathutils.o
```

表示分别要求构建两个目标。

这不是说它们之间建立了依赖关系，而是同时向 make 提出了两个构建要求。
#### 3.1.4 指定变量
```bash
make CC=clang
```

表示在这次 make 执行过程中，把变量 `CC` 设置为 `clang`。

不过，你当前的 Makefile 还没有使用 `CC`，所以这个赋值暂时不会改变实际编译命令。

后面学变量时会详细解释。
### 3.2 Makefile 文件的查找顺序
执行：
```bash
make
```

如果没有指定 `-f`，GNU Make 会按照以下顺序寻找文件：
![[Pasted image 20261216223550.png]]
为什么推荐 `Makefile`？
因为这是最常见、最容易识别的命名方式，其他开发者也容易找到。
如果三个文件同时存在，默认优先使用 `GNUmakefile`。
### 3.3 常用选项：改变构建行为
#### 3.3.1 `-n`：只预览，不执行
```bash
make -n
```

`-n` 是 `--dry-run` 的缩写。

它的意思是：*告诉 make 正常情况下准备执行哪些命令，但不要真正执行这些命令。*

假设当前所有文件都已经构建完成。

执行：
```bash
make -n
```

可能只显示：
```
make: Nothing to be done for 'all'.
```

因为没有命令需要执行。

如果我们修改：
```bash
touch src/main.c
```

然后执行：
```bash
make -n
```

就可能看到：
```bash
gcc -Iinclude -c src/main.c -o main.o
gcc main.o mathutils.o -o app
```

但是注意：*这两条命令只是打印出来，并没有真正执行。*

因此：
- `main.o` 不会被更新。
- `app` 不会被重新链接。
![[Pasted image 20261216223809.png]]
这个选项非常适合调试 Makefile。

比如你不确定某条规则最终会执行什么命令：
```bash
make -n app
```

先预览一下，比直接执行更容易检查。

>[!NOTICE]
>补充一个细节：`-n` 并不是绝对的安全沙箱。Makefile 中的递归 make、以 `+` 开头的命令以及某些特殊情况仍可能执行。因此，不要把它当成对任意 Makefile 都安全的隔离环境。
#### 3.3.2 `-j`：并行构建
这是非常重要的一个选项。

先看普通构建：
```bash
make
```

假设依赖图是：
```
main.c ───────→ main.o ───────┐
                              ├──→ app
mathutils.c ──→ mathutils.o ──┘
```

在普通串行构建时，两个 `.o` 通常依次生成：
```
时间 →

main.o       [编译]
mathutils.o                 [编译]
app                                      [链接]
```

现在执行：
```bash
make -j4
```

意思是：最多允许 4 个任务并行执行。

因为 `main.o` 和 `mathutils.o` 之间没有依赖关系，所以它们可以同时编译。
![[Pasted image 20261216224012.png]]
常见命令：
```bash
make -j4
```

最多 4 个并行任务。
```bash
make -j
```

不限制并行任务数量。

Linux：
```bash
make -j$(nproc)
```

macOS：
```bash
make -j$(sysctl -n hw.ncpu)
```

这里有一个非常重要的知识：*并行构建要求依赖关系必须完整。*

假设你漏写了：
```Makefile
main.o: src/main.c include/mathutils.h
```

中的头文件依赖，make 就可能没有意识到某些目标之间需要等待。

如果规则中没有正确表达依赖关系，并行构建可能产生错误结果。

另外，如果两个任务同时写入同一个输出文件，也可能发生竞争。

所以，并行构建不是简单地把 `-j` 数字调大就可以了。
#### 3.3.3 `-k`：一个目标失败，其他目标继续
先看普通情况。

假设项目有三个独立目标：
```Makefile
.PHONY: all

all: a.o b.o c.o
```

如果 `a.o` 编译失败，普通 make 通常会停止继续构建其他尚未开始的目标。

现在：
```bash
make -k
```

`-k` 是 `--keep-going`。

它告诉 make：*某个目标失败后，只要其他目标不依赖这个失败的目标，就尽可能继续构建。*

例如：
```
       all
      / | \
     /  |  \
   a.o b.o c.o
```

假设：
- `a.o` 编译失败。
- `b.o` 编译成功。
- `c.o` 编译成功。

使用 `-k` 后：
![[Pasted image 20261216224337.png]]
这个选项特别适合大型项目。

比如项目有 100 个源文件，你不希望第一个文件编译失败，就导致其他 99 个文件完全没有检查机会。

使用：
```bash
make -k
```

可以尽可能一次看到多个编译错误。

>[!NOTE]
>注意：如果最终目标 `app` 依赖失败的 `a.o`，那么 `app` 仍然无法成功生成。
#### 3.3.4 `-B`：强制重新构建
```bash
make -B
```

`-B` 是 `--always-make`。

它的意思是：*不考虑文件时间戳，强制认为目标需要重新构建。*

假设当前项目：
```
main.c ───────→ main.o ───────┐
                              ├──→ app
mathutils.c ──→ mathutils.o ──┘
```

正常执行：
```bash
make
```

如果所有文件都是最新的：
```
Nothing to be done.
```

而执行：
```bash
make -B
```

则会重新执行构建规则：
```bash
gcc -Iinclude -c src/main.c -o main.o
gcc -Iinclude -c src/mathutils.c -o mathutils.o
gcc main.o mathutils.o -o app
```

*`-B` 和 `make clean` && `make` 有什么区别？*

两者有区别：

| 对比         | `make -B` | `make clean && make` |
| ---------- | --------- | -------------------- |
| 强制重新执行构建规则 | 是         | 是                    |
| 删除旧的 `.o`  | 否         | 是                    |
| 删除旧的 `app` | 否         | 是                    |
| 删除多余的构建产物  | 否         | 取决于 clean 命令         |
| 重新生成目标     | 是         | 是                    |
例如，你之前生成过一个：
```
old.o
```

后来已经不需要它了。

`make -B` 不会自动删除它。

所以：
- 想强制重新执行构建命令：`make -B`
- 想清理旧产物，再从头构建：`make clean && make`

这两个操作不要混淆。
#### 3.3.5 `-C`：切换目录后执行 make
```bash
make -C build
```

它等价于：
```bash
cd build && make
```

假设项目结构：
```
project/
├── Makefile
├── src/
└── build/
    └── Makefile
```

如果你当前在 `project/`：
```bash
make -C build
```

make 会先进入：
```bash
project/build/
```

然后读取里面的 Makefile。

再看：
```bash
make -C libs/foo
```

就是进入 `libs/foo` 目录执行 make。

*为什么这个选项很重要？*
因为大型项目通常会有多个子项目：
```
project/
├── Makefile
├── src/
├── libs/
│   ├── foo/
│   │   └── Makefile
│   └── bar/
│       └── Makefile
└── build/
```

可以通过：
```bash
make -C libs/foo
make -C libs/bar
```

分别构建子项目。

>[!NOTICE]
>这里要记住：`-C` 改变的是 make 的工作目录，因此 Makefile 中的相对路径通常也会相对于切换后的目录解析。
#### 3.3.6 `-f`：指定 Makefile
默认情况下：
```bash
make
```

会按照前面介绍的顺序寻找 Makefile。

如果你想使用其他文件：

```bash
make -f build.mk
```

就会读取 `build.mk`。

例如：
```
project/
├── Makefile
├── debug.mk
└── release.mk
```

可以这样使用：
```bash
make -f debug.mk
make -f release.mk
```

这样就可以为不同构建配置准备不同的 Makefile。
#### 3.3.7 多个 `-f `又是什么意思？
```bash
make -f common.mk -f project.mk
```

意思是：按照指定顺序读取两个 Makefile。

可以理解成：
```
读取 common.mk
       ↓
继续读取 project.mk
       ↓
合并到同一个 make 数据库
       ↓
执行构建
```

注意：这不是两个独立的 make 进程，也不是自动创建两个独立的构建环境。

后面的文件可以使用前面文件定义的变量和规则。
#### 3.3.8 `-p`：查看 make 的内部数据库
```bash
make -p
```

这个选项很有意思。

你可以把 make 理解成一个构建系统，它内部维护着：
- 所有目标。
- 所有依赖。
- 所有规则。
- 所有变量。
- 内置的隐含规则。

`-p` 可以把 make 的数据库打印出来。

例如：
```bash
make -p -f /dev/null | less
```

这里：
- `-p`：打印数据库。
- `-f /dev/null`：读取一个空的 Makefile。
- `| less`：通过 less 分页查看。

为什么使用 `/dev/null`？
因为我们暂时不想读取项目自己的 Makefile，只想看看 GNU Make 自带了哪些规则和变量。

如果想查看项目的最终规则：
```bash
make -pn | grep -A3 '^app'
```

这里：
- `-p`：打印数据库。
- `-n`：不真正执行普通构建命令。
- `grep -A3`：匹配 `app`，并显示后面三行。

这个选项属于调试和深入学习工具，平时不需要经常使用。
#### 3.3.9 `-q`：只检查是否需要重新构建
```bash
make -q app
```

`-q` 是 `--question`。

它的意思是：*不执行构建，只检查目标是否已经是最新状态。*

与 `-n` 的区别：

| 选项   | 行为                         |
| ---- | -------------------------- |
| `-n` | 打印准备执行的命令                  |
| `-q` | 不执行命令，也不打印构建命令，主要通过退出码表示状态 |
`-q` 的退出码：

| 退出码 | 含义        |
| --- | --------- |
| `0` | 目标已经是最新状态 |
| `1` | 目标需要重新构建  |
| `2` | 发生错误      |
例如：
```bash
make -q app
echo $?
```

如果 app 已经是最新的：
```
0
```

如果 app 需要重新构建：
```
1
```

在 Shell 脚本中有什么用？**
例如：

```bash
if make -q app; then
    echo "up to date"
else
    echo "needs rebuild or make error"
fi
```

这里我特意把错误也考虑进去了。

因为 `if` 的 `else` 分支不仅会接收退出码 1，也会接收退出码 2。

如果需要区分三种情况，可以这样：
```bash
make -q app
status=$?

case "$status" in
    0) echo "up to date" ;;
    1) echo "needs rebuild" ;;
    2) echo "make error" ;;
esac
```
这就是 `-q` 在自动化脚本中的用途。
### 3.4 其他常见选项
前面介绍的是比较常用的选项。下面把剩下的选项按照功能分类。
#### 3.4.1 控制输出
| 选项                     | 含义            | 说明                  |
| ---------------------- | ------------- | ------------------- |
| `-s`                   | 静默模式          | 不打印执行的命令，但命令仍然执行    |
| `-w`                   | 打印目录信息        | 显示进入和离开目录           |
| `--no-print-directory` | 不打印目录信息       | 禁止输出目录切换信息          |
| `-Otarget`             | 按目标同步输出       | 并行构建时，同一目标的输出尽量放在一起 |
| `-Oline`               | 按行同步输出        | 每行输出尽量保持完整          |
| `-Orecurse`            | 按递归 make 同步输出 | 将递归 make 的输出组织在一起   |
举个例子：

```bash
make -s
```

正常情况下：
```bash
gcc -Iinclude -c src/main.c -o main.o
```

静默模式下：
```
（不显示这条命令）
```

但编译仍然发生。

注意，`-s` 不等于 `-n`：
- `-s`：执行，但不显示命令。
- `-n`：通常不执行，只显示命令。
#### 3.4.2 控制错误处理
|选项|含义|
|---|---|
|`-i`|忽略所有 recipe 命令的错误|
|`-k`|某个目标失败后，继续构建其他不依赖它的目标|

这两个很容易混淆。

假设：
```Makefile
a:
	false

b:
	echo hello
```

执行：
```bash
make -k
```

即使 `a` 失败，也会尝试构建 `b`。

但是整体仍然报告失败。

执行：
```bash
make -i
```

则会忽略命令失败，继续处理。

还有一种更局部的写法：
```Makefile
clean:
	-rm -f *.o
```

注意 `rm` 前面的 `-`。

它表示：*只忽略这一条命令的错误。*

因此：
- `make -i`：全局忽略命令错误。
- `-k`：继续处理其他独立目标，但保留失败状态。
- 命令前的 `-`：局部忽略某条命令的错误。

一般不建议随便使用 `-i`，因为它可能掩盖真正的构建错误。
#### 3.4.3 控制内置规则和变量
| 选项   | 含义                  |
| ---- | ------------------- |
| `-r` | 禁用 GNU Make 内置的隐含规则 |
| `-R` | 禁用 GNU Make 内置变量    |
GNU Make 自带了一些规则。

例如，某些情况下，即使你没有明确写出：
```Makefile
main.o: main.c
	gcc -c main.c -o main.o
```

GNU Make 也能够根据内置隐含规则推导出如何生成 `.o`。

`-r` 就是关闭这些内置隐含规则。
```bash
make -r
```

而 `-R` 用来禁用内置变量：
```bash
make -R
```

两者区别：
- `-r`：规则。
- `-R`：变量。

这两个选项通常用于深入研究 Makefile 的规则推导过程。
#### 3.4.4 控制变量优先级
```bash
make -e
```

`-e` 是 `--environment-overrides`。

它改变环境变量和 Makefile 变量之间的优先级。

例如：
```bash
export CC=clang
```

Makefile：
```Makefile
CC = gcc

app:
	$(CC) main.c -o app
```

默认情况下，普通 Makefile 变量赋值通常会覆盖环境变量。

因此使用：
```bash
make
```

会使用 `gcc`。

而：
```bash
make -e
```

会让环境变量优先于普通的 Makefile 赋值，因此这里会使用 `clang`。

不过，命令行变量赋值通常仍然具有更高优先级：
```bash
make -e CC=gcc
```

这里使用命令行传入的 `gcc`。

变量优先级后面专门有一章学习，到时候再系统整理。
#### 3.4.5 其他调试与性能选项
| 选项                           | 含义                 |
| ---------------------------- | ------------------ |
| `-d`                         | 输出详细调试信息           |
| `--debug=FLAGS`              | 指定调试信息类型           |
| `--warn-undefined-variables` | 使用未定义变量时给出警告       |
| `-l LOAD`                    | 系统负载过高时暂停启动新的任务    |
| `-W FILE`                    | 假设指定文件刚刚被修改        |
| `-t`                         | 只更新目标时间戳，不执行正常构建命令 |
| `-v`                         | 查看 GNU Make 版本     |
#### 3.4.6 这里有三个值得单独理解。
##### 3.4.6.1 `-W`：模拟文件发生变化
```bash
make -W src/main.c -n
```

意思是：假设 `src/main.c` 刚刚被修改过，然后预览哪些命令会执行。

它不会真的修改 `src/main.c` 的时间戳。

适合检查依赖关系是否正确。
##### 3.4.6.2 `-t`：只更新时间戳
```bash
make -t
```
它会对需要更新的目标执行 touch 操作，而不是执行正常的构建命令。

例如，本来应该：
```bash
gcc -c main.c -o main.o
```

使用 `-t` 后，不会真正编译，而是更新 `main.o` 的时间戳。

这样 make 下次检查时，可能认为目标已经是最新的。

因此它有可能造成：

```
main.o 时间戳更新了
但 main.o 内容根本没有更新
```

所以要谨慎使用。
##### 3.4.6.3 `-l`：限制并行构建负载
```bash
make -j8 -l4
```

意思是：
- 最多允许 8 个并行任务。
- 当系统负载达到指定阈值时，不再启动新的任务。

它控制的是系统负载，而不是简单地限制 CPU 使用率。
### 3.5 make 的退出码与错误处理
这一节讲的是：make 执行完毕后，如何告诉外部程序执行结果。

在 Linux Shell 中，每个命令执行完毕都会返回一个退出码。

通常：
```bash
echo $?
```

可以查看上一条命令的退出码。
#### 3.5.1 make 的退出码
GNU Make 的退出码：

| 退出码 | 含义               |
| --- | ---------------- |
| `0` | 成功               |
| `1` | 使用 `-q` 时，目标需要更新 |
| `2` | 发生错误             |
例如：
```bash
make
echo $?
```

构建成功：
```
0
```

构建失败：
```
2
```

而：
```bash
make -q app
echo $?
```

如果需要重新构建：
```
1
```
#### 3.5.2 为什么命令失败，make 会停止？
例如：
```Makefile
app:
	gcc main.c -o app
	echo "build finished"
```

假设 GCC 编译失败。

因为 GCC 返回了非零退出码，make 默认认为这条 recipe 执行失败。

于是：
```
gcc main.c -o app
       ↓
    编译失败
       ↓
 make 检测到错误
       ↓
 停止后续构建
```

常见错误输出：
```
make: *** [Makefile:2: app] Error 1
```

这里的 `Error 1` 是 recipe 中失败命令返回的退出码，不是 make 自己的退出码。

这两个概念不要混淆。
### 3.6 make 输出中的常见提示
这一部分非常实用。

以后你运行 make，经常会看到这些信息。
#### 3.6.1 Nothing to be done
```
make: Nothing to be done for 'all'.
```

意思是：

`all` 没有需要执行的构建工作。

例如：
```Makefile
.PHONY: all

all: app
```

如果 `app` 已经是最新的，而 `all` 又没有命令，那么就可能出现这个提示。
#### 3.6.2 is up to date
```
make: 'app' is up to date.
```

意思是：`app` 已经是最新的，不需要重新生成。

这两个提示有一点区别：

| 提示                             | 说明             |
| ------------------------------ | -------------- |
| `Nothing to be done for 'all'` | all 没有需要执行的工作  |
| `'app' is up to date`          | app 这个文件目标已经最新 |
#### 3.6.3 No rule to make target
```
make: *** No rule to make target 'xxx'. Stop.
```

意思是：make 找不到生成 `xxx` 的规则，而且也找不到对应的文件。

例如：
```bash
make hello
```

但是 Makefile 中没有 `hello` 目标，目录里也没有 `hello` 文件。

make 就不知道应该怎么处理。
```
我要构建 hello
      ↓
hello 文件存在吗？
      ↓
    不存在
      ↓
有生成 hello 的规则吗？
      ↓
    没有
      ↓
构建失败
```
### 3.7 最常用命令速查
学完这一节，不需要马上记住所有选项。

我建议先掌握下面这些：

| 命令                 | 用途          | 重要程度 |
| ------------------ | ----------- | ---- |
| `make`             | 默认构建        | 必须掌握 |
| `make app`         | 指定目标        | 必须掌握 |
| `make clean`       | 清理产物        | 必须掌握 |
| `make -n`          | 预览构建命令      | 必须掌握 |
| `make -j4`         | 并行构建        | 必须掌握 |
| `make -k`          | 失败后继续构建其他目标 | 必须掌握 |
| `make -B`          | 强制重建        | 常用   |
| `make -C build`    | 指定目录执行      | 常用   |
| `make -f build.mk` | 指定 Makefile | 常用   |
| `make -q app`      | 检查目标是否最新    | 了解   |
| `make -p`          | 查看 make 数据库 | 了解   |
| `make -W FILE`     | 模拟文件修改      | 调试   |
| `make -d`          | 输出详细调试信息    | 调试   |


---

## 4 默认目标与 `.DEFAULT_GOAL`
这里有三个容易混淆的概念：
1. 默认目标：`make` 不带参数时，默认构建谁？
2. `.DEFAULT_GOAL`：如何显式指定默认目标？
3. `.DEFAULT`：如果 make 不知道如何构建某个目标，该怎么办？
### 4.1 默认目标：make 默认构建谁？
#### 4.1.1 make 如何选择默认目标？
假设有一个 Makefile：

```Makefile
clean:
	rm -f *.o app

app: main.o
	gcc $^ -o $@

main.o: main.c
	gcc -c main.c -o main.o
```

现在执行：
```bash
make
```

你可能以为它会构建 `app`，但实际上不是。

*GNU make 默认选择 Makefile 中遇到的第一个符合条件的普通目标。*

这里第一个目标是：
```Makefile
clean:
	rm -f *.o app
```

所以默认目标就是 `clean`。

执行过程：
![[Pasted image 20261217225557.png]]
这就是默认目标的常见陷阱。
#### 4.1.2 什么叫普通目标？
这里需要注意：不是简单地说「第一个出现的目标」就一定是默认目标。

GNU make 会排除一些特殊情况，例如：
- 以 `.` 开头的特殊目标。
- 模式规则，例如 `%.o: %.c`。

看一个例子：
```Makefile
.PHONY: all clean

%.o: %.c
	gcc -c $< -o $@

all: app

app: main.o
	gcc $^ -o $@

clean:
	rm -f *.o app
```

这里：

|目标|是否作为默认目标候选|
|---|---|
|`.PHONY`|否，特殊目标|
|`%.o`|否，模式规则|
|`all`|是|
|`app`|是|
|`clean`|是|

所以直接执行 `make`，默认目标是 `all`。
#### 4.1.3 为什么惯例是把 all 放在第一位？
因为 `all` 通常是一个聚合目标（Aggregate Target）。

它本身不需要生成文件，而是通过依赖关系，把整个项目需要构建的内容组织起来。

例如：
```Makefile
.PHONY: all clean

all: app tests

app: main.o mathutils.o
	gcc $^ -o $@

tests: test.o mathutils.o
	gcc $^ -o $@

main.o: src/main.c include/mathutils.h
	gcc -Iinclude -c $< -o $@

mathutils.o: src/mathutils.c include/mathutils.h
	gcc -Iinclude -c $< -o $@

test.o: tests/test.c include/mathutils.h
	gcc -Iinclude -c $< -o $@

clean:
	rm -f *.o app tests
```

直接执行：
```bash
make
```

构建关系是：
![[Pasted image 20261217225911.png]]
这样就能做到：

|命令|效果|
|---|---|
|`make`|构建 all，即 app 和 tests|
|`make app`|只构建 app 及其依赖|
|`make tests`|只构建 tests 及其依赖|
|`make clean`|执行清理|

>[!NOTE]
>注意：`all` 不是 GNU make 强制要求的名字，只是约定俗成的命名方式。
### 4.2 `.DEFAULT_GOAL`：显式指定默认目标
如果我们不想依赖目标在 Makefile 中的排列顺序，可以使用：
```Makefile
.DEFAULT_GOAL := app

clean:
	rm -f *.o app

app: main.o
	gcc $^ -o $@
```

即使 `clean` 写在 `app` 前面：
```Makefile
clean:
	rm -f *.o app

app: main.o
	gcc $^ -o $@
```

只要前面指定了：
```Makefile
.DEFAULT_GOAL := app
```

执行：
```bash
make
```

就会构建 `app`，而不是 `clean`。
#### 4.2.1 它的本质是什么？
可以把它理解成一个特殊变量：

```Makefile
.DEFAULT_GOAL := app
```

相当于告诉 make：不要按照第一个普通目标来决定默认目标，我明确指定默认目标为 app。

对比一下：
![[Pasted image 20261217230140.png]]
#### 4.2.2 查询当前默认目标
可以通过：
```Makefile
$(.DEFAULT_GOAL)
```

获取当前默认目标的名字。

例如：
```Makefile
.DEFAULT_GOAL := app

.PHONY: all clean

all:
	@echo "all"

app:
	@echo "app"

clean:
	@echo "clean"

show:
	@echo "默认目标是：$(.DEFAULT_GOAL)"
```

执行：
```bash
make show
```

输出：
```
默认目标是：app
```

这里的 `show` 是显式指定的目标，因此执行它并不意味着构建默认目标。
#### 4.2.3 多次赋值，最后一次生效
例如：
```Makefile
.DEFAULT_GOAL := app
.DEFAULT_GOAL := tests

app:
	@echo "构建 app"

tests:
	@echo "构建 tests"
```

最后默认目标是：
```
tests
```
因为最后一次赋值覆盖了前面的值。
#### 4.2.4 赋空值会发生什么？
例如：
```Makefile
.DEFAULT_GOAL := app

.DEFAULT_GOAL :=

clean:
	@echo "clean"

app:
	@echo "app"
```

第二次赋值将默认目标重置为空。

之后 make 会重新按照默认规则寻找第一个普通目标。

因此这里默认目标是：
```
clean
```

>[!NOTE]
>注意：这不是说 make 不再有默认目标，而是让 make 重新自动选择。
### 4.3 `.DEFAULT`：没有规则时的兜底规则
这是最容易和 `.DEFAULT_GOAL` 混淆的地方。

先看一个普通情况：
```Makefile
app: main.o
	gcc $^ -o $@
```

假设我们执行：
```bash
make unknown
```

但是 Makefile 中没有：
```Makefile
unknown:
	...
```

make 也找不到任何能够生成 `unknown` 的隐含规则。

那么就会报错：
```
make: *** No rule to make target 'unknown'. Stop.
```

原因很简单：*make 被要求构建 `unknown`，但是它不知道应该怎样构建它。*
#### 4.3.1 使用 `.DEFAULT` 提供兜底规则
我们可以这样写：
```Makefile
.DEFAULT:
	@echo "不知道如何构建目标：$@"
```

再执行：
```bash
make unknown
```

输出：
```
不知道如何构建目标：unknown
```

这里：
- `.DEFAULT` 是特殊目标。
- 它提供一个兜底 recipe。
- `$@` 表示当前正在尝试构建的目标。

它的作用是：*当 make 找不到其他适用规则来构建某个目标时，使用** `.DEFAULT` **提供的命令。*

>[!NOTICE]
>注意，这不意味着所有错误都会被 `.DEFAULT` 捕获。例如，某个已经找到的 recipe 执行失败，并不会因此转而执行 `.DEFAULT`。
#### 4.3.2 `.DEFAULT` 的工作流程
![[Pasted image 20261218142954.png]]
这里有个重要细节：
`.DEFAULT` 不会覆盖已经存在的显式规则，也不是所有目标都会无条件执行它。
### 4.4 三者的区别总结
这是本节最重要的内容。

| 名称              | 类型         | 解决的问题             |
| --------------- | ---------- | ----------------- |
| 默认目标            | make 的选择机制 | 直接运行 `make` 时构建谁？ |
| `.DEFAULT_GOAL` | 特殊变量       | 如何明确指定默认目标？       |
| `.DEFAULT`      | 特殊目标       | 找不到构建规则时怎么办？      |
用一句话记忆：
![[Pasted image 20261218143044.png]]
### 4.5 一个综合例子
把三个概念放在同一个 Makefile 中：

```Makefile
.DEFAULT_GOAL := app

.PHONY: clean

clean:
	@echo "清理项目"

app:
	@echo "构建主程序"

.DEFAULT:
	@echo "不知道如何构建：$@"
```

分别执行：

| 命令             | 执行结果          |
| -------------- | ------------- |
| `make`         | 执行 `app`      |
| `make app`     | 执行 `app`      |
| `make clean`   | 执行 `clean`    |
| `make unknown` | 执行 `.DEFAULT` |

---

## 5 伪目标 `.PHONY`
这一节讲的是 Makefile 中一个非常重要的机制：*伪目标* `.PHONY`**。**

前面学习过，make 的核心逻辑是：根据目标、依赖以及文件时间戳，判断目标是否需要重新执行。

但这会带来一个问题：`clean`、`test`、`run` 这些目标，通常并不是要生成的文件，而是我们希望 make 执行的某个操作。

如果它们恰好和真实文件重名，就可能发生冲突。
### 5.1 为什么会出现伪目标问题？
#### 5.1.1 make 默认把目标当作文件看待
先看一个简单的 Makefile：
```Makefile
clean:
	rm -f *.o app
```

我们希望执行：
```bash
make clean
```

就删除编译产物。

正常情况下：
```
demo/
├── Makefile
├── main.c
├── main.o
├── mathutils.o
└── app
```

执行 `make clean`：
```
make clean
    │
    ▼
clean 目标需要更新？
    │
    ▼
没有名为 clean 的文件
    │
    ▼
执行 recipe
    │
    ▼
删除 main.o、mathutils.o、app
```

看起来没有问题。

但是，如果目录里恰好出现一个叫 `clean` 的文件：
```
demo/
├── Makefile
├── clean       ← 真实文件
├── main.o
├── mathutils.o
└── app
```

此时执行：
```bash
make clean
```

make 会发现：
- 目标名称是 `clean`
- 当前目录已经存在一个名为 `clean` 的文件
- `clean` 没有依赖
- 它没有理由认为这个文件已经过期

于是 make 可能认为目标已经是最新的，不执行删除命令。

```
make clean
    │
    ▼
clean 文件存在
    │
    ▼
clean 没有依赖
    │
    ▼
make 认为 clean 已经是最新的
    │
    ▼
不执行 rm
```

结果就是：*你想执行清理操作，make 却把 clean 当成一个已经构建完成的文件。*

这就是伪目标要解决的问题。
### 5.2 `.PHONY`：告诉 make 这个目标不是文件
#### 5.2.1 声明伪目标
修改 Makefile：
```Makefile
.PHONY: clean

clean:
	rm -f *.o app
```

这里：
```Makefile
.PHONY: clean
```

意思是：*声明 `clean` 是一个伪目标，不应该把它当成普通文件目标来判断是否需要更新。*

现在即使目录里有真实的 `clean` 文件：
```
demo/
├── Makefile
├── clean       ← 真实文件
├── main.o
├── app
└── mathutils.o
```

执行：
```bash
make clean
```

make 依然会执行：
```bash
rm -f *.o app
```
#### 5.2.2 加上 `.PHONY` 后，执行逻辑变了
![[Pasted image 20261218150248.png]]
所以 `.PHONY` 的核心价值是：
- 避免伪目标与真实文件同名造成冲突。
- 确保伪目标被请求时，其 recipe 不会因为同名文件存在而被跳过。
- 对伪目标不进行普通目标那种文件时间戳判断。
- make 不会为伪目标寻找隐含规则来尝试构建它。

注意一个容易误解的地方：*`.PHONY` 并不意味着这个目标每次运行 `make` **都会自动执行。*

例如：
```Makefile
.PHONY: clean

clean:
	rm -f *.o app
```

执行：
```bash
make app
```

不会因此自动执行 `clean`。

只有当你请求 `clean`，或者某个目标依赖 `clean` 时，它才会参与构建过程。
### 5.3 常见伪目标：它们本质上是操作名称
实际项目中，我们经常会看到：
```Makefile
.PHONY: all clean test run install help
```

这些目标大多不是为了生成同名文件，而是为了提供项目操作入口。

|目标|常见用途|是否通常生成同名文件|
|---|---|---|
|`all`|构建项目主要产物|否|
|`clean`|删除编译产物|否|
|`distclean`|更彻底地清理生成文件|否|
|`install`|安装程序或资源|否|
|`uninstall`|卸载程序或资源|否|
|`test`|执行测试|否|
|`check`|执行检查|否|
|`dist`|打包源码或发行包|不一定|
|`help`|显示帮助信息|否|
|`run`|构建并运行程序|否|
|`format`|格式化代码|否|
|`lint`|执行静态检查|否|

这里的名称都是惯例，不是 make 的关键字。

你完全可以写：
```Makefile
.PHONY: my_build my_clean my_test
```

make 并不要求一定使用 `all`、`clean` 或 `test`。
### 5.4 实用的 help 目标
项目中经常会有一个 `help` 目标，用于告诉使用者可以执行哪些操作。

```Makefile
.PHONY: help

help:
	@echo "可用目标:"
	@echo "  make        构建程序"
	@echo "  make clean  清理"
	@echo "  make run    运行"
	@echo "  make test   测试"
```

执行：
```bash
make help
```

输出：
```
可用目标:
  make        构建程序
  make clean  清理
  make run    运行
  make test   测试
```

这里的 `@` 是 recipe 前缀，表示执行命令时不把命令本身打印出来。

例如：
```Makefile
help:
	echo "Hello"
```

执行时可能先打印命令：
```
echo "Hello"
Hello
```

而：
```Makefile
help:
	@echo "Hello"
```

只打印：
```
Hello
```
### 5.5 伪目标也可以有依赖：聚合目标
```Makefile
.PHONY: all build test

all: build test

build: app

test: app
	./app --selftest

app: main.o mathutils.o
	gcc $^ -o $@

main.o: src/main.c include/mathutils.h
	gcc -Iinclude -c $< -o $@

mathutils.o: src/mathutils.c include/mathutils.h
	gcc -Iinclude -c $< -o $@
```

执行：
```bash
make all
```

依赖关系：
![[Pasted image 20261218150802.png]]
需要理解两个细节：

*第一，`all` 不需要命令*
```Makefile
all: build test
```

它只是表达：当 all 被请求时，需要先完成 build 和 test。

它本身不执行任何 recipe，也不需要生成 `all` 文件。

*第二，共享依赖不会重复构建*
`build` 和 `test` 都依赖 `app`。

make 在一次构建过程中会管理目标的更新状态，通常不会因为两个目标共同依赖 `app`，就把 `app` 重复链接两次。

不过这个例子中，`test` 的 recipe 会在依赖 `app` 构建完成后执行测试。
### 5.6 FORCE 惯用法：没有 .PHONY 时怎么办？
这一节有个历史用法：
```Makefile
clean: FORCE
	rm -f *.o app

FORCE:
```

这里 `FORCE` 是一个没有命令、没有依赖的普通目标。

假设目录中没有 `FORCE` 这个文件：
```
demo/
├── Makefile
├── main.o
└── app
```

当执行：
```bash
make clean
```

make 会检查：
```
clean
  │
  └── 依赖 FORCE
```

由于 `FORCE` 没有对应文件，也没有 recipe 可以生成它，make 会把这个目标视为需要更新的目标。

于是：
```
FORCE 需要更新
    │
    ▼
clean 的依赖发生更新
    │
    ▼
clean 需要更新
    │
    ▼
执行 rm -f *.o app
```

#### 5.6.1 `FORCE` 和 `PHONY` 的区别
|特性|`.PHONY`|`FORCE` 惯用法|
|---|---|---|
|是否为 GNU make 的特殊机制|是|否|
|是否需要定义空目标|不需要|通常需要|
|是否防止同名文件影响目标判断|是|需要避免 FORCE 文件出现|
|是否容易理解|更清晰|属于传统技巧|
|现代 GNU make 是否推荐|推荐|通常不必使用|

注意：`FORCE` 并不是 make 的特殊关键字。

如果有人写：
```
FORCE:
```

make 并不会因为名字叫 `FORCE` 就自动知道它要强制更新。

真正产生效果的是：这个目标没有对应文件，也没有生成它的 recipe，因此它会被认为需要更新。

而 `.PHONY` 是 make 明确支持的机制。
### 5.7 实际项目中应该怎么写？
对于普通 C 项目，可以这样组织：

```Makefile
.PHONY: all clean run test help

all: app

app: main.o mathutils.o
	gcc $^ -o $@

main.o: src/main.c include/mathutils.h
	gcc -Iinclude -c $< -o $@

mathutils.o: src/mathutils.c include/mathutils.h
	gcc -Iinclude -c $< -o $@

run: app
	./app

test: app
	./app --selftest

clean:
	rm -f *.o app

help:
	@echo "make        构建程序"
	@echo "make run    构建并运行"
	@echo "make test   执行测试"
	@echo "make clean  清理产物"
```

各目标的关系：
```
make
 │
 ▼
all
 │
 ▼
app
 ├── main.o
 └── mathutils.o


make run
 │
 ▼
run
 │
 ▼
app
 │
 ▼
执行 ./app


make test
 │
 ▼
test
 │
 ▼
app
 │
 ▼
执行 ./app --selftest


make clean
 │
 ▼
clean
 │
 ▼
删除 *.o 和 app
```

这里最重要的设计原则是：
- `app` 是真实文件目标，应该依赖文件时间戳判断是否需要重新构建。
- `all`、`clean`、`run`、`test`、`help` 是操作型目标，通常应该声明为 `.PHONY`。
- `all` 可以作为默认目标，负责组织项目主要产物。
- 不要把真正要生成的文件目标误声明为伪目标，否则会破坏 make 对文件更新状态的正常判断。

>[!NOTICE]
>一句话总结：真实文件目标负责描述产物及其依赖，伪目标负责提供项目操作入口。

---

## 6 增量构建原理
这一节是 Makefile 中最核心的内容之一：**增量构建（Incremental Build）**。
前面我们已经学过：
- 目标（Target）：要构建什么。
- 依赖（Dependency）：构建它需要什么。
- 规则（Rule）：如何构建它。
- 伪目标（`.PHONY`）：表示一个操作，而不是普通文件。

现在要解决一个问题：*如果项目有 100 个 `.c` 文件，我只修改了其中一个，make 怎么知道应该重新编译哪些文件，而不是全部重新编译？*

答案就是：依赖关系 + 文件修改时间（mtime）。
### 6.1 make 如何决定是否重新构建？
#### 6.1.1 先理解文件修改时间
假设我们有一个非常简单的 C 项目：
```
demo/
├── main.c
├── main.o
└── app
```

构建过程：
```
main.c  ──编译──>  main.o  ──链接──>  app
```

这三个文件都有自己的修改时间（mtime）。

假设：

|文件|修改时间|
|---|---|
|`main.c`|10:00|
|`main.o`|10:01|
|`app`|10:02|

这说明：
- `main.o` 比 `main.c` 新。
- `app` 比 `main.o` 新。

因此，当前的构建产物看起来是最新的。

make 就可以跳过编译和链接。
#### 6.1.2 make 的判断规则
对于一个普通文件目标 `T`，make 主要检查两件事：
1. 目标文件是否存在？
2. 目标的依赖是否比目标更新？

可以画成这样：
![[Pasted image 20261218154252.png]]
这里有一个特别重要的细节：*make 会先递归检查依赖，再决定当前目标是否需要更新。*

例如：

```Makefile
app: main.o
	gcc main.o -o app

main.o: main.c
	gcc -c main.c -o main.o
```

make 不会直接拿 `main.o` 当前的时间戳和 `app` 比较就结束，而是先确保 `main.o` 已经是最新的。
### 6.2 用一个完整例子推演增量构建
我们使用前面学习过的项目：
```
demo/
├── Makefile
├── include/
│   └── mathutils.h
└── src/
    ├── main.c
    └── mathutils.c
```

Makefile：
```Makefile
.PHONY: all clean

all: app

app: main.o mathutils.o
	gcc $^ -o $@

main.o: src/main.c include/mathutils.h
	gcc -Iinclude -c src/main.c -o main.o

mathutils.o: src/mathutils.c include/mathutils.h
	gcc -Iinclude -c src/mathutils.c -o mathutils.o

clean:
	rm -f *.o app
```
#### 6.2.1 第一次构建完成后
假设所有文件时间如下：
![[Pasted image 20261218154657.png]]
执行：
```bash
make
```

make 的检查顺序可以理解为：
##### 6.2.1.1 第一步：检查 main.o
```
main.o
├── src/main.c             10:00
└── include/mathutils.h    假设 09:50
```

`main.o` 是 10:01。

两个依赖都比 `main.o` 旧，因此跳过编译。
##### 6.2.1.2 第二步：检查 mathutils.o
```
mathutils.o
├── src/mathutils.c        10:00
└── include/mathutils.h    09:50
```

两个依赖都比 `mathutils.o` 旧，因此也跳过编译。
##### 6.2.1.3 第三步：检查 app
```
app
├── main.o                 10:01
└── mathutils.o            10:01
```

两个依赖都比 `app` 旧，因此跳过链接。

最终：
```
make: Nothing to be done for 'all'.
```

这就是增量构建：没有必要重新构建的文件，就不重复处理。
#### 6.2.2 修改一个源文件，会发生什么？
现在假设我们只修改了 `main.c`：
```bash
touch src/main.c
```

修改后的时间：

|文件|修改时间|
|---|---|
|`main.c`|10:30|
|`main.o`|10:01|
|`mathutils.c`|10:00|
|`mathutils.o`|10:01|
|`app`|10:02|

我们再次执行：
```bash
make
```

make 会沿着依赖关系检查。
##### 6.2.2.1 第一步：检查 main.o
```
main.o
├── main.c       10:30  ← 比 main.o 新
└── mathutils.h  09:50
```

发现：
```
main.c (10:30) > main.o (10:01)
```

所以必须重新编译：
```bash
gcc -Iinclude -c src/main.c -o main.o
```

假设重新生成的 `main.o` 时间为 10:31。
##### 6.2.2.2 第二步：检查 mathutils.o
```
mathutils.o
├── mathutils.c  10:00
└── mathutils.h  09:50
```

依赖没有比 `mathutils.o` 新，因此不需要重新编译。
##### 6.2.2.3 第三步：检查 app
```
app
├── main.o       10:31  ← 比 app 新
└── mathutils.o  10:01
```

发现：
```
main.o (10:31) > app (10:02)
```

所以需要重新链接：
```bash
gcc main.o mathutils.o -o app
```

整个过程：
![[Pasted image 20261218155110.png]]
最终只有两个操作：
```
1. 重新编译 main.c → main.o
2. 重新链接 main.o + mathutils.o → app
```

`mathutils.c` 没有变化，因此不需要重新编译。

这就是增量构建最有价值的地方：*只重新处理受修改影响的部分。*
#### 6.2.3 如果修改的是头文件呢？
假设我们修改：
```bash
touch include/mathutils.h
```

因为两个 `.o` 都依赖这个头文件：
```
main.o: src/main.c include/mathutils.h

mathutils.o: src/mathutils.c include/mathutils.h
```

所以两个目标都会过期：
```
修改 mathutils.h
       │
       ├──────────────┐
       ▼              ▼
    main.o        mathutils.o
   重新编译        重新编译
       │              │
       └──────┬───────┘
              ▼
             app
           重新链接
```

这也解释了为什么 C 项目中，头文件依赖关系非常重要。

如果 Makefile 漏掉了：
```Makefile
main.o: include/mathutils.h
```

那么修改头文件后，make 可能不知道 `main.o` 需要重新编译，导致程序仍然使用旧的目标文件。

这不是 make 算法出错，而是我们提供的依赖关系不完整。
### 6.3 缺失的依赖：make 为什么会报错？
看下面的规则：
```Makefile
main.o: main.c foo.h
	gcc -c main.c -o main.o
```

假设当前目录：
```
demo/
├── Makefile
├── main.c
└── （没有 foo.h）
```

执行：
```bash
make main.o
```

make 需要先检查 `main.o` 的所有依赖：
```
main.o
├── main.c     存在
└── foo.h      不存在
```

它发现 `foo.h` 不存在，于是尝试寻找能够生成 `foo.h` 的规则。

例如，如果有：
```Makefile
foo.h:
	echo "// generated header" > foo.h
```

那么 make 可以先生成 `foo.h`，再继续构建 `main.o`。

但如果没有任何适用规则，make 就不知道如何满足这个依赖。

于是报错：
```
make: *** No rule to make target 'foo.h',
needed by 'main.o'. Stop.
```

可以把它理解成：
![[Pasted image 20261218155809.png]]
因此，依赖必须满足至少一个条件：
1. 文件已经存在。
2. make 能找到适用的规则来生成它。

>[!NOTE]
>注意：如果依赖是一个伪目标，也不需要对应的真实文件，因为 `.PHONY` 已经告诉 make 它是一个操作型目标。
### 6.4 如何观察 make 的决策过程？
平时我们执行：
```bash
make
```

通常只能看到：
```
gcc -Iinclude -c src/main.c -o main.o
gcc main.o mathutils.o -o app
```

但我们不知道 make 是如何决定这些操作的。

GNU make 提供了一些调试选项。
#### 6.4.1 `--debug=b`：查看基本重建原因
```bash
make --debug=b
```

`b` 表示 basic。

它会显示比较重要的构建决策，例如：
- 为什么某个目标需要重建。
- 为什么某个目标已经是最新的。
- 正在考虑哪个目标。

适合日常学习和排查。
#### 6.4.2 `-d`：显示详细调试信息
```bash
make -d
```

输出会非常多。

可以配合 Linux 的 `less`：
```bash
make -d | less
```

这样就可以上下翻阅。

`-d` 会显示大量规则搜索、隐含规则匹配、文件时间戳比较等细节。
#### 6.4.3 `-n`：只打印命令，不实际执行
```bash
make -n
```

例如：
```
gcc -Iinclude -c src/main.c -o main.o
gcc main.o mathutils.o -o app
```

这可以帮助你提前观察 make 计划执行哪些命令。

注意：`-n` 不是绝对安全的沙箱，递归 make、带 `+` 前缀的命令等情况仍可能实际执行。
#### 6.4.4 `-W`：假装某个文件刚刚修改过
这是一个很适合学习增量构建的选项：

```bash
make -W src/main.c -n
```

`-W FILE` 的意思是：*假装这个文件的修改时间刚刚更新过，但不真正修改文件。*

结合 `-n`：
```bash
make -W src/main.c -n
```

就能观察：
```
如果 main.c 刚刚修改过，
make 会重新执行哪些命令？
```

它非常适合测试依赖关系是否正确。

例如：

| 命令                               | 观察目的                |
| -------------------------------- | ------------------- |
| `make -n`                        | 当前需要执行什么            |
| `make -W src/main.c -n`          | 假设 main.c 修改后需要执行什么 |
| `make -W include/mathutils.h -n` | 假设头文件修改后需要执行什么      |

这里 `-W` 是 make 的模拟时间戳选项，不会真的修改源文件。
### 6.5 时间戳带来的陷阱
到这里，你应该已经发现：

make 判断文件是否需要重新构建，主要依赖的是*修改时间，而不是文件内容*。

这既是增量构建高效的原因，也是它可能出错的原因。
#### 6.5.1 make 不会比较文件内容
假设：
```
main.c  修改时间：10:00
main.o  修改时间：10:01
```

此时 make 认为 `main.o` 是最新的。

但假设有人修改了 `main.c` 的内容，却又把它的修改时间恢复成 09:59：
```
main.c  修改时间：09:59  ← 内容实际上已经变化
main.o  修改时间：10:01
```

make 只看时间戳：
```
main.c (09:59) < main.o (10:01)
```

所以它会跳过编译。

结果：*源代码已经改变，但目标文件没有重新编译。*

这就是时间戳机制的局限性。
#### 6.5.2 常见问题汇总
|场景|可能产生的后果|原因|
|---|---|---|
|时钟不同步（NFS、虚拟机、容器）|漏编或反复重编|文件时间戳不符合实际修改顺序|
|Git 切换分支或版本|触发大量重编|工作区文件被更新，mtime 发生变化|
|修改内容但保留旧 mtime|漏编|make 不检查文件内容|
|命令生成了比依赖更旧的文件|每次都重编|目标始终比依赖旧|
|命令没有真正生成目标文件|每次都重编|目标始终不存在|

这里特别解释两个容易忽略的情况。
##### 6.5.2.1 情况一：命令生成了比依赖更旧的文件
假设：
```
input.c   10:30
output.o  10:20
```

make 判断：
```
input.c 比 output.o 新
```

于是执行：
```
output.o: input.c
	gcc -c input.c -o output.o
```

但由于某种原因，生成的 `output.o` 时间仍然是 10:20。

下一次运行 make：

```
input.c   10:30
output.o  10:20
```

依赖依然比目标新。

于是又编译一次。

如果每次生成的目标时间都没有更新到依赖之后，就会不断重复。
##### 6.5.2.2 情况二：命令没有真正生成目标文件
例如：
```Makefile
app: main.o
	echo "开始构建 app"
```

注意，这个 recipe 只是打印一句话，并没有生成 `app` 文件。

第一次执行：
```bash
make app
```

输出：
```
开始构建 app
```

但目录中依然没有 `app`。

第二次执行：
```bash
make app
```

make 发现 `app` 仍然不存在，因此再次执行 recipe。

于是每次都会执行。
![[Pasted image 20261218160812.png]]
所以有一条重要原则：*对于普通文件目标，recipe 应该真正生成或更新对应的目标文件。*

当然，也有一些有意不生成同名文件的特殊规则，例如 `.PHONY` 操作型目标；它们不遵循普通文件目标的时间戳判断。
### 6.6 本节最重要的知识：make 并不理解 C 代码
最后把整个机制串起来。

假设：
```Makefile
app: main.o mathutils.o
	gcc $^ -o $@

main.o: src/main.c include/mathutils.h
	gcc -Iinclude -c $< -o $@

mathutils.o: src/mathutils.c include/mathutils.h
	gcc -Iinclude -c $< -o $@
```

make 并不知道：
- `main.c` 中具体修改了哪一行。
- 修改的代码是否真的影响程序。
- 哪个 C 函数调用了哪个函数。
- 哪个头文件中的声明发生了变化。

它只知道我们告诉它的依赖关系：
```
                    app
                   /   \
                  /     \
              main.o   mathutils.o
                / \       / \
               /   \     /   \
          main.c  mathutils.h  mathutils.c
```

可以把增量构建总结成：
![[Pasted image 20261218160921.png]]

---

## 7 命令前缀:`@`、`-`、`+`
这一节讲的是 Makefile 中命令行前面的特殊前缀。

前面我们学习了 Makefile 的目标、依赖、规则，知道了 make 会根据依赖关系决定执行哪些命令。

但是还有一个问题：当 make 决定执行一条命令时，make 自己应该怎么处理这条命令？

例如：
- 执行之前，要不要把命令打印出来？
- 命令执行失败了，要不要终止构建？
- 用户使用 `make -n` 进行模拟时，某些命令是否仍然需要执行？

这些就是 `@`、`-`、`+` 三个前缀要解决的问题。
### 7.1 先理解默认行为
先看一个最简单的 Makefile：
```
hello:
	echo "Hello"
```

执行：
```bash
make hello
```

输出：
```
echo "Hello"
Hello
```

这里其实发生了两件事：
![[Pasted image 20261218211518.png]]
所以默认情况下：*make 会先回显命令，再执行命令。*

这里的回显（echoing）就是把即将执行的命令显示出来。
### 7.2 `@`：禁止回显命令
#### 7.2.1 基本用法
在命令前面加 `@`：
```
hello:
	@echo "Hello"
```

执行：
```bash
make hello
```

输出：
```
Hello
```

对比一下：

|写法|make 是否打印命令|是否执行命令|
|---|---|---|
|`echo "Hello"`|是|是|
|`@echo "Hello"`|否|是|

注意：`@` *只是禁止 make 打印命令，并不会禁止命令执行。*
#### 7.2.2 为什么需要`@`？
假设我们正在编译一个大型 C 项目。

如果有 100 个源文件：
```
%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@
```

默认输出可能是：
```
gcc -Wall -O2 -c main.c -o main.o
gcc -Wall -O2 -c math.c -o math.o
gcc -Wall -O2 -c user.c -o user.o
gcc -Wall -O2 -c database.c -o database.o
...
```

这些命令可能会占据大量屏幕空间。

我们可以改成：
```
%.o: %.c
	@echo "  CC    $@"
	@$(CC) $(CFLAGS) -c $< -o $@
```

输出：
```
  CC    main.o
  CC    math.o
  CC    user.o
  CC    database.o
```

这样就形成了一种简洁的构建日志风格。

这里顺便回顾一下：

| 自动变量 | 含义      |
| ---- | ------- |
| `$@` | 当前规则的目标 |
| `$<` | 第一个依赖   |
| `$^` | 所有依赖    |
例如：
```Makefile
main.o: main.c
	@echo "  CC    $@"
	@$(CC) -c $< -o $@
```

其中：
- `$@` → `main.o`
- `$<` → `main.c`
#### 7.2.3 `make -s` 和 `.SILENT`:
如果希望整个构建过程都不回显命令，可以使用：
```bash
make -s
```

也可以在 Makefile 中写：
```Makefile
.SILENT:
```

如果只希望某个目标不回显：
```Makefile
.SILENT: clean
```

这样 `clean` 目标中的命令就不会被 make 回显。

>[!NOTE]
>注意：`-s` 和 `.SILENT` 控制的是命令回显，不是禁止命令执行。
### 7.3 `-`：忽略命令执行失败
这是一个非常重要的前缀。
#### 7.3.1 先理解 make 默认的错误处理
假设我们有：
```
clean:
	rm main.o
	echo "清理完成"
```

如果 `main.o` 不存在：
```bash
make clean
```

可能得到：
```
rm main.o
rm: cannot remove 'main.o': No such file or directory
make: *** [Makefile:2: clean] Error 1
```

为什么没有执行第二条命令？

因为：*make 默认认为：规则中的任何一条命令失败，都意味着当前目标构建失败。*

我们可以把它理解成：
![[Pasted image 20261218213808.png]]
Shell 命令执行完毕后会返回退出状态码：
- `0`：通常表示成功。
- 非 `0`：通常表示失败。

make 根据这个状态码判断是否继续。
#### 7.3.2 使用 `-` 忽略错误
现在修改 Makefile：
```Makefile
clean:
	-rm main.o
	echo "清理完成"
```

注意第一条命令前面的 `-`。

执行：
```bash
make clean
```

即使 `main.o` 不存在，make 也不会因为这条命令失败而终止。

它会继续执行：
```
rm main.o
rm: cannot remove 'main.o': No such file or directory
echo "清理完成"
清理完成
```

这里的含义是：*这条命令即使返回非 0，make 也允许继续执行后续命令。*

>[!NOTE]
>注意一个容易误解的地方：`-` 并不是让命令执行成功，而是让 make 忽略这条命令的失败状态。
### 7.4 为什么更推荐 `rm -f`？
实际上，清理文件时通常更推荐：
```
clean:
	rm -f main.o
	rm -f app
```

`rm -f` 的含义是：
- 文件存在：删除文件。
- 文件不存在：不报错。
- 不会因为文件不存在而返回失败。

这比：
```Makefile
clean:
	-rm main.o
```
更加明确。

两者的区别：

| 写法             | 作用                |
| -------------- | ----------------- |
| `-rm main.o`   | 允许 rm 失败，但忽略失败    |
| `rm -f main.o` | 让 rm 本身不因文件不存在而失败 |
记忆：`-` 是 make 层面的错误处理，`-f` 是 `rm` 命令自身的行为。
### 7.5 `+`：在模拟执行模式下仍然执行命令
这个前缀稍微特殊一些。
要理解它，必须先了解 make 的三个参数：

|参数|含义|
|---|---|
|`-n`|只打印命令，不实际执行（模拟执行）|
|`-q`|只检查目标是否需要更新，不实际构建|
|`-t`|不实际执行构建命令，而是将目标标记为最新|

其中 `-n` 最容易理解。
#### 7.5.1 `make -n` 的作用
例如：
```
hello:
	echo "Hello"
```

执行：
```bash
make -n hello
```

输出：
```
echo "Hello"
```

但不会真正输出：
```
Hello
```

因为 `-n` 的作用就是：*告诉 make：把准备执行的命令打印出来，但不要真的执行。*

这对于检查构建过程非常有用。

例如：
```bash
make -n
```

可以提前查看整个项目准备执行哪些编译命令。
#### 7.5.2 `+` 的作用
现在看：
```
hello:
	+echo "Hello"
```

执行：
```bash
make -n hello
```

结果：
```
echo "Hello"
Hello
```

你会发现：虽然使用了 `-n`，命令仍然执行了。

这就是 `+` 的作用：即使处于 `make -n`**、**`make -q`**、**`make -t` 等特殊模式下，这条命令仍然需要执行。

当然，`+` 不代表无条件执行。正常的目标更新判断仍然存在，只有 make 决定处理该目标时，才涉及这条命令。
### 7.6 为什么需要 `+`？
主要是为了递归调用 make。

什么叫递归调用？

就是一个 Makefile 再去调用另一个 Makefile。

假设项目结构：
```
project/
│
├── Makefile
│
└── subdir/
    ├── Makefile
    ├── main.c
    └── math.c
```

顶层 Makefile：
```
all:
	$(MAKE) -C subdir
```

这里：
```
$(MAKE)
```

实际上就是当前使用的 make 程序。

而：
```bash
make -C subdir
```

表示进入 `subdir` 目录执行其中的 Makefile。

于是形成：
![[Pasted image 20261218215110.png]]
这里有一个问题：

如果执行：
```bash
make -n
```

我们希望顶层 make 只展示构建计划，而不是意外地启动子 make，导致子目录中的命令实际执行。

但是递归 make 有特殊处理机制。

因此 GNU make 规定：使用 `$(MAKE)` 的命令具有特殊地位，即使没有显式写 `+`， 也会自动获得`+` 的效果。

所以：
```
all:
	$(MAKE) -C subdir
```

和：
```
all:
	+$(MAKE) -C subdir
```

对于递归 make 而言，通常不需要额外写 `+`。

这也是为什么递归调用 make 时推荐使用 `$(MAKE)`，而不是直接写死 `make`。
### 7.7 三种前缀可以组合使用
前面三个前缀分别解决三个不同的问题：

|前缀|解决的问题|作用|
|---|---|---|
|`@`|是否显示命令？|不回显|
|`-`|命令失败怎么办？|忽略错误|
|`+`|特殊模式下是否执行？|强制执行该命令|

它们可以组合。

例如：
```
clean:
	@-rm -f temp
```

含义：
1. `@`：不回显这条命令。
2. `-`：即使命令失败，也不让 make 因此终止。

再看：
```
sub:
	+@$(MAKE) -C subdir
```

含义：
- `+`：在特殊模式下仍然执行。
- `@`：不回显这条命令。

不过，递归 make 已经自动具有 `+` 的效果，所以这里显式写 `+` 主要是为了强调。
### 7.8 三个特殊目标
除了命令前缀，Makefile 还提供了几个特殊目标。

它们不是普通的文件目标，而是用来改变 make 的行为。
#### 7.8.1 `.SILENT:`：禁止回显
```
.SILENT:
```

表示整个 Makefile 中的命令默认不回显。

如果只指定一个目标：
```
.SILENT: clean
```

那么只对 `clean` 目标的命令生效。

它与 `@` 的区别：

| 写法               | 作用范围        |
| ---------------- | ----------- |
| `@command`       | 当前这一条命令     |
| `.SILENT:`       | 整个 Makefile |
| `.SILENT: clean` | 指定目标的命令     |
#### 7.8.2 `.IGNORE:`：忽略错误
```
.IGNORE:
```

表示忽略所有命令的错误。

也可以指定目标：
```
.IGNORE: clean
```

表示忽略 `clean` 目标中命令的错误。

与 `-` 的区别：

|写法|作用范围|
|---|---|
|`-command`|当前这一条命令|
|`.IGNORE:`|整个 Makefile|
|`.IGNORE: clean`|指定目标|

一般不建议全局使用 `.IGNORE:`。

因为编译过程中如果真正出现错误，例如：

```
app:
	gcc main.c -o app
```

你通常希望 make 立即停止，而不是忽略错误继续执行。
#### 7.8.3 `.DELETE_ON_ERROR:`：失败时删除不完整的目标文件
这个非常值得理解。

假设我们有：
```
app: main.c
	gcc main.c -o app
```

编译器开始生成 `app`。

但是编译过程中发生错误。

可能出现这种情况：
```
app 文件已经创建
        ↓
编译过程发生错误
        ↓
gcc 返回非 0
        ↓
make 判断目标构建失败
```

问题来了：
虽然构建失败了，但是磁盘上可能已经存在一个不完整的 `app` 文件。

如果不删除它，下一次执行 make 时可能遇到问题。

例如：
```
app 文件存在
        ↓
app 的修改时间又比 main.c 新
        ↓
make 认为 app 不需要重新构建
        ↓
错误地保留了不完整的 app
```

因此 GNU make 提供了：
```
.DELETE_ON_ERROR:
```

它的作用是：*当规则执行失败，并且目标文件已经被修改时，make 会删除这个目标文件。*

可以理解成：
![[Pasted image 20261218215719.png]]
一般可以直接在 Makefile 开头写：
```
.DELETE_ON_ERROR:
```

这样就对整个 Makefile 生效。

>[!NOTE]
>注意：它不是删除所有失败构建相关的文件，而是针对失败规则中已经被修改的目标文件。

---
## 8 注释与续行
### 8.1 注释（Comments）
#### 8.1.1 Makefile 中的注释符号
Makefile 使用 `#` 表示注释。

基本规则：从 `#` 开始，直到当前行结束，后面的内容都被视为注释。

例如：
```
# 这是一个注释

CC = gcc

# 编译器选项
CFLAGS = -Wall -g
```

Make 处理时，可以理解为：
```
CC = gcc
CFLAGS = -Wall -g
```

注释不会参与变量赋值、规则匹配和命令执行。
#### 8.1.2 行尾注释的空格陷阱
看一个例子：
```
CC = gcc        # 使用 GCC 编译器
```

你可能认为：
```
CC = gcc
```

但实际上，这里有一个细节。

在 GNU Make 中，变量赋值行的注释处理与变量值的空白处理有关系。

对于上面的写法，`#` 前面的空格可能保留在变量值中。

可以把它理解为：
```
CC = gcc        
```

也就是说，变量值末尾可能存在空格。

例如：
```
OUTPUT = build/app    
```

如果后续拼接其他字符串：
```
TARGET = $(OUTPUT).exe
```

可能得到：
```
build/app    .exe
```

>[!NOTE]
>注意：GNU Make 对变量赋值行末尾的空白有具体的处理规则，不能简单认为所有空格都会被保留；这里重点是注释符号之前的空格可能成为变量值的一部分。

#### 8.1.3 推荐写法：
```
# 使用 GCC 编译器
CC = gcc

# 编译选项
CFLAGS = -Wall -g
```

把注释放在独立一行，可以避免这类问题。
### 8.2 命令行中的 `#`
这是另一个非常重要的区别。

先看：
```
all:
	echo hi   # 输出 hi
```

这里的 `echo hi` 是 Makefile 的命令行。

它有一个特殊身份：*以 Tab 开头的行，属于交给 Shell 执行的命令。*

因此，这里的 `#` 并不是由 Make 作为 Makefile 注释处理的。

而是：
1. Make 识别出这是一条命令。
2. Make 将命令交给 Shell。
3. Shell 识别 `#` 为注释。
4. Shell 执行 `echo hi`。

可以理解为：
![[Pasted image 20261219144246.png]]
这里有个容易混淆的地方：
Make 默认会先回显正在执行的命令，所以终端中可能看到：
```
echo hi   # 输出 hi
hi
```

第一行是命令回显，第二行才是程序的实际输出。

如果希望 Make 不回显命令，可以在命令前加 `@`：

```
all:
	@echo hi   # 输出 hi
```

此时通常只看到：
```
hi
```
### 8.3 如果想在 Makefile 中使用真正的 `#` 呢？
例如，你希望变量值中包含：
```
file#1.c
```

但是 Make 会把 `#` 识别成注释符号。

因此需要转义：
```
FILE = file\#1.c
```

这样就可以在变量值中使用字面意义上的 `#`。

>[!NOTE]
>注意，这里讨论的是 Makefile 语法层面的转义。如果变量值随后交给 Shell，还需要考虑 Shell 自身的引用和转义规则。

### 8.4 续行（Line Continuation）
#### 8.4.1 为什么需要续行？
假设我们有一个项目：
```
project/
├── main.c
├── mathutils.c
├── util.c
└── Makefile
```

我们需要定义源文件列表：
```
SRCS = main.c mathutils.c util.c
```

如果源文件越来越多，一行可能变得很长：
```
SRCS = main.c mathutils.c util.c network.c database.c logger.c config.c
```

为了方便阅读，可以把它拆成多行。

Makefile 使用反斜杠 `\` 表示续行：
```
SRCS = main.c \
       mathutils.c \
       util.c \
       network.c
```

这里的 `\` 表示：*当前逻辑行还没有结束，下一行继续当前内容。*

Make 会把它们视为一条完整的变量定义。

逻辑上相当于：
```
SRCS = main.c mathutils.c util.c network.c
```

注意：*反斜杠必须是行尾最后一个字符，后面不能再有空格。*

错误示例：
```
SRCS = main.c \    
       mathutils.c
```

这里 `\` 后面有空格，可能导致续行失效。
#### 8.4.2 变量定义中的续行
先记住一个重要规则：*在变量定义中，反斜杠加换行会被替换为一个空格。*

例如：
```
SRCS = main.c \
       mathutils.c \
       util.c
```

最终变量内容相当于：
```
main.c mathutils.c util.c
```

为什么需要替换为空格？

因为如果直接删除换行：
```
main.cmathutils.cutil.c
```

文件名就全部连在一起了。

所以 Make 用一个空格连接各部分。

可以把它理解为：
![[Pasted image 20261219144634.png]]
#### 8.4.3 命令中的续行
这里和变量定义有一个重要区别。

看下面的例子：
```
app: $(OBJS)
	$(CC) $(LDFLAGS) \
	      $(OBJS) \
	      $(LDLIBS) \
	      -o $@
```

这是一个链接命令。

如果所有内容都写在一行：
```
app: $(OBJS)
	$(CC) $(LDFLAGS) $(OBJS) $(LDLIBS) -o $@
```

命令会非常长。

所以我们使用 `\` 拆成多行。

在命令中，Make 会保留反斜杠和换行，将其交给 Shell 处理。

Shell 自己也认识：
```bash
\
```

因此，Shell 会将多行命令连接成一条命令执行。

最终效果相当于：
```bash
gcc $(LDFLAGS) $(OBJS) $(LDLIBS) -o app
```

这里需要注意：
- Make 负责识别命令行。
- Shell 负责解释命令中的反斜杠续行。
- `$@` 是 Make 的自动变量，会在交给 Shell 前展开成目标名称。

这就是为什么变量定义中的续行和命令中的续行，不能完全按照同一种方式理解。
#### 8.4.4 续行中的 Tab 是怎么回事？
这是比较容易让初学者困惑的地方。

先看：
```
app: $(OBJS)
	$(CC) \
	    $(OBJS) \
	    -o $@
```

第二行开头是 Tab。

第三行和第四行看起来有缩进。

在 Makefile 中，命令行必须以 Tab 开头。

对于反斜杠续接的命令，GNU Make 会处理续接行的前导空白，使其成为同一条命令的一部分，而不是把它当成新的 Makefile 命令行。

因此：
```
app: $(OBJS)
	$(CC) \
	    $(OBJS) \
	    -o $@
```

仍然是一条命令，而不是三条独立命令。
#### 8.4.5 空行与行格式
这一节实际上是在讲 Makefile 的语法识别规则。

普通编程语言中，我们经常认为换行只是为了排版。

但 Makefile 不完全一样。*Make 会根据行首字符，以及当前是否处于规则的命令上下文，判断这一行是什么。*
##### 8.4.5.1 空行
例如：
```
CC = gcc


CFLAGS = -Wall -g


all:
	gcc main.c -o app
```

这里的空行不会产生任何实际作用。

它们只是为了提高可读性。

Make 会忽略普通空行。
##### 8.4.5.2 为什么 Tab 特别重要？
这是 Makefile 最特殊的语法规则之一。

先看：
```
all:
	gcc main.c -o app
```

这里：
```
all:
```

表示定义一个名为 `all` 的目标。

下一行以 Tab 开头：
```bash
	gcc main.c -o app
```

因此 Make 知道：

这是一条属于 `all` 目标的命令。

但是，如果你写成：
```
all:
gcc main.c -o app
```

就会出问题。

因为第二行没有 Tab。

Make 不会把它识别为 `all` 的命令。

通常会报错，因为它不是合法的变量定义、规则或其他有效的 Makefile 语法。

正确写法：
```
all:
	gcc main.c -o app
```

这里的 Tab 不是普通缩进，而是 Makefile 语法的一部分。
##### 8.4.5.3 没有规则上下文时，Tab 会怎样？
看这个例子：
```
	gcc main.c -o app

all:
	./app
```

第一行以 Tab 开头。

但是在它之前，并没有定义规则。

所以 Make 不知道这条命令属于哪个目标。

于是会报错：
```
*** commands commence before first target. Stop.
```

它的意思是：*在第一个目标出现之前，就遇到了命令。*

也就是说：
```bash
	gcc main.c -o app
```

没有所属的规则。

因此是不合法的。
### 8.5 Makefile 的基本结构
我们把上面讲过的内容组合起来：
```
# 编译器
CC = gcc

# 编译选项
CFLAGS = -Wall -g

# 源文件
SRCS = main.c \
       mathutils.c \
       util.c

# 目标文件
OBJS = $(SRCS:.c=.o)

# 默认目标
all: app

# 链接
app: $(OBJS)
	$(CC) $(OBJS) -o $@

# 编译
%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

# 清理
clean:
	rm -f $(OBJS) app

.PHONY: all clean
```

观察一下：

|内容|Make 的解释|
|---|---|
|`# 编译器`|注释|
|`CC = gcc`|变量定义|
|`SRCS = main.c \`|变量定义，使用续行|
|`all: app`|规则|
|`$(CC) $(OBJS) -o $@`|命令|
|空行|忽略|
|`.PHONY: all clean`|特殊目标声明|

---
## 9 多命令与 shell 调用方式
这一节要解决一个新的问题：*Make 执行规则中的命令时，到底是怎样调用 Shell 的？*

如果你理解了这一点，就能解释很多看起来很奇怪的问题：
- 为什么 `cd src` 执行了，下一行 `pwd` 却回到了原目录？
- 为什么上一行定义的 Shell 变量，下一行就消失了？
- 为什么 Shell 变量 `$f` 必须写成 `$$f`？
- 为什么 Bash 中能运行的命令，放进 Makefile 却报错？
- `.ONESHELL` 到底改变了什么？

我们从最基础的执行模型开始。
### 9.1 每条命令一个独立的 Shell 进程
#### 9.1.1 先理解什么是 Shell 进程
你平时在 Linux 终端中执行命令：
```bash
pwd
cd /home
ls
```

实际上，你是在一个 Shell 进程中执行这些命令。

例如，你打开 Ubuntu 终端，系统启动一个 Bash 或其他 Shell 进程。

这个 Shell 负责：
1. 接收你输入的命令。
2. 解析命令。
3. 启动相应程序。
4. 管理环境变量、当前工作目录等 Shell 状态。

例如：
```bash
cd /home
pwd
```

执行结果：
```bash
/home
```

为什么？

因为 `cd` 修改的是当前 Shell 进程的工作目录。

第二条命令 `pwd` 仍然在同一个 Shell 进程中执行，所以它能看到目录变化。
#### 9.1.2 Makefile 的执行方式不一样
看下面这个 Makefile：
```
test:
	cd src
	pwd
```

你可能认为它等价于：
```bash
cd src
pwd
```

但实际上不是。

GNU Make 默认会对规则中的每一条命令分别启动一个 Shell。

可以把它理解成：

```
/bin/sh -c "cd src"

/bin/sh -c "pwd"
```

注意：这里启动了两个独立的 Shell 进程。
![[Pasted image 20261219163034.png]]
所以最终输出：
```
/home/me/demo
```

而不是：
```
/home/me/demo/src
```

*核心原因：每一行命令都有独立的 Shell 进程，它们的工作目录不会互相传递。*
#### 9.1.3 从 C 语言角度理解
你可以把它理解成进程之间的状态隔离。

假设有两个独立进程：
```
进程 A                    进程 B
  |                         |
  | 当前目录 = demo          | 当前目录 = demo
  |                         |
  | cd src                  | pwd
  |                         |
  | 当前目录 = demo/src     | 当前目录仍然是 demo
  |                         |
  | 退出                    | 输出 demo
```

这与 C 语言中两个独立进程拥有各自的进程状态是类似的。

不过需要注意：Make 启动的 Shell 子进程通常会继承父进程的初始工作目录和环境，但子进程修改自己的工作目录，不会反向修改 Make 或其他 Shell 的工作目录。

这就是为什么不能把 Makefile 的多行命令，简单理解为在一个终端中依次输入多条命令。
### 9.2 正确写法：让多条操作处于同一个 Shell
既然每一行命令都有独立的 Shell，那么如果我们希望多条操作共享工作目录，应该怎么办？

有两种常见方式。
#### 9.2.1 使用 `&&`
```
test:
	cd src && pwd
```

这里虽然有两个操作：
```
cd src
pwd
```

但它们属于同一条 Make 命令。

Make 启动一个 Shell：
```bash
/bin/sh -c "cd src && pwd"
```

因此两个操作在同一个 Shell 进程中执行。

结果：
```
/home/me/demo/src
```
#### 9.2.2 使用`;`
也可以写成：
```
test:
	cd src; pwd
```

这里的分号表示：*前一个命令结束后，继续执行下一个命令。*

所以：
```bash
cd src; pwd
```

同样可以输出：
```
/home/me/demo/src
```
#### 9.2.3 `;` 与 `&&` 的区别
这是非常重要的知识点。

假设我们执行：
```
cd nonexist
rm -rf *
```

第一条命令失败，因为目录不存在。

如果使用分号：
```
cd nonexist; rm -rf *
```

Shell 的执行逻辑是：
1. 尝试进入 `nonexist`。
2. 进入失败。
3. 不管第一条命令是否成功，继续执行 `rm -rf *`。

这可能造成严重后果。

因为当前目录没有改变，删除操作仍然发生在原目录。

如果使用 `&&`：
```bash
cd nonexist && rm -rf *
```

执行逻辑是：
1. 尝试进入 `nonexist`。
2. 进入失败。
3. 不执行后面的 `rm -rf *`。

对比：

| 运算符    | 执行条件               |
| ------ | ------------------ |
| `;`    | 前一个命令结束后，无论成功失败都继续 |
| `&&`   | 前一个命令成功，才执行后一个命令   |
| `\|\|` | 前一个命令失败，才执行后一个命令   |
再看一个例子：
```bash
mkdir build && cd build && pwd
```

只有前面的操作全部成功，才会继续向后执行。
#### 9.2.4 使用反斜杠拆分长命令
前面学过 Makefile 的续行。

现在可以把它和 Shell 命令结合起来：
```
test:
	cd src && \
	pwd && \
	ls
```

这里要特别注意：

虽然写成了三行，但反斜杠把它们连接成了一条命令。

Make 最终交给 Shell 的逻辑相当于：
```bash
cd src && pwd && ls
```

因此：
- `cd` 修改当前 Shell 的工作目录。
- `pwd` 在新目录中执行。
- `ls` 也在新目录中执行。

这就是使用续行连接多个 Shell 操作的意义。
### 9.3 Shell 变量与 `$$`
这一节是 Makefile 初学者最容易犯错的地方之一。

因为这里同时存在两套变量系统：
1. Makefile 自己的变量系统。
2. Shell 自己的变量系统。

它们都使用 `$`，但含义完全不同。
#### 9.3.1 先认识 Shell 变量
在 Bash 中，可以定义一个变量：
```bash
name="Tom"
```

然后使用：
```bash
echo $name
```

输出：
```
Tom
```

这里的 `$name` 是 Shell 的变量引用。

Shell 还支持使用花括号：
```bash
echo ${name}
```

两种写法都可以。
#### 9.3.2 Makefile 也使用 `$`
例如：
```
CC = gcc
```

引用 Makefile 变量：
```
app:
	$(CC) main.c -o app
```

这里的：
```
$(CC)
```

由 Make 处理。

Make 会先把它展开：
```bash
gcc main.c -o app
```

然后交给 Shell 执行。

问题来了：如果我们想在 Makefile 命令中使用 Shell 变量：
```
list:
	for f in *.c; do echo $f; done
```

你可能认为 `$f` 会被 Shell 识别为变量。

但是 Make 会先处理命令行中的 `$`。

它看到：
```
$f
```

会将其解释为 Make 的单字符变量 `f`。

由于 Makefile 中没有定义 `f`，所以它通常展开为空字符串。

结果相当于：
```
for f in *.c; do echo ; done
```

这就出问题了。
#### 9.3.3 为什么要写 `$$`？
Makefile 使用一个特殊规则：

如果想让一个 `$` 原样传递给 Shell，就需要在 Makefile 中写成 `$$`。

例如：
```
list:
	for f in *.c; do echo $$f; done
```

执行过程：
![[Pasted image 20261219164128.png]]
假设当前目录有：
```
main.c
math.c
util.c
```

执行：
```bash
make list
```

输出：
```
main.c
math.c
util.c
```

所以记住：

| 想使用的变量          | Makefile 中的写法 | 最终交给 Shell |
| --------------- | ------------- | ---------- |
| Make 变量 `CC`    | `$(CC)`       | 展开后的变量值    |
| Shell 变量 `f`    | `$$f`         | `$f`       |
| Shell 变量 `name` | `$$name`      | `$name`    |
| Shell PID       | `$$$$`        | `$$`       |
### 9.4 为什么 `$$$$` 可以获取 Shell PID？
在 Shell 中：
```bash
echo $$
```

这里的 `$$` 是一个特殊变量，表示当前 Shell 的进程 ID（PID）。

但是在 Makefile 中，如果直接写：
```
pid:
	echo $$
```

Make 会把 `$$` 转换为一个 `$`。

传给 Shell 的是：
```bash
echo $
```

这并不是我们想要的结果。

所以应该写：
```
pid:
	echo $$$$
```

处理过程：
```
Makefile 中：$$$$
       ↓ Make 展开
Shell 中：$$
       ↓ Shell 展开
当前 Shell 的 PID
```

记忆口诀：想让 Shell 看见几个 `$`，Makefile 中就写几个 `$` 的两倍。
### 9.5 Shell 变量不跨行
理解了独立 Shell 进程后，这一节就很好理解了。

看下面的例子：
```
x:
	FOO=bar
	echo $$FOO
```

你可能认为：第一行定义了 `FOO=bar`，第二行应该能够读取它。

但实际上输出为空。
#### 9.5.1 原因是什么？
因为 Make 默认给每一行命令启动一个独立 Shell。

第一行：
```bash
/bin/sh -c "FOO=bar"
```

Shell A 定义了变量：
```bash
FOO = bar
```

然后 Shell A 退出。

第二行：
```bash
/bin/sh -c "echo $FOO"
```

Shell B 是一个新的进程。

它没有继承 Shell A 内部定义的普通 Shell 变量。

因此：
```
FOO = 未定义
```

输出为空。
#### 9.5.2 正确写法一：使用分号
```
x:
	FOO=bar; echo $$FOO
```

两个操作放在同一条命令中。

所以它们使用同一个 Shell。

输出：
```
bar
```
#### 9.5.3 正确写法二：使用反斜杠续行
```
x:
	FOO=bar; \
	echo $$FOO
```

这里仍然是一条 Shell 命令。

最终相当于：
```bash
FOO=bar; echo $FOO
```

因此也能正常输出。

注意：这里的 `FOO=bar` 是 Shell 变量赋值。如果写成 `FOO=bar command`，则属于给特定命令设置环境变量，语义有所不同。
#### 9.5.4 这里还有一个值得理解的知识点
为什么子进程能够继承父进程的环境变量，却不能继承父进程的普通 Shell 变量？

因为它们不是同一种东西。

例如：
```bash
FOO=bar
```

这是定义 Shell 变量。

而：
```bash
export FOO=bar
```

除了定义变量，还将它标记为环境变量。

子进程启动时，可以继承父进程的环境变量。
例如：
```bash
export FOO=bar
sh -c 'echo "$FOO"'
```

输出：
```
bar
```

但注意：即使使用 `export`，也不能让默认模式下 Makefile 的下一行自动获得上一行 Shell 的状态。

因为下一行的 Shell 不是上一行 Shell 的子进程，而是 Make 另外启动的进程。

这个区别非常重要。
### 9.6 `.ONESHELL`：整个规则使用一个 Shell
前面我们一直在讲：

默认情况下，每条命令使用独立 Shell。

那么，有没有办法改变这个行为？

有。

GNU Make 提供了一个特殊目标：
```
.ONESHELL:
```

它的意思是：*让每个规则中的所有命令行，都交给同一个 Shell 执行。*

>[!NOTE]
>注意：是每个规则一个 Shell，而不是整个 Makefile 只有一个 Shell。
#### 9.6.1 不使用 `.ONESHELL`
```
test:
	cd src
	pwd
	FOO=bar
	echo $$FOO
```

默认情况下：

| 命令           | Shell | 结果          |
| ------------ | ----- | ----------- |
| `cd src`     | A     | 只修改 A 的工作目录 |
| `pwd`        | B     | 输出原目录       |
| `FOO=bar`    | C     | 只在 C 中定义变量  |
| `echo $$FOO` | D     | 输出空         |
#### 9.6.2 使用 `.ONESHELL`
```
.ONESHELL:

test:
	cd src
	pwd
	FOO=bar
	echo $$FOO
```

现在四条命令都在同一个 Shell 中执行。

执行过程：
```
Shell 启动
    |
    |-- cd src
    |      当前目录变成 src
    |
    |-- pwd
    |      输出 src
    |
    |-- FOO=bar
    |      定义变量
    |
    |-- echo $FOO
           输出 bar
    |
Shell 退出
```

结果：
```
/home/me/demo/src
bar
```

这就是 `.ONESHELL` 的作用。
#### 9.6.3 `.ONESHELL` 的第一个副作用：命令前缀
前面我们学过两个命令前缀：
- `@`：不显示命令本身。
- `-`：忽略该命令的错误。
- `+`：即使在某些特殊执行模式下也强制执行命令。

正常模式下：

```
test:
	@echo hello
	@echo world
```

两条命令都不会被回显。

但是使用 `.ONESHELL` 后，Make 会把多行命令组合起来交给 Shell。

此时，只有第一行的命令前缀具有正常的 Make 特殊前缀处理意义。

例如：
```
.ONESHELL:

test:
	@echo hello
	@echo world
```

在 GNU Make 的 POSIX Shell 识别规则下，后续行开头的这些特殊前缀可能会被 Make 移除。

所以不要简单认为每一行的前缀仍然会像默认模式一样单独生效。
#### 9.6.4 `.ONESHELL` 的第二个副作用：错误处理
这是更加重要的一点。

看下面的 Makefile：
```
.ONESHELL:

test:
	cd nonexist
	echo "继续执行"
```

第一条命令执行失败：
```
cd nonexist
```

但是第二条命令仍然可能执行：
```
echo "继续执行"
```

为什么？
因为 Make 现在只启动了一个 Shell。

默认情况下，Shell 会继续执行后续命令。
Make 最终主要根据整个 Shell 脚本的退出状态判断规则是否成功。
这里最后一条 `echo` 执行成功，整个 Shell 可能返回成功状态。
于是 Make 甚至可能认为这个目标执行成功了。

这会造成一个很危险的问题：*前面的命令已经失败，但 Make 没有发现。*
#### 9.6.5 使用 `set -e`
可以在规则开头增加：
```
.ONESHELL:

test:
	set -e
	cd nonexist
	echo "继续执行"
```

`set -e` 的作用是：在符合其规则的情况下，Shell 遇到失败命令时退出。

于是：
```
set -e
   |
   ↓
cd nonexist
   |
   ↓
执行失败
   |
   ↓
Shell 退出
   |
   ↓
Make 发现规则失败
```

第二条 `echo` 不会执行。

不过，`set -e` 并不是绝对可靠的错误检测机制。它在 `if` 条件、循环、`&&`、`||` 等上下文中存在例外。

如果使用 `.ONESHELL`，应该明确设计脚本的错误处理逻辑，而不是完全依赖 `set -e`。
### 9.7 指定 Shell：`SHELL` 与 `.SHELLFLAGS`
到这里，我们已经知道 Make 会调用 Shell。

那么，它默认调用哪个 Shell？
#### 9.7.1 Make 默认使用什么 Shell？
在 Unix/Linux 环境中，GNU Make 默认使用：
```bash
/bin/sh
```

注意：它不一定是你平时打开终端时使用的 Shell。

例如，你的终端可能使用：
```bash
/bin/bash
```

也可能使用：
```bash
/bin/zsh
```

但 Make 默认仍然可能使用：
```bash
/bin/sh
```

这两者不能混为一谈。
#### 9.7.2 为什么 Bash 命令在 Makefile 中可能失败？
因为 Bash 和 POSIX Shell 的语法并不完全相同。

例如，Bash 支持：
```bash
for i in {1..3}; do
	echo "$i"
done
```

还支持：
```bash
[[ -f main.c ]]
```

但是 `/bin/sh` 不保证支持这些 Bash 特性。

在 Ubuntu 中，`/bin/sh` 通常链接到 Dash。

Dash 是一种轻量级 POSIX Shell，不是 Bash。

因此下面的 Makefile 可能出现问题：
```
test:
	for i in {1..3}; do echo $$i; done
```

如果使用 Dash，`{1..3}` 不会像 Bash 那样展开。
#### 9.7.3 使用 `SHELL := /bin/bash`
如果你需要 Bash 特性，可以指定：
```
SHELL := /bin/bash

test:
	for i in {1..3}; do echo $$i; done
```

这样 Make 就会使用 Bash 执行命令。

这里的：
```
SHELL := /bin/bash
```

是 Makefile 变量赋值。

为什么使用 `:=`？
因为它是立即展开赋值。
这里右边是固定字符串 `/bin/bash`，使用 `=` 也能得到相同结果。
#### 9.7.4 为什么强调 SHELL 不从环境变量继承？
这是 GNU Make 在 Unix/Linux 上的一个特殊行为。

假设你在终端中执行：
```bash
export SHELL=/bin/bash
make
```

GNU Make 通常不会因为环境变量 `SHELL` 是 `/bin/bash`，就自动改用 Bash。

它默认仍然使用 `/bin/sh`。

所以应该直接在 Makefile 中设置：
```
SHELL := /bin/bash
```

另外，Makefile 中设置的 `SHELL` 也不会自动作为普通环境变量传给 Shell 中执行的程序；如果确实需要导出，需要另外处理。
#### 9.7.5 `.SHELLFLAGS` 是什么？
除了指定 Shell，我们还可以指定启动 Shell 时使用的参数。

例如：
```
SHELL := /bin/bash
.SHELLFLAGS := -eu -o pipefail -c
```

这几个参数分别是什么意思？

| 参数            | 作用                 |
| ------------- | ------------------ |
| `-e`          | 遇到符合规则的失败命令时退出     |
| `-u`          | 使用未定义变量时产生错误       |
| `-o pipefail` | 管道中任意命令失败，管道整体返回失败 |
| `-c`          | 将后面的字符串作为命令执行      |
例如：
```bash
false | true
```

默认情况下，管道的退出状态通常由最后一个命令决定。

这里：
- `false` 返回失败。
- `true` 返回成功。

所以整个管道默认返回成功。

但是开启：
```
set -o pipefail
```
后，只要管道中有命令失败，整个管道就会返回失败。

这对于复杂构建脚本非常有用。

*推荐理解：*
```
SHELL := /bin/bash
.SHELLFLAGS := -eu -o pipefail -c
```

意思是：让 Make 使用 Bash，并且在执行命令时开启一组比较严格的错误检查选项。

>[!NOTE]
>注意，`-o pipefail` 是 Bash 等部分 Shell 支持的选项，不是通用 POSIX Shell 选项。

### 9.8 管道、重定向、通配符
这一节主要讲的是：*Makefile 中的命令，实际上仍然是 Shell 命令，所以可以使用 Shell 提供的各种功能。*
#### 9.8.1 管道 `|`
例如：
```
count:
	ls *.c | wc -l
```

这里出现了一个管道：
```bash
ls *.c | wc -l
```

它的作用是：
1. `ls *.c` 列出当前目录中的 C 源文件。
2. `|` 将前一个命令的标准输出连接到后一个命令的标准输入。
3. `wc -l` 统计输入中的行数。

假设目录中有 5 个 `.c` 文件：

```
5
```

这里的管道完全由 Shell 处理，Make 不负责理解 `|` 的具体含义。
#### 9.8.2 重定向 `>`
例如：
```
count:
	ls *.c | wc -l > count.txt
```

这里：
```
> count.txt
```

表示将标准输出重定向到文件。

原本：
```bash
ls *.c | wc -l
```

结果会输出到终端。

增加重定向后：
```bash
ls *.c | wc -l > count.txt
```

结果会写入：
```
count.txt
```

常见的重定向符号：

|符号|作用|
|---|---|
|`>`|覆盖写入|
|`>>`|追加写入|
|`<`|从文件读取输入|
|`2>`|重定向标准错误|
|`2>&1`|将标准错误重定向到标准输出当前指向的位置|

例如：

```
build:
	gcc main.c -o app 2> error.log
```

如果 GCC 输出错误信息，这些标准错误信息就会写入 `error.log`。
#### 9.8.3 通配符 `*`
在 Shell 中：
```bash
ls *.c
```

`*.c` 表示匹配当前目录下所有以 `.c` 结尾的文件名。

例如：
```
main.c
math.c
util.c
```

Shell 会在执行命令前展开通配符。

但是 Makefile 还有一个重要特点：*Make 自己也支持通配符展开。*

需要区分两个处理者。
##### 9.8.3.1 情况一：命令中的通配符
```
clean:
	rm -f *.o
```

这里：
```
*.o
```

由 Shell 展开。

假设目录中有：
```
main.o
math.o
util.o
```

Shell 最终执行的效果相当于：
```bash
rm -f main.o math.o util.o
```
##### 9.8.3.2 情况二：目标和依赖中的通配符
```
app: *.o
```

这里的 `*.o` 位于规则的依赖列表中。

由 Make 负责展开，而不是 Shell。

假设当前目录有：
```
main.o
math.o
util.o
```

Make 会将依赖列表展开为：
```
app: main.o math.o util.o
```
##### 9.8.3.3 情况三：变量定义中的通配符
这里有一个容易混淆的地方。
```
OBJS = *.o
```

此时，Make 不会在定义变量的这一刻自动展开 `*.o`。

变量值仍然是文本：
```
*.o
```

但是，如果后续将它放进规则的依赖列表：
```
OBJS = *.o

app: $(OBJS)
```

GNU Make 在处理规则的依赖列表时，会进行通配符展开。

如果你希望在变量定义阶段就主动进行通配符展开，可以使用：
```
OBJS := $(wildcard *.o)
```

这里的 `wildcard` 是 Make 内置函数。

三种情况总结：

|位置|谁负责展开|示例|
|---|---|---|
|Shell 命令中|Shell|`rm -f *.o`|
|规则目标和依赖中|Make|`app: *.o`|
|普通变量赋值时|默认不展开通配符|`OBJS = *.o`|
|使用 `wildcard` 函数|Make|`OBJS := $(wildcard *.o)`|

这几个规则一定要区分开。
### 9.9 命令太长、太多：可读性建议
最后这一节主要讲工程实践。

Makefile 不仅要能运行，还应该容易阅读、维护。
#### 9.9.1 多条命令应该合理组织
例如：
```
install: app
	install -d $(DESTDIR)/usr/bin
	install -m 755 app $(DESTDIR)/usr/bin/app
```

这里有两条命令。

第一条：
```
install -d $(DESTDIR)/usr/bin
```

创建目标目录。

第二条：

```
install -m 755 app $(DESTDIR)/usr/bin/app
```

将编译好的程序安装到目标目录，并设置权限为 `755`。

这里有几个值得认识的内容：

| 内容           | 含义                    |
| ------------ | --------------------- |
| `install`    | Linux 常见的文件安装工具       |
| `-d`         | 创建目录                  |
| `-m 755`     | 设置文件权限                |
| `$(DESTDIR)` | Make 变量，通常用于指定安装暂存根目录 |
例如：
```bash
make install DESTDIR=/tmp/package
```

最终安装位置会以 `/tmp/package` 为根目录进行组织。

这种方式在 Linux 软件打包、构建和安装中非常常见。
#### 9.9.2 复杂 Shell 脚本不要全部塞进 Makefile
例如：
```
deploy:
	cd build && \
	mkdir -p output && \
	cp app output/ && \
	chmod 755 output/app && \
	echo "deploy complete"
```

虽然可以运行，但随着部署逻辑增加，Makefile 会越来越难维护。

可以将复杂逻辑抽取到独立 Shell 脚本。

例如项目结构：
```
project/
├── src/
├── scripts/
│   └── deploy.sh
├── build/
└── Makefile
```

`deploy.sh`：
```bash
#!/bin/bash

set -e

mkdir -p output
cp build/app output/
chmod 755 output/app

echo "deploy complete"
```

Makefile：
```
deploy:
	bash scripts/deploy.sh
```

这样就把职责分开了：
- Makefile：管理构建目标、依赖关系和构建流程。
- Shell 脚本：处理复杂的命令执行逻辑。

对于大型 C 项目，这种组织方式通常更容易维护。
#### 9.9.3 使用 define 定义多行变量
GNU Make 还提供了 `define`：
```
define DEPLOY_SCRIPT
mkdir -p output
cp build/app output/
chmod 755 output/app
endef
```

之后可以在规则中调用：
```
deploy:
	$(DEPLOY_SCRIPT)
```

这里的 `define` 可以定义包含多行文本的变量。

注意：这些内容最终仍然作为规则命令交给 Shell 执行，并不是 `define` 自己执行了 Shell 脚本。

对于简单命令组合可以使用；对于复杂部署逻辑，我更推荐独立的 `.sh` 文件。

---
## 10 常见错误信息速查

| 错误信息 | 常见原因 | 处理 |
|---|---|---|
| `*** missing separator. Stop.` | 命令行没用 Tab;或语法错误 | `cat -A` 检查,Tab 缩进 |
| `*** No rule to make target 'X'` | 文件 X 不存在且无规则可生成;文件名拼错;缺少依赖文件 | 检查路径、拼写、是否忘了 `include` |
| `make: Nothing to be done for 'X'` | 目标已最新(或没有命令的聚合目标) | 正常 |
| `make: 'X' is up to date.` | 目标文件已最新 | 正常,可 `touch` 源文件或 `make -B` |
| `*** commands commence before first target` | 以 Tab 开头的行出现在任何规则之前 | 去掉缩进或补目标 |
| `*** target pattern contains no '%'` | 静态模式规则写法错误(第 5 章) | |
| `Circular X <- Y dependency dropped.` | 循环依赖 | 修正依赖图 |
| `warning: overriding recipe for target 'X'` | 同一目标定义了多份命令 | 保留一份 |
| `*** [Makefile:N: X] Error 1` | 命令返回非 0,N 是行号 | 看上面编译器的实际错误 |
| `Makefile:N: *** unterminated call to function` | 函数括号未闭合 | 检查 `$( )` |
| `*** recipe commences before first target` | 同上(新版措辞) | |

---
## 11 综合示例:一个"够用"的小型 Makefile
```makefile
# ---------- 基本配置 ----------
.DEFAULT_GOAL := all
.DELETE_ON_ERROR:

# ---------- 目标 ----------
.PHONY: all clean run help

all: app

app: main.o mathutils.o
	@echo "  LINK  $@"
	@gcc main.o mathutils.o -o app

main.o: src/main.c include/mathutils.h
	@echo "  CC    $@"
	@gcc -Wall -Iinclude -c src/main.c -o main.o

mathutils.o: src/mathutils.c include/mathutils.h
	@echo "  CC    $@"
	@gcc -Wall -Iinclude -c src/mathutils.c -o mathutils.o

run: app
	./app

clean:
	rm -f main.o mathutils.o app

help:
	@echo "targets: all (default), run, clean, help"
```

试一试:

```bash
make            # 构建
make            # Nothing to be done for 'all'.
make run
make -n clean
make -B         # 强制重建
```

---
## 12 本章小结
1. 规则 = `目标: 依赖` + Tab 缩进的命令;make 按*时间戳*比较决定是否执行。
2. 默认目标是第一个目标,惯例写 `all`;也可用 `.DEFAULT_GOAL`。
3. 不对应文件的目标必须声明为 `.PHONY`(`all`、`clean`、`install`、`test`...)。
4. 命令前缀:`@` 不回显、`-` 忽略错误、`+` 在 `-n` 下仍执行。
5. *每行命令一个独立 shell*:`cd` 与变量不跨行,要么写同一行(`&&`、`\`),要么 `.ONESHELL`;传给 shell 的 `$` 要写 `$$`。
6. 默认 shell 是 `/bin/sh`;用 bash 特性需显式设置 `SHELL`。
7. 常用调试组合:`make -n`、`make -p`、`make --debug=b`、`make -d`。
8. 建议开启 `.DELETE_ON_ERROR:`,避免失败后残留不完整的目标文件被当作最新。

## 13 练习
1. 手写第 3.2.2 节的 v2 Makefile,依次执行 `make`、`touch include/mathutils.h && make`、`touch src/main.c && make`,说明每次重编了什么。
2. 故意把一条命令的 Tab 换成空格,看错误信息;用 `cat -A` 找出问题。
3. 创建名为 `clean` 的文件,验证没有 `.PHONY` 时 `make clean` 失效;加上 `.PHONY` 后恢复。
4. 把 `clean` 放在 Makefile 第一位,执行 `make` 观察后果;再用 `.DEFAULT_GOAL` 修复。
5. 写一个目标,先 `cd /tmp` 再 `pwd`,比较"两行写法"、`&&` 写法与 `.ONESHELL` 写法的输出。
6. 写一个目标,用 shell 循环打印 `src/*.c` 的每个文件名;分别写 `$f` 与 `$$f`,体会区别。
7. 用 `V=1`/`V=0` 实现可切换的"安静/详细"输出模式(参见 3.7.2)。
8. 使用 `make -n`、`make -W src/main.c -n`、`make --debug=b`,预测并验证重建行为。
9. 用 `make -p -f /dev/null` 找出 `CC`、`CXX`、`RM`、`AR` 的默认值,以及 `%.o: %.c` 对应的内置规则。
10. (思考)为什么命令没有真正生成目标文件会导致每次都重建?在什么场景下会遇到(提示:`touch` 之外的"标记文件"用法)?

## 14 速查卡
```makefile
目标: 依赖1 依赖2          # 规则(命令必须 Tab 缩进)
	命令

.PHONY: all clean           # 伪目标
.DEFAULT_GOAL := all        # 默认目标
.DELETE_ON_ERROR:           # 失败时删除半成品
.ONESHELL:                  # 整个规则一个 shell
SHELL := /bin/bash          # 指定 shell

@cmd     不回显          -cmd    忽略错误          +cmd    -n 下仍执行
$$var    传给 shell 的 $        \  行尾续行        #       注释
```

```bash
make [目标] [VAR=值] -f FILE -C DIR -j N -n -k -B -s -p -q
```
