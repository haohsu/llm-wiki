---
title: DeepTutor
created: 2026-11-14
updated: 2026-11-14
type: entity
tags: [open-source, agent, product, platform, tool]
sources: [raw/articles/deeptutor-README-CN-2026-11-14.md, raw/articles/deeptutor-architecture-docs-2026-11-14.md, raw/articles/deeptutor-paper-and-skill-2026-11-14.md]
confidence: high
---

# DeepTutor

HKUDS（香港大学数据智能实验室）出品的**智能体原生学习工作区**：把辅导、研究、创作、练习连成一个可扩展系统。官方定位"终身个性化辅导"——不只是一个答疑聊天机器人，而是一个带知识库、记忆、书、题库、伴侣智能体与 IM 渠道的学习环境。

- **GitHub**: https://github.com/HKUDS/DeepTutor
- **文档站**: https://deeptutor.info/ ｜ **技能 Hub**: https://eduhub.deeptutor.info/
- **论文**: [DeepTutor: Towards Agentic Personalized Tutoring](https://arxiv.org/abs/2604.26962)（v1 2026-04-10，v3 2026-07-09）
- **星标 / Fork**: 59,000 / 7,159（2026-11-14 API 实测）
- **许可 / 语言**: Apache-2.0；Python（后端）+ TypeScript/Next.js（前端）
- **创建 / 最近推送**: 2025-12-28 / 2026-11-07；最新版本 v1.7.0（2026-10-28）
- **体量**: 5,111 个文件 / 约 258MB；web 1,686、deeptutor 1,396、tests 1,006 个文件；README 有 12 种语言
- **待办压力**: 470 个 open issues，且 README 在**公开招募维护者**

## 产品面：五类区域

| 区域 | 作用域 | 内容 |
|---|---|---|
| 主页 | 工作区 | Chat、Task Board、Calendar、学习笔记本（原 Co-Writer） |
| 学习 | 工作区 | Book（活书）、Mastery Path、Immersive Reading、Practice |
| 资源 | 工作区 | 聊天历史、收藏夹、学习日志、题库、知识中心 |
| Partners | 账号 | 持久伴侣、Partner Groups、资源授权、IM 渠道 |
| 个性化 | 账号 | 我的智能体、人格预设、技能、MCP、CLI 应用、Memory、Settings |

账号级（个性化/Partners）与工作区级（主页/学习/资源）是两套作用域，跨学科项目互相隔离——这个划分决定了多用户部署里谁能看到什么。

## 能力面（同一运行时，多种学习模式）

`chat`（默认）、`ask_questions`、`deep_solve`（展示完整推理）、`deep_question`（出题）、`deep_research`（引用报告）、`visualize`、`math_animator`（Manim 动画，可选视觉审查）、`video_lesson`、`mastery_path`、`immersive_reading`、`audio_overview`、Book/Practice 等；全部共享会话上下文，同时各自保留为特定用途打造的工作流。

工具两层：
- **用户可切换的 8 个**：`brainstorm`、`web_search`、`paper_search`、`zotero_search`、`reason`、`geogebra_analysis`、`imagegen`、`videogen`（后两个要求配置对应生成模型）。
- **上下文门控的**（当轮次具备相应上下文时自动挂载）：`rag`、`kb_files`、`knowledge_frontier`、`read_source`、`read_memory`/`write_memory`、`read_skill`、`load_tools`、`exec`、`web_fetch`、`ask_user`、`list_favorites`/`save_favorite`、`write_note`/`search_notes`、`question_bank`、`github`、`consult_subagent`、`workspace_*`（list/read/search/present/export）。

## 知识中心：多引擎 RAG

每个知识库绑定**单一检索引擎**，可选：LlamaIndex（默认，混合向量+BM25、交叉编码器重排、exact-flat/HNSW FAISS）、PageIndex（页面级引用的推理检索，托管或自托管）、GraphRAG、LightRAG、LightRAG Server（HTTP 外挂）、WeKnora（自托管部署内检索，不复制文档）、Tencent IMA（OpenAPI 读写）、MarginNote 4（插件推送的文档/摘录/脑图卡片）、Kiwix（远程 ZIM 归档按需搜索）、链接式 Obsidian vault（原位读写）。

工程上值得记的三点：

1. **版本化索引**：重新索引写入新的 `version-N` 目录并保留旧版，重建过程中现有索引不被破坏；知识库处于 error 状态也能单独移除那一份解析失败的文档。
2. **来源追踪**：可跟踪 GitHub 仓库（分支 + glob）与文档站点 URL（限深/限页，默认 24 小时重同步），用内容哈希差异识别增删改；也支持"链接文件夹"拾取本地新增文件。
3. **可测量的检索**：`deeptutor kb eval` 用 JSONL（`query` + `gold` 段落）评 Recall@k / Precision@k / nDCG@k / MRR / MAP / Hit@k，纯函数计算、**无模型裁判**，并可 `eval-diff` 对比两次报告；PageIndex 因不返回有序文本块被排除在评估外。详见 [[agent-evaluation-data-flywheel]] 的"零 LLM 判分"传统。

文档解析可选纯文本、MinerU、Docling（含 remote 模式对接 Docling Serve）、Tika（仅远程）、markitdown、PyMuPDF4LLM、LiteParse。

## Memory：可审计的三层金字塔

刻意**不是**隐藏的向量库，而是可读、可整理、可审计的**文件系统**：L1 只追加的 trace、L2 按表面的事实、L3 跨表面综合，Memory Graph 显示 L2→L1 的证据边与 L3→参与表面层的链接。设计细节与取舍见 [[auditable-memory-pyramid]]。

## Partners：账号级持久伴侣

一个 Partner 就是"有个性和电话号码的聊天"——每条入站 Web/IM 消息都变成一次普通的 `ChatOrchestrator` 轮次。它有 `SOUL.md`、模型策略、工具策略、私有资料库，可选私有工作区（复制分配的知识库/技能/收藏）或绑定工作区（共享当前文件）。渠道由 schema 驱动，按已装依赖与凭证接到飞书、Telegram、Slack、Discord、钉钉、QQ/NapCat、企业微信、WhatsApp、Zulip、Mattermost、Matrix、Mochat、Microsoft Teams。Partner Groups 让多个伴侣进入同一共享会话（独立席位、讨论/共享记忆模式、持久历史）。

## Connected Agents 与远程 Hermes 后端

**连接实时智能体**：Claude Code、Codex、Grok CLI、Antigravity、Kimi、opencode、MiMo Code、**Hermes Agent**、OpenClaw、DeepSeek Harness 或 Partner，在 Chat 轮次里通过 `consult_subagent` 调用，工作流流式到 Activity 面板；本地 agent 用自己的认证、工作目录与会话存储。也可导入 ChatGPT / Claude Code / Codex 的历史对话作为**引用**（不转成 DeepTutor 的口吻）。

其中 **Hermes Agent (remote)** 是一条完整适配路径（`backends.hermes_remote`，见 docs-for-dev/remote-hermes-backend.md）：通过 Hermes API Server 的 `/v1/capabilities`、`POST /v1/runs`、SSE `/v1/runs/{run_id}/events`、approval、`stop` 交互；API key 只走环境变量（`DEEPTUTOR_HERMES_REMOTE_API_KEY`），永不落盘、不回显；续聊时先拉 `GET /api/sessions/{id}/messages` 只取最近 40 条非空 user/assistant 行，404 则丢弃旧会话重新开始；每个请求带固定的 `CONSULT_ORIGIN_INSTRUCTION` 递归护栏，要求网关侧 Agent 直接回答而不是再委派回 DeepTutor。对照 [[hermes-web-ui]] 可以看清 Hermes 作为"被调用后端"的形态。

## 技能生态：开放的 Agent-Skills 格式

技能是含 `SKILL.md`（YAML frontmatter + Markdown）与可选参考文件的文件夹——与 DeepTutor 无关的开放格式，任何支持它的注册表都能做技能库来源。内置两个：**EduHub**（自家教育技能 Hub，`eduhub:` 前缀，裸 slug 默认走它）与 **ClawHub**（`clawhub:<owner>/<slug>`）。`deeptutor skill search/install/list/publish/update/login` 管全生命周期；EduHub 也兼容 ClawHub 协议，非 DeepTutor 的 Agent 可用 `npx eduhub install ...`。另可在 `data/user/settings/skill_hubs.json` 添加 `type: "clawhub"`（HTTP API）或 `type: "command"`（包装注册表 CLI）的自定义来源。

**导入安全门**（所有来源共用）：① 检查注册表验证结果，未验证包默认拒绝（`--allow-unverified` 可覆盖）；② 防御性解压（路径穿越、条目数、大小、压缩比、后缀、符号链接检查），移除可执行位；③ frontmatter 规范化为 DeepTutor schema 并**剥离 `always:`**，让下载的技能无法强制注入每个系统提示；④ 写 `.hub-lock.json` 记录 Hub/版本/验证结果/安装时间以便审计与更新。这与 [[claude-code-skills]] 里 Anthropic 技能生态是同一种资产形态。

## CLI：为"被别的 Agent 驱动"而设计

`deeptutor` 一个可执行文件两种用法：交互式 REPL（`deeptutor chat`）与结构化 JSON（`deeptutor run <capability> "..."`）。

- `--format json` 时输出 **NDJSON，每行一个事件**（`content`/`tool_call`/`tool_result`/`done`），每行带 `session_id`；
- **无头安全**：没有 TTY 时 `ask_user` 暂停自动以空回复解决，不会挂死；
- **有状态链式调用**：抓 `done` 事件里的 `session_id`，下一轮 `--session` 复用同一会话状态；
- 仓库根目录带 `SKILL.md` 作为交接文档，也可把 `deeptutor run` 包成 LangChain/AutoGen 的工具。

这是 [[knowledge-as-code]] 的一个强实例——同一个运行时对人和对 Agent 分别给 REPL 与机器可读流。

## 架构（v1.7.0）

```
CLI(Typer) / WebSocket / SDK(DeepTutorApp)
        ↓
TurnApplicationService（durable admission / replay / cancellation）
        ↕ Session store + runtime coordinator（worker leases、通知）
        ↓
TurnEngine → ChatOrchestrator（上下文→能力路由）→ 选中的 capability
        ↓                         ↘ Per-turn StreamBus（流事件）
Agent loop 或 多阶段 pipeline → 已授权工具注册表
```

三条实现约束值得记住（来自 docs-for-dev）：

1. **入参必须走 application service**，不要绕过它直接实例化 orchestrator，否则持久状态、提交身份、重放与恢复会失效。
2. **两套契约**：`BaseTool/ToolDefinition/ToolResult` 描述"一次模型选择的操作"；`TurnCapability/CapabilityManifest` 描述"拥有整轮的能力"，统一用 `emit_capability_result()` 出结果信封（含 `cost_summary`）。**可用 ≠ 有权限**：账号授权、工作区资源策略、模块选择、能力激活都必须在发现与分发时持续生效。
3. **运行时节约**：惰性激活（元数据导入不加载实现）、短生命周期解析 worker（隔离至子进程释放 native 内存，但**不是**不可信代码的 OS 沙箱）、私有 `model_turn` 历史（展示历史与 provider-ready 历史分开，公开响应会脱敏）。

模块化发布：一份源码仓库 + 独立打包的 Python 模块（`deeptutor module list/install/enable/disable`），`installed`/`enabled`/`ready` 是三个不同状态；实验性的 TypeScript `chat-engine` 可通过 `DEEPTUTOR_CHAT_ENGINE` 切换，Python 调度器仍是默认。

## 部署与多用户

桌面版（macOS Apple Silicon/Intel、Windows x64 预览，捆绑 Python+Node）、Docker（`ghcr.io/hkuds/deeptutor:latest`，单端口 3782）、PyPI（`deeptutor[full]` 完整 Web+CLI，`deeptutor` 仅核心聊天+SDK）、源码（Python 3.11–3.14 + Node 22 LTS）、仅 CLI。

多用户认证**默认关闭**（单用户模式），开启后一个 `data/` 树可托管管理员 + 隔离用户 + Partner 作用域；首个注册用户成为管理员；可创建 Standard / Learner / Custom 角色，Learner 锁定学习能力与素材策略、支持带有效期与每日限额的**可撤销设备凭证**，监护人可看报告、批素材、重置凭证。用户不获得原始 API Key。

## 论文与评测

- 框架主张：把"引用可溯源的问题辅导"与"难度校准的题目生成"统一；**混合个性化引擎**＝静态知识 grounding + 动态学习者记忆。
- **TutorBench**：交互式基准，用五领域大学课程的定制学习者画像。
- **第一人称交互评测协议**：由 profile 驱动的"学生模拟器"来做评估。
- 结果：个性化指标平均 +10.8%，五个骨干模型的通用 Agent 推理 +29.4%。

方法学讨论见 [[personalized-tutoring-agent]]。

## 局限与风险

- **复杂度即门槛**：5,000+ 文件、模块化发布、多引擎 RAG、多用户认证、实验性 TS 引擎——个人上手容易（Docker/桌面版），二次开发成本不低。
- **维护带宽**：470 个 open issues + 公开招募维护者 + 三人维护者名单，功能面扩张速度可能快于稳定化。
- **多引擎即多维护面**：每个引擎有自己的嵌入配置约束（例如 LightRAG 查询依赖已发布索引记录的嵌入模型/维度/端点身份，配置一变就要恢复或重建）。
- **安全门不等于可信**：社区技能经过路径/权限/frontmatter 检查，但仍是别人写的脚本与提示词；`exec` 与 CLI 应用在沙箱内运行，隔离强度取决于部署。
- **教育场景的合规**：Learner 角色、监护人控制、未成年人数据与多用户部署的隐私边界，文档给了机制但没有给合规结论。
- **厂商与生态中立性**：反向依赖 PageIndex（有折扣码）、LightRAG/WeKnora/IMA/MarginNote 等第三方；好处是可选，代价是配置面变宽。

## 关联

- [[personalized-tutoring-agent]] — 个性化辅导 Agent 的设计与 TutorBench 评测方法
- [[auditable-memory-pyramid]] — L1/L2/L3 可审计记忆
- [[hermes-web-ui]] — Hermes Agent 作为远程被调用后端（`hermes_remote`）
- [[claude-code-skills]]、[[knowledge-as-code]] — Agent-Skills 格式 / SKILL.md 作为知识资产
- [[agentic-application-architecture]] — 两套契约（Tool vs Capability）、能力激活与权限边界
- [[agent-evaluation-data-flywheel]] — 零 LLM 判分、轨迹与回归的同一思路
