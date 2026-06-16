---
name: fusion-research
description: Use when the user asks to research, compare, evaluate, or design something open-ended (技术选型 / 架构评审 / 跨领域调研 / 风险盘点 / 方案对比). Spawns N parallel sub-agents from different angles via Claude Code's native Agent tool, then synthesizes with a Judge pass that preserves minority "I don't know" findings instead of letting majority vote drown them out. Maps OpenRouter Fusion API's "panel + judge + synthesis" pattern onto a single Claude Code session — same big-tech "multi-model collaboration" gain (panel-only +6.7pp on DRACO over single-model) without paying a separate OpenRouter bill.
---

# Fusion Research

灵感来自 OpenRouter **Fusion API** 的多模型协作机制：N 个 panel 模型独立研究 → judge 模型交叉评审 → 主模型综合输出。

**关键数据**（OpenRouter DRACO benchmark）：
- Opus 4.8 单跑：58.8%
- Opus 4.8 × 3 + Opus 4.8 judge：65.5%（**+6.7 个百分点**）
- 提升的 **3/4 来自"综合"环节本身，1/4 才来自模型多样性**

→ 意味着：在 Claude Code 里用原生 `Agent` tool spawn N 个 sub-agent 也能拿到大头收益，**不用额外调 OpenRouter Fusion API**。

参考：<https://openrouter.ai/blog/announcements/fusion-beats-frontier/>

## When to use

**触发场景**：
- 用户问"研究下 X"、"对比 X 和 Y"、"评审这个方案"、"X 选型建议"、"X 有哪些风险"
- 任务有多个合理答案 / 需要多视角综合
- 不是单一确定性答案能 cover 的

**不要触发**：
- 答案唯一的任务（格式转换、bug 已定位、删除冗余代码、单函数实现）
- 实时迭代场景（用户在线等结果）
- 单页 web 查询能搞定的轻量问题

## How to do it

### Step 1：拆角度（异质 > 同质）

针对用户问题，拆 3 个**互补**角度。同质角度多跑虽然也有收益（DRACO 上 Opus+Opus+Opus 已经 +6.7pp），但异质角度收益更大。常见模板：

| 任务类型 | 推荐角度 |
|---|---|
| 技术选型 | 任务质量 / 成本 / 实操集成 |
| 架构评审 | 性能 / 可维护性 / 演进风险 |
| 方案对比 | 优势面 / 劣势面 / 落地约束 |
| 调研类 | 一手来源 / 社区实践 / 已知陷阱 |

### Step 2：并行 spawn

```
Agent A (Explore):         角度 1（偏调研）
Agent B (Explore):         角度 2（偏调研）
Agent C (general-purpose): 角度 3（偏实操 / 需要更深的工具理解）
```

**每个 sub-agent prompt 必须包含**：

1. 明确的研究目标 + 背景上下文（self-contained，sub-agent 不知道主对话）
2. **硬约束**：「不要凭记忆瞎编，查不到就明说"未找到"」
3. 输出长度上限（如 ≤ 500 字）
4. 「必须加载 web-access skill 并遵循指引」（如果需要联网拿一手来源）
5. 明确要求**敢下判断**，不要"看情况"的废话结论

并行调用要点：**在同一个 message 里发 3 个 `Agent` tool 调用**，否则会变成串行。

### Step 3：Judge 阶段

三 agent 全部回来后，按这个清单交叉评审：

| 维度 | 怎么做 |
|------|--------|
| **共识** | 三家都点到的核心结论 → 这是可信的基线 |
| **分歧 / 张力** | 各家结论差异 → 标 ⚠️ 待核实项 |
| **关键缺口** | 谁老实说"查不到 / 无法验证" → **这个不能被淹没** |
| **独特观点** | 某 agent 单独发现的硬事实 / 反直觉点 |
| **潜在错误** | 凭印象写的数据 / 未引用一手来源的判断 |

### Step 4：综合输出

- 一句话**敢下判断**的结论（不要"看情况"）
- 结构化对照表（决策维度 + 推荐）
- 老实标注待核实项
- 给可立即落地的下一步

## 关键原则

1. **少数派的"我不知道"是最贵的信号**：单个 agent 老实说"价格查不到 / 数据缺失"，比其他 agent 拍脑袋估算的数字更值钱。综合时**保留它**，不要让多数票淹没。
2. **同质 sub-agent 也有 3/4 收益**：实在拆不出异质角度，同质多跑也行。
3. **要敢下判断**：综合输出不要"看情况"。结论给出来，对错都比"模糊"强。
4. **元观察值得花笔墨**：综合时反思"这次得到了什么单跑拿不到的东西"——对用户来说也是 calibration 信号。

## 已知陷阱

- ❌ Sub-agent 拿到主对话的隐式上下文 → spawn 时务必给完整自包含 prompt
- ❌ 串行 spawn（三次单独消息）→ 总耗时变成三倍，没意义
- ❌ Judge 阶段简单"投票多数赢" → 丢掉了 sub-agent 模式最值钱的产物（少数派的不确定结论）
- ❌ 拆角度时三个都偏同一类（如三个都是"成本"）→ 多样性贡献为零

## 实测案例

会话内现场跑过一次"OpenRouter Fusion API 在 Claude Code 工作流里何时值得用"——3 个 sub-agent 并行，墙钟约 150s，sub-agent tokens 共约 105k。Agent B 老实说"OpenRouter API 返回 Fusion 价格 -1，无法估算"——这条被保留进最终结论，比其他 agent 拍脑袋的数字更有价值。

发现日期：2026-06-16
