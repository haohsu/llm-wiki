---
title: Codex 技能生态（Skill 机制与获取渠道）
created: 2026-11-29
updated: 2026-11-29
type: concept
tags: [skill, agent, tool, platform]
sources: [raw/articles/wechat-codex-10-skills-2026-11-29.md]
confidence: high
---

# Codex 技能生态（Skill 机制与获取渠道）

OpenAI Codex 的技能（skill）与 Claude Code / Hermes 的技能是同一种东西：**一个文件夹 + 一份 `SKILL.md`**。真正让 Codex 侧值得单独记一笔的，不是又一份「好用技能清单」，而是它的**加载机制与四条分发渠道**，以及由此带来的两个实操坑（路径割裂、上下文预算）。

本篇以一个国内作者对 10 个技能的首手实测为线索（附耗时），再用 GitHub 仓库核对每条安装命令是否指向真实存在的技能。

## 机制：名字进上下文，正文按需读取

- 技能 = 文件夹，内含 `SKILL.md`（名称、作用、执行流程），可附带脚本与 references。
- Codex 启动时**只注入技能名与简介**，模型判断要调用哪个技能后，才去读对应的 `SKILL.md`。
- 这就是「渐进披露」：好处是几百个技能也能装下，代价是**名字与描述本身占上下文**，装多了模型会误选。

作者的经验阈值：常用技能控制在 **20 个以内**，其余用完即清。这与 [[knowledge-as-code]] 里「知识结构化后按需加载」是同一套取舍。

## 四条获取渠道

| 渠道 | 数量/入口 | 安装方式 | 落盘位置 |
|------|-----------|----------|----------|
| 系统内置 | skill-installer（装技能）、imagegen（生图）等 | 随 Codex 安装 | 系统目录 |
| 官方精选（curated） | 官方仓库 39 款 | `$skill-installer <name>` | `~/.codex/skills` |
| 社区技能 | GitHub 上的各家技能仓库 | `npx skills add <repo> --skill <name> -g` | `~/.agents/skills` |
| 官方插件（plugin） | 65 项能力打成插件包 | Codex App 插件面板 | 插件目录 |

**路径坑（作者实测）**：两条渠道装到两个目录，只放其中一个时常见「命令行能调、App 里搜不到」。稳妥做法是两边同步一份。hatch-pet 就是典型案例——`$skill-installer` 装完 App 的 `$` 菜单里找不到，手动从 `~/.codex/skills` 复制到 `~/.agents/skills` 才出现。

## 10 个技能与实测耗时

| 技能 | 来源 | 实测 | 干什么 |
|------|------|------|--------|
| find-skills | vercel-labs/skills | 49 s | 按需求在技能库里检索、比较、给安装命令（它自己不产出文件） |
| brainstorming | obra/superpowers | 50 s | 先问「给谁看/看完做什么/有无模板/约束」再写；加「不要向我提问」才会跳过反问 |
| writing-plans | 原文写 mattpocock/skills | 1 min 11 s | 需求 → 任务清单 + 每步验收标准 + 风险边界 |
| phaser-2d-game | openai/plugins（game-studio 插件） | 4 min 52 s | 一句话搭可玩的 Phaser 网页游戏，自带跑一局验证 |
| algorithmic-art | anthropics/skills | 3 min 06 s | 算法美学说明 + p5.js 可交互生成艺术，种子决定结果 |
| canvas-design | anthropics/skills | 1 min 27 s | 定视觉语言 → A3 海报，导出 PDF/PNG |
| slack-gif-creator | anthropics/skills | 1 min 07 s | 480×480、2 秒循环 GIF |
| hatch-pet | 官方精选（openai/skills `.curated`） | 6 min 11 s | 九状态动画帧 → 精灵图 + pet.json 桌面宠物包 |
| teach | mattpocock/skills | 1 min 59 s | 定目标 → 按天排课 → 第一课 HTML 课件；需手动 `$teach` |
| handoff | mattpocock/skills | 28 s | 会话压缩成交接文档（进度/待办顺序/建议技能）；需手动 `$handoff` |

## 核对结果（GitHub API，2026-11-29）

逐条查仓库树，确认哪些技能真实存在：

| 仓库 | 结果 |
|------|------|
| anthropics/skills（544 文件） | algorithmic-art、canvas-design、slack-gif-creator 均在 |
| vercel-labs/skills（260） | find-skills 在 |
| openai/plugins（7,845） | `plugins/game-studio`、`plugins/plugin-eval` 在；phaser-2d-game 是 game-studio 内的技能 |
| openai/skills（1,030） | `skills/.curated/hatch-pet`、`skills/.system/skill-installer` 在（「39 款官方精选」对得上这套目录） |
| obra/superpowers（308） | brainstorming 在，**writing-plans 也在** |
| mattpocock/skills（290） | 有 `skills/productivity/{teach,handoff,claude-handoff}` 与 `skills/engineering/*`（to-spec、to-tickets、implement-spec 等），**没有 writing-plans** |

**由此得出一处可复现的错误**：原文技能 3 的安装命令 `npx skills add mattpocock/skills --skill writing-plans -g` 指向一个不在该仓库的技能；**writing-plans 实际在 obra/superpowers**（与 brainstorming 同仓，它自己的表格也把来源写成 Superpowers）。照原文命令装会失败或装到别处。

同类细节还有：单装 game-studio 里的一个技能会断掉跨目录引用（插件按整包设计）；`plugin-eval` 属 openai/plugins 而非精选技能，可用来审计插件资源的失效引用。

## 三条使用心得（作者总结，经验性）

1. **优先选能直接出成果的技能**：需要额外配环境、备素材的技能装完就闲置；游戏、海报、课件、宠物这类开箱即见产出。
2. **装完必须验证**：技能装上 ≠ 依赖资源可用（game-studio 的四个失效引用就是 plugin-eval 查出来的）。
3. **技能会淘汰，规范不会**：`AGENTS.md` 里的约束、自己改过的技能、跑通的工作流，换到别的 Agent 工具仍可迁移——[[agents-md]] 是比技能更长命的一层。

## 与既有页面的关系

- **[[claude-code-skills]]**：Claude Code 侧的技能生态与分发（plugin marketplace / `npx skills add`）；本篇补的是 Codex 侧的四渠道与双路径。
- **[[mattpocock-skills]]**：teach / handoff 的实际来源；该仓库 2026-11 已重组为 engineering / productivity 分类，旧的「15 个技能」清单需按仓库现状核对。
- **[[superpowers]]**：brainstorming 与 writing-plans 都出自这里，说明「方法论型技能」仍是 Codex 场上最常被推荐的一类。
- **[[agents-md]]**：技能之上更稳定的规范层。
- **[[howskills]]**：拆解技能本身的方法论，与本篇「核对安装命令」是同一类动作。

## 待追的问题

- 「官方精选 39 款」「官方插件 65 项」是作者当日的口径，官方没有公开计数页；会随版本变化，引用时应带日期。
- Codex 是否会提供统一技能注册/发现接口（类似 MCP Registry），把两条路径合一？目前靠用户手动双写。
- 技能误选率与安装数量的定量关系仍无公开数据，20 个上限是个人经验。
- 原文标题说 10 个、正文开头说 15 个，属编辑不一致；以正文逐条介绍的 10 个为准。

## 相关页面

- [[claude-code-skills]] — Claude Code 技能生态
- [[mattpocock-skills]] — teach / handoff 出处
- [[superpowers]] — brainstorming / writing-plans 出处
- [[agents-md]] — 技能之上的规范层
- [[knowledge-as-code]] — 知识与流程结构化为可读文件的大趋势
