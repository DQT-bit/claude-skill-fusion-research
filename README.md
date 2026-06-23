<div align="center">

# 三省 · sansheng

> 「吾日三省吾身」—— 把 [OpenRouter Fusion API](https://openrouter.ai/blog/announcements/fusion-beats-frontier/) 的"panel + judge + 综合"协作思路，搬进 Claude Code 原生 `Agent` tool。

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-%E4%B8%89%E7%9C%81%20sansheng-blueviolet)](./SKILL.md)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-compatible-orange)](https://docs.claude.com/en/docs/claude-code/overview)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![灵感来自鲁班](https://img.shields.io/badge/%E6%96%B9%E6%B3%95%E8%AE%BA-%E9%B2%81%E7%8F%AD%20Skill-green)](https://github.com/LearnPrompt/luban-skill)

**3 个 sub-agent 各省其身、各议其事，主 agent 综合时不让多数票淹没少数派的"我不知道"。**

[安装](#安装) · [名字典故](#名字典故) · [它解决什么问题](#它解决什么问题) · [五个动作](#五个动作) · [触发方式](#触发方式) · [实测案例](./examples/openrouter-fusion-research.md)

</div>

---

## 名字典故

**三省**（sān xǐng / sān shěng）—— 双关：

- **三省吾身**（曾子，《论语·学而》）："吾日三省吾身：为人谋而不忠乎？与朋友交而不信乎？传不习乎？" → **独立反思**
- **三省六部**（隋唐官制）：中书省、门下省、尚书省，三个独立机构议事综合决策 → **多视角议政**
- 「三」恰好 = 这个 skill 推荐的 sub-agent 数

一个名字三层意思：独立反思、多部议政、3 个 agent。比 "fusion-research" 中国味浓也更好记。

## 它解决什么问题

你让 Claude Code 做"研究 / 对比 / 选型 / 风险评审"这类**开放性问题**时，单 Opus 一条路走到黑：

- 容易漏掉反面证据
- 不会主动承认"这个我查不到"
- 给一个看起来全面、实际上是一个视角的结论

普通做法是每次手动写一段 prompt 让 Claude 用并行 sub-agent。这个 skill 把"并行调研 + 保留少数派的 Judge"流程固化下来：触发词一命中，第一次就走对路径。

## 关键事实

OpenRouter [DRACO benchmark](https://openrouter.ai/blog/announcements/fusion-beats-frontier/)（深度研究 100 题）：

| 配置 | 得分 |
|---|---|
| Opus 4.8 单跑 | 58.8% |
| Opus 4.8 × 3 + Opus 4.8 judge | **65.5%（+6.7pp）** |
| Fable 5 单跑 | 65.3% |

提升的 **3/4 来自"综合"环节本身，1/4 才来自模型多样性**——意味着同质 sub-agent 也能拿大头收益，不用额外掏钱调 OpenRouter。

## 六个动作

| 动作 | 干什么 | 一句狠话 |
|---|---|---|
| **拆角度** | 把问题拆 3 个互补维度（异质 > 同质） | 三个都拍"成本"等于没拆 |
| **并行三省** | 同条消息里 spawn 3 个 sub-agent | 串行 spawn 就是花三倍时间装样子 |
| **Judge 议政** | 标共识 / 分歧 / 缺口 / 独特观点 | 多数票淹没少数派的"我不知道"是最大浪费 |
| **综合定夺** | 一句话敢下判断 + 老实标注待核实 | "看情况"是这个 skill 的最大失败模式 |
| **元观察**（可选） | 反思"这次得到了什么单跑拿不到的东西" | 给用户校准信号 |
| **落 Obsidian 卡** | 综合完写一张知识卡到 vault | 调研一散就废，沉到 vault 才是知识 |

### Obsidian 知识卡

综合输出之后，自动写一张结构化 `.md` 到你的 vault（默认 `~/Documents/Obsidian/三省研究/`），带 frontmatter（type/date/topic/tags/sources/sub_agents）+ 共识/分歧/缺口/独特发现/下一步/元观察 + `[[相关]]` 占位让你在 Obsidian 里手连。

- 想换 vault 路径：在主对话里告诉 Claude 一次就行（"我的 vault 在 D:\Notes，以后三省卡写那"）
- 不想要：跟 Claude 说"这次不写卡"
- 看长啥样：[`examples/obsidian-cards/2026-06-16-openrouter-fusion-何时值得用.md`](./examples/obsidian-cards/2026-06-16-openrouter-fusion-何时值得用.md)（用 Obsidian 打开看 graph）

## 安装

放到 Claude Code 全局 skill 目录：

```bash
cd ~/.claude/skills
git clone https://github.com/DQT-bit/claude-skill-sansheng.git sansheng
```

Claude Code 新会话自动发现。验证：

```text
对 Claude 说："帮我对比 X 和 Y 哪个更适合 Z"
→ 自动激活
```

## 触发方式

- 「研究下 X」/「对比 X 和 Y」/「评审这个方案」
- 「X 的选型建议」/「X 有哪些风险」/「分析下 X」
- 「调研一下 X」/「X 和 Y 哪个更适合 Z」/「X 方案有什么坑」
- 「**三省一下 X**」/「**让三省看看**」（直呼其名）

## 不要触发

| 场景 | 为什么 |
|---|---|
| bug 修复、格式转换、单函数实现 | 答案唯一，3 个 sub-agent 是浪费 |
| 用户在线等结果（实时迭代） | spawn + 综合至少 1-2 分钟 |
| 单页 web 查询能搞定的轻量问题 | 杀鸡用牛刀 |

## 实测案例

[examples/openrouter-fusion-research.md](./examples/openrouter-fusion-research.md) —— 会话里现场跑过一次"OpenRouter Fusion API 在 Claude Code 工作流里何时值得用"，含 3 个 sub-agent 完整 trace、token 数、Judge 阶段如何保留少数派"我不知道"的全过程。

## 历史与名字变迁

| 名字 | 阶段 |
|---|---|
| `fusion-research` | v0.1 / v0.2 初版（直译 OpenRouter Fusion） |
| **`sansheng` / 三省** | v0.4 及以后（用户反馈"取个有个性的名字"后定名） |

旧 GitHub URL `claude-skill-fusion-research` GitHub 会自动 301 redirect 到这里，已有的克隆 / 书签不破。

## 方法论致谢

- [鲁班 Skill](https://github.com/LearnPrompt/luban-skill) by [@卡尔](https://github.com/LearnPrompt) —— 验料、五步法、"实测表现权重最高"等核心打磨原则
- [OpenRouter Fusion API](https://openrouter.ai/blog/announcements/fusion-beats-frontier/) —— 灵感与 DRACO 数据
- [@APPSO](https://mp.weixin.qq.com) 的文章《Claude Fable 5 平替指南突然爆火》 —— 带来了"3/4 来自综合本身"的反直觉判断

## 姊妹 skill

- [微读 · weidu](https://github.com/DQT-bit/claude-skill-weidu) —— 读 `mp.weixin.qq.com` 公众号文章的稳定姿势

## License

MIT
