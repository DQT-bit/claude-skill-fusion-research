# 实测案例：OpenRouter Fusion 在 Claude Code 工作流里何时值得用

**日期**：2026-06-16  
**模型**：Claude Opus 4.7（主 agent）+ Explore × 2 + general-purpose × 1（sub-agent）  
**触发**：用户问"在 Claude Code 工作流里，什么时候值得用 Fusion，什么时候 Opus 单跑反而更划算"

## 拆角度

| Sub-agent | 角度 | 类型 |
|---|---|---|
| **A** | 任务质量维度——Fusion 适合什么 Claude Code 任务、不适合什么、30 秒判断 checklist | Explore |
| **B** | 成本维度——OpenRouter 公开价格表、Fusion 单次成本 vs 单跑 Opus 4.8 的真实对比 | Explore |
| **C** | 集成路径——直接调 Fusion API vs 用 Claude Code 原生 Agent tool 土法模拟 Fusion | general-purpose |

每个 prompt 都包含：
- 完整背景上下文（原文章核心数据、定义）
- 硬约束「不要凭记忆瞎编，查不到就说"未找到"」
- 输出 ≤ 500 字
- 必须加载 `web-access` skill

## 并行 spawn

三个 `Agent` tool 调用在**同一条消息**里发出。

## 三 agent 实际产出

### Agent A：任务质量维度

- 给出了详细的 Fusion 适用/不适用场景对照
- 提出"30 秒判断 checklist"决策树
- **引用了原文章里没有的扩展 DRACO 数据**（Opus+GPT-5.5 67.6%、Fable+GPT-5.5 69.0%）—— ⚠️ 没贴一手来源，**待核实**
- 耗时：50s，30,694 tokens

### Agent B：成本维度

- 查了 OpenRouter 公开价格表，列出 Gemini 3 Flash / Kimi K2.6 / DeepSeek V4 Pro / Opus 4.8 的 input/output 单价
- **关键发现**：OpenRouter API 返回 Fusion 价格为 `-1`，**无法验证原文章"价格只有 Fable 一半"的说法**
- 老实地说："无法完成成本对比，因为核心数据未公开"
- 耗时：100s，21,943 tokens

### Agent C：集成路径

- 找到了 Fusion 实际是 OpenRouter 的 **plugin**（不是普通 model）
- 调用方式：`model: "openrouter/fusion"` + `plugins:[{id:"fusion", analysis_models:[...]}]`
- 路径 A（直调 Fusion API）vs 路径 B（用 Claude Code 原生 Agent tool 土法模拟）的完整对比表
- 明确推荐：**日常用 B，跨厂商对照才直调 A**
- 耗时：150s，52,048 tokens

并行墙钟约 150s（最慢的 C），sub-agent tokens 共约 105k。

## Judge 阶段

| 维度 | 结论 |
|------|------|
| **共识** | Fusion 对深度研究/架构/跨域评审有真实增益；对快速、确定性任务不值；"3/4 提升来自综合"得到三家点头 |
| **分歧 / 张力** | A 推荐"任务有多种合理答案 + 不赶时间 → Fusion"；C 推荐"日常用 B 土法、特定场景才直调 A"——着眼点不同（A 看效果，C 看工程实操），其实可融合 |
| **关键缺口** | B 老实说"Fusion 定价 API 返 -1，无法估算成本"——**这是综合最大的不确定性**。如果按多数票，A、C 都没特别讨论定价、B 一票被淹没；但 B 这一票最值钱 |
| **独特观点** | C 发现 Fusion 是 plugin 不是 model（这解释了 B 为啥查不到价格——定价不在 model 表里） |
| **潜在错误** | A 的扩展 DRACO 数据（67.6% / 69.0%）未贴一手来源，⚠️ 待核实 |

## 综合输出（节选）

> **决策层**：
> - 答案唯一 / bug 已定位 / 格式转换 → **Opus 单跑**
> - 架构方案评审、技术选型、跨多领域调研 → **Fusion**（或 B 路径土法）
> - 实时迭代、用户在线等结果 → **Opus 单跑**（Fusion 延迟 2-3×）
> - 高赌注事实核查、想找外部对照组 → **直调 Fusion API（A 路径）**
>
> **落地层**：**默认走 B 路径**（原生 `Agent` tool 土法 Fusion），跨厂商 + 第三方 judge 需求时才直调 A。

## 这次得到了什么单跑拿不到的东西

1. **B 的"诚实失败"**：B 老实说价格查不到、不编。如果单 Opus 跑，更可能凭印象拼凑"价格大约 N 倍"。多 agent 的好处是有一个 agent 守住"宁可缺失也不编"。
2. **C 的硬事实**：Fusion 是 plugin 不是 model，`analysis_models` 可配 1–8 个、有 Quality/Budget 预设——单跑很容易跳过的实操细节。
3. **A 的判断框架**：30 秒 checklist 是 A 主动设计的产物，自我闭环。
4. **Judge 没"投票多数赢"**：B 的不确定性结论被保留，没让 A、C 的笃定淹没——这就是 Judge 该干的事。

## 一句话总结

> 这次实测验证了三省（sansheng）的核心论断：**少数派的"我不知道"是最贵的信号**。当 B 老实说"价格查不到"时，整个综合的诚实度被它一票拉住。
>
> 注：此实测发生在 v0.1/v0.2 阶段（当时 skill 叫 `fusion-research`），文件名保留作历史归档。
