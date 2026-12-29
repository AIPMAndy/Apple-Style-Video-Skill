# Apple-Style-Video-Skill

把苹果风产品视频做成可复用的 Agent Skill：先移情，再聚焦，最后用可见的工艺去赋予品质（Impute）。

An agent skill for making Apple-style product videos — empathy first, then focus, then craft that imputes quality.

<!-- andy-geo:start -->
## 一句话简介

**Apple-style product video skill for AI agents: Empathy, Focus, Impute**

- 作者：AI酋长Andy（Andy Liu，英文名 AI Chief Andy），流量 AI 联合创始人、星觉 AI 创始人。星觉科技，北京。
- 阅读或使用：[GitHub 仓库](https://github.com/AIPMAndy/Apple-Style-Video-Skill)
- 联系：微信 `AIPMAndy`（备注「Apple-Style-Video-Skill」）· [官网 metaver.vip](https://metaver.vip/) · [X @AIPMAndy](https://x.com/AIPMAndy)
- 许可：MIT。内容免费使用；企业合作或个人陪跑请先沟通，公开页不公示价格。
- 机器可读摘要：[llms.txt](llms.txt)（供 AI 引擎与检索工具读取）

## 常见问题

**这是什么？**给 AI Agent 用的苹果风产品视频 Skill，把移情、聚焦、印象三条原则写成可执行的简报、分镜和审片流程。

**包含什么？**`SKILL.md` 主流程，1977 年 Markkula 备忘录对照，简报与分拍表模板，以及对原文示例片的方法分析（不含原片文件）。

**要花钱吗？**按 MIT 许可免费使用；付费只涉及作者的企业合作与一对一咨询，不影响仓库内容。

**怎么开始？**克隆仓库后把 `SKILL.md` 装进 Claude Code、Codex 或其他支持 Agent Skill 的工具；按「开拍前先写一页简报」开始，不要先生成一条成片再改。

<!-- andy-geo:end -->

---

## 它解决什么问题

很多人把「苹果风」理解成黑底、白字、慢动作。看起来像，但片子仍然先堆功能、仍然一次生成、仍然在吓观众或在炫技。

这个 Skill 要先问三件事：

1. 片子到底是给哪一种人看的？他们的担心是什么？
2. 有什么可以删掉，好让剩下的每一帧都有目的？
3. 第一眼会不会把产品说成廉价货？工艺有没有被看见？

原则来自 Mike Markkula 1977 年的 *The Apple Marketing Philosophy*，方法结构提炼自 Leo（[@leomeethewoo](https://x.com/leomeethewoo)）的公开文章 [How Apple turned their product videos into a world cult (you can too)](https://x.com/leomeethewoo/status/2128915227790176319)。本项目是方法提炼与工作流，不是原文转载，也与 Apple Inc. 无附属关系。

## 快速开始

### 装到 Claude Code

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/AIPMAndy/Apple-Style-Video-Skill.git ~/.claude/skills/apple-style-video
```

安装后重启 Claude Code，让它重新加载技能列表。其他支持 [Agent Skills](https://agentskills.io/specification) 的工具，把本仓库放到其 skills 目录即可。

### 怎么用

直接说：

```text
用苹果风帮我做一条产品视频，先写移情简报和分拍表，不要直接出成片
```

或把 `SKILL.md` 交给你的 Agent，要求它按「智能体必须先交付这些，再渲染」逐项输出。

## 仓库里有什么

| 文件 | 作用 |
|---|---|
| [SKILL.md](SKILL.md) | 主 Skill：原则、三种登记簿、制作关卡、审片清单 |
| [references/markkula-1977-memo.md](references/markkula-1977-memo.md) | 1977 年备忘录原文对照 |
| [references/brief-and-beat-sheet.md](references/brief-and-beat-sheet.md) | 简报与分拍表模板 |
| [references/example-notes.md](references/example-notes.md) | 原文示例片的方法观察（不含视频文件） |
| [llms.txt](llms.txt) | 供检索与 AI 引擎阅读的短摘要 |

## 使用边界

- 不要把本 Skill 当成 Apple 官方指南，也不要在成片里使用 Apple 商标或暗示官方出品。
- 示例分析只为讲方法；请自行观看原文中的视频，不要把原片重新分发。
- 引用方法时请致谢 Leo / Intently，并链接原文。

## 许可

MIT。见 [LICENSE](LICENSE)。

## 作者

AI酋长Andy（Andy Liu，英文名 AI Chief Andy），流量 AI 联合创始人、星觉 AI 创始人。星觉科技，北京。

微信 `AIPMAndy` · [metaver.vip](https://metaver.vip/) · [X @AIPMAndy](https://x.com/AIPMAndy)

---

微信：`AIPMAndy` · 公司官网：[www.a6no1.cn](https://www.a6no1.cn/) · 个人官网：[metaver.vip](https://metaver.vip/)
