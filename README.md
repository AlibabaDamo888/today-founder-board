# today-founder-board

```yaml
skill: founder-board
repo: https://github.com/AlibabaDamo888/today-founder-board
for: Today (todayai.cn) local skill
category: work
what: "创业董事会：把你的生意点子摆到三位董事面前各评一遍——报价视角（Hormozi《$100M Offers》）、垄断视角（Thiel《从 0 到 1》）、产品视角（乔布斯传）——每位打分并给出最大的一条反对意见，最后合成 Go / No-Go。"
use_when:
  - "「这个点子值不值得做」「帮我挑挑毛病」"
  - "项目启动前做一次冷静评审"
not_for:
  - "给融资建议或估值"
  - "替代真实市场验证"
triggers:
  - "这个点子怎么样"
  - "帮我挑挑毛病"
  - "这事值不值得做"
  - "董事会评审一下"
skill_path: ~/.today/skills/user/founder-board/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-founder-board.git ~/.today/skills/user/founder-board
commands:
  - "读 references/upstream-skill.md 的完整流程（Jakeschincariol/founder-skill）"
input: "一句话生意（客户、问题、方案、收费）"
output: "三位董事评审 + 综合判断 + 下一步验证"
runtime: "纯提示词"
upstream: https://github.com/Jakeschincariol/founder-skill
upstream_stars: "7,247"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Jakeschincariol/founder-skill](https://github.com/Jakeschincariol/founder-skill)（2026-12-28：7,247 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-founder-board.git ~/.today/skills/user/founder-board
```

说「帮我开一次董事会，评审这个点子：……」。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词（上游 SKILL.md + lenses.md 原文在 references/）。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[Jakeschincariol/founder-skill](https://github.com/Jakeschincariol/founder-skill)

## 许可证

MIT，见 `LICENSE`。
