---
title: Hindsight
created: 2026-12-04
updated: 2026-12-04
type: entity
tags: [company, open-source, agent, platform, product, model, data]
sources: [raw/articles/hindsight-README-2026-12-04.md, raw/articles/hindsight-arxiv-2512.12818-2026-12-04.md, raw/articles/hindsight-integration-hermes-2026-12-04.md, raw/articles/hindsight-integration-paperclip-2026-12-04.md, raw/articles/hindsight-github-metadata-2026-12-04.md]
---

# Hindsight

## 概述

Hindsight 是 Vectorize.io（2026 年品牌改为 Hindsight AI）开源的 **Agent 长期记忆系统**，MIT 许可。自我定位一句话：**"Agent Memory That Learns"** —— 大多数记忆系统做的是「召回对话历史」，它声称做的是「让 Agent 学到东西」：从原始事实里抽实体与时间关系，在后台把零散事实 consolidate 成带证据的信念，再把信念汇总成可被直接读取的常驻答案。

它不卖「更长的上下文」，卖的是**证据与推断分离**：世界事实、Agent 经历、观察（信念）、心智模型（对某个问题的常驻答案）是四种不同的东西，各自有不同的写入与读取规则。

同门论文（arXiv 2512.12818，2025-12-14）作者含 Vectorize.io、华盛顿邮报与 Virginia Tech（Naren Ramakrishnan，LSTM 共同发明人）；README 称基准结果由 VT Sanghani 中心与华盛顿邮报独立复现。

## 关键数据（2026-12-04 实测）

| 指标 | 数据 |
| --- | --- |
| GitHub Stars | 64,602（页面口径 64.7k） |
| Forks | 7,448 |
| 创建时间 | 2025-10-30 |
| 最近推送 | 2026-12-03 |
| 贡献者 / 提交 / 发布 | 294 / 4,473 / 80（最新 v1.3.1，2026-12-02） |
| 语言构成 | Python 69.6% / TypeScript 16.9% / MDX 9.4% / Rust 1.6% |
| License | MIT |
| PyPI | `hindsight-api` 1.3.1（86 个版本）、`hindsight-client` 1.3.1（85 个版本），需 Python ≥3.11 |
| 仓库体量 | 5,651 个文件：docs 1,506 / api-slim 1,202 / integrations 1,061 / clients 680 / control-plane 374 / skills 171 |
| 官网 / 文档 | hindsight.ai（文档在 `/oss`），基准榜 benchmarks.hindsight.ai |

版本节奏是「周更」：86 个 `hindsight-api` 版本对应约 13 个月，且客户端与服务端版本号绑定升级。

## 它反对什么

论文摘要把主流做法讲得很直白：现有记忆系统把记忆当成外挂层，从对话里抽片段、存进向量库或图库、检索 top-k 塞回提示词。问题不是召回率，而是三件更根本的事：

1. **证据与推断被混为一谈** —— 检索到的片段和模型脑补的结论在同一条通道里回到上下文，Agent 无法解释自己为什么这么想。
2. **长时程组织能力弱** —— 事实之间不连边，问「Alice 去年春天做了什么」需要时间推理，不是语义相似度。
3. **无法追溯地更新** —— 新信息进来通常覆盖旧值，信念怎么变的、依据哪几条证据变的，都留不下来。

Hindsight 的解法是把记忆做成**结构化的推理基质**：四张逻辑网络 + 三个操作。

## 四类记忆

| 类型 | 是什么 | 例子 |
| --- | --- | --- |
| World fact | 被告知的客观陈述 | 「Alice 在 Google 工作」 |
| Experience fact | 这个 bank 自己做过的事 | 「我向 Bob 推荐了 Python」 |
| Observation | 从多条事实合并出的、带证据的信念 | 「用户原本偏爱 React，现在转向 Vue」 |
| Mental model / Page | 针对常问问题的常驻答案、bank 自己写的活文档 | 「这个用户的偏好是什么」 |

写入时先分流入 world / experience 两条通路，再表示成**实体 + 关系 + 时间序列**，配稀疏与稠密两套向量表示。这解释了它为什么同时要 Postgres + pgvector 和一层图结构：不是「RAG 换个名字」，是四种检索通道各取所需。

## 三个操作

**retain（写）**：调用 LLM 抽取关键事实、时间信息、实体与关系，再归一化成规范实体、时间序列与检索索引。每写一次就是一次 LLM 调用 —— 这是它的成本结构，也是它比「直接塞向量库」贵的地方。

**recall（读）**：并行跑四种检索 —— 语义（向量相似）、关键词（BM25 精确匹配）、图（实体/时间/因果链）、时间（时间区间过滤）；再用 reciprocal rank fusion 合并、用 cross-encoder 重排，最后按 token 预算裁剪。召回预算是显式参数（`low` / `mid` / `high`）。

**reflect（想）**：不是查找而是推理，允许在记忆之间建立新连接、形成新理解。典型场景是「这个项目有哪些风险要处理」「为什么这几封外联有回应」——需要判断而非检索的活。

## Observations：信念修订而非覆盖

retain 进来的事实不会堆成平铺的一堆。后台 consolidation 把相关事实合并成 **observation**：一条去重后的信念，**每条都保留原始引文与证据计数（proof count）**，新证据到来时是*refine* —— 加强、削弱或扩展既有信念 —— 而不是悄悄替换。

这是整套设计里最值得借鉴的一处：它把「推理的可追溯性」从口号变成了数据结构。上一次 ingest 记过的 [[auditable-memory-pyramid]] 用文件系统达到同样目的（L2 每条引用 L1 实体），Hindsight 用带证据边的记录达到同一目的 —— 两者的差别不在目标，在基质。

## Mental models 与 Pages：把「已定案的认知」做成一次数据库读

**Mental model** 是对某个问题的常驻答案：问题定义一次，Hindsight 写答案、存下来、后台随新记忆重写。读它是**一次数据库读，不触发检索、不调 LLM** —— 所以 Agent 可以在启动时带着一页「已经想清楚的东西」开工，而不是每个会话重新发现一遍。

**Pages** 是心智模型的产品化外壳：bank 自己写的活文档，文件夹组织像 wiki、可搜索、**可以按 markdown 投影到磁盘**。注意最后这一点 —— 它和「可审计记忆」派的诉求在一个点上合流了：机器原生的记忆系统，也能在需要时吐出人能读的文件。

## Banks：隔离、性格与模板

- **一个 bank 就是一个大脑**：一个用户、一个 Agent 或一个项目一个，隔离是硬约束，无跨 bank 泄漏。
- **disposition traits**（怀疑程度、字面程度、共情程度）决定 reflect 怎么在自己的记忆上推理 —— 同样的记忆，不同性格的 bank 会得出不同的判断。
- **bank templates** 用声明式配置生成 bank，不用手点。
- **多语言默认开启**：检测并保留输入语言，事实留在原语言，实体保留原字形（「张伟」不会被改成「Zhang Wei」）。这条在中文场景下不是小事。
- **Memory Defense**：opt-in 的逐 bank 策略，扫 45 类密钥/PII 模式，命中选择打码（`[REDACTED:github_token]`）或整条拦截，发生在落库之前。

## 推理栈：三个自托管小模型

大部分记忆系统的隐性成本在「存储与召回之间那一堆小判断」：这条事实是不是新的、这几条记忆哪条更相关、这一页要不要改。Hindsight 把这些判断交给专门的决策模型，**返回结构化答案而不是待解析的文本**，从而显著减少调用用户 LLM 的次数：

| 模型 | 作用 | 体量 | 许可 |
| --- | --- | --- | --- |
| `hs-decide-1-flash` | 决策（recall / consolidation / reflect / pages 内部的判断） | 0.8B | Apache 2.0 |
| `hs-rerank-1` | 重排召回结果 | 114M | MIT |
| `hs-embed-1` | 嵌入（384 维） | 112M | MIT |

三个模型都支持 8 种语言，可自托管，也可走官方的 Hindsight Inference 托管推理。这一步棋的含义比「省 token」更大：它把「记忆系统必须依赖前沿大模型」这条默认假设松开了，让记忆层自己带一份小而专用的判断力。

## 工程形态

| 维度 | 支持 |
| --- | --- |
| 部署 | Docker 镜像（`images.hindsight.ai/hindsight`，API :8888 / UI :9999）、外部 Postgres、`pip install hindsight-api`、Helm、Hindsight Cloud、嵌入式 `pg0`（零配置本地） |
| 存储 | PostgreSQL + pgvector；企业版支持 Oracle AI Database 23ai（README 称功能对齐，未独立核验） |
| 模型 | 25+ LLM provider，含 ollama / lmstudio / llamacpp 本地与任意 OpenAI 兼容端点；也支持无 API key 的订阅态（`openai-codex`、`claude-code`、`cursor`、`github-copilot`） |
| 客户端 | Python、Node（`@vectorize-io/hindsight-client`）、Go、CLI、REST |
| 集成 | README 称 60+，仓库里 48 个集成目录；另有一行代码的 LiteLLM 包装（`wrap_openai` / `wrap_anthropic`，覆盖 100+ 模型） |
| MCP | 每个 bank 自带 MCP 端点 `http://localhost:8888/mcp/{bank_id}/`，把 retain / recall / reflect 暴露成工具 |
| 运维 | Prometheus 指标、admin CLI（迁移/修 bank/卡住的操作）、retain 与 consolidation 生命周期 webhook、租户/鉴权/存储扩展点 |
| 评测 | 仓库自带 `hindsight-system-evals`（含 hermes、coding_agents、consolidation 套件）与 `hindsight-system-tests` |

基准上是这么摆的：论文口径 LongMemEval 用开源 20B 模型把整条基线从 39% 提到 83.6%，扩 backbone 到 91.4%；LoCoMo 89.61%（最强既有开源系统 75.78%）。文档站当年的活榜则是 LongMemEval-S 94.6%（次优系统 74.0%）、LoCoMo 92.0%（次优 80.3%）。**两组数字不可直接比**：模型、版本、评测集变体都不同，页面并列记录，不当作同一结论。

## 与 Hermes 的关系（本 wiki 的运行环境）

这一节和本 wiki 的使用者直接相关：Hindsight 是 Hermes 的**记忆 provider**，而且是唯一被写进插件目录（plugin catalog）的第三方记忆实现。

- 安装：`hermes plugins install hindsight` 然后 `hermes memory setup`；插件目录条目在 `NousResearch/hermes-agent` 的 `plugin-catalog/hindsight.yaml`，pin 在一个被 review 过的 commit 上。
- **2026-09-23 的搬家**：它原本就在 Hermes 核心里（`plugins/memory/hindsight/`），Nous 把所有记忆 provider 移出核心树，改由 Hindsight 团队在自家仓库维护。`hermes update` 会自动做迁移，记忆数据本来就不在 Hermes 树里，不受影响。
- 三档运行模式：`cloud`（api.hindsight.ai）、`local_embedded`（插件把 `hindsight-api` 作为**独立进程**拉起，自带嵌入 Postgres `pg0`，空闲 5 分钟自动停）、`local_external`（连你自己跑的实例）。
- 激活方式是 `config.yaml` 里的 `memory.provider: hindsight`，**不是** `hermes plugins enable` —— Hermes 把 provider 视为 `kind: exclusive`，插件启用开关刻意跳过它们。
- 一个值得记的工程细节：插件刻意不把 `hindsight-all` 装进 Hermes venv。原因是依赖解不开（api-slim 要 `protobuf>=7.35.1`，而 `mem0ai` / `modal` 压着 <7.0；`opentelemetry-semantic-conventions>=0.65b0` 与 `mistralai` 冲突），而且体积在 macOS arm64 是 482 MB、Linux x86_64 达 3.2 GB（torch 的 CUDA wheels）。所以 venv 里只放 `hindsight-client` + `hindsight-embed`，服务端另起进程。
- 配置在 `~/.hermes/hindsight/config.json`，支持 `bank_id_template`（按仓库/工作区/平台/用户派生 bank）、per-chat 覆盖、多 bank 追加。

## 与 Paperclip 的关系

上一页 ingest 的 [[paperclip]] 恰好在 Roadmap 上把「Memory / Knowledge」标成 🟡，而 Hindsight 仓库里就有对应的集成：`hindsight-integrations/paperclip`，一个需要 Paperclip `2026.720.0+` 的 TS 插件。

- 挂钩方式符合 Paperclip 的事件模型：`agent.run.started` 时取 issue 标题+描述做一次 recall 并缓存；`issue.comment.created` 时把整条评论 retain；运行中 Agent 可调 `hindsight_recall` / `hindsight_retain` 两个工具。
- **隔离粒度是记忆系统的产品决策**：默认 `bankGranularity = ["company","agent"]`，bank id 形如 `paperclip::{companyId}::{agentId}`；可退化为整公司、整 Agent，或加一层 `user`（GDPR 场景）；也可以关掉动态 bank 用一把静态共享 bank。
- 一处诚实的边界：`autoRetain` 只挂在评论事件上，因为 Paperclip 的 `agent.run.finished` 载荷不带 Agent 输出 —— 所以「run 结束自动落记忆」这件事在这个集成里做不到，只能靠 Agent 显式调 `hindsight_retain`。

## 与「可审计记忆金字塔」的对照

同样是三层结构，赌注押在相反的地方 —— 这是本页最值得记的一条：

| 维度 | [[auditable-memory-pyramid]]（DeepTutor） | Hindsight |
| --- | --- | --- |
| 存储基质 | 文件系统 Markdown/JSONL，人可 `cat` | Postgres + pgvector + 图 + 时间序列 |
| 第一层 | L1 trace：只追加的事件流水 | 原始 memory（world / experience fact） |
| 第二层 | L2 facts：按面整理，每条引用 L1 实体 | Observation：合并后的信念，带引文与证据计数 |
| 第三层 | L3 synthesis：画像/偏好等跨面综合 | Mental model / Page：对某问题的常驻答案 |
| 更新语义 | 可修订、可去重的文件覆写 | refine 而非覆盖，保留信念演变历史 |
| 读取成本 | 读文件即可，但需要模型整理 | 心智模型是一次 DB 读；recall 需检索+重排 |
| 可审计性 | 默认可读、可直接删错误印象 | 证据引文可查、可导出 markdown，但主存不可直接编辑 |
| 隐私控制 | 权限问题（谁能读文件） | Memory Defense：落库前扫 45 类模式打码/拦截 |
| 规模假设 | 个人 / 小团队 | 多租户 + 企业（Oracle、Helm、租约） |

结论：金字塔派把**可解释性放在存储基质上**（用文件换透明度），Hindsight 把**可解释性放在数据结构上**（用证据边换透明度），然后用「pages 可投影成 markdown」补回一点人类可读性。前者的弱点是规模化与并发，后者的弱点是写入成本（每次 retain 一次 LLM 调用）与「主存是黑箱」——需要打开 UI 或导出来看它认为你是谁。两者在 [[agentic-os]] 的 Evidence 对象上是同一个诉求的两个实现。

## 生态位

| 对比对象 | 差异 |
| --- | --- |
| 向量库 + RAG（pgvector、Pinecone 类） | 那些是存储与检索组件，不建模事实、不做信念修订、不管时间语义；Hindsight 是「记忆应用」而非「索引」 |
| 知识图谱方案 | 图谱擅长实体关系，弱在时间与「这条信念依据什么」；Hindsight 把图当成四条召回通道之一 |
| Mem0 / Zep 之类记忆层 | 同层竞品，差异在「证据与推断分离」的显式建模（observation 带引文与 proof count）与自带小模型做判断 |
| [[paperclip]] 的组织记忆 | Paperclip 记的是「谁做了什么」的活动与任务历史；Hindsight 记的是「这个 bank 相信什么」，两者可叠加（见上节集成） |
| [[hermes-web-ui]] 侧的会话记忆 | 会话历史是 trace；Hindsight 提供的是从 trace 抽出的信念层 |

## 局限与风险

- **写入即 LLM 调用**：retain 与 consolidation 都靠模型抽取，成本与延迟随写入量线性增长。高频工具调用场景下，记忆层可能比被记忆的 Agent 更贵 —— 官方用小模型（0.8B 决策、114M 重排、112M 嵌入）对冲，但那意味着自己维护一套推理服务或付费买 Hindsight Inference。
- **基准数字三套口径**：论文（91.4% LongMemEval）、文档活榜（94.6% LongMemEval-S）、README 对比图（"as of January 2026"）互不可比，且都是自家发布的榜。独立复现只有 README 的一句声明（VT + 华盛顿邮报），没有第三方论文或公开评测脚本可复核 —— 仓库里虽有 `hindsight-system-evals`，但跑的是自家套件。
- **品牌与命名在迁移中**：组织从 `vectorize-io` 改成 `hindsightai`，公司名从 Vectorize 改成 Hindsight AI，但 npm scope 仍是 `@vectorize-io/*`、Go module 仍是 `github.com/vectorize-io/hindsight`、容器镜像在 `images.hindsight.ai`。文档里的安装命令按生态各写各的，照抄容易 404。
- **云是默认路径**：LiteLLM 包装默认连 Hindsight Cloud，Paperclip 插件默认 `https://api.hindsight.ai`。自托管要多配一圈（API URL、密钥引用、超时），不是无脑默认。
- **Memory Defense 默认关闭**：密钥/PII 扫描是 opt-in 的逐 bank 策略，默认状态下敏感信息会正常进库。把它当合规能力宣传之前，得先确认它在你这个 bank 上是开着的。
- **依赖面很宽**：Postgres + pgvector（或 Oracle 23ai）、可选的三个 HF 模型、48 个集成各自的版本与 changelog。「60+ 集成」的另一面是 60+ 个需要跟进的兼容面，Hermes 插件 README 里那一大段依赖冲突就是证据。
- **嵌入式模式的体积与依赖陷阱**：`hindsight-all` 在 Linux x86_64 是 3.2 GB（CUDA wheels），且与常见 Agent 栈的 protobuf / opentelemetry pin 直接冲突 —— 想「装一个包就本地跑起来」的人大概率会在依赖解析上卡住。
- **open-core 信号明确**：核心 MIT，Hindsight Cloud（按用量计费、99.9% SLA）与 Hindsight Inference（托管自家三个模型）是收费面。这不影响自托管可用性，但决定了「哪些新能力先出现在云上」。
- **"used in production at Fortune 500"** 是 README 自述，无客户名单与可核验细节。

## 相关页面

- [[auditable-memory-pyramid]] — 同构三层的反向实现，本页有逐维对照
- [[paperclip]] — 已集成：`hindsight-integrations/paperclip` 插件补上它的记忆层
- [[hermes-web-ui]] — 本 wiki 运行环境的记忆 provider 就是这套插件
- [[agentic-os]] — 记忆服务的最小要求（更新/删除/访问控制）与 Evidence 对象
- [[agentic-application-architecture]] — Memory 与 Knowledge 的治理分工
- [[agent-evaluation-data-flywheel]] — observation 的「证据计数」与飞轮里的样本可信度是同一种思路
- [[personalized-tutoring-agent]] — 学习者记忆是同一问题的窄场景版本

## 来源

- `raw/articles/hindsight-README-2026-12-04.md` — 仓库 README 全文（定位、四类记忆、三操作、观察/心智模型、决策模型、bank、集成、部署）
- `raw/articles/hindsight-arxiv-2512.12818-2026-12-04.md` — 论文标题、作者、摘要与引言节录
- `raw/articles/hindsight-integration-hermes-2026-12-04.md` — Hermes 记忆 provider 插件 README 全文（安装、三模式、迁移、依赖冲突、排障）
- `raw/articles/hindsight-integration-paperclip-2026-12-04.md` — Paperclip 插件 README 全文（事件挂钩、bank 粒度、Agent 工具）
- `raw/articles/hindsight-github-metadata-2026-12-04.md` — ungh.dev / GitHub 页面 / PyPI / git tree 实测快照
