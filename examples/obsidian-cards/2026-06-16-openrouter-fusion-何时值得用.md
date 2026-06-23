---
type: research
date: 2026-06-16
topic: OpenRouter Fusion 在 Claude Code 工作流里何时值得用
tags: [claude-code, openrouter, fusion, 多模型协作, 三省调研]
sources:
  - https://openrouter.ai/blog/announcements/fusion-beats-frontier/
sub_agents:
  - A 任务质量维度（适用/不适用场景 + 30秒判断 checklist）
  - B 成本维度（OpenRouter 公开价格表 + Fusion 单次成本对比）
  - C 集成路径（直调 API vs Claude Code Agent tool 土法模拟）
---

# OpenRouter Fusion 在 Claude Code 工作流里何时值得用

> 一句话判断：深度研究/架构评审/跨域调研值得上 Fusion，bug 修复/格式转换/实时迭代单跑 Opus 反而更划算；落地默认走"原生 Agent tool 土法 Fusion"，跨厂商对照才直调官方 API。

## 共识

- Fusion 对**深度研究、架构方案、跨域评审**有真实增益（DRACO benchmark +6.7pp）
- **"3/4 提升来自综合环节本身、1/4 来自模型多样性"**——意味着同家族 sub-agent 也能拿大头收益
- 对快速、确定性任务（bug 已定位、格式转换、单函数实现）**不值得**

## 分歧 ⚠️

- A 给的判断框架是"任务有多种合理答案 + 不赶时间 → Fusion"（看效果）
- C 给的判断是"日常用原生 Agent tool 土法、特定场景才直调 API"（看工程实操）
- 着眼点不同，可融合：**效果上 A、落地上 C**

## 缺口（少数派的"我不知道"）

- **B 老实说**：查了 OpenRouter API，Fusion 价格返回 `-1`，**无法验证原文章"价格只有 Fable 一半"的说法**
- 这条最值钱——如果按多数票，A/C 都没特别讨论定价、B 一票会被淹没；保留它后整个综合的诚实度被它拉住

## 独特发现

- C 发现 Fusion 实际是 OpenRouter 的 **plugin** 不是普通 model
- 调用方式：`model: "openrouter/fusion" + plugins:[{id:"fusion", analysis_models:[...]}]`
- 这解释了 B 为什么查不到价格——定价不在 model 表里
- `analysis_models` 可配 1-8 个，有 Quality/Budget 预设

## 下一步

- [x] 在 Claude Code 里用原生 `Agent` tool 跑一次土法 Fusion（已实现为 [[三省 sansheng skill]]）
- [ ] 高赌注事实核查场景时，再考虑直调官方 Fusion API 做跨厂商对照
- [ ] 定价问题持续关注 OpenRouter 后续更新（API 何时不再返 -1）

## 元观察

这次跑得到了三件单跑拿不到的东西：

1. **B 的"诚实失败"**：B 老实说价格查不到、不编。单 Opus 跑大概率会凭印象拼"价格大约 N 倍 Opus"。多 agent 的好处是有人守住"宁可缺失也不编"
2. **C 的硬事实**：Fusion 是 plugin 不是 model——单跑容易跳过的实操细节
3. **Judge 没"投票多数赢"**：B 的不确定性被保留，没让 A/C 的笃定淹没

## 相关

[[三省 sansheng skill]] [[Claude Code Agent tool]] [[多模型协作]] [[少数派的我不知道]]
