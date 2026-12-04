---
title: 可审计记忆金字塔（L1/L2/L3）
created: 2026-11-14
updated: 2026-12-04
type: concept
tags: [agent, data, architecture, tool, trend]
sources: [raw/articles/deeptutor-README-CN-2026-11-14.md, raw/articles/deeptutor-architecture-docs-2026-11-14.md, raw/articles/hindsight-README-2026-12-04.md]
confidence: medium
---

# 可审计记忆金字塔

[[deeptutor|DeepTutor]] 的记忆系统设计：**用文件系统而不是隐藏向量库**做长期个性化记忆，三层结构、每条结论都能追到证据。

> 原文的表述很直接：Memory 是一个"你可以读取、整理和审计"的系统，**刻意设计为非隐藏的向量库**。

## 三层

| 层 | 形态 | 内容 | 一致性 |
|---|---|---|---|
| **L1 trace** | `trace/<surface>/<date>.jsonl`，只追加 | 工作区镜像 + 事件追踪（每次交互发生了什么） | 只追加，等价于 Trace |
| **L2 facts** | `L2/<surface>.md` | 按表面整理的事实，**每条带对 L1 实体的引用** | 可修订、可去重 |
| **L3 synthesis** | `L3/<profile\|recent\|scope\|preferences>.md` | 跨表面综合（画像、近期、范围、偏好），**记录参与了哪些 L2 表面层** | 可重建、可对比 |

Memory Graph 把金字塔可视化：L3 在中心、L2 在中环、L1 在外圈，显示精确的 **L2→L1 证据边**与 **L3→参与表面层**的链接。追踪覆盖 `chat`、`notebook`、`quiz`、`kb`、`book`、`partner`、`cowriter` 七个表面；整合器的更新/审计/去重预算在 Settings → Memory 可调。

## 为什么值得单独记

1. **反向的架构选择**：主流做法是把记忆埋进向量库（检索快、可写不可查）。这里的取舍是**可解释性优先**——用户能打开文件看"模型认为我是谁"，也能删掉错误印象。这与 [[aliyun-ai-agent-handbook|handbook]] 的警告一致：Memory 的风险是"错误经验被反复沿用"，因此需要写入门槛与**遗忘机制**，而向量库通常同时失去这两者。
2. **证据链是内建的**：L2 引用 L1，L3 记录参与综合的 L2 层——所以任何一条个性化结论都能顺着边回到原始事件。这正是 [[agentic-os]] 里 **Evidence** 对象要求的"独立于执行方的证据来源"，只不过它落在应用层而不是系统层。
3. **与数据飞轮同构**：L1 很像飞轮里的 Trace，L2/L3 像 Pipeline 加工出的样本与结论，只是对象是"学习者"而不是"任务"。差别在于飞轮为**改进 Agent** 服务，金字塔为**改进体验**服务——见 [[agent-evaluation-data-flywheel]]。
4. **结构化 ≠ 向量化**：Memory（Agent 运行中生成的经验）与 Knowledge（组织既有内容）在这里分得很清——前者进金字塔，后者进知识库（带权限过滤与时效管理）。[[agentic-application-architecture]] 专门说明这两者的治理责任不同，塞进同一个向量库会同时失去两类治理。

## 另一种实现：Hindsight（证据放结构里）

[[hindsight]] 是同构的三层，但把赌注押在相反的地方 —— 用数据库而非文件，用带证据边的记录而非可读文件来保证可追溯：

| 维度 | 本页（文件系统） | Hindsight |
| --- | --- | --- |
| L1 / 第一层 | 只追加的 trace 文件 | 原始 memory（world / experience fact），入库即向量化 |
| L2 / 第二层 | 按面整理的 facts，每条引用 L1 | Observation：合并后的信念，带引文与证据计数 |
| L3 / 第三层 | 画像/偏好综合 | Mental model / Page：对某问题的常驻答案（一次 DB 读，不调 LLM） |
| 更新语义 | 文件覆写、可去重 | refine 而非覆盖，保留信念演变 |
| 可读性 | 默认可 `cat` | 主存是黑箱，靠 UI 或导出的 markdown 补 |

值得从这里借的一点：**新证据到达时是 refine 既有信念（加强/削弱/扩展），不是覆盖**。文件系统派目前靠「可回看原文」兜底，但缺少「这条结论被哪几次证据修改过」的记录结构；Hindsight 的 proof count 与引文正好补这一层。反过来，金字塔派的可删除性（用户能直接删掉错误印象）在数据库实现里是产品功能而非默认能力，需要显式设计。

## 代价

- **读写成本与扩展性**：文件 + 摘要整合在个人/小团队规模下清晰，在多用户、百万级事件时通常要退化为"热冷分层 + 索引"，否则读取与整合都会变慢。
- **摘要偏差**：L2/L3 是模型整理出来的，压缩会丢细节；好在证据边允许回溯，代价是"回看原文"的成本。
- **并发与隔离**：多用户部署里记忆按账号/工作区隔离，共享伴侣时"关系记忆保持独立"是显式规则（见 [[deeptutor]] Partners 一节）。
- **隐私**：可审计意味着可读——谁有权读 L1 里的原始对话，是权限问题而不是设计问题；未成年人场景需要监护人控制配套。

## 开放问题

- 可审计记忆能否扩展到企业规模（多租户、跨组织），还是要变成"审计快照 + 向量检索"的混合体？
- L3 综合由模型生成，出现矛盾时以哪一层为准？目前只有人去改文件。
- 这类"人能读的记忆"是否会被监管偏好（数据可携带、可删除）反过来推动成为默认形态？

## 关联

- [[deeptutor]] — 实现与表面清单
- [[agentic-os]] — Evidence 对象与记忆服务的最小要求（更新/删除/访问控制）
- [[agent-evaluation-data-flywheel]] — Trace→样本→结论的同构结构
- [[agentic-application-architecture]] — Memory vs Knowledge 的治理分工
- [[personalized-tutoring-agent]] — 金字塔是该框架"动态学习者记忆"的实现
- [[hindsight]] — 同构三层的数据库实现（证据放结构里），对照见「另一种实现」节
