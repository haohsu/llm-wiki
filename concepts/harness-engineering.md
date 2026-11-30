---
title: Harness Engineering
created: 2026-04-14
updated: 2026-11-14
type: concept
tags: [agent, architecture, trend]
sources: [raw/articles/2026年最火的工程范式来了！Harness 工程（Harness Engineering）到底是什么？—— 10篇顶级文章带你彻底搞懂.md, raw/articles/Beyond Prompts and Context Harness Engineering for AI Agents.md, raw/articles/Harness Engineering Building Systems That Make AI Agents ….md, raw/articles/aliyun-ai-agent-handbook-toc-2026-11-14.md]
---

# Harness Engineering

## 定义

Harness Engineering 是 2026 年初兴起的工程范式，指围绕 AI Agent 设计约束、反馈循环、文档结构、Linting 规则、可观测性管道和生命周期管理系统，使 Agent 能在大规模下可靠运行的学科。

**核心公式：Agent = Model + Harness**

- **Model（模型）= 马**：强大、快速，但自己不知道往哪跑
- **Harness（缰绳系统）= 约束+反馈+工具编排+生命周期管理**：让智能变得可用
- **工程师 = 骑手**：不再亲自写代码，而是设计让 Agent 可靠写代码的「环境」

词源来自马术——缰绳、马鞍、嚼子——一整套用来驾驭强壮但不可预测动物的装备。

## 诞生时间线

| 时间 | 事件 | 关键人物 |
| --- | --- | --- |
| 2025年11月 | Anthropic 发布长时 Agent Harness 工程报告 | Anthropic 工程团队 |
| 2026年1月 | Phil Schmid 预言"Agent Harness 将定义2026年" | Phil Schmid |
| 2026年2月5日 | Mitchell Hashimoto 首次命名"Harness Engineering" | HashiCorp 联合创始人 |
| 2026年2月11日 | OpenAI 发布百万行代码实验报告，标题使用"Harness Engineering" | OpenAI Codex 团队 |
| 2026年2月17日 | Martin Fowler 网站发布权威评析 | Birgitta Böckeler / Thoughtworks |
| 2026年3月 | LangChain 发布"Agent Harness 解剖学" | LangChain 团队 |

## 原始定义（Mitchell Hashimoto）

> "每次 Agent 犯错时，你花时间设计一个解决方案，确保 Agent 永远不会再犯同样的错误。"

这是 Harness Engineering 运动的概念起点，来自 HashiCorp 联合创始人 Mitchell Hashimoto 在 Ghostty 项目中的实践。他的 AGENTS.md 文件中每一行都代表一个过去的 Agent 失败案例及其防范规则。

## 工程师角色的转变

| 传统软件工程 | Harness Engineering |
| --- | --- |
| 写代码 | 设计 Agent 运行的环境 |
| 调试代码 | 调试 Agent 行为模式 |
| 审查代码 | 审查 Agent 输出 + Harness 有效性 |
| 写测试 | 设计测试策略供 Agent 执行 |
| 维护文档 | 构建机器可读的文档基础设施 |

**核心转变**：从"生产正确代码"到"生产让 Agent 可靠产出正确代码的环境"。

## 稀缺性反转

传统开发中，计算便宜，人的注意力中等稀缺。Agent-first 环境中，代码吞吐量激增，瓶颈变为人的 QA 能力。**稀缺资源变为人的注意力**。这改变了所有工程权衡：等待昂贵，修正便宜。

## 关键实验证据

### OpenAI：百万行代码，零行手写
- 5个月，3→7名工程师，~1500 PR，~100万行代码
- 速度约为人工开发的 10 倍
- 关键：初始效果差，随着 Harness 改进而急剧提升

### Hashline：仅改编辑格式，6.7% → 68.3%
- 安全研究员 Can Boluk 的实验
- 给每行加 2-3 字符 hash，让模型通过 hash 引用行而非精确文本
- Grok Code Fast 1 基准分数从 6.7% 跳到 68.3%
- **模型权重未变，只变了 Harness**

### LangChain：Top 30 → Top 5
- 固定模型 gpt-5.2-codex，仅改进 Harness
- Terminal Bench 2.0 分数从 52.8% 升至 66.5%
- 主要改进：自验证循环、上下文工程、循环检测

## 与其他概念的关系

| 概念 | 关注问题 | 典型场景 |
| --- | --- | --- |
| [[harness-engineering-vs-context-engineering#Prompt Engineering\|Prompt Engineering]] | "怎么措辞？" | 单次交互优化 |
| [[harness-engineering-vs-context-engineering\|Context Engineering]] | "模型看到什么？" | 管理上下文窗口中的全部信息 |
| Harness Engineering | "系统阻止、度量和修复什么？" | Agent 运行环境的完整生命周期 |

**关系：Harness Engineering ⊃ Context Engineering ⊃ Prompt Engineering**

## 核心洞察

1. **模型是大宗商品，Harness 才是护城河** — 模型性能趋同（Claude、GPT、Gemini），Harness 是各团队必须自己构建的资产
2. **约束解决方案空间反而提升效率** — 反直觉：限制 Agent 的行动范围让它更快收敛到正确解
3. **Harness 需要"可撕裂"设计** — 过度工程化的 Harness 在模型升级时会崩溃
4. **投资复利效应** — 每次 Harness 改进都适用于未来所有 Agent 运行

## 企业侧的窄化与责任边界（阿里云《AI Agent Handbook》第 03 章）

2026 年下半年的企业侧文档把 Harness 从"范式"推进为"可划分的责任层"。[[aliyun-ai-agent-handbook|这份 handbook]] 的定义更窄、边界更清楚：

> _Harness 编排层是位于模型与运行环境之间，用于构造上下文、组织任务循环、提供能力、约束行为并验证中间结果的代码、配置与执行逻辑。_

三层否定值得记住：**Harness 不是更长的 System Prompt**（Prompt 只是它每轮生成的输入之一）；**不是某个 Agent Framework 的同义词**（Framework/CLI/SDK/托管服务都只是实现它的方式）；**不是 Runtime 或 Sandbox**（Harness 决定"下一步给模型看什么、允许它提什么行动"，Runtime 负责持续承载，Sandbox 限制影响范围）。

| 层次 | 回答的问题 |
| --- | --- |
| Model | 能理解和推理到什么程度 |
| Harness 编排 | Agent 如何工作（Loop、Context、State、Plan、Tool、Skill、Subagent、Permission、Verification） |
| Runtime | 如何持续运行（承载、调度、并发、等待、恢复） |
| Sandbox/Environment | 在哪里行动、影响范围多大 |
| Agent Platform | 如何规模化交付与治理 |

工程落地时 Harness 要按八个对象开发：Agent Contract、Execution、Context & State、Capability、Environment、Control、Interaction、Quality —— 且**先固定 Agent Contract 再选框架**（"不能从选择框架或打开工具开始"）。另一个补充判断：脚手架必须随模型迭代重新评估甚至简化，为旧模型缺陷设计的复杂 Harness 会限制新模型。

**四类构建入口**（差异不在模型能力，而在"通用行为由谁实现、Runtime/Sandbox 由谁提供、企业还欠哪些责任"）：

| 入口 | 代表 | 企业仍需承担 |
| --- | --- | --- |
| 高代码框架自主构建 | AgentScope、LangChain、DeepSeek Harness | 组合后行为、执行基础、安全、恢复、评估、业务验收 |
| 产品化 Harness | QwenPaw、Hermes（CLI/SDK 与"工作区助手"两条路线） | 多租户接入、业务 Task、隔离环境、凭证、Artifact 与 Outcome |
| 基于模型构建（Managed Agents） | Qoder Cloud Agents、Claude Managed Agent | 身份映射、业务状态、审批、数据边界、结果验收、退出机制 |
| 基于云产品构建 | 阿里云 AgentCore 一类 | 业务 Task、数据与权限边界、扩展集成、效果评估 |

三条边界补充了本文前半部分（英文圈"模型之外的一切"的广义用法）缺失的部分：**任务语义不下沉**（终止条件、验收标准留在应用侧），**能力发现与执行授权分开**，**自主性与权限/可撤销范围/可验证性匹配**。完整架构见 [[agentic-application-architecture]]，系统层延伸见 [[agentic-os]]。

## 相关概念
- [[harness-engineering-components]] — 四大支柱详解
- [[harness-engineering-vs-context-engineering]] — 与 Context/Prompt Engineering 辨析
- [[agent-harness-patterns]] — 实践模式
- [[openai-harness-engineering]] — OpenAI 实验详情
- [[anthropic-agent-harness]] — Anthropic 实践
- [[langchain-agent-harness]] — LangChain 实践
- [[flue]] — Astro 团队的 TypeScript Agent 框架（内置 Harness、headless、可编程）
- [[revfactory-harness]] — L3 元工厂：领域描述 → Agent 团队 + 技能
- [[martin-fowler-harness-engineering]] — Martin Fowler 站上的三层含义与 Feedforward/Feedback 评析
- [[phil-schmid-agent-harness]] — 2026 年 1 月「Harness 定义这一年」的预言
- [[craft-agents-oss]] — Agent 团队协作管理平台
- [[jcode]] — 多会话编码 Agent（多会话工作流）
