---
title: AI Agent Handbook（阿里云）
created: 2026-11-14
updated: 2026-11-14
type: entity
tags: [open-source, platform, agent, trend, product]
sources: [raw/articles/aliyun-ai-agent-handbook-README-2026-11-14.md, raw/articles/aliyun-ai-agent-handbook-survey-2026-11-14.md, raw/articles/aliyun-ai-agent-handbook-toc-2026-11-14.md]
confidence: high
---

# AI Agent Handbook（阿里云）

阿里云开源的企业级 Agent 全书：围绕 Agent 的**架构、构建、运行、治理、调优**整个应用生命周期，把阿里云、云上企业客户与开源社区的一线实践整理成 30 章 + 3 个专题 + 一份开发者调研报告。原名《AI 原生应用架构白皮书》（2025-09 发布），因市场关注点从"快速构建智能体"转向工程化、规模化、组织化三大挑战而重构为开源项目。

- **GitHub**: https://github.com/aliyun/ai-agent-handbook
- **在线阅读**: https://aliyun.github.io/ai-agent-handbook/（VitePress 站点，另有在线闯关小游戏）
- **星标 / Fork**: 3,228 / 403（2026-11-14 API 实测）
- **许可 / 语言**: Apache-2.0；JavaScript（VitePress），正文为中文 Markdown
- **创建 / 最近推送**: 2026-09-11 / 2026-11-13（每周收录新实践，不定期更新旧章节）
- **体量**: 582 个文件 / 约 212MB（多为章节配图）；84 个 Markdown、约 190 万字节正文

## 全书骨架

| 篇 | 章 | 主题 |
|---|---|---|
| 调研报告 | — | 2026 Agent 开发者调研（1,906 份问卷） |
| 前言 | — | 《智以致用：从造出智能，到用好智能》 |
| 架构篇 | 01–02 | 定义对象、判断形态、选成熟度、给参考架构 |
| 构建篇 | 03–06 | 以 Harness 为核心，组织任务、信息、行动 |
| 运行篇 | 07–12 | 从单 Agent 稳定运行到异步、多 Agent、分布式通信 |
| 治理篇 | 13–16 | 可观测、安全、AI 资产、行为生成与验证 |
| 调优篇 | 17–24 | 模型调优 + Agent 调优，轨迹→数据集→实验闭环 |
| 实践篇 | 25–29 + 3 专题 | 研发效能、设计工程、运维/IT、客户运营、Agent Infra 赛道、Jev、Personal Agent、FDE |
| 总结与展望 | 30 | 从 Agentic Application 到 Agentic OS |

逐章一句话（详见 raw 里的 structure 镜像）：

1. **01 AI 原生应用的新阶段** — Coding Agent 是拐点；应用形态从 Chat/RAG/Workflow/Copilot 走向 Agentic Application；L1–L4 成熟度。
2. **02 参考架构** — 三视图（组件/平台/生命周期）、五责任域、五原则、五阶段闭环、Agent Release。
3. **03 范式：Harness 构建方式与责任边界** — `Agent = Model + Harness`；四类构建入口；Harness 编排层窄定义。
4. **04 任务** — Agent Loop、权威状态、Planning 与阶段门禁、Subagent 委派契约。
5. **05 信息** — Context 构建管线、压缩与卸载、Session/Task/Workspace、Memory 与 Knowledge 分工、Skill 渐进披露。
6. **06 行动** — Action Plane、Function Calling/MCP/A2A 边界、Environment Contract、Permission 与 HITL、Trace 闭环。
7. **07 运行时与沙箱** — 沙箱提供什么、会话亲和与工作区挂载、休眠续行、故障后继续。
8. **08 状态存储与语义资产** — Event Log/Checkpoint/Durable Execution、工作区快照后端、记忆与知识分层。
9. **09 AI 网关与统一流量治理** — LLM/MCP/Agent 三类网关粒度；智能路由（HiRoute）、300 亿 Token 的 AI Coding 实践。
10. **10 异步任务与自动化流程** — 任务语义与完成语义、异步架构、定时与触发、HITL 与资源利用率。
11. **11 Multi-Agent 协作与编排** — 团队拓扑、异构 Agent 接入、协作收益与协调成本。
12. **12 分布式通信** — 四个通信面、四档交互语义、同步/异步形态、手脑分离、选型决策。
13. **13 可观测性** — 观测模型与语义、埋点与 eBPF 无侵入采集、全链路分析。
14. **14 安全** — 应用/模型/数据三层防护、新的攻击面、出站与身份。
15. **15 AI 资产的发现与管理** — Prompt Registry 版本化、Skill 验证发布、Agentic Resource Registry。
16. **16 行为生成与质量验证** — Agent Simulation：用户模拟器 + 环境模拟器。
17. **17 模型调优** — SFT / Agentic RL / 蒸馏；附推理框架科普（Prefill/Decode、KV Cache、TTFT/TBT）。
18. **18 调优总览与实践** — 数据飞轮总图 + 平台选型（AgentLoop）与接入踩坑。
19. **19 轨迹数据** — 怎么读一条 Trace，把排障/成本/质检落到行动。
20. **20 运行时数据处理** — 声明式 Pipeline，把轨迹加工成业务样本。
21. **21 黄金数据集** — 题库构建、评分标准、三种用法（校准/比对/回归）。
22. **22 Badcase** — 评估器 → 历史评估 → 挑选 badcase → 配实验 → 前后差异。
23. **23 受控自进化** — 经验库、召回实验、把稳定方法沉淀为 Skill/SQL/Script/Workflow。
24. **24 边缘运行时与全球优化** — 边缘评估指标、就近接入与智能路由、语义缓存。
25. **25 研发效能**（8 篇案例）— Code Review Agent（Kitta）、PatchPilot、内核定向测试 ABACI、运维评测 STAROps、Agentic SOC 组织重构、云通信端到端、数据库报警到自愈。
26. **26 设计工程** — GenUI（声明式 UI 交付而不是生成界面代码）、Vibe Designing。
27. **27 运维/安全/企业 IT** — 吉利汽车、塔斯汀万店连锁、畅捷通的可观测与智能运维。
28. **28 客户/销售/运营** — MiniMax 长周期记忆底座（PolarDB）、滔搏体育多 Agent、信永中和办公提效、B 站全域内容洞察。
29. **29 GOAI Agent Infra 赛道** — 11 个领域、9 个作品的架构选择。
30. **30 从 Agentic Application 到 Agentic OS** — 五项结论、六类工程约束、三条下沉判据、九类管理对象、三层结构、自治阶梯。

三个专题：**Jev**（一个专做结构化决策的小模型，替代 LLM-as-a-Judge 的评测与路由实践，5 篇）、**Personal Agent**（十款产品观察、AgentScope 的 Agent-as-a-Service、DeepSeek SuperAgent 拆解）、**FDE**（AI Coding 全生命周期的企业级前向部署工程实践）。

## 五条核心主张

1. **`Agent = Model + Harness`，先划分责任边界**：模型是概率性认知核心，可靠性不能寄托于模型本身；Harness 是把概率判断嵌入确定性边界的工程系统。定义与拆解见 [[agentic-application-architecture]]。
2. **形态不是替代链**：Chat/RAG、Workflow、Copilot、Single-Agent、Long-Horizon、Multi-Agent 长期共存，企业应为每类任务选"**最低充分架构**"，而不是往最高自主度升级。
3. **架构设计先于构建**：形态选择、权限边界、评估口径一旦定错，后续只能重构，因此架构设计被列为生命周期第一段而不是构建的一部分。
4. **可观测、安全、评估是运行前提，不是上线补丁**：每个被授予的自主性都要有对等的边界、证据与验证手段。
5. **从应用到系统层**：当多个 Agent 长期并发运行，调度/隔离/授权/恢复/审计这些经典 OS 职责重新出现但假设被改写，于是有 Agentic OS 的讨论（见 [[agentic-os]]）。

## 2026 调研报告要点（1,906 份有效问卷）

- **投入已成共识，生产化仍是少数派**：暂无计划 22%→15%，已开发完成或开发中 46%（去年 36%），但真正部署到生产只有 **18%**，持续迭代不到 10%。
- 形态分布：单 Agent 为主 40%、已引入多 Agent 42%、把 HITL 当主要架构设计 15% —— 不是新旧替代，自主度是可调参数。
- Coding 先规模化：采购 Coding 工具 57%、用通用 Agent 框架 78%、近四成两者并用；供应商高度碎片化，"可迁移的工程抽象比押注某个框架更有价值"。
- 最难的三件事：上下文与记忆管理（90% 有明确需求）、多模型路由与成本治理（63% 认为最需补齐）、评估与可观测。
- 评估现状：**55% 靠人工抽查，基于轨迹自动评估只有 6%，用公开 benchmark 不到 5%，28% 没有体系**；有评估的企业任务成功率是没有评估企业的约两倍（70%+ 的比例），已上线并持续迭代的达 84%。
- MCP：关注或已落地 37%，企业内私有部署仅 9%，28% 明确需要服务管理与注册中心 —— 缺的是企业级配套，不是协议理解。
- 可观测诉求里成本归因（50%）仅次于全链路追踪，高于审计合规。
- 上线率差距是工程能力差距：上海大型企业已上线 45%、小微 16%。

## 视角与局限

- **厂商视角**：案例与方法大量以阿里云自有产品为落点（AgentScope、AgentCore、Qoder/Cloud Agents、AgentLoop、HiRoute、PolarDB、ARMS），选型章节的产品边界说的是"以版本为准"；把它当**方法论与问题地图**读比当**中立选型指南**读更准。
- **案例自报**：企业案例的收益数字多为一手自述，无第三方审计；失败路径写得比成功路径少（GOAI 作品与组织重构两章例外）。
- **深度不均**：01–06、30 是概念密度最高的部分；19–23 更像产品操作手册（"建一份黄金集""跑第一条 Pipeline"），对非该平台用户价值递减。
- **样本偏中国开发者**：调研来自北京/深圳/广州/上海/杭州的线下沙龙，不能直接外推到全球。
- **仍属进行时**：章节每周更新，结论会被 revise；引用时注意看站点的更新时间。
- **一个细节**：第 03 章表 3-2 把 **Hermes** 与 QwenPaw 一起列为"产品化 Harness"的两类示例（Coding Agent CLI/SDK 之外的"工作区助手"路线）—— 与 [[claude-code-skills]] 里 Hermes 的定位一致。

## 关联

- [[agentic-application-architecture]] — 该书的参考架构页：五责任域、三视图、五原则、五阶段
- [[harness-engineering]] — 该书给出的 Harness 编排层窄定义与四类构建入口，补充了 2026 上半年英文圈的定义
- [[agentic-os]] — 第 30 章的 Agentic OS 论述
- [[agent-evaluation-data-flywheel]] — 调优篇的轨迹→数据集→实验闭环
- [[agent-harness-patterns]]、[[harness-engineering-components]] — 与英文圈实践模式的对照
- [[knowledge-as-code]] — 全书以 Markdown + VitePress 开源维护，本身是"知识即代码"的一份企业样本
