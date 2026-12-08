---
title: Archify
created: 2026-12-08
updated: 2026-12-08
type: entity
tags: [open-source, agent, tool, product]
sources: [raw/articles/archify-readme-2026-12-08.md, raw/articles/archify-llms-txt-2026-12-08.md, raw/articles/archify-skill-md-2026-12-08.md, raw/articles/archify-code-analysis-usage-2026-12-08.md, raw/articles/archify-metadata-2026-12-08.md]
---

# Archify

## 概述

把「想法 / 计划 / 概念 / 工作流 / 一段 Mermaid / 一个代码库」变成可交互的离线 HTML 图，或变成「结论在先」的一页式解释页（explainer）。以 Agent Skill 形式分发，支持 Cursor、Claude Code、Codex CLI、opencode、GitHub Copilot、Devin 六个 agent。官方自我定位是一句否定句：**「不是通用绘图编辑器，也不是 Mermaid 主题」**。

- 官网 / 安装入口：<https://archify.si>（同 `archify.si/llms.txt`）
- 仓库：<https://github.com/tt-a1i/archify>，作者 tt-a1i
- 许可：Apache-2.0（保留历史 MIT 授权，仓内有 `LICENSE-MIT` 与 `NOTICE`）

它的核心交付物不是「一张图」，而是**经过校验、可原子替换的单个 HTML 文件**：生成 → 校验 → 预览 → 交付四步中，校验不通过就不替换上一次已知good的产物。

## 关键数据（截至 2026-12-08 实测）

| 项 | 值 |
|---|---|
| stars / forks / watchers | 105,173 / 7,212 / 245 |
| open issues | 370 |
| 创建 / 最近 push | 2026-04-15 / 2026-12-07 |
| commits / branches / tags / releases | 3,338 / 339 / 32 / 31 |
| 最新版本 | v3.3.5（2026-12-06） |
| contributors | 112 |
| 语言构成 | JavaScript 89.8% / TypeScript 3.5% / CSS 2.9% / Astro 1.2% / HTML 1.1% / Rust 1% |
| 仓库体量 | 2,335 个文件、正文约 172 MB；`archify/`（技能本体）671 个文件，`test/` 494，`docs/` 347，`website/` 254 |
| 文档 | 全仓 262 个 .md；含 `DESIGN.md`、`PRODUCT.md`、`ROADMAP.md`、`REVIEWING.md`、`THIRD_PARTY_NOTICES.md` 与 4 种语言的 README |

版本节奏极快：`2.16.0`（2026-08-30）→ `3.0.0`（09-28）→ `3.1.0`（10-14）→ `3.2.0`（10-18）→ `3.3.0`（11-23）→ 11-24/25/30、12-01、12-06 连续五个补丁。**3.3.0 是一次大版本跃迁**，同时加入了 Code Analysis、Story 视频、PR 走查与自动布局。

## 四种产物

| 模式 | 做什么 | 触发方式 |
|---|---|---|
| 原生图（native diagram） | 十种类型中的一种；agent 写 typed JSON IR，渲染成单文件 HTML | 描述系统 / 读仓库取证据 |
| Explainer（一页式） | 「结论先行 + 每问一版块」，嵌表格、步骤、图表、经校验的小图 | 说「做成一页」/「用页面讲」；默认 `offer` 模式下由 agent 主动提议 |
| Story（故事 / 视频） | 给已有图加时间轴 + 字幕 + 合成音轨，导出 1920×1080 @60fps（WebM 默认，MP4 需 H.264/AAC）；也可把多张图编排成一个 stage 页 | 让 agent「加一段引导故事」 |
| Code Analysis（仓库诊断） | 见下节 | 明确要求分析仓库架构健康 |

十种图类型：architecture、workflow、sequence、dataflow、lifecycle、ERD、class、tree、timeline、waterfall。其中 ERD / class / tree / timeline / waterfall 是 3.1 新增。

## 机制：为什么交付是可信的

- **Typed JSON IR** —— 每个渲染器背后都有 schema 与可复现的源文件，图不是「让模型画 SVG」，而是先产出结构化数据再渲染。
- **交付前原子校验** —— schema、布局、HTML/SVG、route、label 与 route 的间距检查全部通过，候选产物才原子替换目标文件，否则保留上一次已验证结果（last-good）。
- **失败给修复收据** —— `validate --json` / `deliver --json` 返回稳定规则码 + 具体对象 + 实测证据 + 允许的修复动作，而不是 Node 堆栈；技能正文规定只做两轮修正。
- **预览仅限回环** —— 可选桌面预览在随机 `127.0.0.1` 端口 watch 一个 JSON，只在通过全部闸门后刷新。
- **「真实交互」是条硬约束** —— focus / upstream-downstream reach / route / role lens / story 都复用作者写下的节点与关系，不凭空补拓扑，也不声称运行时影响（reach 明确标注不含运行时含义）。
- **源码证据要显式开启** —— 只有标注为 Evidence-backed 的节点才自我标记 `SRC n`，打开 Git 校验过的文件与行区间并钉在一个公开 commit 上。

## Code Analysis（Architecture Diagnosis）

**内置于技能本体，无需额外安装**。指向一个仓库即可得到：

- 依赖星图（Atlas）：模块是环上的弧、文件是刻度、依赖是曲线、函数是复杂度尖峰；可切 3D 模型；选中模块会展开其扇区。
- 排序后的 findings：依赖环、模块间循环、高耦合、复杂度热点、违反配置的分层规则、超大文件。
- 每条 finding 附可复制给编码 agent 的修复任务（任务标注证据状态，须自行核对源码）。

实测细节：**一次分析只跑一个语言 adapter**，从 JS/TS、Python、Java、Go（需 Go 1.18+ 与根 `go.mod`）、Rust（需 Cargo 1.71+ 与根 `Cargo.toml`）、C/C++（需 `compile_commands.json` 与 libclang）中选一个；某语言占比 ≥90% 时自动选中。解析器与 schema 包已内置，**首次分析不需要 `npm ci` 或联网**。PR 模式在 merge-base 与 head 两个不可变 Git blob 上跑同一套分析器，**不改本地 checkout、不执行仓库代码与 hooks**，并且影响面读取有明确上限（32 个变更文件、4 MiB 配对源码、80 个变更定义、160 条结果记录）。报告里的 issue 计数会挂回架构图的组件上。

## 安装与分发

- **Agent 优先**：README 的首选路径是把 `llms.txt` 丢给 agent 让它自己装（`npx -y skills@latest add https://archify.si --skill archify --skill archify-pr --agent <agent> --global --copy --yes`）。从 `archify.si` 装的是**仅含 Skill 的压缩包，比 git clone 小约 83%**。
- **默认带 `archify-pr` 伙伴技能**：只在 diff 有实质变化时提议画图，文档/锁文件/格式化类改动保持沉默；`[archify pr: on-demand]` 可关闭提议。
- **Hermes Agent 集成**（与本 wiki 读者直接相关）：`hermes skills install skills-sh/tt-a1i/archify/archify -y`，README 明确标注这是**社区 Skill-only 集成、不是 Nous 官方产品、无遥测**，且不在 agent switcher 名单里。
- **DeepSeek Harness**：可选社区插件 `@tt-a1i/archify-dsh@1.2.0`（针对 dev-preview `@deepseek-ai/dsh@0.2.2-rc.5`，非官方）。
- 其余可选面：Claude.ai 上传 `archify.zip`、项目知识库上传 zip（退化为 prompt 驱动）。

## 生态位

它站在三个圈的交界：

1. **图表生成技能**（本地圈）：与 [[architecture-diagram-generator]]、[[excalidraw-diagram-generator]] 同类，但把「10 种类型 + 校验闸门 + 离线查看器」做成了一整个产品。
2. **Agent Skill 分发生态**：[[claude-code-skills]] 那一侧的 `npx skills add` 路线，同时铺到 Codex 与 [[codex-skill-ecosystem]] 说的 `~/.agents/skills` 路径。
3. **代码结构分析工具**：这一侧原本是 SonarQube / dependency-cruiser / code-maat 一类独立工具，Archify 把它做成了「技能顺手提供的一屏」。

## 与既有概念的对照

| 判据（来自 [[architecture-diagram-generator]] 的分类） | Archify 的对应物 | 判定 |
|---|---|---|
| 只用自然语言描述 | ✅ 支持；且可完全不读仓库 | ✅ |
| 输出独立 HTML | ✅ 单文件、离线可看、带交互 | ✅ |
| 只做架构图 | ✗ 十种类型 + 一页解释页 + 故事视频 | ✅ 超出 |
| 暗色主题固定 | ✗ 明/暗双主题、多种视觉预设、7 种内置语言 | ✅ 超出 |
| 无需校验即可交付 | ✗ schema + 布局 + 间隙三类闸门，失败不替换 | ✅ 超出（更严） |
| 「AI 画 SVG」式一次生成 | ✗ typed JSON IR + 结构化重写 | 机制不同 |
| 通用绘图 / WYSIWYG | ✗ 官方明确排除在范围外 | 边界一致 |

**独立判断**：官方说自己不是绘图工具；按上述判据它也不只是「画图技能」，而是**「结构化制图 + 交付闸门 + 代码静态诊断」三合一，外壳是 Agent Skill**。真正稀缺的不是十种图（这些类型在 Mermaid/draw.io 里都有），而是**「校验不过就不交付」这条工程约束**，以及把架构图与代码诊断结果互相挂钩（组件上显示 issue 计数）。

## 局限与风险

- **不是「无遥测」的干净叙事**：图内有一个更新检查，会 GET 固定的 stable manifest（约 24h ±20% 一次，失败后 6h/24h 重试），README 声明服务端只看到 IP 与时间、看不到版本/Agent/项目数据/prompt/设备 ID，且可用 `ARCHIFY_UPDATE_CHECK_DISABLED=1` 完全关闭；页脚也带 Star 链接与反馈菜单。这些是默认开启的行为，需要知情。
- **商业面明显**：README 内嵌 OpenLux / PackyCode / Infistar 三家的**带返利链接**赞助位（折扣 7.5%、赠 $1、赠 ¥5 试用），页面另有微信/支付宝打赏二维码，作者自称 Devin Ambassador 并把 Devin 列为赞助位（README 自陈「我们自行加入以表支持」）。开源且 Apache-2.0，但增长动作与商业合作是实打实的。
- **370 个 open issue**、339 个分支、每天多次发布：活跃度极高，也意味着接口与安装方式仍在漂移（更新清单、DSH 插件的冻结版本都需人工对齐）。
- **口径问题（已记入 raw 快照）**：README 自述「GitHub Trending 周榜全语言第 1」，依据是作者自己发的截图，未独立核验；第三方代理 ungh.cc 同日报 92,926 stars，与官方 API 的 105,173 差 12%，缓存偏旧。
- **交付依赖本地 Node 与（C/C++）libclang**：Claude.ai 沙箱里「取决于沙箱是否有 Node 访问」，失败时说明只给文本答案、不声称产出 HTML。
- **体积**：仓库 2.0 GB、正文 172 MB，`test/` 494 个文件与 `benchmarks/` 196 个文件占了相当比重，clone 成本不低（官方因此推 skill-only 压缩包）。

## 相关页面

- [[architecture-diagram-generator]] — 同类技能的极简对照（单一图类型、无校验闸门）
- [[excalidraw-diagram-generator]] — 另一种图表技能路线（输出 .excalidraw JSON）
- [[claude-code-skills]] — 本页所属的分发生态总览
- [[codex-skill-ecosystem]] — Archify 也走 `~/.agents/skills` 这一侧的安装路径

## 来源

- `raw/articles/archify-readme-2026-12-08.md`（README 逐字镜像，604 行）
- `raw/articles/archify-llms-txt-2026-12-08.md`（`llms.txt`，Agent 安装入口）
- `raw/articles/archify-skill-md-2026-12-08.md`（`archify/SKILL.md`）
- `raw/articles/archify-code-analysis-usage-2026-12-08.md`（Code Analysis 使用文档，708 行）
- `raw/articles/archify-metadata-2026-12-08.md`（实测元数据快照：API + 仓库页 + git tree 聚合）
