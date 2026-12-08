# Obsidian 复选框、对话气泡、标注框速查

## 一、复选框

- 提供方：**AnuPpuccin 主题**
- 开启方式：Style Settings → Checkboxes → `Enable Custom Checkboxes`
- 写法：`- [字符] 内容`（字符区分大小写，例如 `I` 和 `i` 含义不同）

> 下面的分类是为了方便查阅而划分的，并非主题官方分类。

### 任务状态

| 写法      | 含义  |
| ------- | --- |
| `- [ ]` | 未完成 |
| `- [x]` | 已完成 |
| `- [/]` | 进行中 |
| `- [-]` | 已取消 |
| `- [>]` | 已改期 |
| `- [<]` | 已排期 |

### 标记提醒

| 写法 | 含义 |
|---|---|
| `- [!]` | 重要 |
| `- [?]` | 疑问 |
| `- [*]` | 星标 |
| `- [b]` | 书签 |

### 记录信息

| 写法 | 含义 |
|---|---|
| `- [n]` | 笔记 |
| `- [i]` | 信息 |
| `- [I]` | 想法 |
| `- ["]` | 引用 |
| `- [l]` | 位置 |
| `- [S]` | 金额 |
| `- [k]` | 钥匙 |

### 评价与趋势

| 写法 | 含义 |
|---|---|
| `- [p]` | 优点 |
| `- [c]` | 缺点 |
| `- [u]` | 上升 |
| `- [d]` | 下降 |
| `- [w]` | 胜利 |
| `- [f]` | 火焰 |

### 效果示例

- [ ] 未完成
- [x] 已完成
- [/] 进行中
- [-] 已取消
- [>] 已改期
- [<] 已排期
- [!] 重要
- [?] 疑问
- [*] 星标
- [b] 书签
- [n] 笔记
- [i] 信息
- [I] 想法
- ["] 引用
- [l] 位置
- [S] 金额
- [k] 钥匙
- [p] 优点
- [c] 缺点
- [u] 上升
- [d] 下降
- [w] 胜利
- [f] 火焰

## 二、对话气泡

- 提供方：**AnuPpuccin 主题**
- 开启方式：Style Settings → Checkboxes → `Enable Speech Bubbles`
- 写法：`- [数字] 内容`，数字为 `0` 到 `9`，共 10 种

```markdown
- [0] 气泡 0
- [1] 气泡 1
```

### 效果示例

- [0] 气泡 0
- [1] 气泡 1
- [2] 气泡 2
- [3] 气泡 3
- [4] 气泡 4
- [5] 气泡 5
- [6] 气泡 6
- [7] 气泡 7
- [8] 气泡 8
- [9] 气泡 9

## 三、标注框（Callout）

- 提供方：**Obsidian 自带功能**（外观会受主题影响）

### 基本写法

```markdown
> [!tip] 自定义标题
> 内容

> [!warning]- 默认收起
> 内容

> [!example]+ 默认展开，可收起
> 内容

> [!question] 可以嵌套
> > [!todo] 内层标注框
```

- 类型名不区分大小写
- 不支持的类型会按 `note` 显示（自定义过的除外）

### 类型一览

| 类型 | 别名 | 中文含义 |
|---|---|---|
| `note` | | 笔记 |
| `abstract` | `summary`、`tldr` | 摘要 |
| `info` | | 信息 |
| `todo` | | 待办 |
| `tip` | `hint`、`important` | 提示 |
| `success` | `check`、`done` | 成功 |
| `question` | `help`、`faq` | 问题 |
| `warning` | `caution`、`attention` | 警告 |
| `failure` | `fail`、`missing` | 失败 |
| `danger` | `error` | 危险 |
| `bug` | | 缺陷 |
| `example` | | 示例 |
| `quote` | `cite` | 引用 |

### 效果示例

> [!note] note
> 笔记

> [!abstract] abstract
> 摘要

> [!info] info
> 信息

> [!todo] todo
> 待办

> [!tip] tip
> 提示

> [!success] success
> 成功

> [!question] question
> 问题

> [!warning] warning
> 警告

> [!failure] failure
> 失败

> [!danger] danger
> 危险

> [!bug] bug
> 缺陷

> [!example] example
> 示例

> [!quote] quote
> 引用

## 参考来源

- [AnuPpuccin GitHub 说明](https://github.com/AnuPpuccin/AnuPpuccin)
- [Obsidian 帮助：Callouts](https://obsidian.md/help/callouts)
