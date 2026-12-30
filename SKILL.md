---
name: founder-board
description: "创业董事会：把你的生意点子摆到三位董事面前各评一遍——报价视角（Hormozi《$100M Offers》）、垄断视角（Thiel《从 0 到 1》）、产品视角（乔布斯传）——每位打分并给出最大的一条反对意见，最后合成 Go / No-Go。用户说「这个点子怎么样」时用。"
metadata:
  version: "today.1"
  today:
    category: work
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash"
---

# founder-board（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：「这个点子值不值得做」「帮我挑挑毛病」
- **用**：项目启动前做一次冷静评审
- **不用**：给融资建议或估值
- **不用**：替代真实市场验证

## 怎么做

1. 用一段话写清：卖给谁、解决什么、凭什么赢、怎么收钱。
2. 三位董事依次评：看好的理由 / 最致命的一个问题 / 0–10 分。
3. 老板（你）汇总：一致的共识、最大的风险、下一步最便宜的验证动作。

## 规则

- 三票都要写，不准和稀泥。
- 每个批评都要给「怎么补」。
