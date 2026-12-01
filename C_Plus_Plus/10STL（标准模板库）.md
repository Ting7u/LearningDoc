# 第 10 章 STL（标准模板库）

> 本章目标：掌握 STL 六大组件——**容器、迭代器、算法、函数对象、分配器**，加上一批实用的"词汇类型"（`pair`、`tuple`、`optional`、`variant`、`any`、`bitset`）；并学会按场景选择容器。
> 示例默认 C++17，需要更高标准的地方会单独标注。关于复杂度，标准给出的是**保证的上界**；底层数据结构（如红黑树）属于常见实现，而非标准强制。

---

## 10.1 STL 全景

```
 容器(Container) ──持有──▶ 元素
      │
      │ begin()/end() 提供
      ▼
 迭代器(Iterator) ◀──读写、遍历── 算法(Algorithm)
                                      │ 可定制行为
                                      ▼
                               函数对象 / lambda / 谓词
 容器 ──分配内存──▶ 分配器(Allocator)
```

设计思想：**算法与容器解耦**。算法只依赖迭代器接口，所以同一个 `std::sort`、`std::find` 能用在 `vector`、`deque`、原生数组上。

---

## 10.2 序列式容器

### 10.2.1 `std::vector`：默认首选

动态数组，元素**连续存储**，随机访问 O(1)，尾部插入均摊 O(1)。

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> v;
    v.reserve(100);              // 预分配容量，避免多次重新分配
    for (int i = 0; i < 5; ++i) v.push_back(i * i);

    v.emplace_back(25);          // 原地构造，避免多余拷贝/移动
    v.insert(v.begin() + 2, 99); // 中间插入：O(n)
    v.erase(v.begin());          // 擦除：O(n)

    std::cout << "size=" << v.size() << " cap=" << v.capacity() << "\n";
    for (int x : v) std::cout << x << " ";
    std::cout << "\n";

    int* raw = v.data();         // 连续存储，可直接和 C 接口互操作
    (void)raw;
    return 0;
}
```

要点：

- `size()` 是元素个数，`capacity()` 是已分配可容纳个数。`reserve(n)` 只改 `capacity`；`resize(n)` 改 `size`。
- 容量增长策略（如翻倍）由实现决定，标准只要求尾部插入均摊 O(1)。
- `push_back` 触发重新分配时，**所有迭代器、指针、引用都失效**（见 10.7.3）。
- `shrink_to_fit()` 是"请求"而非保证。
- `std::vector<bool>` 是**特化版本**：按位压缩存储，`operator[]` 返回代理对象而非 `bool&`，因此不满足一般容器的要求（例如不能 `bool* p = &v[0]`）。需要真正的 `bool` 数组时，可用 `std::vector<char>` 或 `std::deque<bool>` 等替代。

**擦除-移除惯用法（erase-remove idiom）**：

```cpp
#include <algorithm>

std::vector<int> v{1, 2, 3, 2, 4, 2};

// C++11~17
v.erase(std::remove(v.begin(), v.end(), 2), v.end());
// std::remove 只是把"保留元素"前移并返回新的逻辑末尾，不改变容器大小，
// 所以必须配合 erase 真正删掉尾部。

// C++20：一行搞定
// std::erase(v, 2);
// std::erase_if(v, [](int x) { return x % 2 == 0; });
```

### 10.2.2 `std::deque`：双端队列

分段连续存储（若干块 + 索引表），**两端插入/删除 O(1)**，随机访问 O(1)（常数比 `vector` 略大），但**不保证整体连续**。

```cpp
#include <deque>

std::deque<int> d;
d.push_back(1);
d.push_front(0);       // vector 做不到 O(1) 头插
d.pop_front();
```

适用：需要两端操作、又要随机访问（如滑动窗口、BFS 队列底层）。

### 10.2.3 `std::list`：双向链表

每个元素独立节点，**任意位置已知迭代器处插入/删除 O(1)**，不支持随机访问，缓存局部性差。

```cpp
#include <list>
#include <iostream>

std::list<int> a{1, 2, 3}, b{10, 20};
auto it = a.begin();
++it;                         // 指向 2
a.splice(it, b);              // 把 b 的所有节点"拼接"到 it 之前，O(1)，不拷贝元素
// a: 1 10 20 2 3，b 变空；原指向元素的迭代器仍然有效

a.sort();                     // list 自带成员 sort（std::sort 要求随机访问迭代器，不能用于 list）
a.unique();                   // 去除相邻重复
```

### 10.2.4 `std::forward_list`：单向链表

只有 `next` 指针，更省内存；没有 `size()`、没有 `push_back`。插入/删除需要"前驱"：

```cpp
#include <forward_list>

std::forward_list<int> fl{1, 2, 3};
fl.push_front(0);
auto it = fl.before_begin();     // 指向第一个元素"之前"的哨位
fl.insert_after(it, -1);         // 在头部之前再插入
fl.erase_after(fl.begin());      // 删除 begin() 之后的元素
```

### 10.2.3 `std::array`：固定大小数组

封装 C 数组，大小是模板参数（编译期常量），**没有额外开销**，栈上存储。

```cpp
#include <array>

std::array<int, 4> a{1, 2, 3, 4};
a.at(2);                // 带越界检查
a[2];                   // 不检查
a.size();               // 4，constexpr
auto [x, y, z, w] = a;  // 结构化绑定
```

对 C 程序员：它相当于"带 `.size()`、能拷贝赋值、能传引用且不会退化为指针的 `int arr[4]`"。

### 10.2.4 序列容器速查

| 容器 | 随机访问 | 头部插删 | 尾部插删 | 中间插删 | 存储 |
|---|---|---|---|---|---|
| `vector` | O(1) | O(n) | 均摊 O(1) | O(n) | 连续 |
| `deque` | O(1) | O(1) | O(1) | O(n) | 分段连续 |
| `list` | 不支持 | O(1) | O(1) | O(1)（已知位置） | 链式 |
| `forward_list` | 不支持 | O(1) | 需遍历 O(n) | O(1)（已知前驱） | 链式 |
| `array` | O(1) | 不适用 | 不适用 | 不适用 | 连续（定长） |

---

## 10.3 关联式容器（有序）

`set` / `map` / `multiset` / `multimap`：元素按 key **有序**存放，查找/插入/删除 **O(log n)**。标准没有规定具体结构，主流实现通常使用红黑树。

| 容器 | key 唯一 | 存储内容 |
|---|---|---|
| `set` | 是 | key |
| `multiset` | 否 | key |
| `map` | 是 | key → value |
| `multimap` | 否 | key → value |

### 10.3.1 `map` 的常用操作

```cpp
#include <iostream>
#include <map>
#include <string>

int main() {
    std::map<std::string, int> score;

    score["alice"] = 90;                    // operator[]：不存在则默认构造 value 并插入
    score.insert({"bob", 80});              // 已存在则不修改
    score.emplace("carol", 70);
    score.insert_or_assign("bob", 85);      // C++17：存在则赋值，不存在则插入
    score.try_emplace("dave", 60);          // C++17：存在时不构造/不移动参数

    // 查找
    auto it = score.find("alice");
    if (it != score.end()) std::cout << it->first << "=" << it->second << "\n";

    // at：不存在抛 std::out_of_range
    // 注意：用 operator[] 只读查询会"意外插入"默认值
    // int x = score["nobody"];   // 插入了 {"nobody", 0}

    // 遍历：按 key 升序
    for (const auto& [name, s] : score) std::cout << name << ": " << s << "\n";

    // 范围查询
    auto lo = score.lower_bound("b");   // 第一个 key >= "b"
    auto hi = score.upper_bound("c");   // 第一个 key >  "c"
    for (auto i = lo; i != hi; ++i) std::cout << i->first << " ";
    std::cout << "\n";

    score.erase("dave");
    return 0;
}
```

### 10.3.2 自定义比较器

比较器必须满足**严格弱序（strict weak ordering）**：`comp(a,a)==false`、非对称、可传递、不可比性可传递。违反会导致未定义行为（常见于误写 `<=`）。

```cpp
#include <set>
#include <string>

struct ByLength {
    bool operator()(const std::string& a, const std::string& b) const {
        if (a.size() != b.size()) return a.size() < b.size();
        return a < b;               // 长度相同再按字典序，避免被视为"等价"而去重
    }
};

std::set<std::string, ByLength> s{"pear", "fig", "banana", "kiwi"};
// 顺序：fig, kiwi, pear, banana
```

注意：`set`/`map` 用"**等价**"（`!comp(a,b) && !comp(b,a)`）而非 `==` 判断重复。上面若只比较长度，"pear" 与 "kiwi" 会被视为同一个 key。

### 10.3.3 透明比较器（C++14）：异构查找

```cpp
std::map<std::string, int, std::less<>> m;   // std::less<> 是"透明"比较器
m["hello"] = 1;
m.find("hello");   // 可以直接用 const char* 查，不需要先构造临时 std::string
```

### 10.3.4 节点句柄（C++17）

```cpp
std::map<int, std::string> a{{1, "one"}, {2, "two"}};
std::map<int, std::string> b;

auto nh = a.extract(1);        // 取出节点，不拷贝元素
nh.key() = 100;                // key 可以修改（普通方式做不到）
b.insert(std::move(nh));       // 插入另一个容器

b.merge(a);                    // 把 a 中 b 里没有的节点转移过来
```

### 10.3.5 `multimap` 注意点

没有 `operator[]`；用 `equal_range` 取同 key 的范围：

```cpp
std::multimap<int, std::string> mm{{1, "a"}, {1, "b"}, {2, "c"}};
auto [first, last] = mm.equal_range(1);
for (auto it = first; it != last; ++it) std::cout << it->second << " ";   // a b
```

---

## 10.4 无序关联容器

`unordered_set` / `unordered_map` / `unordered_multiset` / `unordered_multimap`：基于**哈希表**，平均 O(1) 查找/插入/删除，最坏 O(n)；元素**无序**。

```cpp
#include <unordered_map>
#include <string>
#include <iostream>

int main() {
    std::unordered_map<std::string, int> freq;
    for (std::string w : {"a", "b", "a", "c", "a"}) ++freq[w];

    for (const auto& [w, c] : freq) std::cout << w << ":" << c << " ";  // 顺序不确定
    std::cout << "\n";

    std::cout << "buckets=" << freq.bucket_count()
              << " load_factor=" << freq.load_factor()
              << " max_load=" << freq.max_load_factor() << "\n";

    freq.reserve(1000);      // 预留，减少 rehash
    return 0;
}
```

要点：

- **负载因子**（`load_factor = size / bucket_count`）超过 `max_load_factor` 时触发 **rehash**。
- rehash 会使**迭代器失效**，但元素的**指针/引用仍然有效**（元素节点本身不移动）。
- 自定义类型作 key，需提供 **哈希函数** 和 **相等比较**：

```cpp
#include <cstddef>
#include <functional>
#include <unordered_set>

struct Point {
    int x, y;
    bool operator==(const Point& o) const { return x == o.x && y == o.y; }
};

struct PointHash {
    std::size_t operator()(const Point& p) const {
        std::size_t h1 = std::hash<int>{}(p.x);
        std::size_t h2 = std::hash<int>{}(p.y);
        return h1 ^ (h2 + 0x9e3779b9 + (h1 << 6) + (h1 >> 2));   // 常见的 hash_combine 手法
    }
};

std::unordered_set<Point, PointHash> pts;
pts.insert({1, 2});
```

- 有序 vs 无序怎么选：需要**按序遍历、范围查询、最坏性能可预期** → `map/set`；只需**快速点查**、key 哈希好写 → `unordered_*`。小数据量时两者实际速度差异不大，请以实测为准。

---

## 10.5 容器适配器

适配器不是独立容器，而是在底层容器上**限制接口**。它们**没有迭代器**，不能遍历。

### 10.5.1 `stack`（LIFO，默认底层 `deque`）

```cpp
#include <stack>

std::stack<int> st;
st.push(1); st.push(2);
st.top();      // 2
st.pop();      // 注意：pop 返回 void，不返回元素
```

### 10.5.2 `queue`（FIFO，默认底层 `deque`）

```cpp
#include <queue>

std::queue<int> q;
q.push(1); q.push(2);
q.front(); q.back();
q.pop();
```

### 10.5.3 `priority_queue`（默认大顶堆，底层 `vector`）

```cpp
#include <functional>
#include <queue>
#include <vector>

std::priority_queue<int> maxHeap;                                     // 堆顶为最大值
std::priority_queue<int, std::vector<int>, std::greater<int>> minHeap; // 堆顶为最小值

minHeap.push(5); minHeap.push(1); minHeap.push(3);
minHeap.top();   // 1
minHeap.pop();
```

自定义类型 + lambda 比较器（注意：`priority_queue` 的比较器语义是"**优先级低**的返回 true"）：

```cpp
struct Task { int priority; std::string name; };

auto cmp = [](const Task& a, const Task& b) { return a.priority < b.priority; };
std::priority_queue<Task, std::vector<Task>, decltype(cmp)> pq(cmp);
// 这里 priority 大的在堆顶
```

---

## 10.6 C++23 新增：`flat_map` 等

C++23 引入了 `std::flat_map`、`std::flat_set`、`std::flat_multimap`、`std::flat_multiset`（头文件 `<flat_map>` / `<flat_set>`）。

设计思路：用**排序后的连续序列**（默认 `vector`）存储 key（以及 value），而不是节点式的树。

| | `map`（树） | `flat_map`（有序连续） |
|---|---|---|
| 查找 | O(log n)，指针追逐，缓存不友好 | O(log n)，二分，缓存友好 |
| 遍历 | 慢 | 快（连续内存） |
| 插入/删除 | O(log n) | **O(n)**（需要移动元素） |
| 迭代器稳定性 | 插入不失效 | 插入/删除会使迭代器失效 |

适用：**读多写少、数据量不太大**的场景。

```cpp
// C++23
#include <flat_map>

std::flat_map<int, std::string> fm;
fm.emplace(2, "two");
fm.emplace(1, "one");
```

> 编译器与标准库对 `<flat_map>` 的支持进度我不能确切断言，使用前请查阅你所用工具链的支持列表；如果暂不可用，可以用"排序的 `std::vector<std::pair<K,V>>` + `std::lower_bound`"手动实现同样思路。

---

## 10.7 迭代器

### 10.7.1 迭代器分类

迭代器是"广义指针"。能力从弱到强：

| 类别 | 能力 | 典型来源 |
|---|---|---|
| 输入（Input） | 单遍读，`++`、`*`（读）、`==` | `istream_iterator` |
| 输出（Output） | 单遍写，`++`、`*`（写） | `ostream_iterator`、`back_inserter` |
| 前向（Forward） | 多遍读写，只能 `++` | `forward_list`、`unordered_*` |
| 双向（Bidirectional） | 加上 `--` | `list`、`set`、`map` |
| 随机访问（Random Access） | 加上 `+n`、`-n`、`[]`、`<` 比较 | `deque`、`vector`、`array` |
| 连续（Contiguous，C++17 引入概念，C++20 有对应概念类型） | 随机访问 + 元素内存连续 | `vector`、`array`、`string`、原生指针 |

算法会按迭代器类别选择实现。例如 `std::sort` 需要随机访问迭代器，所以不能用于 `list`；`std::advance(it, n)` 对随机访问是 O(1)，对双向/前向是 O(n)。

### 10.7.2 常用迭代器工具

```cpp
#include <iterator>
#include <vector>
#include <list>
#include <algorithm>
#include <iostream>

int main() {
    std::list<int> l{1, 2, 3, 4, 5};

    auto it = l.begin();
    std::advance(it, 2);                    // 前进 2 步（原地修改 it）
    auto it2 = std::next(it);               // 返回前进后的副本，it 不变
    auto d = std::distance(l.begin(), it);  // 2

    // 反向迭代
    for (auto r = l.rbegin(); r != l.rend(); ++r) std::cout << *r << " ";
    std::cout << "\n";

    // 插入迭代器：让算法"往容器里追加"
    std::vector<int> out;
    std::copy(l.begin(), l.end(), std::back_inserter(out));   // 等价于逐个 push_back

    // 流迭代器
    std::copy(out.begin(), out.end(), std::ostream_iterator<int>(std::cout, " "));
    std::cout << "\n";
    return 0;
}
```

### 10.7.3 迭代器失效规则（务必牢记）

| 容器 | 插入 | 擦除 |
|---|---|---|
| `vector` | 若**发生重新分配**：全部失效；否则插入点及之后失效（尾部追加且无重新分配时，仅 `end()` 失效） | 擦除点及之后失效 |
| `deque` | 在中间插入：全部迭代器和引用失效；在**两端**插入：迭代器失效，但**元素引用/指针仍有效** | 中间擦除：全部失效；两端擦除：仅被擦元素（及 `end()`）失效 |
| `list` / `forward_list` | 不失效 | 仅被擦元素失效 |
| `set` / `map` 及 multi 版本 | 不失效 | 仅被擦元素失效 |
| `unordered_*` | 无 rehash：不失效；**发生 rehash：迭代器全部失效，元素的引用/指针仍有效** | 仅被擦元素失效 |

> 上表是常见情形的总结，细节（如 `swap`、`resize`、`reserve`、`assign` 等操作的影响）请以标准或 cppreference 的"Iterator invalidation"章节为准。

**典型错误：遍历中擦除**

```cpp
std::vector<int> v{1, 2, 3, 4, 5};

// 错误：erase 之后 it 失效，再 ++it 是未定义行为
// for (auto it = v.begin(); it != v.end(); ++it)
//     if (*it % 2 == 0) v.erase(it);

// 正确：用 erase 的返回值（指向被删元素之后的有效迭代器）
for (auto it = v.begin(); it != v.end(); ) {
    if (*it % 2 == 0) it = v.erase(it);
    else ++it;
}
// 关联容器 C++11 起 erase 同样返回下一个迭代器（C++11 之前的 map 不是），
// 所以同样可以 it = m.erase(it)。
```

---

## 10.8 算法

头文件：`<algorithm>`（通用）、`<numeric>`（数值）。所有算法都以**迭代器区间 `[first, last)`**（左闭右开）为输入。

### 10.8.1 查找类

```cpp
#include <algorithm>
#include <vector>

std::vector<int> v{3, 1, 4, 1, 5, 9, 2, 6};

auto it1 = std::find(v.begin(), v.end(), 4);                              // 按值
auto it2 = std::find_if(v.begin(), v.end(), [](int x) { return x > 4; }); // 按条件
auto cnt = std::count(v.begin(), v.end(), 1);                             // 2
bool any = std::any_of(v.begin(), v.end(), [](int x) { return x == 9; });
bool all = std::all_of(v.begin(), v.end(), [](int x) { return x > 0; });
bool none = std::none_of(v.begin(), v.end(), [](int x) { return x < 0; });

// 以下要求区间已排序：
std::sort(v.begin(), v.end());
bool has = std::binary_search(v.begin(), v.end(), 5);           // O(log n)
auto lb = std::lower_bound(v.begin(), v.end(), 4);              // 第一个 >= 4
auto ub = std::upper_bound(v.begin(), v.end(), 4);              // 第一个 >  4
```

### 10.8.2 排序类

```cpp
std::sort(v.begin(), v.end());                         // 升序；不保证稳定
std::sort(v.begin(), v.end(), std::greater<int>());    // 降序
std::stable_sort(v.begin(), v.end());                  // 稳定排序：相等元素保持原有相对顺序
std::partial_sort(v.begin(), v.begin() + 3, v.end());  // 只保证前 3 个是最小的 3 个且有序
std::nth_element(v.begin(), v.begin() + 3, v.end());   // 第 3 位是排序后应有的元素，左小右大（不全排序）

// 复杂类型按字段排序
struct Person { std::string name; int age; };
std::vector<Person> ps{{"A", 30}, {"B", 25}, {"C", 30}};
std::sort(ps.begin(), ps.end(), [](const Person& a, const Person& b) {
    if (a.age != b.age) return a.age < b.age;
    return a.name < b.name;
});
```

### 10.8.3 变换与修改类

```cpp
#include <numeric>

std::vector<int> src{1, 2, 3, 4};
std::vector<int> dst(src.size());

std::transform(src.begin(), src.end(), dst.begin(), [](int x) { return x * x; });  // 1 4 9 16
std::for_each(src.begin(), src.end(), [](int& x) { x += 1; });
std::copy_if(src.begin(), src.end(), std::back_inserter(dst), [](int x) { return x % 2 == 0; });
std::fill(dst.begin(), dst.end(), 0);
std::reverse(src.begin(), src.end());
std::rotate(src.begin(), src.begin() + 1, src.end());     // 左旋 1 位

// remove / unique 类：只重排，不真正删除，需配合 erase
std::vector<int> w{1, 1, 2, 2, 3, 3, 3};
w.erase(std::unique(w.begin(), w.end()), w.end());        // 需先排序/相邻才能去重 -> 1 2 3
```

### 10.8.4 数值算法（`<numeric>`）

```cpp
std::vector<int> a{1, 2, 3, 4, 5};

int s = std::accumulate(a.begin(), a.end(), 0);             // 15；初值类型决定累加类型！
double avg = std::accumulate(a.begin(), a.end(), 0.0) / a.size();   // 注意用 0.0
long long prod = std::accumulate(a.begin(), a.end(), 1LL, std::multiplies<>());

std::vector<int> pre(a.size());
std::partial_sum(a.begin(), a.end(), pre.begin());          // 前缀和：1 3 6 10 15

std::vector<int> seq(5);
std::iota(seq.begin(), seq.end(), 10);                      // 10 11 12 13 14

int dot = std::inner_product(a.begin(), a.end(), a.begin(), 0);   // 点积

// C++17：reduce（可并行、不保证求值顺序，要求运算满足结合律/交换律）
// int s2 = std::reduce(a.begin(), a.end());
```

> `accumulate` 的初值类型很关键：`std::accumulate(v.begin(), v.end(), 0)` 对 `double` 容器会在每步截断为 `int`。

### 10.8.5 C++17 并行算法与 C++20 Ranges（简介）

- C++17：很多算法新增**执行策略**重载，如 `std::sort(std::execution::par, v.begin(), v.end());`（需要 `<execution>`，实际能否并行及加速效果取决于标准库实现与平台，部分实现可能需要额外链接并行后端库，这点请以你的工具链文档为准）。
- C++20：`<ranges>` 提供 `std::ranges::sort(v)`、视图（view）与管道语法：

```cpp
// C++20
#include <ranges>
#include <vector>
#include <iostream>

std::vector<int> v{1, 2, 3, 4, 5, 6};
auto evenSquares = v
    | std::views::filter([](int x) { return x % 2 == 0; })
    | std::views::transform([](int x) { return x * x; });
for (int x : evenSquares) std::cout << x << " ";   // 4 16 36
```

---

## 10.9 函数对象与谓词

### 10.9.1 三种写法

```cpp
#include <algorithm>
#include <functional>
#include <vector>

// 1) 函数指针
bool isEven(int x) { return x % 2 == 0; }

// 2) 函数对象（仿函数）：重载 operator()，可携带状态
struct GreaterThan {
    int threshold;
    bool operator()(int x) const { return x > threshold; }
};

int main() {
    std::vector<int> v{1, 2, 3, 4, 5, 6};

    auto a = std::count_if(v.begin(), v.end(), isEven);
    auto b = std::count_if(v.begin(), v.end(), GreaterThan{3});
    auto c = std::count_if(v.begin(), v.end(), [](int x) { return x % 3 == 0; });   // 3) lambda
    (void)a; (void)b; (void)c;
    return 0;
}
```

lambda 本质上就是编译器生成的匿名函数对象。捕获方式：`[=]` 值捕获、`[&]` 引用捕获、`[x, &y]` 混合、`[this]`、C++14 的初始化捕获 `[p = std::move(ptr)]`。

### 10.9.2 标准函数对象

`<functional>` 提供：`plus`、`minus`、`multiplies`、`divides`、`modulus`、`negate`、`equal_to`、`not_equal_to`、`greater`、`less`、`greater_equal`、`less_equal`、`logical_and/or/not`、`bit_and/or/xor`。C++14 起可以写成"透明"形式 `std::greater<>()`，自动推导类型。

### 10.9.3 `std::function`、`std::bind`、`std::mem_fn`

```cpp
std::function<int(int, int)> op = [](int a, int b) { return a + b; };   // 类型擦除的通用可调用包装
op = std::multiplies<int>();                                             // 可以重新赋值为别的可调用对象

auto add5 = std::bind(std::plus<int>(), std::placeholders::_1, 5);       // 绑定部分参数
// add5(10) == 15。现代代码通常直接用 lambda 替代 bind：[](int x) { return x + 5; }
```

`std::function` 有类型擦除开销（可能涉及动态分配和间接调用），在性能敏感处，优先把 lambda 作为模板参数传递（如 `template <typename F> void run(F f)`）。

### 10.9.4 谓词的要求

- **一元谓词**：`bool pred(const T&)`；**二元谓词**：`bool pred(const T&, const T&)`。
- 用于排序/有序容器的比较器必须是**严格弱序**。
- 谓词应当是**纯函数式**的：算法可能拷贝谓词、调用次数与顺序不一定确定。把计数器放在谓词内部状态里再期望外面看到结果，是常见的 bug（因为拷贝）。需要共享状态时，用引用捕获。

---

## 10.10 分配器与 `pmr`

### 10.10.1 分配器（Allocator）

每个标准容器都有一个**分配器模板参数**（默认 `std::allocator<T>`），负责：分配/释放原始内存。（构造/销毁元素在 C++11 之后通过 `allocator_traits` 完成。）

最小自定义分配器示例（C++11 起所需成员很少）：

```cpp
#include <cstddef>
#include <iostream>
#include <new>
#include <vector>

template <typename T>
struct LoggingAlloc {
    using value_type = T;

    LoggingAlloc() = default;
    template <typename U>
    LoggingAlloc(const LoggingAlloc<U>&) noexcept {}

    T* allocate(std::size_t n) {
        std::cout << "allocate " << n * sizeof(T) << " bytes\n";
        return static_cast<T*>(::operator new(n * sizeof(T)));
    }
    void deallocate(T* p, std::size_t) noexcept {
        std::cout << "deallocate\n";
        ::operator delete(p);
    }
};

template <typename T, typename U>
bool operator==(const LoggingAlloc<T>&, const LoggingAlloc<U>&) { return true; }
template <typename T, typename U>
bool operator!=(const LoggingAlloc<T>&, const LoggingAlloc<U>&) { return false; }

int main() {
    std::vector<int, LoggingAlloc<int>> v;
    for (int i = 0; i < 5; ++i) v.push_back(i);   // 观察重新分配的次数与大小
    return 0;
}
```

传统分配器的缺点：**分配器类型是容器类型的一部分**，`vector<int, A>` 与 `vector<int, B>` 是不同类型，难以互相赋值/传参。

### 10.10.2 `pmr`（C++17，Polymorphic Memory Resources）

`<memory_resource>` 引入**运行期多态**的内存资源：容器类型固定为 `std::pmr::vector<T>` 等（内部使用 `polymorphic_allocator`），具体从哪里取内存由构造时传入的 `memory_resource*` 决定。

常用资源：

| 资源 | 特点 |
|---|---|
| `new_delete_resource()` | 直接用 `operator new/delete` |
| `monotonic_buffer_resource` | 只增不减的"线性分配"，快；资源销毁时一次性释放；单个对象的释放不回收内存 |
| `unsynchronized_pool_resource` | 内存池，单线程使用，无锁 |
| `synchronized_pool_resource` | 内存池，线程安全 |
| `null_memory_resource()` | 一旦分配就抛异常，常用于"限制不得堆分配" |

```cpp
#include <array>
#include <cstddef>
#include <iostream>
#include <memory_resource>
#include <string>
#include <vector>

int main() {
    alignas(std::max_align_t) std::array<std::byte, 4096> buffer;   // 栈上缓冲区
    std::pmr::monotonic_buffer_resource pool{buffer.data(), buffer.size()};

    std::pmr::vector<std::pmr::string> names{&pool};   // 容器和字符串都从 pool 取内存
    names.emplace_back("alice");
    names.emplace_back("bob");

    for (const auto& n : names) std::cout << n << "\n";
    return 0;
}   // 作用域结束，pool 一次性回收；names 必须先于 pool 销毁（声明顺序保证）
```

注意事项：

- **资源对象的生命周期必须长于使用它的容器**。
- `monotonic_buffer_resource` 缓冲区耗尽时，默认回退到"上游资源"（默认为 `get_default_resource()`）继续分配。
- `pmr::string` 等元素类型被放入 `pmr::vector` 时，会通过"使用分配器的构造（uses-allocator construction）"自动继承同一资源，这是 `pmr` 的便利之处。
- 典型收益：减少碎片、减少 `malloc` 调用、让短生命周期对象批量释放；具体加速比取决于场景，请以基准测试为准。

---

## 10.11 容器选择与复杂度

### 10.11.1 决策建议

```
需要键值查找？
├─ 是 ─ 需要有序/范围查询？
│       ├─ 是 ─ map / set    （读多写少且数据量小 → 可考虑 flat_map，C++23）
│       └─ 否 ─ unordered_map / unordered_set
└─ 否 ─ 需要定长？
        ├─ 是 ─ array
        └─ 否 ─ 需要频繁头部插删？
                ├─ 是 ─ deque
                └─ 否 ─ vector      ← 默认选择
                特例：已知迭代器处大量插删、且需要稳定的引用/迭代器 → list
```

**经验法则**：**先用 `vector`**。现代 CPU 对连续内存的缓存友好性，常常使得 `vector` 在中小规模下即便做 O(n) 插入，也比 O(1) 的链表快。这是经验性结论，具体数据请以自己程序的实测为准。

### 10.11.2 复杂度总表（标准保证的上界/均摊）

| 操作 | vector | deque | list | set/map | unordered_* |
|---|---|---|---|---|---|
| 随机访问 | O(1) | O(1) | — | — | — |
| 按 key 查找 | O(n) | O(n) | O(n) | O(log n) | 平均 O(1)，最坏 O(n) |
| 头部插入 | O(n) | O(1) | O(1) | — | — |
| 尾部插入 | 均摊 O(1) | O(1) | O(1) | — | — |
| 中间插入 | O(n) | O(n) | O(1)* | O(log n) | 平均 O(1) |
| 是否有序 | 否（按插入序） | 否 | 否 | 是 | 否 |

\* 已知位置的迭代器。

---

## 10.12 实用类型：`pair`、`tuple`、`optional`、`variant`、`any`、`bitset`

### 10.12.1 `std::pair`

```cpp
#include <utility>
#include <map>

std::pair<int, std::string> p{1, "one"};
p.first; p.second;
auto q = std::make_pair(2, "two");     // C++17 起可以直接 std::pair q{2, "two"} (CTAD)

std::map<int, std::string> m{{1, "a"}};
for (const auto& [k, v] : m) { /* 结构化绑定 */ }
```

`pair` 的比较是字典序（先比 `first`，相等再比 `second`），所以 `std::pair` 可直接作为 `set`/`map` 的 key，或直接 `sort`。

### 10.12.2 `std::tuple`

```cpp
#include <tuple>

std::tuple<int, double, std::string> t{1, 2.5, "x"};
std::get<0>(t);                         // 按下标取
std::get<std::string>(t);               // 按类型取（类型必须唯一）
auto [a, b, c] = t;                     // 结构化绑定

int x; double y; std::string z;
std::tie(x, y, z) = t;                  // 解包到已有变量
std::tie(std::ignore, y, std::ignore) = t;   // 忽略部分

auto t2 = std::tuple_cat(t, std::make_tuple(42));      // 拼接
auto r = std::apply([](int i, double d, const std::string& s) { return i + d; }, t);  // 以元组作为参数调用
```

典型用途：函数"返回多个值"、`tie` 实现多字段字典序比较：

```cpp
struct Version {
    int major, minor, patch;
    bool operator<(const Version& o) const {
        return std::tie(major, minor, patch) < std::tie(o.major, o.minor, o.patch);
    }
};
```

### 10.12.3 `std::optional`（C++17）

表示"可能有值，也可能没有"，替代用 `-1`、`nullptr` 当"无效值"的做法。

```cpp
#include <optional>
#include <string>
#include <iostream>

std::optional<int> parseInt(const std::string& s) {
    try { return std::stoi(s); }
    catch (...) { return std::nullopt; }
}

int main() {
    auto r = parseInt("123");
    if (r) std::cout << *r << "\n";               // 或 r.value()（无值时抛 bad_optional_access）
    std::cout << parseInt("abc").value_or(-1) << "\n";   // -1

    std::optional<std::string> name;
    name.emplace("alice");
    name.reset();                                  // 清空
    return 0;
}
```

### 10.12.4 `std::variant`（C++17）：类型安全的联合体

```cpp
#include <iostream>
#include <string>
#include <variant>

// 辅助：把多个 lambda 合并成一个可调用对象
template <class... Ts> struct overloaded : Ts... { using Ts::operator()...; };
template <class... Ts> overloaded(Ts...) -> overloaded<Ts...>;   // 推导指引（C++17 需要）

int main() {
    std::variant<int, double, std::string> v = 42;

    v = std::string("hi");
    std::cout << v.index() << "\n";                        // 当前持有的备选项下标：2
    std::cout << std::holds_alternative<std::string>(v) << "\n";   // 1

    if (auto* p = std::get_if<std::string>(&v)) std::cout << *p << "\n";   // 不抛异常的访问
    // std::get<int>(v);   // 类型不匹配会抛 std::bad_variant_access

    std::visit(overloaded{
        [](int i)                { std::cout << "int " << i << "\n"; },
        [](double d)             { std::cout << "double " << d << "\n"; },
        [](const std::string& s) { std::cout << "string " << s << "\n"; },
    }, v);
    return 0;
}
```

- `std::monostate` 可作为第一个备选项，使 `variant` 能够"默认构造为空状态"。
- `visit` 要求访问者能处理**所有**备选项，否则编译失败——这正是它比 C 风格 `union + tag` 更安全的原因。

### 10.12.5 `std::any`（C++17）：类型擦除的任意值容器

```cpp
#include <any>
#include <iostream>
#include <string>

std::any a = 42;
a = std::string("hello");

if (a.has_value() && a.type() == typeid(std::string))
    std::cout << std::any_cast<std::string>(a) << "\n";

try { std::any_cast<int>(a); }              // 类型不匹配
catch (const std::bad_any_cast&) { std::cout << "bad cast\n"; }

if (auto* p = std::any_cast<std::string>(&a)) std::cout << *p << "\n";   // 指针版本，失败返回 nullptr
```

`any` 有类型擦除与可能的堆分配开销，且丢失了编译期类型信息。**能用 `variant`（类型集合已知）就不要用 `any`**。

### 10.12.6 `std::bitset`：定长位集合

```cpp
#include <bitset>
#include <iostream>

std::bitset<8> b("10110010");     // 大小是编译期常量
b.set(0);                         // 置 1
b.reset(1);                       // 清 0
b.flip(2);                        // 翻转
b.test(3);                        // 检查（带越界检查）
b[4];                             // 不检查
b.count();                        // 1 的个数
b.any(); b.none(); b.all();

std::cout << b << "\n";           // 输出二进制串
std::cout << b.to_ulong() << "\n";// 转成整数（超出 unsigned long 范围会抛 std::overflow_error）
auto c = b & std::bitset<8>(0x0F);// 支持 & | ^ ~ << >>
```

适用：标志位集合、小规模筛法等。需要运行期可变长度的位集合，可用 `std::vector<bool>`（注意其特殊性，见 10.2.1），或第三方库。

---

## 10.13 综合示例：词频统计 Top-K

把容器、算法、lambda 综合起来：

```cpp
#include <algorithm>
#include <iostream>
#include <sstream>
#include <string>
#include <unordered_map>
#include <vector>

int main() {
    std::string text = "the quick brown fox jumps over the lazy dog the fox";

    // 1) 统计词频（无序容器：只需要快速计数）
    std::unordered_map<std::string, int> freq;
    std::istringstream iss(text);
    for (std::string w; iss >> w; ) ++freq[w];

    // 2) 拷贝到 vector 以便排序（关联容器不能 sort）
    std::vector<std::pair<std::string, int>> items(freq.begin(), freq.end());

    // 3) 取前 K：频率降序；频率相同按字典序，保证结果确定
    const std::size_t K = 3;
    std::partial_sort(items.begin(), items.begin() + std::min(K, items.size()), items.end(),
        [](const auto& a, const auto& b) {
            if (a.second != b.second) return a.second > b.second;
            return a.first < b.first;
        });

    for (std::size_t i = 0; i < std::min(K, items.size()); ++i)
        std::cout << items[i].first << ": " << items[i].second << "\n";
    return 0;
}
// 输出：
// the: 3
// fox: 2
// brown: 1
```

这个例子体现了 STL 的典型工作流：**选对容器 → 搬到适合算法的容器 → 选对算法 → 用 lambda 定制行为**。

---

## 10.14 小结与自测

**核心知识点回顾**

1. 六大组件：容器、迭代器、算法、函数对象、分配器；算法通过迭代器与容器解耦。
2. 默认选 `vector`；两端操作用 `deque`；定长用 `array`；链表仅在特殊场景使用。
3. 有序用 `map/set`（O(log n)），无序用 `unordered_*`（平均 O(1)）；`flat_map`（C++23）适合读多写少。
4. 适配器无迭代器，`priority_queue` 默认大顶堆。
5. 迭代器分六类；**迭代器失效规则**是最常见的 bug 来源，遍历中擦除要用 `erase` 的返回值。
6. 排序/有序容器的比较器必须是**严格弱序**；`accumulate` 初值类型决定结果类型。
7. `pmr` 通过运行期多态的内存资源，避免"分配器类型污染容器类型"，并便于使用栈缓冲区/内存池。
8. 词汇类型：`pair`/`tuple`（组合）、`optional`（可能无值）、`variant`（类型安全联合）、`any`（类型擦除）、`bitset`（定长位集）。

**思考题**

1. 为什么 `std::sort` 不能用于 `std::list`？应该用什么？
2. 对 `std::vector<int> v`，在持有 `int& r = v[0]` 的情况下调用 `v.push_back(1)`，`r` 还安全吗？什么情况下才能保证安全？
3. `std::map::operator[]` 与 `at()`、`find()` 的区别？在只读查询时为什么要避免 `operator[]`？
4. 写一个自定义比较器让 `set<string>` 忽略大小写比较，并说明它为什么满足严格弱序。
5. 用 `std::variant<int, std::string, std::vector<int>>` 和 `std::visit` 写一个能打印任意备选项的函数。
6. 把 10.13 的例子改成使用 `std::priority_queue` 实现 Top-K，比较两种做法的复杂度。
