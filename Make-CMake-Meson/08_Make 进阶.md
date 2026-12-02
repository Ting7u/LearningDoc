# 第 8 章 Make 进阶

> **验证环境**:GNU Make 4.3、gcc 13.3、`/bin/sh` 为 dash(Linux)。本章的示例和输出都在这个环境里实际跑过。
> 凡是本机验证不了的内容(BSD make、nmake、GNU make 4.4 的新特性),文中都会明确标注"来源"或"未验证"。
> Makefile 里的配方行必须以 **Tab** 开头。

---

## 8.1 `include` 与 `-include`

### 8.1.1 基本用法

```make
include config.mk                 # 找不到就报错并停止
-include nothere.mk               # 找不到就静默忽略
sinclude nothere2.mk              # -include 的同义词(SysV 写法)
-include $(wildcard mk/*.mk)      # 配合 wildcard:没有匹配文件也没关系
include a.mk b.mk                 # 一行可以写多个
```

`include` 的效果等同于把被包含文件的内容**原地粘贴**进来。`MAKEFILE_LIST` 变量按读取顺序记录了到目前为止读过的所有 makefile:

```make
include config.mk
-include nothere.mk
$(info files read so far: $(MAKEFILE_LIST))
```

```
files read so far: Makefile config.mk
```

找不到文件时两者的区别(第 6 章已见过):

```
Makefile:1: missing.mk: No such file or directory
make: *** No rule to make target 'missing.mk'.  Stop.
```

被包含文件里的相对路径是**相对于 make 的当前目录**(不是相对于被包含文件自己所在的目录)。我实测:`include sub/x.mk` 之后 `$(CURDIR)` 并没有变。如果想从别的目录找被包含文件,用 `-I`:

```
$ make -I inc2 -f M4        # M4 里写 include found.mk,文件在 inc2/ 下
found-via-I
```

不加 `-I inc2` 时同样的命令会报找不到 `found.mk`。

### 8.1.2 make 会"重新生成"被包含的文件

如果被 include 的文件本身有规则可以生成,make 会先生成它,然后**重新启动自己**重读 Makefile。这正是第 6 章 `.d` 文件的工作原理。

```make
.PHONY: all
all:
	@echo "GENERATED=$(GENERATED)"

include gen.mk

gen.mk:
	@echo "[generating gen.mk]"
	echo 'GENERATED := yes' > $@
```

```
$ make
[generating gen.mk]
echo 'GENERATED := yes' > gen.mk
GENERATED=yes
$ make
GENERATED=yes
```

第二次 make 不再生成,因为 `gen.mk` 已存在。

一个容易忽略的事实:**`make -n` 也会真的生成被包含的文件**(我实测:`-n` 之后 `gen2.mk` 确实被创建了)。因为 make 必须先读到它才知道要做什么。所以不要在这类规则里放有破坏性的操作。

### 8.1.3 坑 1:`include` 会抢走默认目标

默认目标是 Makefile 里**第一条规则**的第一个目标。如果你把 `include gen.mk` 写在 `all:` 之前,而被包含文件里有规则,那条规则就成了默认目标:

我把上面的例子改成"先 include、后写 all"(`all` 依然是 `.PHONY`),运行 `make` 的结果是 make 只去生成/检查 `gen.mk`,**根本没有执行 `all`**。

同样的陷阱在非递归 make(8.2.6)里更典型。解法有两个:

1. 把默认目标(`all`)写在所有 `include` **之前**;
2. 显式声明 `.DEFAULT_GOAL := all`(第 7 章 7.6.3 也用过)。

### 8.1.4 坑 2:`MAKEFILE_LIST` 里会混进 `-include` 进来的 `.d` 文件

第 6 章的 `-include $(DEPS)` 会把所有 `.d` 文件都加进 `MAKEFILE_LIST`。我在 8.6 的工程模板里写了个 `help` 目标,最初是这样的:

```make
help:
	@grep -E '^[a-zA-Z_-]+:.*## ' $(MAKEFILE_LIST) | awk -F':.*## ' '{printf "  %-10s %s\n", $$1, $$2}'
```

首次构建之前它是好的;**构建之后**(`.d` 文件出现了),`MAKEFILE_LIST` 变成了多个文件,`grep` 在多文件时会给每行加 `文件名:` 前缀,结果目标名那一列全变成了 `Makefile`。

我用一个测试 Makefile 数过:构建后 `$(words $(MAKEFILE_LIST))` 是 7。修法:

```make
	@grep -hE '^[a-zA-Z_-]+:.*## ' $(firstword $(MAKEFILE_LIST)) | ...
```

`-h` 不输出文件名,`$(firstword $(MAKEFILE_LIST))` 只取主 Makefile(第一个元素永远是主 Makefile)。8.6 里的最终版本已经是修好的。

---

## 8.2 递归 make 与非递归 make

### 8.2.1 基本写法

大项目常把每个子目录写成独立的 Makefile,顶层 Makefile 进入各子目录再调用 make:

```make
export TOP_VAR := from-top
LOCAL_VAR := not-exported
SUBDIRS := sub

.PHONY: all $(SUBDIRS) clean
all: $(SUBDIRS)
	@echo "top: MAKELEVEL=$(MAKELEVEL)"

$(SUBDIRS):
	$(MAKE) -C $@ CFLAGS=-O2

clean:
	$(MAKE) -C sub clean
```

要点:

- **一定用 `$(MAKE)`,不要写死 `make`**。`$(MAKE)` 是 make 自己的路径,而且 make 对含有 `$(MAKE)` 的配方行有**特殊待遇**(见下)。
- `-C dir`:先 `cd dir` 再运行 make。make 会打印 `Entering directory ...` / `Leaving directory ...`;用 `--no-print-directory` 可以关掉,`-s` 同时让命令不回显。
- **`.PHONY: $(SUBDIRS)` 不能省**:子目录名是已存在的目录,否则 make 会认为目标已是最新而什么也不做。我在测并行时就踩了这个:没写 `.PHONY` 时 `make` 直接输出 `Nothing to be done for 'all'`,所有子 make 都没跑。

### 8.2.2 变量怎么传给子 make

子目录的 Makefile 里打印:`MAKELEVEL`、`TOP_VAR`、`LOCAL_VAR`、`CFLAGS`、`MAKEFLAGS`。实测结果:

| 变量 | 子 make 里的值 | 原因 |
|------|----------------|------|
| `MAKELEVEL` | `1`(顶层是 0) | 每进一层加 1 |
| `TOP_VAR` | `from-top` | 用 `export` 导出了,经环境变量传下去 |
| `LOCAL_VAR` | 空 | 没导出,**不会**传下去 |
| `CFLAGS` | `-O2` | **命令行变量**会自动通过 `MAKEFLAGS` 传给子 make |

子 make 里看到的 `MAKEFLAGS` 是 `w -- CFLAGS=-O2`:`w` 是因为用了 `-C`(隐含 `-w`),`--` 之后是传下来的命令行变量。

控制变量传递:

```make
export VAR := value        # 导出
unexport VAR               # 不导出(哪怕环境里本来有)
export                     # 单独写 export:导出所有变量(不推荐)
.EXPORT_ALL_VARIABLES:     # 同上,见 8.4.8
```

### 8.2.3 `$(MAKE)` 行的特殊待遇

(a) **`-n` 时仍会执行**。`make -n` 只打印命令不执行,但含有 `$(MAKE)` 的配方行例外:它会被真正执行(子 make 同样带上 `-n`),这样才能打印出子目录里将要执行的命令。我对比了两种写法:

```
$ make -n                       # 配方写 $(MAKE) -C sub:子目录的命令也被列出来
$ make -n -f Makefile.plain     # 配方写 make -C sub:只打印这一行,不展开
```

如果有一行没有 `$(MAKE)` 但你想让它在 `-n` 时也执行,在行首写 `+`。

(b) **jobserver**:`$(MAKE)` 行会继承并行预算(8.3.4)。

### 8.2.4 错误传播:`for` 循环会吞掉错误

很多人这样写:

```make
SUBDIRS := a b c
bad:
	for d in $(SUBDIRS); do $(MAKE) --no-print-directory -C $$d; done
```

其中 `b/Makefile` 会失败(`false`)。实测:`make bad` 打印了 a、b、c 三个"building",**但 make 的退出码是 0**——`for` 循环的退出状态是最后一次迭代(c)的,b 的失败被吞了。

两种修法:

```make
good:
	for d in $(SUBDIRS); do $(MAKE) --no-print-directory -C $$d || exit 1; done

.PHONY: $(SUBDIRS) best
best: $(SUBDIRS)
$(SUBDIRS):
	@$(MAKE) --no-print-directory -C $@
```

- `good`:第一个失败就退出,退出码 2,`c` 不会被构建。
- `best`(推荐):每个子目录是一个独立的 phony 目标,这样 make 自己管理错误;加 `-k` 时 a、c 照常构建,最后整体退出码 2;而且这种写法能并行(`-j`)。

### 8.2.5 递归 make 的缺点

1. **目录之间的依赖得手工声明**。设 `app` 依赖 `lib` 里生成的文件:

   ```make
   .PHONY: all app lib
   all: app lib
   app lib:
   	@$(MAKE) --no-print-directory -C $@ ...
   ```

   顺序执行时,`app` 排在 `lib` 前面,结果 `app` 的检查输出 `app: LIB NOT READY!`——顺序是你"碰巧"写的。补上 `app: lib` 才对,而且补上以后 `-j2` 也正确。

2. **没有全局依赖图**。每个子 make 只知道自己目录里的事,于是要么过度构建,要么漏构建。
3. **并行要靠 jobserver**(8.3.4),用错了就失效。
4. 每进一层都要启动一个新的 make 进程并重读 Makefile。

### 8.2.6 非递归 make:一个 make、一张依赖图

做法:每个子目录只放一个 `module.mk`(**不是**独立的 Makefile),顶层 Makefile `include` 它们。

```
n1/
├── Makefile
└── src/
    ├── liba/{a.c, module.mk}
    └── app/{main.c, module.mk}
```

`src/liba/module.mk`:

```make
LIBA_SRCS := src/liba/a.c
LIBA_OBJS := $(LIBA_SRCS:%.c=build/%.o)
build/liba.a: $(LIBA_OBJS)
	ar rcs $@ $^
```

`src/app/module.mk`:

```make
APP_SRCS := src/app/main.c
APP_OBJS := $(APP_SRCS:%.c=build/%.o)
build/app: $(APP_OBJS) build/liba.a
	$(CC) $^ -o $@
```

顶层 `Makefile`:

```make
.PHONY: all clean
all: build/app

include src/liba/module.mk
include src/app/module.mk

build/%.o: %.c
	@mkdir -p $(@D)
	$(CC) -c $< -o $@

clean:
	rm -rf build
```

实测:`make` 成功构建出 `build/app` 并运行(退出码 0);再 `make` 什么都不做;`make clean; make -j2` 也正确——`build/app` 对 `build/liba.a` 的依赖是同一张图里的边,并行时 make 自己保证顺序。

**反面教材**(8.1.3 的坑):

```make
include src/liba/module.mk      # <-- 第一条规则变成了 build/liba.a
include src/app/module.mk
.PHONY: all
all: build/app
...
```

用这个版本运行 `make`,结果只构建了 `build/liba.a`,`build/` 下没有 `app`——默认目标是 `build/liba.a`。所以:**`all` 放在 include 之前**。

非递归 make 的代价:变量全在同一个命名空间里(所以上面的变量名都带了前缀 `LIBA_`、`APP_`),路径要写成从顶层开始的相对路径。

---

## 8.3 并行构建

### 8.3.1 `-j`

```make
all: a b c d
a: ; @echo "start $@"; sleep 1; echo "end   $@"
b: ; @echo "start $@"; sleep 1; echo "end   $@"
c: ; @echo "start $@"; sleep 1; echo "end   $@"
d: ; @echo "start $@"; sleep 1; echo "end   $@"
```

4 个目标各睡 1 秒,实测总耗时:

| 命令 | 耗时 |
|------|------|
| `make` | 约 4 秒 |
| `make -j2` | 约 2 秒 |
| `make -j4` | 约 1 秒 |
| `make -j`(不限数量) | 约 1 秒 |

- `-jN`:最多同时跑 N 个配方。`-j` 不带数字 = 不限制。
- `-lN`(`--load-average`):系统负载超过 N 就不再启动新作业,可以和 `-j` 配合,避免把机器压垮。
- 并行时**启动顺序和结束顺序都不固定**:我这次 `-j4` 的结束顺序是 b、c、a、d,每次运行可能不同。

### 8.3.2 输出同步:`-O`

并行时各目标的输出会交错。`-O`(`--output-sync`)可以整理:

| 取值 | 含义(来源:GNU make 手册 Options Summary) |
|------|------|
| `none` | 不同步(默认) |
| `line` | 每一行输出各自成组 |
| `target` | "output from the entire recipe of each target is grouped together"(不带类型时默认选它) |
| `recurse` | 整个递归 make 的输出成组 |

我用两个各打印 3 行的目标 `-j2` 试:不加 `-O` 时 a、b 的行**交错**出现;加 `-Otarget` 后,每个目标的 3 行连在一起。代价是输出要等该目标结束才出来,不再实时。

### 8.3.3 并行 bug:缺失的依赖

"串行没问题、并行就出错",几乎总是**依赖没写全**。例子:

```make
all: setup out/a out/b
setup:
	@sleep 0.5; mkdir -p out; echo "setup done"
out/%:
	@touch $@; echo "made $@"
```

- 串行:`all` 的先决条件按书写顺序处理(setup → out/a → out/b),一切正常。
- `make -j2`:`setup` 和 `out/a` **同时**开始,`out/a` 的 `touch` 发现 `out/` 还不存在,报 `touch: cannot touch 'out/a': No such file or directory`。

注意一个细节:配方里是 `touch $@; echo ...`,`echo` 成功了,所以 make 认为这条配方**成功**——错误被 `;` 吞掉,最终得到的是缺文件却没报错的构建。写配方时用 `&&` 或分成多行。

修法是把"目录必须先存在"写成依赖,并且用仅顺序依赖(第 6 章):

```make
all: out/a out/b
out/%: | out
	@touch $@; echo "made $@"
out:
	@sleep 0.5; mkdir -p out; echo "mkdir out"
```

`make -j2` 结果正确。

### 8.3.4 jobserver:`-j` 预算怎么在递归 make 之间共享

顶层 make 启动时,会创建一个"令牌池"(jobserver),把令牌数 = `-j` 的值。每个要跑的作业从池里取一个令牌;子 make 通过 `MAKEFLAGS` 里的 `--jobserver-auth=...` 知道怎么接入同一个池。我在 4.3 上看到的 `MAKEFLAGS` 是:

```
 -j2 --jobserver-auth=3,4
```

其中 `3,4` 是两个**文件描述符**(管道的读端和写端)。这些描述符只传给"需要的"配方行:

- 普通配方行里 `ls /proc/self/fd` 只能看到 fd 0/1/2;
- 配方行含 `$(MAKE)`,或者行首写了 `+`,fd 3、4 才会传下来(我实测在 `+` 行里看到了管道 fd 3、4)。

**实验**:顶层有 `s1`、`s2` 两个子目录,每个子目录有两个耗时 1 秒的任务(共 4 个任务)。我记录了每个任务的开始/结束时间,算出**同时运行的最大任务数**:

| 做法 | `-j` | 最大并发 | 总耗时 |
|------|------|---------|--------|
| 子目录用 `$(MAKE) -C` | 1 | 1 | 4.0s |
| 同上 | 2 | 2 | 2.0s |
| 同上 | 3 | 3 | 2.0s |
| 同上 | 4 | 4 | 1.0s |
| 配方写成 `make -C $@`(没用 `$(MAKE)`,没 `+`) | 4 | **2** | 2.0s |
| 同上但行首加 `+` | 4 | 4 | 1.0s |
| `$(MAKE) -j4 -C $@`(子 make 自己再指定 -j) | 2(顶层) | **4** | 1.0s |

结论:

1. 用 `$(MAKE)` 时,整个进程树里**总并发 ≤ `-j`**(上表前 4 行),预算是共享的。
2. 没用 `$(MAKE)` 也没加 `+`,子 make 接不上 jobserver,make 会警告并退化成串行:
   ```
   make[1]: warning: jobserver unavailable: using -j1.  Add '+' to parent make rule.
   ```
   于是总并发只剩"每个子目录 1 个"。
3. 子 make 自己写 `-j4` 会**重置** jobserver,预算失控:
   ```
   make[1]: warning: -j4 forced in submake: resetting jobserver mode.
   ```
   所以子 Makefile 里**不要**硬编码 `-j`。

**版本说明**:以上是 4.3 的行为(管道 + 文件描述符)。GNU make 的 NEWS 里记载,命名管道(fifo)形式的 jobserver 和 `--jobserver-style` 选项是在 4.3.90 引入的(4.3.90 是 4.4 的预发布版本号,这一点是我的理解,NEWS 里没有明确写"4.4")。新版本里 `MAKEFLAGS` 看起来会不同(我记得是 `--jobserver-auth=fifo:...`,**这条我没有验证过**)。

### 8.3.5 `.NOTPARALLEL`

写了它,即使给了 `-j`,这份 Makefile 也按串行执行。实测:两个各睡 1 秒的目标,`make -j4` 仍然约 2 秒。

```make
.NOTPARALLEL:
all: a b
```

**带先决条件的写法在不同版本上行为不同**:

- 我在 4.3 上测了 `.NOTPARALLEL: grp`(`grp` 依赖 `g1 g2`,另有一个无关目标 `other`):结果**整个 make 都串行了**(总耗时 3 秒 = g1、g2、other 依次执行),也就是先决条件被忽略。
- 当前在线的 GNU make 手册(`Parallel-Disable` 一页)对带先决条件的情形有单独的描述。**哪个版本开始改变,我没有查到**,所以请以你机器上的 `make --version` 对应的手册为准。

更常见也更安全的做法是:并行不安全的地方**把依赖补全**,而不是关掉并行。

### 8.3.6 `.WAIT`

新版手册里的 `.WAIT` 可以写在先决条件之间,表示"左边的全做完再做右边的":

```make
all: a .WAIT b
```

我在 4.3 上试了,make 报找不到名为 `.WAIT` 的规则,即**4.3 不支持**。新版手册里有文档,但 NEWS 的抓取内容里我没找到它的引入版本,所以不写具体版本号。

---

## 8.4 特殊目标

特殊目标是 make 赋予了含义的名字。下面每个都有实测。

### 8.4.1 `.PHONY`

声明"这不是文件名"。三个效果:

**(1) 防止和同名文件冲突**:

```make
clean:
	@echo "cleaning..."
```

若目录里恰好有个文件叫 `clean`:

```
$ make clean
make: 'clean' is up to date.
```

加了 `.PHONY: clean` 就正常执行。

**(2) 总是重新执行,并且"传染"**:依赖一个 phony 目标的文件目标每次都会被重建。

```make
.PHONY: gen
gen: ; @echo "gen runs"
out.txt: gen
	@echo "out.txt rebuilt"; echo x > $@
```

连续 `make out.txt` 两次,两次都打印 `out.txt rebuilt`。

**(3) 跳过隐含规则搜索**。目录里有 `foo.c`:

```make
foo:
```

没有 `.PHONY` 时 `make` 会用内置规则编译(`cc foo.c -o foo`);写了 `.PHONY: foo` 则:

```
make: Nothing to be done for 'foo'.
```

顺便,`foo: ;`(空配方)也能阻止隐含规则搜索:输出 `'foo' is up to date.`。

### 8.4.2 `.SUFFIXES`

第 5 章已讲。`.SUFFIXES:`(无先决条件)清空默认后缀列表。

### 8.4.3 `.DEFAULT`

"没有任何规则可用时"的兜底配方:

```make
all: foo.o
.DEFAULT:
	@echo ".DEFAULT recipe for [$@]"
```

目录里没有 `foo.c`,`make` 输出:

```
.DEFAULT recipe for [foo.o]
```

`make whatever` 同样触发。它只对"确实没有规则(包括隐含规则)"的目标起作用。

### 8.4.4 `.PRECIOUS`、`.INTERMEDIATE`、`.SECONDARY`

先回顾**中间文件**:设有 `%.b2: %.a2` 和 `%.c2: %.b2` 两条模式规则,只有 `y.a2`,`make y.c2` 会经过 `y.b2`。`y.b2` 没被你明确写成目标,所以是中间文件。实测:

```
$ make y.c2
  [a2->b2] y.a2
  [b2->c2] y.b2
rm y.b2
$ make y.c2          # y.b2 已被删,但 y.c2 是最新的
make: 'y.c2' is up to date.
$ touch y.a2; make y.c2
  [a2->b2] y.a2
  [b2->c2] y.b2
rm y.b2
```

第二次的结果值得注意:**中间文件缺失本身不会触发重建**,只有它的上游(`y.a2`)比目标新才会。

| 特殊目标 | 效果 |
|---------|------|
| `.SECONDARY:` | 不删除中间文件(无先决条件 = 所有文件) |
| `.INTERMEDIATE: file` | 把 `file` **强制**标记为中间文件(即使它被明确写成了目标,也会被删) |
| `.PRECIOUS: file` | 即使被中断或出错,也**不删除**目标;也不当中间文件删 |

我实测了这几点:

- 加 `.SECONDARY:` 后 `make y.c2` 不再有 `rm y.b2`。
- 把 `y.b2` 明确写成 `all: y.b2 y.c2` 的先决条件,它就不再是中间文件,不被删。
- 在此基础上再写 `.INTERMEDIATE: y.b2`,它又被删了(输出里又出现 `rm y.b2`)。
- 中断行为,见下一节。

### 8.4.5 `.DELETE_ON_ERROR`

问题:配方写到一半失败了,留下一个**不完整**的目标文件,下次 make 会误以为它是好的。

```make
out.txt:
	echo partial > $@
	false
```

不加特殊目标时,失败后 `out.txt` 还在。加上 `.DELETE_ON_ERROR:` 后失败时输出:

```
make: *** Deleting file 'out.txt'
```

GNU make 手册的原话(Special Targets 一页):".DELETE_ON_ERROR … delete the target of a rule if it has changed and its recipe exits with a nonzero exit status, just as it does when it receives a signal"。也就是说**收到信号时 make 默认就会删除**正在构建的目标,`.DELETE_ON_ERROR` 是让"配方失败"也享受同样待遇。建议每个 Makefile 都写上。

我实测了信号的情形(用 `kill -TERM` 终止正在运行 `echo partial > out.txt; sleep 5` 的 make):输出 `make: *** Deleting file 'out.txt'`,文件被删;加了 `.PRECIOUS: out.txt` 之后文件保留。

关于 Ctrl-C(SIGINT):手册对 `.PRECIOUS` 的描述是 "if make is killed or interrupted during execution of their recipes, the target is not deleted"(killed 和 interrupted 一视同仁)。**我这次没能直接测 SIGINT**——我的沙箱里后台进程会忽略 SIGINT,所以改用了 SIGTERM。

### 8.4.6 `.ONESHELL`

默认情况下,**配方的每一行是一个独立的 shell**,所以 `cd` 不会延续到下一行:

```make
no-oneshell:
	cd /tmp
	pwd              # 打印的还是原来的目录
```

加上 `.ONESHELL:`,整个配方作为**一个脚本**交给一个 shell:

```make
.ONESHELL:
demo:
	cd /tmp
	pwd
	X=hello
	echo "X=$$X"
```

输出 `/tmp` 和 `X=hello`:`cd` 和变量赋值都延续了。

三个注意点(全部实测):

**(1) 出错不会停**。`.ONESHELL` 的 shell 默认没有 `-e`:

```make
tricky:
	false
	echo "this still runs under .ONESHELL (no -e)"
```

`echo` 照样执行。要么在脚本里写 `set -e`(写了之后第二行不再执行,退出码 2),要么:

```make
.ONESHELL:
SHELL := /bin/bash
.SHELLFLAGS := -eu -o pipefail -c
```

这样 `false` 之后的行不会执行,make 退出码为 2。

**(2) 行首的 `@`、`-`、`+` 前缀**:只有**第一行**的前缀决定"整段脚本是否回显/是否忽略错误"。我测了三个配方:

- 第一行无前缀、第二行写了 `@echo ...`:整段脚本被回显,回显出来的命令里第二行**没有 `@`**——说明后续行的前缀字符被剥掉了(否则 `@echo` 会被 shell 当命令名而报找不到)。
- 第一行是 `@echo ...`:整个配方都不回显。
- 第一行是 `-false`、第二行 `echo ...`:回显出来的是 `false` 和 `echo ...`(`-` 被剥掉),退出码 0——但这是因为最后一条命令成功了,不能说明 `-` 起了作用。

我是在 dash(`/bin/sh`)下测的。"后续行前缀被剥掉"是否取决于所用 shell,我没有测别的 shell。

**(3) 和 `cd` 相关的老写法**(`cd dir && cmd`)仍然有效,只是不再必须。

### 8.4.7 `.SILENT`

```make
.SILENT: quiet
quiet: ; echo "quiet runs without echo of command"
loud:  ; echo "loud shows command"
```

`make quiet loud`:`quiet` 只显示输出,`loud` 先回显命令再显示输出。`.SILENT:` **不带先决条件**时对所有目标生效(我测了 `make all b`,命令都不回显)。命令行的 `-s`/`--silent` 效果类似。

### 8.4.8 `.EXPORT_ALL_VARIABLES`

```make
FOO := foo-value
BAR = bar-value
show:
	@echo "shell sees FOO=[$$FOO] BAR=[$$BAR]"
```

默认:`FOO=[] BAR=[]`(Makefile 里定义的变量默认**不**导出给 shell)。加上 `.EXPORT_ALL_VARIABLES:`:两个都导出了。

更细的控制(都实测过):

```make
export FOO := foo-value          # 定义并导出
unexport BAZ                     # 环境里有 BAZ=fromenv,unexport 后配方里为空
show: export FOO := target-only  # 只对这个目标导出,配方里 FOO=[target-only]
export                           # 单独写:导出全部变量
```

环境变量(比如 `BAZ=fromenv make`)默认就会传给配方,不需要 `export`。

---

## 8.5 `VPATH` 与 `vpath`

### 8.5.1 `VPATH`:全局搜索路径

当源文件和 Makefile 不在同一目录时,告诉 make 去别处找先决条件:

```
v1/
├── Makefile
├── src/{main.c, util.c}
└── inc/util.h
```

```make
VPATH = src:inc
CPPFLAGS = -Iinc

app: main.o util.o
	@echo '$$^ = $^'
	$(CC) $^ -o $@

%.o: %.c util.h
	@echo '$$< = $<   $$@ = $@   $$^ = $^'
	$(CC) $(CPPFLAGS) -c $< -o $@
```

配方里的 `$<`、`$^` 会被替换成**找到的实际路径**(`src/main.c`、`inc/util.h`),而 `.o` 产物生成在当前目录。`touch inc/util.h` 后再 make,两个 `.o` 都重建——说明通过 VPATH 找到的头文件参与了过期判断。

`VPATH` 的缺点是**不分文件类型**:`src:inc` 对所有文件都搜索。

### 8.5.2 `vpath`:按模式指定路径

```make
vpath %.c src
vpath %.h inc
CPPFLAGS = -Iinc
app: main.o util.o
	$(CC) $^ -o $@
%.o: %.c util.h
	$(CC) $(CPPFLAGS) -c $< -o $@
```

语法:

```make
vpath %.c src:other    # 多个目录用冒号分隔
vpath %.c              # 清除 %.c 的搜索路径
vpath                  # 清除所有 vpath
```

这些形式我都实测可以被正确解析。

### 8.5.3 三个坑

**(1) `wildcard` 不搜索 VPATH**:

```make
VPATH = src
$(info wildcard=[$(wildcard *.c)]  wildcard-src=[$(wildcard src/*.c)])
```

`$(wildcard *.c)` 为空,`$(wildcard src/*.c)` 才有结果。需要列文件时要写明目录。

**(2) 在 VPATH 目录里"碰巧"存在的产物会被直接使用**:我先在 `src/` 里手工编译出 `util.o`(时间戳比 `util.c` 新),再运行 `make`:make 认为 `util.o` 已经是最新的,**没有重新编译**,链接用的是 `src/util.o`(`$^` 里出现的是 `main.o src/util.o`)。把 `src/util.o` 的时间改成 2000 年后,make 才在当前目录重新编出 `util.o`,于是 `src/util.o` 和 `./util.o` 同时存在。

教训:**别让产物落在 VPATH 的搜索目录里**,用独立的 `build/` 目录(这也是 8.6 和第 6 章的做法)。

**(3)** VPATH 只影响"先决条件的查找"。想把产物放到别的目录,仍要自己在规则里写目标路径。

现代项目更常用"镜像目录 + `build/` 输出"(第 6 章),不太依赖 VPATH,但读老项目时会遇到它。

---

## 8.6 典型工程模板

一个同时包含:多目录、多目标、Debug/Release、静态库 + 动态库、测试、`install`/`uninstall`、`clean`/`distclean`、`dist`、`help` 的完整 Makefile。

### 8.6.1 目录结构

```
proj/
├── Makefile
├── include/mylib.h
├── lib/{add.c, greet.c}          # 库
├── app/main.c                    # 程序 hello(链接静态库)
├── tools/calc.c                  # 程序 calc(链接动态库)
└── tests/test_add.c              # 测试
```

`include/mylib.h`:

```c
#ifndef MYLIB_H
#define MYLIB_H
int mylib_add(int a, int b);
const char *mylib_greeting(void);
#endif
```

`lib/add.c`:

```c
#include "mylib.h"
int mylib_add(int a, int b) { return a + b; }
```

`lib/greet.c`:

```c
#include "mylib.h"
const char *mylib_greeting(void) { return "hello from mylib"; }
```

`app/main.c`:

```c
#include <stdio.h>
#include "mylib.h"
int main(void) { printf("%s\n", mylib_greeting()); return 0; }
```

`tools/calc.c`:

```c
#include <stdio.h>
#include <stdlib.h>
#include "mylib.h"
int main(int argc, char **argv) {
    if (argc != 3) { fprintf(stderr, "usage: calc A B\n"); return 2; }
    printf("%d\n", mylib_add(atoi(argv[1]), atoi(argv[2])));
    return 0;
}
```

`tests/test_add.c`:

```c
#include <stdio.h>
#include "mylib.h"
int main(void) {
    if (mylib_add(2, 3) != 5) { puts("FAIL"); return 1; }
    puts("PASS test_add");
    return 0;
}
```

### 8.6.2 Makefile

```make
# ==============================================================
#  mylib: 静态库 + 动态库 + 两个可执行文件 + 测试
# ==============================================================
PACKAGE := mylib
VERSION := 1.0.0
SOMAJOR := 1

# ---- 用户可覆盖的配置: make BUILD=release prefix=/opt/x V=1 ----
BUILD ?= debug
V     ?= 0

# CC 自带内置默认值 cc, 所以不能用 ?=, 用 origin 判断
ifeq ($(origin CC),default)
  CC := gcc
endif

# ---- GNU 约定的安装目录变量 ----
prefix      ?= /usr/local
exec_prefix ?= $(prefix)
bindir      ?= $(exec_prefix)/bin
libdir      ?= $(exec_prefix)/lib
includedir  ?= $(prefix)/include
INSTALL     ?= install

# ---- Debug / Release ----
ifeq ($(BUILD),debug)
  OPT := -O0 -g
else ifeq ($(BUILD),release)
  OPT := -O2 -DNDEBUG
else
  $(error BUILD must be debug or release, got '$(BUILD)')
endif

# ---- 安静模式: V=1 显示完整命令, 否则只显示一行摘要 ----
ifeq ($(V),1)
  Q   :=
  say  = @:
else
  Q   := @
  say  = @printf '  %-7s %s\n' '$(1)' '$(2)'
endif

CPPFLAGS += -Iinclude -MMD -MP
CFLAGS   += -Wall -Wextra $(OPT)

# ---- 目录与文件 ----
OUT := build/$(BUILD)
OBJ := $(OUT)/obj
PIC := $(OUT)/obj-pic

LIB_SRCS  := $(wildcard lib/*.c)
LIB_OBJS  := $(LIB_SRCS:%.c=$(OBJ)/%.o)
LIB_PICS  := $(LIB_SRCS:%.c=$(PIC)/%.o)

STATIC_LIB    := $(OUT)/lib/lib$(PACKAGE).a
SHARED_REAL   := $(OUT)/lib/lib$(PACKAGE).so.$(VERSION)
SHARED_SONAME := lib$(PACKAGE).so.$(SOMAJOR)
HELLO := $(OUT)/bin/hello
CALC  := $(OUT)/bin/calc
TEST  := $(OUT)/bin/test_add

DEPS := $(LIB_OBJS:.o=.d) $(LIB_PICS:.o=.d) \
        $(OBJ)/app/main.d $(OBJ)/tools/calc.d $(OBJ)/tests/test_add.d

# ---- 目标 ----
.DEFAULT_GOAL := all
.PHONY: all lib check install uninstall clean distclean dist help
.DELETE_ON_ERROR:

all: $(HELLO) $(CALC)               ## 构建 hello 和 calc
lib: $(STATIC_LIB) $(SHARED_REAL)   ## 只构建静态库和动态库

$(HELLO): $(OBJ)/app/main.o $(STATIC_LIB)
	@mkdir -p $(@D)
	$(call say,LINK,$@)
	$(Q)$(CC) $^ -o $@

$(CALC): $(OBJ)/tools/calc.o $(SHARED_REAL)
	@mkdir -p $(@D)
	$(call say,LINK,$@)
	$(Q)$(CC) $< -o $@ -L$(OUT)/lib -l$(PACKAGE) -Wl,-rpath,'$$ORIGIN/../lib'

$(TEST): $(OBJ)/tests/test_add.o $(STATIC_LIB)
	@mkdir -p $(@D)
	$(call say,LINK,$@)
	$(Q)$(CC) $^ -o $@

$(STATIC_LIB): $(LIB_OBJS)
	@mkdir -p $(@D)
	$(call say,AR,$@)
	$(Q)$(AR) rcs $@ $^

$(SHARED_REAL): $(LIB_PICS)
	@mkdir -p $(@D)
	$(call say,LD-SO,$@)
	$(Q)$(CC) -shared -Wl,-soname,$(SHARED_SONAME) $^ -o $@
	$(Q)ln -sf $(notdir $@) $(OUT)/lib/$(SHARED_SONAME)
	$(Q)ln -sf $(SHARED_SONAME) $(OUT)/lib/lib$(PACKAGE).so

$(OBJ)/%.o: %.c
	@mkdir -p $(@D)
	$(call say,CC,$<)
	$(Q)$(CC) $(CPPFLAGS) $(CFLAGS) -c $< -o $@

$(PIC)/%.o: %.c
	@mkdir -p $(@D)
	$(call say,CC-PIC,$<)
	$(Q)$(CC) $(CPPFLAGS) $(CFLAGS) -fPIC -c $< -o $@

check: $(TEST) $(CALC)              ## 构建并运行测试
	$(Q)$(TEST)
	$(Q)test "$$($(CALC) 2 3)" = "5" && echo "PASS calc (shared lib via rpath)"

install: all lib                    ## 安装 (支持 DESTDIR 和 prefix)
	$(INSTALL) -d $(DESTDIR)$(bindir) $(DESTDIR)$(libdir) $(DESTDIR)$(includedir)
	$(INSTALL) -m 755 $(HELLO) $(CALC) $(DESTDIR)$(bindir)
	$(INSTALL) -m 644 $(STATIC_LIB) $(DESTDIR)$(libdir)
	$(INSTALL) -m 755 $(SHARED_REAL) $(DESTDIR)$(libdir)
	ln -sf $(notdir $(SHARED_REAL)) $(DESTDIR)$(libdir)/$(SHARED_SONAME)
	ln -sf $(SHARED_SONAME) $(DESTDIR)$(libdir)/lib$(PACKAGE).so
	$(INSTALL) -m 644 include/$(PACKAGE).h $(DESTDIR)$(includedir)

uninstall:                          ## 卸载
	$(RM) $(DESTDIR)$(bindir)/hello $(DESTDIR)$(bindir)/calc
	$(RM) $(DESTDIR)$(libdir)/lib$(PACKAGE).a $(DESTDIR)$(libdir)/lib$(PACKAGE).so
	$(RM) $(DESTDIR)$(libdir)/$(SHARED_SONAME) $(DESTDIR)$(libdir)/lib$(PACKAGE).so.$(VERSION)
	$(RM) $(DESTDIR)$(includedir)/$(PACKAGE).h

clean:                              ## 删除当前 BUILD 的构建产物
	$(RM) -r $(OUT)

distclean: clean                    ## 删除所有生成物 (含另一种 BUILD 和源码包)
	$(RM) -r build $(PACKAGE)-$(VERSION).tar.gz

DIST_FILES := Makefile $(wildcard include/*.h lib/*.c app/*.c tools/*.c tests/*.c)
dist: $(PACKAGE)-$(VERSION).tar.gz  ## 打源码包 (需要 GNU tar)
$(PACKAGE)-$(VERSION).tar.gz: $(DIST_FILES)
	$(call say,TAR,$@)
	$(Q)tar czf $@ --transform 's,^,$(PACKAGE)-$(VERSION)/,' $(DIST_FILES)

help:                               ## 显示本帮助
	@grep -hE '^[a-zA-Z_-]+:.*## ' $(firstword $(MAKEFILE_LIST)) | \
	  awk -F':.*## ' '{printf "  %-10s %s\n", $$1, $$2}'

-include $(DEPS)
```

### 8.6.3 设计要点

| 设计 | 说明 |
|------|------|
| `BUILD ?= debug` + `OUT := build/$(BUILD)` | Debug/Release 各自一个输出目录,切换不用 `clean`,也不会互相覆盖 |
| `ifeq ($(origin CC),default)` | `CC` 是内置变量,`?=` 无效(第 7 章 7.3.4) |
| `Q` 与 `say` | `V=1` 时显示完整命令;默认只显示 `  CC      lib/add.c` 这样的摘要。用 `$(call ...)` 实现(第 7 章) |
| 静态库对象与动态库对象分开(`obj/` 与 `obj-pic/`) | 动态库要 `-fPIC`,静态库不必,所以同一份源码编两次 |
| `-Wl,-soname,libmylib.so.1` + 两个符号链接 | 标准的 so 版本布局:`.so.1.0.0`(真文件)、`.so.1`(运行时找的名字)、`.so`(链接时 `-lmylib` 找的名字) |
| `-Wl,-rpath,'$$ORIGIN/../lib'` | 让可执行文件在**自己所在目录的上一级的 `lib/`** 里找动态库。`$$` 是 make 的转义,到 shell 变成 `$ORIGIN`,单引号避免 shell 展开 |
| `.DEFAULT_GOAL := all` | 防止默认目标被别的规则抢走(8.1.3) |
| `.DELETE_ON_ERROR:` | 8.4.5 |
| `-include $(DEPS)` | 第 6 章的自动依赖。`help` 要用 `$(firstword $(MAKEFILE_LIST))`(8.1.4) |
| `CPPFLAGS += ...`、`CFLAGS += ...` | 用 `+=` 保留用户从环境里传入的值。**注意**:命令行上的 `make CFLAGS=-O3` 会让 Makefile 里的 `+=` 整个失效(我测了:结果只剩 `-O3`);要让它们同时生效须写 `override CFLAGS += ...` |

### 8.6.4 实测

```
$ make
$ ./build/debug/bin/hello
hello from mylib
$ ./build/debug/bin/calc 2 3
5
$ make                         # 什么都没改
make: Nothing to be done for 'all'.
```

构建产物:

```
build/debug/
├── bin/{hello, calc}                 # (make check 之后还有 test_add)
├── lib/{libmylib.a, libmylib.so → libmylib.so.1 → libmylib.so.1.0.0}
├── obj/{lib/*.o, app/main.o, tools/calc.o, 各自的 .d}
└── obj-pic/lib/*.o, *.d
```

用 `readelf -d` 看 ELF 动态段:

```
$ readelf -d build/debug/lib/libmylib.so.1.0.0 | grep SONAME
 ... Library soname: [libmylib.so.1]
$ readelf -d build/debug/bin/calc | grep -E 'NEEDED|RUNPATH|RPATH'
 ... (NEEDED)  Shared library: [libmylib.so.1]
 ... (RUNPATH) Library runpath: [$ORIGIN/../lib]
```

注意:现代链接器默认写的是 **RUNPATH**(不是旧式的 RPATH),这是我在这台机器上看到的,别的工具链可能不同。

其余目标(都实测过):

```
$ make check
PASS test_add
PASS calc (shared lib via rpath)

$ touch include/mylib.h; make        # 头文件变了:依赖它的 .o 重编(第 6 章的自动依赖)
$ make BUILD=release                 # 另一个输出目录 build/release
$ make V=1                           # 回显完整的 gcc 命令
$ make BUILD=foo
Makefile:..: *** BUILD must be debug or release, got 'foo'.  Stop.
$ make -j2 -Otarget                  # 从头并行构建,结果正确
```

安装到临时目录(`DESTDIR`),然后**直接运行安装出来的程序**:

```
$ make install DESTDIR=$PWD/stage prefix=/usr
$ find stage -type f -o -type l
stage/usr/bin/{hello, calc}
stage/usr/include/mylib.h
stage/usr/lib/{libmylib.a, libmylib.so, libmylib.so.1, libmylib.so.1.0.0}
$ stage/usr/bin/calc 4 5
9
```

`calc` 能跑,是因为 `$ORIGIN/../lib` 解析到了 `stage/usr/lib`。`make uninstall DESTDIR=... prefix=/usr` 之后 `stage/` 里一个文件都不剩(留下空目录)。

```
$ make dist
$ tar tzf mylib-1.0.0.tar.gz        # 每个文件都在 mylib-1.0.0/ 前缀下
$ make clean                        # 只删 build/debug,build/release 还在
$ make distclean                    # 删 build/ 和 tar 包
$ make help
  all        构建 hello 和 calc
  lib        只构建静态库和动态库
  check      构建并运行测试
  install    安装 (支持 DESTDIR 和 prefix)
  uninstall  卸载
  clean      删除当前 BUILD 的构建产物
  distclean  删除所有生成物 (含另一种 BUILD 和源码包)
  dist       打源码包 (需要 GNU tar)
  help       显示本帮助
```

---

## 8.7 GNU 约定目标与 `DESTDIR`、`prefix`

GNU 编码标准("Makefile Conventions")规定了一套**标准目标名**,让用户不看文档也知道怎么构建、安装。来源:GNU make 手册 *Standard Targets* 一页,以下是它列出的全部名字:

`all`、`install`、`install-html`、`install-dvi`、`install-pdf`、`install-ps`、`install-strip`、`uninstall`、`clean`、`distclean`、`mostlyclean`、`maintainer-clean`、`TAGS`、`info`、`dvi`、`html`、`pdf`、`ps`、`dist`、`check`、`installcheck`、`installdirs`。

最常用的几个:

| 目标 | 约定的含义 |
|------|-----------|
| `all` | 编译整个程序(应是 Makefile 的**默认目标**) |
| `install` | 把东西复制到最终位置 |
| `uninstall` | 删除 `install` 装的东西 |
| `check` | 运行自带测试 |
| `clean` | 删除 `make` 构建出的文件(**保留**配置生成的文件) |
| `distclean` | 比 `clean` 更彻底:删掉所有配置过程生成的文件,回到刚解压的状态 |
| `dist` | 生成源码发布包 |

我的 8.6 模板按这个约定实现了 `all install uninstall check clean distclean dist`。

### 8.7.1 安装目录变量

`prefix` 是总前缀,各目录由它派生。我在模板里用的默认值(与 GNU 约定一致):

| 变量 | 默认值 |
|------|--------|
| `prefix` | `/usr/local` |
| `exec_prefix` | `$(prefix)` |
| `bindir` | `$(exec_prefix)/bin` |
| `libdir` | `$(exec_prefix)/lib` |
| `includedir` | `$(prefix)/include` |

GNU 标准里还有 `sbindir`、`datarootdir`、`mandir` 等一长串。上表以外的默认值我这里没有逐项列出——需要的话请查 GNU make 手册 *Directory Variables* 一页。**用 `?=` 定义**,这样 `make prefix=/opt/x install` 或环境变量都能覆盖。

### 8.7.2 `DESTDIR`:暂存安装

GNU 标准对它的描述(*DESTDIR: Support for Staged Installs*):它是"a variable prepended to each installed target file":

```make
$(INSTALL_PROGRAM) foo $(DESTDIR)$(bindir)/foo
$(INSTALL_DATA) libfoo.a $(DESTDIR)$(libdir)/libfoo.a
```

用户在命令行上给它一个**绝对路径**:

```
make DESTDIR=/tmp/stage install
```

原本装到 `/usr/local/bin`、`/usr/local/lib` 的文件就装到 `/tmp/stage/usr/local/...`。两条规矩(同一页):

1. Makefile **不要自己设置** `DESTDIR`;
2. 它的值**不能写进任何文件的内容里**,即"any embedded file names will not be modified"——它只是打包时的临时根目录,不是真实安装位置。

用途:打 rpm/deb 包、在不改动系统的前提下检查安装结果(8.6.4 就是这么做的)。

`DESTDIR` 和 `prefix` 的区别:`prefix` 是程序**运行时**认为自己所在的位置(会被编进程序或配置里),`DESTDIR` 只是**安装时**临时的根。

---

## 8.8 调试 Makefile

先说一个实用原则:**先用 `-n`,再用 `$(info)`,最后才上 `-d`**。

### 8.8.1 测试用例

```make
CFLAGS := -O2
all: hello
hello: hello.o
	$(CC) $^ -o $@
```

(目录里有一个 `hello.c`。)

### 8.8.2 `-n`、`-q`、`-W`、`-o`、`-t`、`-B`

| 选项 | 作用 | 实测 |
|------|------|------|
| `-n` | 只打印不执行 | 加 `-B` 可以看"全部重建"会执行什么 |
| `-q` | 询问模式:不执行,用**退出码**表示是否需要更新 | 最新 → 0;需要更新 → 1;无规则等错误 → 2 |
| `-W file` | 假装 `file` 刚被修改 | `make -n -W hello.c` 列出会重建的命令 |
| `-o file` | 假装 `file` 很旧、不触发重建 | `touch hello.c; make -n -o hello.c` → `Nothing to be done` |
| `-t` | **不执行**配方,只把目标 touch 一下 | 实测会 touch `hello.o` 和 `hello`;用于"我知道产物没问题,别重编" |
| `-B` | 无条件重建所有目标 | |
| `-k` | 出错后继续做不依赖失败目标的部分 | 最后输出 `Target 'all' not remade because of errors.` |
| `-i` | 忽略所有配方的错误 | 输出里错误后跟 `(ignored)` |

配方行首写 `-` 的效果和 `-i` 类似但只针对这一行:`make` 输出 `Error 1 (ignored)` 后继续执行下一行。

### 8.8.3 `--trace`:为什么重建了?

```
$ touch hello.c; make --trace
<builtin>: update target 'hello.o' due to: hello.c
cc -O2   -c -o hello.o hello.c
Makefile:4: update target 'hello' due to: hello.o
cc hello.o -o hello
```

(命令行细节随你的 `CFLAGS` 而异。)每个被重建的目标都会说明**原因**(哪个先决条件更新了),以及规则定义在哪个文件的第几行(`<builtin>` 表示内置隐含规则)。这是定位"为什么又重编了"最快的办法。

手册说 `--trace` 是 `--debug=print,why` 的缩写——**这条来自较新版本的手册**;我在 4.3 上只验证了 `--trace` 的输出效果,没有测 `--debug=print`/`why` 这两个字母本身。

### 8.8.4 `--debug[=FLAGS]` 与 `-d`

官方 *Options Summary* 的说明:

| 字母 | 含义 |
|------|------|
| `a`(all) | 全部调试信息,等同于 `-d` |
| `b`(basic) | 每个被判定过期的目标,及是否构建成功 |
| `v`(verbose) | 更详细(例如读了哪些 makefile),包含 basic |
| `i`(implicit) | 每个目标的**隐含规则搜索**过程,包含 basic |
| `j`(jobs) | 子命令调用的细节 |
| `m`(makefile) | 重建 makefile 时的信息,包含 basic |
| `p`(print)、`w`(why) | 见上节;**这两个字母是最新手册里的,我在 4.3 上没测** |
| `n`(none) | 关闭已启用的调试信息 |

不带参数的 `--debug` 等于 basic;"只有第一个字符有意义"。输出量差别很大,我在一个只有两个目标的小 Makefile 上数行数:`b` 15 行、`v` 26 行、`i` 422 行、`j` 5 行、`m` 15 行、`a`(= `-d`)约 840 行。**所以别直接上 `-d`**,先选对字母。写错字母会报 `unknown debug level specification`。

### 8.8.5 其他调试手段

**打印变量**:第 7 章的 `print-%` 技巧:

```make
print-%:
	@echo '$* = $($*)'
```

`make print-OBJS`。

**`$(info)` / `$(warning)` / `$(error)`**:读 Makefile 时执行(第 7 章)。`$(warning)` 带 `文件:行号`,最适合定位"这行是在哪个文件里被展开的"。

**`--warn-undefined-variables`**:引用了未定义的变量就警告,能抓到变量名拼错:

```
M2:1: warning: undefined variable 'UNDEFINED_VAR'
```

**`-p`(`--print-data-base`)**:打印 make 的整个内部数据库:所有变量(带来源)、所有规则。配合 `-n` 使用(`make -p -n`)避免真的构建。变量的来源注释这样写:

```
# makefile (from 'Makefile', line 1)
CFLAGS := -O2
```

内置变量则是 `# default` + `CC = cc`。想知道"这个变量到底是在哪定义的"查这个最快。

**内置变量**:

```make
$(info MAKECMDGOALS=[$(MAKECMDGOALS)])      # 命令行上给的目标
$(info .DEFAULT_GOAL=[$(.DEFAULT_GOAL)])    # 默认目标
$(info .FEATURES=$(.FEATURES))              # 本 make 支持的特性
```

`make second first` 时 `MAKECMDGOALS` 是 `second first`。`.DEFAULT_GOAL` 在读到第一条规则**之前**是空的(我在文件顶部打印得到 `[]`),所以要在规则之后再读。4.3 的 `.FEATURES` 是:

```
target-specific order-only second-expansion else-if shortest-stem undefine oneshell nocomment grouped-target extra-prereqs archives jobserver output-sync check-symlink load
```

可以用来做特性检测,比比较版本号更可靠:

```make
ifneq (,$(filter grouped-target,$(.FEATURES)))
  ...
endif
```

**分组目标 `&:`**(4.3 有 `grouped-target` 特性):

```make
a b &: src
	@echo "one recipe -> $@"; touch a b
```

`make a b` 只执行**一次**配方,同时产出 a、b——和第 5 章的多目标模式规则语义一致,但可以用在普通规则上。

---

## 8.9 常见坑

### 8.9.1 Tab

用空格缩进配方,会得到:

```
Makefile:2: *** missing separator (did you mean TAB instead of 8 spaces?).  Stop.
```

4.3 的提示已经相当直白。我还试了 **CRLF 换行**:在 Linux 的 4.3 上,简单情形(变量赋值、配方行、反斜杠续行)**都能正常工作**——变量值末尾没有带上 `\r`。我没有测更复杂的情形(比如配方里调用的脚本文件本身是 CRLF),那些可能仍然出问题。

### 8.9.2 变量展开时机

```make
X = first
Y := $(X)
X = second
Z ?= keep-me
Z ?= ignored
$(info [parse] X=$(X) Y=$(Y) Z=$(Z))
all:
	@echo "[recipe] X=$(X) Y=$(Y)"
X = third
```

```
[parse] X=second Y=first Z=keep-me
[recipe] X=third Y=first
```

- `:=` 在定义时展开(`Y=first`)。
- `=` 每次引用时才展开。**配方里看到的是整个 Makefile 读完以后的最终值**(`X=third`),而不是写这条规则时的值。
- `?=` 只在变量**未定义**时赋值。

其他几个展开相关的坑(都实测):

| 写法 | 结果 |
|------|------|
| `W = $(W) more`(递归变量引用自己) | 报错 `Recursive variable 'W' references itself (eventually).  Stop.` 改用 `:=` 或 `+=` |
| `W := $(W) more` 再 `W += again` | `W` 是 ` more again`(注意开头的空格) |
| 先决条件里写 `foo: $@.o`(自动变量) | `$@` 在先决条件里是空的,于是 make 去找名叫 `.o` 的东西(需要第二次展开,见 `.SECONDEXPANSION`,第 6 章) |
| `make CFLAGS=-O3` 而 Makefile 里写 `CFLAGS = -O0` | 命令行赢:`CFLAGS=-O3`。想让 Makefile 压过命令行要写 `override CFLAGS = ...` |
| 环境里 `FOO=from-env`,Makefile 里 `FOO = from-makefile` | Makefile 赢;`make -e` 才让环境变量赢 |

### 8.9.3 隐含规则的干扰

```make
prog: prog.o util.o
	$(CC) $^ -o $@
```

目录里只有 `prog.c`。运行 `make`,会**先**用内置规则把 `prog.o` 编出来,然后才报错:

```
make: *** No rule to make target 'util.o', needed by 'prog'.  Stop.
```

更隐蔽的:Makefile 里只有 `all: prog`,**完全没写 `prog` 的规则**,make 照样用内置规则 `cc prog.c -o prog` 把它造出来。加 `-r` 后才变成 `No rule to make target 'prog'`。这就是第 5 章说"自己写全了规则就关掉内置规则(`MAKEFLAGS += -rR`)"的原因。

### 8.9.4 `$` 与 `$$`

```make
all:
	@echo "wrong:   $HOME"
	@echo "right:   $$HOME"
	@for i in 1 2 3; do printf "%s " $$i; done; echo
	@echo "pid:     $$$$" | sed 's/[0-9][0-9]*/<PID>/'
	@echo "subshell: $$(echo hi | tr a-z A-Z)"
	@echo "make-shell: $(shell echo hi | tr a-z A-Z)"
	@echo "awk: $$(echo 'a b c' | awk '{print $$2}')"
	@echo "percent: 100%"
```

- `$HOME`:make 把它读成变量 `$H` 后面跟字面量 `OME`——`H` 没定义,所以打印 **`OME`**。
- `$$HOME`:`$$` 是 make 的转义,shell 看到 `$HOME`,打印 `/root`。
- `$$$$`:shell 看到 `$$`,即当前进程号。
- `$$(...)` 是 shell 的命令替换;`$(shell ...)` 是 make 的函数,**读 Makefile 时**就执行了。
- `awk` 里的 `$2` 也要写成 `$$2`。
- `%` 在配方里**不特殊**,原样传给 shell。

变量**值**里的 `$` 也要小心:

```make
PRICE = costs $$5
all:
	@echo "dq: $(PRICE)"
	@echo 'sq: $(PRICE)'
```

`PRICE` 展开后是 `costs $5`;放在**双引号**里传给 shell,shell 又把 `$5` 当位置参数展开成空,得到 `dq: costs `;放在**单引号**里才能得到 `sq: costs $5`。

### 8.9.5 `#` 与行尾空格

```make
URL = http://x/#frag
```

变量值在 `#` 处被当作注释截断,得到 `http://x/`。要写字面的 `#`,用 `\#`:`URL = http://x/\#frag`(实测得到完整的 `http://x/#frag`)。

```make
SRCS = a.c \
       b.c # trailing
```

得到 `a.c b.c `——值末尾带着一个空格(`#` 前面的空格属于值)。第 7 章讲过它会让 `ifeq` 判断失败。

### 8.9.6 `/bin/sh` 不是 bash

Debian/Ubuntu 上 `/bin/sh` 是 dash。配方里写 bash 专有语法:

```make
all:
	@[[ -n x ]] && echo bash-ism-ok
```

得到 `/bin/sh: 1: [[: not found`(退出码 127)。在 Makefile 顶部写 `SHELL := /bin/bash` 就好了。想要可移植,配方就写 POSIX sh 语法。

### 8.9.7 并行不安全

8.3.3。串行没问题、并行出错 = 缺依赖。

---

## 8.10 不同的 make:GNU make、BSD make、nmake

> **声明**:这一节的信息来自官方文档的抓取(bmake 手册、微软 NMAKE 文档),**我没有在本机上运行过 BSD make 或 nmake**(沙箱里没有)。凡文档里没说的,我明确标为"未验证",不做推测。

### 8.10.1 GNU make

Linux 的标准 make,本章全部内容针对它。在某些系统上它叫 `gmake`(BSD 上通常如此,这是常见做法,我没有验证)。

### 8.10.2 BSD make(以 bmake / NetBSD make 手册为准)

来源是 bmake 的 man 手册。注意:**FreeBSD、OpenBSD、NetBSD 的 make 是不同的分支,细节会有差异**;我只读了 bmake 的手册,别的没读。

手册里提到、与 GNU make **写法不同**的东西:

| 方面 | GNU make | bmake(手册所述) |
|------|----------|-------------------|
| 条件 | `ifeq` `ifdef` … `endif` | `.if` `.ifdef` `.ifndef` `.elif` `.else` `.endif`(以点开头) |
| 包含 | `include` / `-include` | `.include <file>` / `.include "file"`,以及 `.sinclude`、`.-include` |
| 循环 | 没有(要靠 `foreach` 函数 + `eval`) | `.for` … `.endfor` |
| 变量修饰符 | `$(var:a=b)`、`patsubst` 等函数 | `${VAR:Mpattern}`、`:N`、`:S`、`:U`、`:D` 等修饰符 |
| 搜索路径 | `VPATH` / `vpath` | `.PATH` |

手册里还提到了 `.MAKE`、`.OBJDIR` 等特殊变量/目标。

**这页手册没有说**(因此我不下结论):是否支持 GNU 风格的 `$(shell ...)`、`$(wildcard ...)`、`%` 模式规则。我印象里 BSD make 的写法差别比较大,**但这只是印象,未验证**。

实用结论:**要同时支持 GNU 和 BSD,只用 POSIX make 的公共子集**(普通规则、后缀规则、简单变量),或者提供 GNU make 的使用说明。

### 8.10.3 nmake(Microsoft)

来源是微软 Learn 上的 NMAKE 文档。

**预处理指令**以 `!` 开头:`!IF`、`!IFDEF`、`!IFNDEF`、`!ELSE`、`!ELSEIF`、`!ELSEIFDEF`、`!ELSEIFNDEF`、`!ENDIF`、`!INCLUDE`、`!MESSAGE`、`!ERROR`、`!UNDEF`、`!CMDSWITCHES`。

**推理规则**(NMAKE 对"隐含规则"的叫法)用后缀形式,例如 `.c.obj:`;文档还给出带路径的形式 `{from_path}.from_ext{to_path}.to_ext:`,以及"批处理模式"规则(用 `::` 结尾,把多个源文件一次交给编译器)。注意 nmake 常见的目标文件后缀是 `.obj` 而不是 `.o`。

**文档页里没覆盖、我未验证**:`$@`、`$*`、`$**`、`$?`、`$<` 这些预定义宏的具体含义(我记得 nmake 有类似的一套,但没在抓取到的页面里确认),以及 nmake 默认查找哪个文件名。

### 8.10.4 对比小结

| | GNU make | BSD make (bmake) | nmake |
|---|---|---|---|
| 条件 | `ifeq`/`ifdef` | `.if`/`.ifdef` | `!IF`/`!IFDEF` |
| 包含 | `include` | `.include` | `!INCLUDE` |
| 隐含/模式规则 | `%.o: %.c`、后缀规则 | 手册所述含后缀规则;`%` 规则**未验证** | 推理规则 `.c.obj:` |
| 并行 | `-j`(jobserver) | (本节未查) | (本节未查) |

---

## 8.11 小结

| 主题 | 要点 |
|------|------|
| `include` | `-include` 容忍缺失;被包含文件有规则时会触发重启;**`include` 会抢默认目标**;`MAKEFILE_LIST` 含 `.d` 文件 |
| 递归 make | 用 `$(MAKE) -C`;子目录名要 `.PHONY`;`for` 循环要 `|| exit 1`;目录间依赖要手写 |
| 非递归 make | `module.mk` + 一张全局依赖图;`all` 放在 include 之前 |
| 并行 | 总并发 ≤ `-j`(用 `$(MAKE)`/`+`);子 make 不要写 `-j`;缺依赖会在并行时暴露;`-O` 整理输出 |
| 特殊目标 | `.PHONY` `.DELETE_ON_ERROR` `.ONESHELL` `.SILENT` `.PRECIOUS` `.SECONDARY` … |
| VPATH | 产物别放进搜索目录;`wildcard` 不搜索 VPATH |
| 约定 | `all install uninstall check clean distclean dist`;`prefix`/`DESTDIR` |
| 调试 | `-n` → `--trace` → `$(info)` → `-p`;`-d` 是最后手段 |
| 坑 | Tab、展开时机、隐含规则、`$$`、`#`、dash |

### 练习

1. 把 8.6 的 Makefile 加一个 `install-strip` 目标(GNU 约定:安装时去掉调试符号,提示:`$(MAKE) INSTALL_PROGRAM='$(INSTALL) -s' install` 之类,先自己想清楚怎么写)。
2. 给 8.2.4 的 `bad` 目标写一个测试:在子目录 b 里 `false`,用 `echo $?` 验证退出码,再换成 `good`/`best`。
3. 做 8.3.4 的并发实验:把 `sleep 1` 换成别的耗时,改变 `-j`,观察 jobserver 警告;再试试顶层 `make -j2` + 子 Makefile 里写 `-j4`。
4. 在 8.6 的工程里再加一个库 `lib2/`(把 8.2.6 的 `module.mk` 思路用上),让整个工程变成非递归结构。
5. 用 `make --trace` 和 `make -p -n` 调查:`touch include/mylib.h` 之后,哪些目标为什么被重建了?

---

**Sources:**

- [GNU make manual — Special Targets](https://gnu.org/s/make/manual/html_node/Special-Targets.html)
- [GNU make manual — Disabling Parallel Execution](https://www.gnu.org/s/make/manual/html_node/Parallel-Disable.html)
- [GNU make manual — Options Summary](https://www.gnu.org/s/hello/manual/make/Options-Summary.html)
- [GNU make manual — Standard Targets](https://www.gnu.org/s/make/manual/html_node/Standard-Targets.html)
- [GNU make manual — Directory Variables](https://www.gnu.org/s/hello/manual/make/Directory-Variables.html)
- [GNU Coding Standards — DESTDIR: Support for Staged Installs](https://www.gnu.org/prep/standards/html_node/DESTDIR.html)
- [GNU make NEWS](https://gnu.googlesource.com/make/+/7d484017077089a/NEWS)
- [bmake(1) manual](https://man.archlinux.org/man/extra/bmake/bmake.1.en)
- [Microsoft Learn — NMAKE makefile preprocessing](https://learn.microsoft.com/en-us/cpp/build/makefile-preprocessing)
- [Microsoft Learn — NMAKE inference rules](https://learn.microsoft.com/en-us/cpp/build/inference-rules)
