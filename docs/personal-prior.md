# 个人语料先验（personal prior）设计草案

状态：**设计阶段，未实现**。本文件是本仓实验方向的唯一依据，实现过程中若偏离，先改这里。

## 0. 要解决的问题

T9 连打现在的分值：

```
cost = idx_w·(−log10(词频秩 + rank_smooth)) − word_penalty·系数 + user_w·学习权重
```

词与词之间**没有转移信息**，于是 `9923` 的最优解是「无线充电 / 一言不发 / 意想不到」
这种高频词堆叠，`我想吃饭` 即使全拼正确也排不进前 6。

权重扫描已证明这条路走死（见主干 `docs/engine.md` 第 10 节），缺的是**语言模型**，
不是系数。方案 1 就是补上这一块。

## 1. 分层

```
personal/            （采集与派生，不进引擎）
  sources/           来源适配器，一个来源一个文件
  normalize/         原文 → 统一样本
  derive/            样本 → prior.bin / 风格卡
  eval/              留出集与指标
```

引擎侧只认 `prior.bin` 格式，不关心来源。

## 2. 统一样本（接口契约的核心）

所有来源归一成同一种记录：

```json
{ "text": "...", "source_id": "weibo-own", "ts": 1735689600,
  "kind": "post|comment|essay|chat", "register": "spoken|written", "lang": "zh" }
```

- `register` 必须标：短消息/聊天 = `spoken`，文章/笔记 = `written`。
  两者统计分开加权，混算会把手写书面语当成口语先验。
- `source_id` 用于溯源与单独开关。

## 3. 来源适配器接口

每个适配器只做三件事：

```text
declare()  → { id, owner, consent, kind, register }
read()     → 条目流（只读本地文件/导出包，不做网络抓取）
emit()     → 统一样本流
```

**不做自动抓取**。B 站、微博等平台的条款禁止自动化获取；本人内容走平台自带导出功能，
拿导出文件进来。

首批只做两个：

1. `local-file`：`.md` / `.txt` / `.doc` 导出文本，`register=written`
2. `weibo-export`：本人微博导出包，`register=spoken`，`kind=post`

## 4. 派生层产出

| 产物 | 内容 | 用途 |
|---|---|---|
| `prior.bin` | 字符 bigram 计数（可选词 bigram） | 引擎加载 |
| `manifest.json` | 来源、条数、字数、时间范围、sha256 | 审计：证明 bin 里有什么、没有什么 |
| `style.md` | 句长分布、常用词、语气词、结构偏好 | 写作参考（可选） |

`prior.bin` 格式（草案，实现时定稿并写进本文）：

```
magic  "AIPR"  u16 version
u32    total_count           // 归一化用
u32    n_pairs
repeat: u32 prev_cp, u32 next_cp, u16 count
```

按 `(prev_cp, next_cp)` 升序，二分查找。CJK 基本区在 BMP 内，绝大多数 pair 可压到
u16，先按 u32 出，实测体积再决定是否优化。

## 5. 引擎接线（契约）

CLI 与 C ABI 各加一处，**默认关闭，默认行为与现在完全一致**：

```
--prior=<path>   载入 prior.bin
--prior-w=<f>    权重，默认 0（不生效）
```

多个 prior 可叠加，`scope` 分 `global`（LCCC）与 `personal`（本人语料），
引擎只看权重列表，不看来源。

打分只加不减：

```
score += prior_w · (log10(count + 1) − log10(total))
```

只做加分、不做减分，理由是样本量小，减分会把词典里本来对的词压掉。

## 6. 两道闸门

1. **脱敏**：归一化阶段替换手机号、身份证、地址、他人姓名，之后的产物不含原文。
2. **留出**：按**时间**切最近 10% 作评测集，不参与统计，模拟未来输入。

## 7. 验收线

| 项 | 线 |
|---|---|
| `9923` | 「我想吃饭」进前 3 |
| `95464` | 「眼镜」进前 3（已在 beam 24 内） |
| 26 键 `corpus-26.tsv` | 不低于 81.7% |
| T9 树 DP 评测 | 不低于 71.6%（78/109） |
| 真题留出集 | 只报数，不设线（样本由用户提供） |

任一条破了，先怀疑权重与接线位置，不要改设计。

## 8. 与主干的关系

- 本仓实验成功 → 按文件挑回 `luckyme258/ai-input` 主干（新模块 + `dict.zig` 接线 + 测试）
- 实验失败 → 保留文档与数字，结论写回主干 `docs/engine.md`，代码留在这里
