
## 1. 终端、Shell、内核：三者的关系
### 1.1 为什么需要这三个东西？
先假设你打开了一台 Linux 计算机。

你想完成一件事情：
```bash
ls -l /tmp
```

你希望计算机能够列出 `/tmp` 目录中的文件。

但问题来了：*你输入的这行文字，计算机究竟由谁来理解？*

CPU 并不能直接理解：
```bash
ls -l /tmp
```

CPU 执行的是机器指令。

因此，需要一个中间层来处理用户输入的命令。

这里就涉及三个角色：
![[Pasted image 20261220155049.png]]
>[!NOTE]
>注意：这是一种概念上的简化关系。实际运行时，Shell 和终端程序都是普通用户空间进程，它们通过操作系统提供的接口与内核交互。
### 1.2 终端（Terminal）是什么？
终端本质上是一个提供文本交互的程序。

例如：
- Windows Terminal
- GNOME Terminal
- macOS Terminal
- iTerm2

它主要做两件事情：
1. 接收你的键盘输入。
2. 把 Shell 输出的文字显示出来。

可以把终端理解为一个输入输出窗口。

例如：
```bash
$ ls -l /tmp
```

这里：
- 你在终端中输入命令。
- 终端将输入传递给 Shell。
- Shell 执行命令。
- 执行结果再显示在终端中。

*关键点：终端本身并不负责理解  `ls` 是什么。*

它只是把输入交给 Shell。
#### 1.2.1 一个容易混淆的地方
终端和 Shell 不是同一个程序。

例如：

你可以打开 Windows Terminal，然后启动：
```bash
bash
```

也可以启动：
```bash
zsh
```

甚至可以启动：

```bash
python
```

终端没有发生变化，但是里面运行的程序变了。

这就说明：
- 终端是交互界面。
- Shell 是命令解释器。
- 两者相互独立。
### 1.3 Shell 是什么？
Shell 是一个命令解释器。

它的主要工作是：*读取用户输入的命令，理解命令的含义，然后组织操作系统执行相应任务。*

例如：
```bash
ls -l /tmp
```

Shell 需要理解：

|内容|含义|
|---|---|
|`ls`|要执行的命令|
|`-l`|传递给命令的选项|
|`/tmp`|传递给命令的参数|

然后找到 `ls` 程序并执行。
#### 1.3.1 Shell 本身也是一个程序
这一点非常重要。

例如：
```bash
/bin/bash
```

这是 Bash Shell 的一个可执行文件路径。

你可以查看：
```bash
which bash
```

可能得到：
```
/usr/bin/bash
```

也可以查看：
```bash
file /usr/bin/bash
```

你会发现它是一个可执行文件。

所以，Shell 并不是操作系统内核的一部分，而是运行在用户空间的普通程序。
### 1.4 Shell 有两个身份
#### 1.4.1 身份一：交互式命令解释器
你打开终端后，一条一条输入：
```bash
pwd
ls
cd /tmp
```

这是交互式使用。
#### 1.4.2 身份二：脚本解释器
你可以把命令写进文件：

`hello.sh`

```bash
#!/bin/bash

echo "Hello Shell"

pwd

ls
```

然后执行：
```bash
bash hello.sh
```

Shell 会读取这个文件，并按照脚本中的内容执行命令。

所以，Shell 不仅是一种命令行工具，也是一门脚本语言。
### 1.5 内核（Kernel）是什么？
内核是操作系统的核心部分。

它负责管理计算机的各种资源。

例如：

|管理对象|内核负责什么|
|---|---|
|进程|创建、调度、终止进程|
|内存|管理内存分配与虚拟内存|
|文件系统|管理文件和目录的访问|
|设备|管理磁盘、网卡等设备|
|网络|提供网络协议栈等功能|

例如，你执行：
```bash
ls /tmp
```

真正读取目录信息的过程，需要操作系统提供的文件系统服务。

Shell 并不会直接操作磁盘硬件。

它通过系统调用等机制请求内核完成相关操作。
#### 1.5.1 用 C 语言理解
假设你写了一个 C 程序：
```c
#include <stdio.h>

int main(void)
{
    FILE *fp = fopen("test.txt", "r");

    if (fp == NULL) {
        perror("fopen");
        return 1;
    }

    fclose(fp);

    return 0;
}
```

这里：
```c
fopen("test.txt", "r");
```

表面上是调用 C 标准库函数。

但在底层，C 标准库会通过操作系统提供的接口完成文件打开操作。

在 Linux 上，这通常涉及 `openat()` 等系统调用。

Shell 执行外部程序时，也需要依靠操作系统提供的进程管理能力。
### 1.6 Shell 执行一条命令时发生了什么？
我们从你输入：
```bash
ls -l /tmp
```

开始。
#### 1.6.1 第一步：读取输入
Shell 会等待用户输入。

当你按下回车后，Shell 得到一行命令：
```bash
ls -l /tmp
```

然后开始解析。
#### 1.6.2 第二步：解析命令
Shell 不会简单地把所有内容直接交给操作系统。

它需要先处理语法。

例如：
```bash
ls -l /tmp
```

解析后，大致形成：
```c
argv[0] = "ls";
argv[1] = "-l";
argv[2] = "/tmp";
argv[3] = NULL;
```

这里的 `argv` 是你在 C 语言中非常熟悉的东西。

例如：
```c
int main(int argc, char *argv[])
```

如果执行：
```bash
ls -l /tmp
```

那么：
```c
argc = 3;
```

参数分别是：
```c
argv[0] = "ls";
argv[1] = "-l";
argv[2] = "/tmp";
```

不过需要注意，Shell 的解析远比简单的空格切分复杂。

例如：
```bash
echo "hello world"
```

虽然中间有空格，但引号会让 Shell 把 `hello world` 作为一个整体参数。

还有变量展开：
```bash
name="Tom"

echo "$name"
```

Shell 会先把 `$name` 展开为 `Tom`，然后再组织参数。

还有通配符：
```bash
ls *.txt
```

Shell 可能会先将 `*.txt` 展开为匹配的文件名，再把结果传给程序。

所以 Shell 的工作不只是分割字符串，而是要按照 Shell 语法完成解析和展开。
#### 1.6.3 第三步：找到 ls 程序
Shell 如何知道 `ls` 在哪里？

它会根据命令查找规则寻找对应的程序。

对于常见的外部命令，会使用 `PATH` 环境变量指定的目录进行查找。

例如：
```bash
echo $PATH
```

可能输出：
```
/usr/local/bin:/usr/bin:/bin
```

Shell 会依次检查这些目录。

例如：
```
/usr/local/bin/ls
/usr/bin/ls
/bin/ls
```

如果找到符合条件的可执行程序，就可以执行它。

这里先记住：*PATH 是一个环境变量，保存了多个用于搜索可执行程序的目录。*

后面会详细讲。
#### 1.6.4 第四步：创建子进程
找到了 `ls`，接下来怎么执行？

在 Linux 上，一个典型的执行过程是：
```
Shell 进程
    |
    | fork()
    v
子进程
    |
    | exec()
    v
运行 ls 程序
```

`fork()`

`fork()` 用于创建一个新进程。

例如：
```c
pid_t pid = fork();
```

调用成功后，会产生父子两个进程：
- 父进程：原来的 Shell。
- 子进程：新创建出来的进程。

`exec()`

`exec()` 系列函数用于让当前进程执行另一个程序。

例如：
```c
execvp("ls", argv);
```

它会让当前子进程的程序映像被 `ls` 替换。

注意：*exec 并不是再创建一个进程，而是替换当前进程正在执行的程序。*

原来的子进程仍然是同一个进程，只是运行的程序发生了变化。
#### 1.6.5 第五步：Shell 等待子进程结束
Shell 创建子进程后，通常会等待它执行完毕。

例如：
```c
waitpid(pid, &status, 0);
```

这表示等待指定子进程结束，并获取其退出状态。

当 `ls` 执行结束后：
1. 子进程退出。
2. Shell 获取退出状态。
3. Shell 显示下一个命令提示符。
4. 等待用户输入下一条命令。
#### 1.6.6 把整个过程串起来
![[Pasted image 20261220160944.png]]
这个过程可以用 C 语言模拟：
```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void)
{
    pid_t pid = fork();

    if (pid < 0) {
        perror("fork");
        return 1;
    }

    if (pid == 0) {
        // 子进程

        char *argv[] = {
            "ls",
            "-l",
            "/tmp",
            NULL
        };

        execvp("ls", argv);

        // 只有 execvp 执行失败才会运行到这里
        perror("execvp");
        _exit(127);
    }

    // 父进程
    int status;

    waitpid(pid, &status, 0);

    printf("子进程执行结束\n");

    return 0;
}
```

编译：
```bash
gcc main.c -o test
```

运行：
```bash
./test
```

这个程序就模拟了一个非常简化的 Shell 外部命令执行过程。

>[!NOTE]
>需要注意：真实 Shell 还要处理重定向、管道、后台任务、信号、作业控制等，这个例子暂时没有涉及。

---
## 2. 常见的 Shell
你可能会看到很多不同的 Shell：
- sh
- bash
- zsh
- dash
- fish

它们有什么区别？

首先需要理解：*Shell 是一种程序，不同的 Shell 是不同的命令解释器实现。*

就像 C 编译器有 GCC、Clang 一样。
### 2.1 `sh`
`sh` 最初指 Bourne Shell。

现在很多系统中的 `/bin/sh` 并不是原始 Bourne Shell，而是一个兼容实现。

例如：
- Debian / Ubuntu 通常将 `/bin/sh` 指向 dash。
- 某些系统可能将 `/bin/sh` 指向 bash。

因此：
```bash
/bin/sh
```

表示通过系统提供的 sh 接口启动 Shell，但不一定意味着实际运行的是原始 Bourne Shell。
### 2.2 `bash`
Bash 是 GNU 项目的 Shell。

全称：
```
Bourne-Again Shell
```

它兼容大量传统 sh 语法，同时增加了很多功能。

例如：
```bash
name="Tom"

echo "$name"
```

还支持数组：
```bash
arr=(apple banana orange)

echo "${arr[0]}"
```

也支持：
```bash
[[ "$name" == "Tom" ]]
```

Bash 在 Linux 环境中非常常见。

*建议你目前主要学习 Bash。*
### 2.3 `zsh`
Zsh 也是一种功能丰富的 Shell。

它的交互体验很好，支持丰富的补全、主题和插件。

macOS 从 Catalina（10.15）开始，默认登录 Shell 改为 zsh。

>[!NOTE]
>注意：zsh 并不等于 bash，它们有各自的语法和行为差异。
### 2.4 `dash`
Dash 是一种轻量级 Shell。

它主要关注：
- 启动速度。
- 资源占用。
- POSIX Shell 兼容性。

Debian 和 Ubuntu 通常将 `/bin/sh` 指向 dash。

例如：
```bash
#!/bin/sh

echo "Hello"
```

如果使用 POSIX 兼容语法编写脚本，通常可以由 dash 执行。
### 2.5 `fish`
Fish 的全称是 Friendly Interactive Shell。

它特别注重交互体验。

例如，它提供语法高亮、自动建议等功能。

但是：*fish 的脚本语法不兼容 POSIX Shell。*

因此，通常不使用 fish 编写要求跨 Shell 移植的通用脚本。
### 2.6 查看当前 Shell
先执行：
```bash
echo $SHELL
```

例如：
```
/bin/zsh
```

它表示你的默认登录 Shell。

然后执行：
```bash
echo $0
```

例如：
```
bash
```

它表示当前 Shell 进程的名称（具体显示形式可能因启动方式而不同）。
#### 2.6.1 为什么两个结果可能不同？
假设：
```
默认登录 Shell：zsh
```

你打开终端后，执行：
```bash
bash
```

此时：
```bash
echo $SHELL
```

可能还是：
```
/bin/zsh
```

但是：
```bash
echo $0
```

可能是：
```
bash
```

原因是：
- `$SHELL` 通常是登录环境设置的环境变量。
- `$0` 是当前 Shell 使用的特殊参数。

这两个变量代表的不是同一件事情。

## 3. POSIX 标准
这是一个非常重要的概念。
### 3.1 为什么会有 POSIX？
想象一下：

你编写了一个 Shell 脚本。

这个脚本在 Ubuntu 上可以运行，但是在 macOS 上无法运行。

为什么？

因为不同操作系统使用的 Shell 可能不同，不同 Shell 支持的语法和功能也可能不同。

为了提高不同 UNIX 系统之间的兼容性，就需要制定统一的标准。

这就是 POSIX 的重要作用之一。

POSIX 全称：*Portable Operating System Interface*

它是由 IEEE 制定的一系列操作系统接口标准。

其中包括 Shell 命令语言及相关工具的规范。
### 3.2 POSIX 和 Bash 的关系
可以这样理解：
![[Pasted image 20261220162733.png]]
这里要注意：POSIX 规定的是标准，不是一个叫 POSIX 的 Shell 程序。不同 Shell 对标准的支持程度也有所不同。
### 3.3 什么是可移植性？
例如：
```bash
if [ "$a" = "x" ]; then
    echo "yes"
fi
```

这是 POSIX Shell 兼容的写法。

而：
```bash
if [[ "$a" == "x" ]]; then
    echo "yes"
fi
```

这是 Bash 提供的扩展语法。

如果你使用：
```bash
sh test.sh
```

运行第二种写法，在使用 dash 的系统上就可能报错。

因此：
- 写通用脚本：尽量使用 POSIX Shell 语法。
- 写 Bash 脚本：可以使用 Bash 的扩展功能。

初学阶段先掌握 Bash，之后再专门学习 POSIX 与 Bash 的差异，是比较合适的路线。
## 4. 命令的基本格式
### 4.1 命令由什么组成？
先看：
```bash
ls -l /tmp
```

通常可以抽象成：
```
命令 [选项] [参数]
```

其中：

| 组成  | 含义               |
| --- | ---------------- |
| 命令  | 要执行的程序或 Shell 命令 |
| 选项  | 控制命令的行为          |
| 参数  | 告诉命令具体操作什么对象     |
例如：
```bash
ls -l /tmp
```

- `ls`：列出目录内容。
- `-l`：使用详细列表格式。
- `/tmp`：指定要查看的目录。

>[!NOTE]
>注意：这只是常见命令的组织形式，并不是 Shell 语法强制规定所有命令都必须这样排列。
### 4.2 什么是短选项？
例如：
```bash
ls -l
```

这里：
```bash
-l
```

就是短选项。

通常使用一个横线加一个字母。

例如：
```bash
ls -a
ls -l
ls -h
```
### 4.3 什么是合并短选项？
例如：
```bash
ls -la
```

通常等价于：
```bash
ls -l -a
```

也就是同时启用两个选项。

这里：
- `-l`：详细列表。
- `-a`：显示隐藏文件。

>[!NOTE]
>注意，不是所有命令都支持任意合并方式，具体要看该命令的参数解析规则。
### 4.4 什么是长选项？
例如：
```bash
ls --all
```

长选项一般使用两个横线加一个单词。

例如：
```bash
ls --all
ls --human-readable
```

长选项通常比短选项更容易理解。
### 4.5 带值的选项
有些选项需要额外提供一个值。

例如：
```bash
head -n 5 file.txt
```

这里：
- `head`：命令。
- `-n`：选项。
- `5`：选项的值。
- `file.txt`：文件参数。

也可以使用某些程序支持的形式：
```bash
head --lines=5 file.txt
```

注意：选项值和普通参数不是一回事。

`5` 是 `-n` 的值，而 `file.txt` 是要读取的文件。
### 4.6 双横线 `--` 的作用
这个知识点非常实用。

假设你创建了一个文件：
```bash
touch -test.txt
```

可能会出现问题。

因为 `-test.txt` 以横线开头，某些命令可能会把它解释成选项。

那么应该怎么办？

使用：
```bash
touch -- -test.txt
```

这里的：
```bash
--
```

表示：*从这里开始，后面的内容不再作为选项解析，而是作为普通参数处理。*

例如：
```bash
rm -- -test.txt
```

这样就能明确告诉 `rm`，要删除的是名为 `-test.txt` 的文件。

>[!NOTE]
>注意：`--` 是许多命令约定支持的选项结束标记，并不是所有程序都必须支持。
### 4.7 一行执行多条命令
这一部分很重要，因为后面写 Shell 脚本会大量使用。
#### 4.7.1 分号 `;`
例如：
```bash
cd /tmp; ls; pwd
```

表示：
1. 执行 `cd /tmp`。
2. 执行 `ls`。
3. 执行 `pwd`。

无论前一条命令成功还是失败，后面的命令都会继续执行。

*它们之间没有成功与否的条件关系。*
#### 4.7.2 双与号 `&&`
例如：
```bash
cd /tmp && ls
```

表示：*只有前一条命令成功，才执行后一条命令。*

例如：
```bash
mkdir project && cd project
```

如果目录创建成功，就进入目录。

如果创建失败，就不会执行 `cd project`。

这在安装软件、创建目录、编译程序时很常见。

例如：
```bash
cmake -S . -B build && cmake --build build
```

只有 CMake 配置成功，才继续构建。
#### 4.7.3 双竖线 `||`
例如：
```bash
cd /nonexist || echo "目录不存在"
```

表示：*只有前一条命令失败，才执行后一条命令。*

例如：
```bash
mkdir project || echo "创建目录失败"
```

如果目录创建失败，就输出错误提示。
#### 4.7.4 三者的区别
| 符号     | 含义   | 后续命令执行条件 |
| ------ | ---- | -------- |
| `;`    | 顺序执行 | 无条件      |
| `&&`   | 逻辑与  | 前一个命令成功  |
| `\|\|` | 逻辑或  | 前一个命令失败  |
这里还有一个重要概念：

Shell 使用退出状态码表示命令执行结果。

通常：
- `0`：成功。
- 非 `0`：失败或其他非成功状态。

例如：
```bash
ls /tmp
echo $?
```

`$?` 表示上一条前台命令的退出状态码。

如果执行成功，通常输出：
```
0
```

你可以自己试试：
```bash
ls /nonexistent
echo $?
```

通常会得到非零状态码。

这就是 `&&` 和 `||` 能够判断命令是否成功的基础。
#### 4.7.5 反斜杠 `\` 换行
例如：
```bash
ls -l \
    /tmp
```

这里反斜杠表示续行。

Shell 会把下一行接在当前命令后面处理。

实际上相当于：
```bash
ls -l /tmp
```

为什么需要这个功能？

因为有些命令非常长。

例如：
```bash
cmake \
    -S . \
    -B build \
    -DCMAKE_BUILD_TYPE=Debug
```

拆成多行后更容易阅读。

>[!NOTE]
>注意：反斜杠后面不要再添加空格，否则可能无法实现预期的续行效果。

---
## 5. 命令的类型
这是另一个非常重要的知识点。

你可能认为：
```bash
ls
cd
echo
pwd
```

它们都是一样的东西。

但实际上，它们可能属于完全不同的类别。

Shell 中常见的命令有四类：
1. 内建命令。
2. 外部命令。
3. 别名。
4. 函数。
### 5.1 内建命令（Builtin）
内建命令是由 Shell 自己实现的命令。

例如：
```bash
cd
export
alias
type
```

它们不需要通过 PATH 找到一个独立的可执行文件来完成操作。

例如：
```bash
cd /tmp
```

`cd` 是 Shell 内建命令。

为什么需要这样设计？

因为 Shell 本身就是一个进程。

假设 Shell 想改变当前工作目录。

它可以调用：
```bash
chdir("/tmp");
```

这个操作会改变调用进程自己的当前工作目录。

如果 `cd` 是一个外部程序：
```
Shell 进程
    |
    | 创建子进程
    v
cd 外部程序
    |
    | chdir("/tmp")
    v
子进程目录发生变化
    |
    v
子进程退出
```

子进程改变了自己的目录，然后退出。

Shell 自己的当前工作目录完全没有变化。

因此，`cd` 必须由 Shell 自己执行，或者由能够影响 Shell 本身的其他机制完成。

这就是为什么 `cd` 通常是内建命令。
### 5.2 外部命令
外部命令是磁盘上的独立可执行程序。

例如：
```bash
ls
grep
cp
mv
```

在 Linux 中：
```bash
type ls
```

可能得到：
```bash
ls is /usr/bin/ls
```

说明 Shell 找到了一个独立的可执行程序。

你也可以查看：
```bash
file /usr/bin/ls
```

在典型的 Linux 环境中，它会显示这是一个 ELF 可执行文件。

当你执行：
```bash
ls -l
```

Shell 通常会创建子进程，然后使用 `exec()` 系列函数执行这个程序。
### 5.3 别名（alias）
别名就是给命令起一个简短的名字。

例如：
```bash
alias ll='ls -l'
```

以后输入：
```bash
ll
```

Shell 会将它展开为：
```bash
ls -l
```

你可以查看：
```bash
alias
```

也可以删除：
```bash
unalias ll
```

>[!NOTE]
>注意：别名主要是 Shell 的文本替换机制，不是一个独立的外部可执行文件。
### 5.4 函数
Shell 还可以定义自己的函数。

例如：
```bash
hello()
{
    echo "Hello Shell"
}
```

调用：
```bash
hello
```

就会执行函数中的内容。

Shell 函数可以包含多条命令，也可以接收参数。

例如：
```bash
greet()
{
    echo "Hello $1"
}
```

调用：
```bash
greet Tom
```

输出：
```bash
Hello Tom
```

这里的 `$1` 表示函数接收到的第一个位置参数。

函数我们后面专门讲。
### 5.5 使用 type 查看命令类型
这是非常值得养成的习惯。

执行：
```bash
type cd
type ls
type echo
type ll
```

可能得到：
```
cd is a shell builtin
ls is /usr/bin/ls
echo is a shell builtin
ll is aliased to `ls -l'
```

通过这个命令，你可以知道 Shell 到底把某个名称解释成了什么。
#### 5.5.1 which 和 type 有什么区别？
例如：
```bash
which ls
```

它主要用于查找外部可执行文件。

而：
```bash
type ls
```

可以识别：
- 内建命令。
- 外部命令。
- 别名。
- 函数。

因此，在学习 Shell 时，我更建议你优先使用：

```bash
type 命令名
```

另外，`which` 的行为在不同系统中可能有所不同。
## 6. PATH 环境变量
### 6.1 为什么需要 PATH？
假设你想执行：
```bash
ls
```

`ls` 实际上是一个磁盘上的可执行文件。

那么 Shell 怎么知道它在哪里？

难道每次都需要输入：
```bash
/usr/bin/ls
```

显然不方便。

因此，系统提供了一个环境变量：
```bash
PATH
```

它保存了多个用于查找可执行程序的目录。
### 6.2 查看 PATH
执行：
```bash
echo $PATH
```

可能输出：
```
/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
```

注意：多个目录之间使用冒号 `:` 分隔。

可以理解为：
```
PATH
  |
  +-- /usr/local/bin
  |
  +-- /usr/bin
  |
  +-- /bin
  |
  +-- /usr/sbin
  |
  +-- /sbin
```
### 6.3 Shell 如何使用 PATH？
假设：
```
PATH=/usr/local/bin:/usr/bin:/bin
```

当你执行：
```bash
ls
```

Shell 会按照查找规则搜索相应的目录。

大致相当于检查：
```
/usr/local/bin/ls
/usr/bin/ls
/bin/ls
```

找到符合条件的程序后，就可以执行。

如果找不到，就会出现：
```
bash: xxx: command not found
```

这里要注意：并不是所有命令都需要通过 PATH 查找。

例如：
```bash
cd
```

它是内建命令，不需要通过 PATH 找到外部程序。
### 6.4 为什么有时候安装了软件，却提示 command not found？
假设你安装了一个程序：
```
/opt/myapp/bin/myapp
```

但是执行：
```bash
myapp
```

却提示：
```
command not found
```

为什么？
因为：
```
/opt/myapp/bin
```

可能没有添加到 PATH 中。

你可以直接使用绝对路径：
```bash
/opt/myapp/bin/myapp
```

也可以将目录添加到 PATH：
```bash
export PATH="/opt/myapp/bin:$PATH"
```

这里：
```bash
export
```

是 Shell 内建命令，用来设置导出环境变量。

```bash
"$PATH"
```

表示原来的 PATH 值。

因此，这条命令的意思是：

在原来的 PATH 前面增加一个新的目录。

为什么放在前面？
因为 PATH 查找通常按照目录顺序进行，前面的目录优先。
### 6.5 PATH 和 C 语言中的环境变量
你在 C 语言中也可以读取环境变量。

例如：
```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    char *path = getenv("PATH");

    if (path != NULL) {
        printf("PATH = %s\n", path);
    }

    return 0;
}
```

这里：
```c
getenv("PATH");
```

就是获取当前进程的 PATH 环境变量。

这说明：
Shell 中的环境变量并不是 Shell 独有的概念。
它属于操作系统进程环境的一部分。
子进程通常会继承父进程导出的环境变量。

这也是为什么你在 Shell 中设置 PATH 后，启动的外部程序能够读取到它。
## 7. 运行脚本
这部分涉及 Shell 脚本运行中两个非常重要的概念：
1. 脚本到底是由谁执行的？ 是 Bash 读取脚本，还是操作系统直接启动脚本？
2. 脚本运行在哪个 Shell 进程中？ 是新创建的子进程，还是当前 Shell？

这两个问题看起来相似，但实际上是两条不同的知识线。

尤其是第二个问题，它关系到后面学习：
- 环境变量配置。
- `export`。
- `.bashrc` 和 `.bash_profile`。
- `source`。
- Shell 函数和变量作用域。
### 7.1 什么是 Shell 脚本？
先看一个最简单的文件：

`hello.sh`

```bash
#!/usr/bin/env bash

echo "Hello, Shell!"
```

它其实就是一个普通文本文件。

里面写的是 Shell 能够理解的命令。

例如：
```bash
echo "Hello, Shell!"
```

当 Bash 读取到这一行时，就会执行 `echo` 命令。

这里需要建立一个概念：*Shell 脚本本身不是一个编译好的可执行程序，而是一份包含 Shell 命令的文本文件。*

这和 C 语言有明显区别。

C 语言：
```c
#include <stdio.h>

int main(void)
{
    printf("Hello, C!\n");
    return 0;
}
```

需要经过：
```
C 源代码
   |
   v
编译器 GCC
   |
   v
可执行文件
   |
   v
操作系统加载执行
```

而 Shell：
```
Shell 脚本
   |
   v
Bash 读取脚本
   |
   v
逐条解释并执行命令
```

因此，Shell 脚本通常不需要像 C 程序一样先编译成机器码。
### 7.2 运行脚本的三种方式
虽然三种方式都能运行同一个脚本，但它们的执行机制并不相同。
#### 7.2.1 方式一：交给解释器运行
执行：
```bash
bash hello.sh
```

这句话应该怎么理解？

拆开来看：
```
bash       hello.sh
  |           |
  |           |
解释器      脚本文件
```

意思就是：*启动 Bash 程序，让 Bash 去读取并执行 hello.sh 文件中的内容。*

这里有两个重要角色：
- `bash`：负责解释和执行脚本的程序。
- `hello.sh`：提供给 Bash 读取的文本文件。

具体发生了什么？
假设你现在打开终端，已经运行着一个 Bash Shell。

当前进程关系大致是：
![[Pasted image 20261220211243.png]]
这里说的新的 Bash 进程，是从原来的 Shell 启动的一个独立进程。

它们有各自独立的进程地址空间。
##### 7.2.1.1 为什么不需要执行权限？
因为你并没有要求操作系统直接执行 `hello.sh`。

你实际上执行的是：
```bash
bash hello.sh
```

操作系统启动的是 Bash 程序。

而 `hello.sh` 只是 Bash 读取的普通文本文件。

所以只需要对脚本文件有读取权限，不需要执行权限。

你可以验证：
```bash
chmod -x hello.sh

bash hello.sh
```

仍然可以正常运行。

前提是你对文件具有读取权限。
#### 7.2.2 方式二：直接执行脚本
现在换一种方式：
```bash
chmod +x hello.sh

./hello.sh
```

这次和前面的执行方式不同。

你不是让 Bash 去读取文件，而是直接要求操作系统执行这个文件。
##### 7.2.2.1 第一步：chmod +x
```bash
chmod +x hello.sh
```

`chmod` 是修改文件权限的命令。

其中：
- `ch`：change。
- `mod`：mode。
- `+x`：增加执行权限。

在 Linux 中，文件权限通常包含三类：

|对象|含义|
|---|---|
|u|文件所有者|
|g|所属用户组|
|o|其他用户|
例如：
```bash
chmod u+x hello.sh
```

表示给文件所有者增加执行权限。

而：
```bash
chmod +x hello.sh
```

表示给所有者、所属组和其他用户增加执行权限（具体权限变更还受文件系统及权限设置影响）。

可以查看：
```bash
ls -l hello.sh
```

例如：
```
-rwxr-xr-x 1 user user 42 Dec 20  hello.sh
```

其中：
```
-rwxr-xr-x
```

表示文件权限。

第一个字符：
```
-
```

表示普通文件。

后面的三个字符一组：
```
rwx
r-x
r-x
```

分别对应：
- 所有者：读取、写入、执行。
- 所属组：读取、执行。
- 其他用户：读取、执行。

这里的 `x` 就是执行权限。
##### 7.2.2.2 第二步：为什么使用 `./hello.sh`？
这里有一个值得理解的细节。

为什么不能直接写：
```bash
hello.sh
```

而是要写：
```bash
./hello.sh
```

原因是 Shell 查找外部命令时，通常会搜索 PATH 中的目录。

而当前目录通常不在 PATH 中。

所以：
```
hello.sh
```

Shell 会尝试在 PATH 指定的目录中寻找名为 `hello.sh` 的程序。

而：
```
./hello.sh
```

明确告诉 Shell：

去当前目录寻找 `hello.sh`。

这里：
```
.
```
表示当前目录。

```
/
```
表示路径分隔符。

因此：
```
./hello.sh
```

就是：
```
当前目录/hello.sh
```

注意：`./` 不是执行权限的要求，而是指定文件路径的方式。你也可以使用绝对路径执行：

```
/home/user/scripts/hello.sh
```
##### 7.2.2.3 第三步：谁决定使用 Bash？
现在执行：
```bash
./hello.sh
```

操作系统需要知道：

这个文件到底应该交给哪个解释器？

这就涉及脚本第一行：
```bash
#!/usr/bin/env bash
```

这叫 Shebang。

当 Linux 内核通过 `execve()` 等机制执行一个符合脚本格式的文件时，会识别开头的 `#!`，根据指定的解释器启动相应程序。

因此，执行过程可以简化为：
![[Pasted image 20261220212016.png]]
这里有个重要细节：
`./hello.sh` 并不意味着内核自己理解 Shell 语法。

内核只负责识别脚本解释器并启动它。

真正理解
```bash
echo "Hello, Shell!"
```

的仍然是 Bash。
#### 7.2.3 方式三：`source` 或点号 `.`
这是三种方式中最值得深入理解的一种。

执行：
```bash
source hello.sh
```

或者：
```bash
. hello.sh
```

两者在 Bash 中作用基本相同。

它们的意思是：*让当前正在运行的 Shell 读取并执行指定文件中的命令。*

注意这里的关键词：**当前 Shell。**

*和前两种方式有什么区别？*
假设你现在已经打开了一个终端：
```
进程 A：Bash
```

现在执行：
```bash
source hello.sh
```

执行过程是：
```
进程 A：Bash
    |
    | source hello.sh
    |
    v
进程 A 直接读取 hello.sh
    |
    v
在进程 A 中执行脚本命令
    |
    v
执行结束
    |
    v
仍然是进程 A
```

没有因为 `source` 而创建一个新的 Bash 子进程来执行脚本。

因此，脚本中的操作可以直接影响当前 Shell。
##### 7.2.3.1 通过变量理解
先创建：
`set_name.sh`

```bash
NAME="Alice"
```

然后在终端执行：
```
bash set_name.sh

echo "$NAME"
```

你会发现：没有输出 Alice。

为什么？
因为执行 `bash set_name.sh` 时，启动了另一个 Bash 进程。

假设进程关系是：
```
父进程：当前 Bash
    |
    +---- 子进程：新的 Bash
                 |
                 +---- NAME="Alice"
```

`NAME` 是子进程中的普通 Shell 变量。

父进程有自己的内存空间，子进程修改自己的变量，不会反过来修改父进程的变量。

这和 C 语言的进程内存隔离非常相似。

例如：
```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void)
{
    int num = 10;

    pid_t pid = fork();

    if (pid == 0) {
        num = 100;
        printf("子进程 num = %d\n", num);
        return 0;
    }

    wait(NULL);

    printf("父进程 num = %d\n", num);

    return 0;
}
```

输出：
```
子进程 num = 100
父进程 num = 10
```

为什么？

因为 `fork()` 创建子进程后，父子进程拥有各自独立的地址空间。

Shell 的普通变量也遵循类似的进程隔离原则。

*再看 source*
现在执行：
```bash
source set_name.sh

echo "$NAME"
```

输出：
```
Alice
```

为什么？

因为：
```bash
source set_name.sh
```

没有启动一个新的 Bash 来执行文件。

它直接在当前 Bash 中执行：
```
NAME="Alice"
```

所以当前 Shell 的变量被修改了。
![[Pasted image 20261220212706.png]]
### 7.3 source 为什么这么重要？
你以后经常会看到这样的命令：
```bash
source ~/.bashrc
```

或者：
```bash
source .env
```

为什么不直接：
```bash
bash .env
```

因为这些文件往往包含需要影响当前 Shell 的变量配置。

例如：
`config.sh`

```bash
NAME="Alice"
PROJECT_DIR="/home/user/project"
export PROJECT_DIR
```

如果执行：
```bash
bash config.sh
```

变量是在子 Bash 中设置的。

当前 Shell 无法直接获得这些变量。

但执行：
```bash
source config.sh
```

就可以在当前 Shell 中设置变量。

例如：
```bash
source config.sh

echo "$NAME"
echo "$PROJECT_DIR"
```

输出：
```
Alice
/home/user/project
```

这里再补充一个容易混淆的地方：

`NAME` 和 `PROJECT_DIR` 的区别。

```bash
NAME="Alice"
```
这是普通 Shell 变量。

```bash
export PROJECT_DIR
```
这是将变量标记为导出变量，使它能够进入之后启动的子进程的环境。

例如：
```bash
source config.sh

bash -c 'echo "$NAME"'
bash -c 'echo "$PROJECT_DIR"'
```

结果是：
```

/home/user/project
```

为什么？

因为：
- `NAME` 没有 export，子进程不会通过环境变量继承它。
- `PROJECT_DIR` 被 export，子进程可以通过环境变量获得它。

这里你需要记住三个概念：

|概念|含义|
|---|---|
|普通 Shell 变量|当前 Shell 中可以使用|
|导出变量|可以传递给后续启动的子进程|
|source|在当前 Shell 中执行文件内容|

另外，子进程修改已经继承的环境变量，也不会反过来修改父进程的环境变量。
### 7.4 三种脚本运行方式的完整对比
|对比项目|`bash a.sh`|`./a.sh`|`source a.sh`|
|---|---|---|---|
|谁读取脚本|Bash|Shebang 指定的解释器|当前 Shell|
|是否需要执行权限|不需要|需要|不需要|
|是否需要读取权限|需要|需要|需要|
|是否启动新的解释器进程|是|是|否|
|是否影响当前 Shell 变量|不直接影响|不直接影响|可以|
|是否影响当前目录|不直接影响|不直接影响|可以|
|是否读取 Shebang|忽略|由内核处理|忽略|

这里的「不直接影响」是指脚本中对自身变量、工作目录等的修改，不会反向修改父 Shell。脚本仍然可以通过文件、信号等其他外部机制产生影响。

特别注意这一行：

| 方式            | 是否读取 Shebang |
| ------------- | ------------ |
| `bash a.sh`   | 不读取其解释器指令    |
| `./a.sh`      | 内核识别 Shebang |
| `source a.sh` | 不读取其解释器指令    |

## 8. Shebang（`#!`）
前面已经接触过：
```bash
#!/usr/bin/env bash
```

现在专门讲一下它的工作原理。
### 8.1 Shebang 是什么？
Shebang 指的是脚本文件开头的：
```bash
#!
```

它后面通常跟着一个解释器路径。

例如：
```bash
#!/bin/bash

echo "Hello"
```

这表示：当操作系统直接执行这个脚本时，使用 `/bin/bash` 作为解释器。

再看一个例子：
```bash
#!/usr/bin/python3

print("Hello")
```

这表示使用 Python 解释器执行脚本。

所以，Shebang 并不是 Shell 独有的功能。

它适用于多种脚本语言。
### 8.2 为什么必须放在第一行？
因为操作系统识别脚本解释器时，会检查文件开头是否存在：
```bash
#!
```

它不是在整个文件中搜索解释器声明。

例如：

正确：
```bash
#!/bin/bash

echo "Hello"
```

错误：
```bash
echo "Hello"

#!/bin/bash
```

第二种情况下，操作系统不会把后面的 `#!/bin/bash` 当作解释器声明。

如果通过 Bash 读取这个文件，它只会把这一行当作注释。

因此，Shebang 必须放在文件的第一行开头。
### 8.3 常见的 Shebang 写法
#### 8.3.1 写法一：直接指定 Bash 路径
```bash
#!/bin/bash
```

意思是：

使用 `/bin/bash` 执行脚本。

优点：
- 简单。
- 明确。
- 不需要通过 PATH 搜索 Bash。

缺点：
不同系统中 Bash 的安装路径可能不同。

例如，某些系统可能安装在其他位置。
#### 8.3.2 写法二：通过 env 查找 Bash
```bash
#!/usr/bin/env bash
```

这个写法非常常见。

我们拆开来看：
```
#!/usr/bin/env bash
   |          |    |
   |          |    |
   |          |    +-- 要查找的程序名称
   |          |
   |          +------- env 程序
   |
   +------------------ Shebang 标记
```

这里的 `/usr/bin/env` 是一个外部程序。

它可以根据 PATH 查找指定程序。

例如：
```bash
/usr/bin/env bash
```

相当于让 `env` 在 PATH 中寻找 Bash，然后启动它。

假设：
```
PATH=/usr/local/bin:/usr/bin:/bin
```

那么 `env` 会根据 PATH 查找：
```
/usr/local/bin/bash
/usr/bin/bash
/bin/bash
```

因此：
```bash
#!/usr/bin/env bash
```

比：
```bash
#!/bin/bash
```

具有更好的路径灵活性。

不过，它也有一个前提：系统中必须存在 `/usr/bin/env`，而且 PATH 中能够找到 Bash。
#### 8.3.3 写法三：使用 `sh`
```bash
#!/bin/sh
```

表示使用系统提供的 sh 解释器。

如果你编写的是 POSIX Shell 脚本，可以使用这种写法。

例如：
```bash
#!/bin/sh

NAME="Alice"

echo "$NAME"
```

注意：`/bin/sh` 实际指向哪个程序，取决于操作系统。
#### 8.3.4 写法四：Python
```python
#!/usr/bin/env python3

print("Hello Python")
```

同样可以通过：
```bash
chmod +x hello.py

./hello.py
```

直接执行。

这说明 Shebang 是操作系统支持的一种脚本执行机制，而不只是 Bash 的语法。
### 8.4 为什么 `bash hello.sh` 会忽略 Shebang？
这是一个很值得理解的问题。

假设文件内容是：
```bash
#!/bin/bash

echo "Hello"
```

现在执行：
```bash
bash hello.sh
```

实际发生的是：
1. 操作系统启动 Bash。
2. Bash 打开 `hello.sh`。
3. Bash 读取第一行。
4. Bash 发现第一行以 `#` 开头。
5. Bash 将其作为注释处理。
6. Bash 继续执行后面的命令。

所以：
```bash
#!/bin/bash
```

对这次执行没有决定解释器的作用。

因为解释器已经由你明确指定了：
```bash
bash hello.sh
```

可以通过下面的实验理解：

创建 `test.sh`：
```bash
#!/bin/sh

echo "Current Shell: $0"

echo "Hello"
```

然后执行：
```bash
bash test.sh
```

再执行：
```bash
sh test.sh
```

虽然文件第一行写的是：
```bash
#!/bin/sh
```

但是第一次仍然由 Bash 读取，第二次由 sh 读取。

这就证明了：*使用解释器运行脚本时，实际使用哪个解释器，由你执行命令时指定，而不是由 Shebang 决定。*
### 8.5 常见报错深入理解
#### 8.5.1 Permission denied
例如：
```bash
./hello.sh
```

输出：
```
Permission denied
```

通常是因为没有执行权限。

检查：
```bash
ls -l hello.sh
```

如果输出：
```
-rw-r--r-- 1 user user 42 Dec 20 hello.sh
```

可以看到没有 `x`。

解决：
```bash
chmod +x hello.sh
```

然后：
```bash
./hello.sh
```

>[!NOTE]
>注意：即使有执行权限，也可能因为所在文件系统设置了 `noexec` 等限制而无法直接执行。
#### 8.5.2 command not found
例如：
```bash
hello.sh
```

输出：
```
bash: hello.sh: command not found
```

可能原因：当前目录不在 PATH 中。

解决：
```bash
./hello.sh
```

这里的 `./` 明确表示当前目录。
#### 8.5.3 bad interpreter
例如：
```
bash: ./hello.sh: bad interpreter: No such file or directory
```

可能原因之一：
Shebang 指定的解释器路径不存在。

例如：
```bash
#!/abc/bash
```

系统找不到 `/abc/bash`。

另一种常见原因是 Windows 和 Linux 的换行符不同。

*CRLF 和 LF*
Windows 通常使用：
```
CRLF
```

Linux 通常使用：
```
LF
```

如果你在 Windows 中创建脚本，然后直接放到 Linux 中执行，可能出现换行符问题。

例如：
```bash
#!/bin/bash
```

在 Windows CRLF 格式下，实际字节结构类似：
```bash
#! /bin/bash\r\n
```

其中 `\r` 是回车符。

在某些情况下，内核会把 `\r` 也当作解释器路径的一部分，导致找不到解释器。

可以使用：
```bash
file hello.sh
```

查看文件格式。

如果确认是 CRLF，可以转换：
```bash
dos2unix hello.sh
```

如果没有安装 `dos2unix`，也可以使用其他文本工具转换。

## 9. 综合例子：一个会读参数的脚本
新建 `args.sh`：

```bash
#!/usr/bin/env bash

# 这是注释
echo "脚本名:     $0"
echo "第一个参数:  $1"
echo "第二个参数:  $2"
echo "参数个数:    $#"
```

运行：

```bash
chmod +x args.sh
./args.sh foo bar
```

输出：

```
脚本名:     ./args.sh
第一个参数: foo
第二个参数: bar
参数个数:   2
```

> **C 语言类比**：`$0` 对应 `argv[0]`，`$1` 对应 `argv[1]`，`$#` 对应 `argc - 1`。
> 注意 Shell 的 `$#` **不含**脚本名本身。
## 本章小结
- 终端是窗口，Shell 是命令解释器，内核才是真正干活的；Shell 通过 fork + exec 运行外部命令。
- bash 是学习首选；zsh 是 macOS 默认；写通用脚本要注意 POSIX 兼容。
- 命令格式：`命令 [选项] [参数]`；用 `type` 区分内建命令和外部命令。
- 运行脚本三种方式：`bash a.sh`、`./a.sh`（需 `chmod +x`）、`source a.sh`（在当前 Shell 执行）。
- 脚本第一行写 shebang，推荐 `#!/usr/bin/env bash`。
## 练习
1. 用 `echo $SHELL` 和 `echo $0` 查看你当前的 Shell，思考两者为什么可能不同。
2. 用 `type` 分别查看 `cd`、`echo`、`ls`、`grep`，判断各自是内建命令还是外部命令。
3. 写一个 `hello.sh`，分别用 `bash hello.sh` 和 `./hello.sh` 运行，观察 `Permission denied` 并解决它。
4. 写一个 `set_name.sh`，对比 `bash set_name.sh` 与 `source set_name.sh` 之后变量是否存在。
5. 写一个 `args.sh`，打印前三个参数和参数总数，用不同数量的参数运行它。
6. 思考：为什么 `cd` 不能做成外部命令？
### 参考答案要点
1. 如果默认是 zsh、你在其中手动执行了 `bash`，`$SHELL` 仍是 zsh，而 `$0` 是 bash。
2. `cd`、`echo` 在 bash 中是内建命令（`echo` 同时也存在外部版本，但 Shell 优先用内建的）；`ls`、`grep` 是外部命令。
3. 用 `chmod +x hello.sh` 加权限后再运行。
4. 只有 `source` 之后，当前 Shell 才能看到 `NAME`。
5. 用 `$1 $2 $3 $#`，参数不足时对应位置为空。
6. 子进程改变工作目录不会影响父进程，所以 `cd` 必须由 Shell 自己执行。
