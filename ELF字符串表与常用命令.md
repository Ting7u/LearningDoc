# ELF 字符串表与链接/装载/库常用命令

> 学习笔记：对应《程序员的自我修养》3.4.4 节「字符串表」，并整理链接、装载和库相关的常用命令。

---

## 一、字符串表（String Table）

### 1. 为什么需要字符串表

字符串长度不固定，无法用固定大小的结构体字段存放。做法是：

- 把所有字符串首尾相接，集中放进一块区域（字符串表）
- 每个字符串以 `\0` 结尾
- 其他地方引用字符串时，只记一个数字：**该字符串在表中的起始偏移**

### 2. 表 3-12 / 3-13 的含义

表中每格一个字符，是一段连续字节：

```
偏移: 0  1  2  3  4  5  6  7  8  9  10 11 12 13 14 15 16 17 18 19 20 21 22
内容: \0 h  e  l  l  o  w  o  r  l  d  \0 M  y  v  a  r  i  a  b  l  e  \0
```

从某偏移开始读，直到遇到 `\0`，就是一个字符串：

| 偏移 | 字符串 | 说明 |
|---|---|---|
| 0 | 空字符串 | 该处直接是 `\0` |
| 1 | helloworld | 从 h 读到 d 后的 `\0` |
| 6 | world | 与 helloworld **共用尾部** |
| 12 | Myvariable | 从 M 读到末尾 `\0` |

要点：

- 引用字符串只需一个偏移数字，不用管长度
- 字符串可以共用尾部，节省空间

### 3. 两种字符串表

字符串表本身也是 ELF 中的一个**段（section）**：

| 段名 | 全称 | 用途 |
|---|---|---|
| `.strtab` | String Table | 保存普通字符串，如符号名（函数名、变量名） |
| `.shstrtab` | Section Header String Table | 保存段表用到的字符串，主要是段名（`sh_name`） |

例：段表某项 `sh_name = 1`，表示去 `.shstrtab` 偏移 1 处读字符串，得到该段的名字（如 `.text`）。

### 4. e_shstrndx 的作用

- `e_shstrndx` 是 ELF 文件头 `Elf32_Ehdr` 的最后一个成员
- 全称 Section header string table index
- 含义：**`.shstrtab` 在段表中的下标**
- 书中例子：`SimpleSection.o` 的 `e_shstrndx = 8`，`readelf -S` 显示 `.shstrtab` 正是第 8 项

### 5. 解析 ELF 文件的流程

1. 读 **ELF 文件头** → 得到段表位置（`e_shoff`）和 `e_shstrndx`
2. 用 `e_shstrndx` 在段表中找到 **`.shstrtab`**
3. 用 `.shstrtab` 把每个段的 `sh_name` 偏移翻译成段名
4. 进而解析整个 ELF 文件

**结论：只要分析 ELF 文件头，就能找到段表和段表字符串表，从而解析整个文件。**

---

## 二、动手验证

```bash
# 1. 生成目标文件
cat > test.c << 'EOF'
int global_var = 84;
int main() { return global_var; }
EOF
gcc -c test.c -o test.o

# 2. 看文件头，找 e_shstrndx（Section header string table index）
readelf -h test.o

# 3. 看段表，确认 .shstrtab 的序号 == e_shstrndx
readelf -S test.o

# 4. 看字符串表内容
readelf -p .shstrtab test.o    # 按字符串显示（偏移 + 字符串，对应表 3-13）
readelf -x .shstrtab test.o    # 按十六进制显示（对应表 3-12）
```

### 手动解析脚本（64 位，`parse.py`）

```python
import struct, sys
d = open(sys.argv[1], 'rb').read()

shoff, = struct.unpack_from('<Q', d, 0x28)                       # e_shoff
shentsize, shnum, shstrndx = struct.unpack_from('<HHH', d, 0x3A) # e_shentsize / e_shnum / e_shstrndx
print(f"e_shoff={shoff}, e_shnum={shnum}, e_shstrndx={shstrndx}")

def sh(i):  # sh_name, sh_type, sh_flags, sh_addr, sh_offset, sh_size
    return struct.unpack_from('<IIQQQQ', d, shoff + i * shentsize)

stroff = sh(shstrndx)[4]  # .shstrtab 的文件偏移

for i in range(shnum):
    name_off, _, _, _, off, size = sh(i)
    start = stroff + name_off
    name = d[start:d.index(b'\0', start)].decode()
    print(f"[{i:2}] sh_name={name_off:<4} -> {name!r:16} offset={off:#x} size={size}")
```

运行：`python3 parse.py test.o`，结果应与 `readelf -S` 一致。

---

## 三、命令速查

### 1. readelf：看 ELF 结构（最常用）

| 命令 | 作用 |
|---|---|
| `readelf -h a.o` | 文件头 |
| `readelf -S a.o` | 段表（所有 section） |
| `readelf -l a.out` | 程序头表（装载时用，看 segment） |
| `readelf -s a.o` | 符号表 |
| `readelf -r a.o` | 重定位表 |
| `readelf -d a.out` | 动态段（依赖哪些 `.so`） |
| `readelf -p <段名> a.o` | 按字符串打印某段 |
| `readelf -x <段名> a.o` | 按十六进制打印某段 |
| `readelf -a a.o` | 以上全部 |

### 2. objdump：看内容与反汇编

| 命令 | 作用 |
|---|---|
| `objdump -d a.o` | 反汇编代码段 |
| `objdump -x a.o` | 所有头信息 |
| `objdump -s a.o` | 各段十六进制内容 |
| `objdump -r a.o` | 重定位信息 |
| `objdump -dr a.o` | 反汇编并显示重定位（很好用） |

### 3. 其他查看工具

| 命令 | 作用 |
|---|---|
| `nm a.o` | 看符号表（简洁） |
| `size a.o` | 看各段大小 |
| `strings a.o` | 提取可打印字符串 |
| `xxd a.o` | 看原始字节 |

`nm` 输出字母含义：

| 字母 | 含义 |
|---|---|
| `T` / `t` | 代码段中的全局 / 局部函数 |
| `D` / `d` | 已初始化数据 |
| `B` / `b` | 未初始化数据（.bss） |
| `R` | 只读数据 |
| `U` | 未定义（需链接解决） |

### 4. 编译与链接过程

```bash
gcc -E hello.c -o hello.i   # 预处理
gcc -S hello.c -o hello.s   # 编译成汇编
gcc -c hello.c -o hello.o   # 汇编成目标文件
gcc hello.o -o hello        # 链接成可执行文件
```

常用选项：

| 选项 | 作用 |
|---|---|
| `gcc -v` | 显示编译过程用了哪些程序（cc1、as、collect2/ld） |
| `-m32` | 生成 32 位程序 |
| `-static` | 静态链接 |
| `-g` | 带调试信息 |
| `-fno-stack-protector` | 关闭栈保护，减少实验干扰 |
| `ld a.o b.o -o ab` | 手动调用链接器 |
| `ld -T link.lds ...` | 指定链接脚本 |

### 5. 静态库（.a）

```bash
ar rcs libfoo.a a.o b.o   # 打包成静态库
ar -t libfoo.a            # 列出库内的 .o
ar -x libfoo.a            # 解包
gcc main.c -L. -lfoo      # 链接 libfoo.a（-L 指定目录，-l 指定库名）
```

### 6. 动态库（.so）与装载

```bash
gcc -fPIC -shared -o libfoo.so a.c   # 生成共享库（-fPIC：地址无关代码）
ldd a.out                            # 看依赖哪些动态库
LD_LIBRARY_PATH=. ./a.out            # 临时指定动态库搜索路径
ldconfig -p                          # 看系统已缓存的动态库
```

### 7. 运行时观察装载

| 命令 | 作用 |
|---|---|
| `cat /proc/<pid>/maps` | 看进程虚拟地址空间布局 |
| `strace ./a.out` | 跟踪系统调用（execve、mmap、open 动态库） |
| `ltrace ./a.out` | 跟踪库函数调用 |
| `gdb ./a.out` | 调试器（内存、寄存器、反汇编） |

---

## 四、学习路线建议

不用一次全学，按这个顺序练：

1. `gcc -c`：生成 `.o`
2. `readelf -h / -S / -s / -r`：看 `.o` 的结构
3. `objdump -dr`：看反汇编和重定位，理解"链接时到底改了什么"
4. `nm`：快速看符号
5. `ar` + `gcc -l`：做静态库
6. `ldd` / `/proc/pid/maps`：看动态库和装载

**当前阶段（3.4 节 ELF 结构）** 只需熟悉：`gcc -c`、`readelf -h`、`readelf -S`。
