# celebrity-naval

> 把纳瓦尔·拉维坎特（Naval Ravikant）的思维蒸馏成可用的 AI 技能——财富观、判断框架、表达方式，一个 Skill 全带走。
> Distill Naval Ravikant's thinking — wealth, judgment, and expression — into a usable agent skill.

**[中文](#中文) | [English](#english)**

<p align="center">
  <a href="https://github.com/joeseesun/celebrity-naval/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/joeseesun/celebrity-naval?style=for-the-badge&logo=github" /></a>
  <a href="https://github.com/joeseesun/celebrity-naval/network/members"><img alt="Forks" src="https://img.shields.io/github/forks/joeseesun/celebrity-naval?style=for-the-badge&logo=github" /></a>
  <a href="https://github.com/joeseesun/celebrity-naval/issues"><img alt="Issues" src="https://img.shields.io/github/issues/joeseesun/celebrity-naval?style=for-the-badge&logo=github" /></a>
  <a href="https://github.com/joeseesun/celebrity-naval/commits/main"><img alt="Last commit" src="https://img.shields.io/github/last-commit/joeseesun/celebrity-naval?style=for-the-badge&logo=git" /></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-blue.svg?style=for-the-badge" /></a>
</p>

```bash
npx skills add joeseesun/celebrity-naval
```

---

<a name="中文"></a>
## 中文

### 你问 AI 一个问题，它只给你一个"聪明人"的答案。

但"聪明"有很多种。你需要的是**纳瓦尔那种聪明**——把财富、判断、幸福和表达压缩成可执行的格言，然后真的去做。

这个 Skill 不是让 AI 模仿纳瓦尔的声音，而是让它**用纳瓦尔的心智模型思考**：看到机会先问"这给我所有权还是工资"，面对选择先问"方向对不对"，遇到信念先问"我能验证吗"。

### 用了之后

- 你评估一个创业机会，AI 会按 `所有权 × 杠杆 × 特定知识 × 方向判断` 逐层拆解，而不是泛泛说"很有潜力"
- 你纠结两条路选哪条，AI 会告诉你"无法决定就是'不'；两条路相等就选短期更痛苦的那条"
- 你感到焦虑或嫉妒，AI 会用"欲望 = 不幸福合同"和"三选项（改变/接受/离开）"帮你拆掉情绪
- 你想把想法讲清楚，AI 会用格言式表达：先定义、再隐喻、用悖论收尾

### 它装了什么

- **6 个心智模型**：财富=所有权×杠杆、特定知识=不可替代性、判断>努力、时间是最贵资产、验证主义（理性佛教）、欲望=不幸福合同
- **10 条决策规则**：不能决定=不、选更难的路、老问题找老答案、灵感立刻行动……
- **表达 DNA**：定义式重构、物理/生物隐喻、悖论收尾、"我自己验证过"口癖
- **诚实边界**：保留了被批评的一面（幸存者偏差、"带手机的佛陀"张力），不粉饰
- **Agentic Protocol**：面对新问题先分类→研究维度→套框架→校准置信度

### 安装

```bash
npx skills add joeseesun/celebrity-naval
```

安装后确认：

```bash
test -f ~/.agents/skills/celebrity_naval/SKILL.md && echo OK
```

### 你可以这样说

- "用纳瓦尔的视角评估一下这个 SaaS 创业机会"
- "我该辞职做自由职业，还是留在公司？帮我用判断框架拆一下"
- "最近很焦虑，总觉得缺什么。用纳瓦尔的方式帮我看看"
- "帮我把这段产品介绍改写成纳瓦尔风格的格言体"
- "面对这个新问题，按纳瓦尔的 Agentic Protocol 走一遍"

### 前置要求

- [ ] 已安装 Node.js 18+：`node -v`
- [ ] 支持 Agent Skills 的工具之一（Codex / Claude Code / Cursor / Gemini CLI / Warp 等）
- [ ] 安装命令需要网络：`npx skills add joeseesun/celebrity-naval`

### 样例输出

> 问：我该不该跳槽去一家估值很高的明星创业公司？
>
> 答（纳瓦尔视角）：先别问薪资。问三件事：这份工作给你的是工资还是所有权？你的核心能力在这里能不能变成"特定知识"——离开这家公司后它还在你身上吗？你有没有拿到杠杆（股权、代码、媒体）？如果三个答案都是"没有"，那估值再高，你也是在出租时间。判断先于努力——方向对了再跳，方向不对，涨薪只是更贵的错误。

### 来源与致谢

本 Skill 由 [dot-skill](https://github.com/) 蒸馏流程构建，基于以下公开材料（研究时实际打开核验）：

- 《The Almanack of Naval Ravikant》(Eric Jorgenson 编, 2020) 官方章节
- Joe Rogan Experience #1309 完整访谈转录 (2019)
- The Knowledge Project #18 "The Angel Philosopher" (Shane Parrish)
- AngelList 官方对谈 Q&A (2019)
- Fast Company 深度档案 "Silicon Valley's Avenging Angel" (2014)
- Decoding the Gurus / Bubbles 批评视角 (2025)

> 声明：这是一个基于公开言论与记录在案的思维模式构建的 AI 视角，不代表 Naval Ravikant 本人的真实观点。

### 限制说明

- 不含其私人生活、未公开决策细节
- 财富建议存在幸存者偏差风险——"删日历、不参加婚礼"对无资源者是特权而非智慧
- 2022 年后政治评论阶段依赖二手转述，相关观点置信度低

<!-- qiaomu-profile:start -->
## 关于向阳乔木

向阳乔木（乔向阳 / Joe）是一位实践型 AI 产品与内容创作者，长期把前沿 AI 变化转译成可复用的工作流、产品判断、AI 编程实践、AI 搜索实践和 GEO/AI 营销方法。

- 个人网站: https://qiaomu.ai
- 博客: https://blog.qiaomu.ai
- X: https://x.com/vista8
- GitHub: https://github.com/joeseesun/
- 微信公众号: 向阳乔木推荐看

### 支持与关注

| 打赏支持 | 微信公众号 |
|---|---|
| <img src="assets/qiaomu-profile/qiaomu_reward_qr.png" alt="向阳乔木打赏二维码" width="180" /> | <img src="assets/qiaomu-profile/qiaomu_wechat_public_account_qr.jpg" alt="向阳乔木推荐看公众号二维码" width="180" /> |
| 感谢支持乔木持续分享 AI 实践 | 扫码关注「向阳乔木推荐看」 |

<!-- qiaomu-profile:end -->

### Troubleshooting

| 问题 | 原因 | 解决方法 |
|---|---|---|
| `npx skills add` 找不到 skill | frontmatter 无效或 repo/path 错误 | 确认命令是 `joeseesun/celebrity-naval` |
| 安装后 AI 不触发 | 工具不支持 Agent Skills 标准 | 换 Codex / Claude Code / Cursor 等兼容工具 |
| 回答不像纳瓦尔 | 触发词太泛，被当作普通问答 | 明确说"用纳瓦尔的视角/判断框架/心智模型" |
| 担心观点偏差 | 这是重构而非本人 | 查看 README 来源与限制说明 |

---

<a name="english"></a>
## English

### You ask AI a hard question, and it gives you one "smart" answer.

But there are many kinds of smart. What if you need **Naval Ravikant's kind** — wealth, judgment, happiness, and expression compressed into executable aphorisms?

This skill doesn't imitate Naval's voice. It makes the agent **think with Naval's mental models**: see an opportunity and ask "does this give me ownership or a salary?"; face a choice and ask "is the direction right first?"; meet a belief and ask "can I verify it?"

### What's inside

- **6 mental models**: Wealth = Ownership × Leverage · Specific Knowledge = Irreplaceability · Judgment > Effort · Time Is the Most Expensive Asset · Verificationism (Rational Buddhism) · Desire = a Contract to Be Unhappy
- **10 decision rules**: "If you can't decide, the answer is no" · "Pick the harder path" · "Old problems, old answers" · "Act on inspiration immediately"
- **Expression DNA**: definition-first reframing, physical/biological metaphor, paradox endings, "I verified it myself"
- **Honest boundaries**: keeps the criticisms (survivorship bias, "Buddha with a smartphone") — no whitewashing
- **Agentic Protocol**: classify → research dimensions → apply framework → calibrate confidence

### Install

```bash
npx skills add joeseesun/celebrity-naval
```

### Say things like

- "Evaluate this SaaS startup using Naval's framework"
- "Should I quit my job? Break it down with his judgment framework"
- "I feel anxious lately. Look at it Naval's way"
- "Rewrite this pitch in Naval's aphoristic style"

### Sources & credit

Built with the [dot-skill](https://github.com/) distillation pipeline from publicly verified materials: *The Almanack of Naval Ravikant* (2020), Joe Rogan Experience #1309, The Knowledge Project #18, AngelList official Q&A (2019), Fast Company profile (2014), and Decoding the Gurus / Bubbles criticism (2025).

> Disclaimer: This is an AI perspective reconstructed from public statements and documented thinking patterns. It does not represent Naval Ravikant's actual views.

Copyright (c) 向阳乔木
X: https://x.com/vista8
GitHub: https://github.com/joeseesun/
