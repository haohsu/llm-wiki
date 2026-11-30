---
title: Agent 协议栈：MCP / A2A / AG-UI 的分层
created: 2026-11-29
updated: 2026-11-29
type: concept
tags: [agent, api, platform, comparison, trend]
sources: [raw/articles/wechat-ag-ui-2026-11-29.md, raw/articles/ag-ui-spec-1.0-changelog-2026-11-29.md, raw/articles/aliyun-ai-agent-handbook-toc-2026-11-14.md]
confidence: medium
---

# Agent 协议栈：MCP / A2A / AG-UI 的分层

2025–2026 年 Agent 圈出现了一组「互不冲突、可同时使用」的协议，各自占据一条边界：**MCP 管 Agent↔工具，A2A 管 Agent↔Agent，AG-UI 管 Agent↔人**。这一页把三者放在同一张地图上，说明为什么第三条边界直到最近才被标准化，以及协议栈内部正在形成的桥接层。

## 三分层

| 协议 | 边界 | 解决什么 | 典型产物 |
|------|------|----------|----------|
| MCP | Agent ↔ 工具/数据 | Agent 如何发现并调用工具、读资源、拿提示 | MCP Server、工具 ACL、MCP Gateway |
| A2A（Agent2Agent） | Agent ↔ Agent | 异构 Agent 如何描述能力、委派任务、移交 | Agent Card、任务生命周期、注册中心 |
| [[ag-ui]] | Agent ↔ 人/界面 | 一次运行如何外化为可订阅的事件流，状态如何双向同步，人如何插进来 | SSE/Protobuf 事件流、前端工具、interrupt/resume |
| A2UI | Agent ↔ 生成式 UI | Agent 如何产出界面描述而不是文字 | A2UI 组件树、MCP Apps（工具自带界面） |

A2UI 不是第四层，而是 AG-UI 下游的一个横切能力：AG-UI 负责「事件与状态」，A2UI 负责「界面写什么」。[[ag-ui]] 仓库里 `middlewares/a2ui-middleware` 与 `middlewares/mcp-apps-middleware` 的存在，正是这两者与事件流的粘合点。

## 为什么第三块拼图晚出现

前端适配的痛点是具体可数的：文字要逐字流、工具调用要显示、危险操作要确认、页面筛选条件要回传给 Agent。每个框架（LangGraph、CrewAI、Mastra）各有一套事件，前端写一层胶水，后端换框架胶水白写。

前两条边界解决的是**能力接进来**（工具、别的 Agent），第三条解决的是**过程看得见、人插得进**。前者是「系统怎么变强」，后者是「人怎么用得上」——一旦产品化，后者立刻变成瓶颈。

## AG-UI 超出「流式文字」的部分

仅流式输出，各框架自己就能做。协议真正多管的三件事：

1. **状态双向**。Agent 改状态（写笔记、更新计划），前端也改状态（填表单、改筛选）；`STATE_SNAPSHOT` 整份替换、`STATE_DELTA` 走 RFC 6902，`MESSAGES_SNAPSHOT` 负责把会话本身对齐。
2. **工具定义在前端**。前端发起运行时把工具清单一起传过去（如 `confirmAction`），Agent 发调用事件，真正执行的是前端代码。于是「给 Agent 开哪些工具」由应用按用户权限决定，敏感操作不下放给 Agent。
3. **人在回路写进协议**。run 遇到需要批准的动作就**结束**并说明在等什么，下一次 run 用 `resume` 带回答复；`resume` 必须覆盖每个 interrupt（答复或显式放弃，省略不算放弃），过期未答的只能放弃不能补答。

这三条与 [[agentic-application-architecture]] 的判定特征高度重合——那里把「维持跨步骤、跨请求的任务状态（可暂停、恢复、重试、移交）」列为 Agentic Application 的特征之一，AG-UI 就是这条特征在 UI 协议上的外化。[[aliyun-ai-agent-handbook]] 的 06 行动章同样把 Function Calling / MCP / A2A 的职责边界与 HITL 放在同一节讨论。

## 协议栈内部的桥

三条边界不是干净分离的，边界之间已经有官方桥：

| 桥 | 位置 | 作用 |
|----|------|------|
| a2a-middleware | ag-ui 仓库 | A2A 作为上游/下游 Agent 时的转接 |
| mcp-middleware / mcp-apps-middleware | ag-ui 仓库 | 工具调用与工具自带界面接入事件流 |
| a2ui-middleware | ag-ui 仓库 | 生成式 UI 组件树接入状态与活动事件 |
| agent-spec 集成 | ag-ui 仓库 | 规格化 Agent 描述的互转 |
| A2A Registry（Nacos） | 阿里云手册 15.4.5 | 企业侧的 Agent 发现与注册 |

桥的存在说明一件事：**协议之间的竞争点不在语义，而在默认实现与注册中心**。语义上三家都在做「把分布式交互变成可观测的事件/任务」，谁掌握注册与发现，谁就掌握入口。

## 与框架内置流式的关系

协议层与框架层不是替代关系，而是**分工**：

- 框架（[[langchain-agent-harness|LangGraph]] 等）持有编排语义：循环、工具选择、状态机；
- 协议持有外化语义：事件名、顺序、错误、恢复。
- 但协议一旦标准化，**前端不再跟框架绑定**——这是框架方愿意做集成的原因（能卖进更多产品），也是产品方愿意接的原因（能换框架）。

## 开放问题

- **版本碎片**：AG-UI 1.0 已把行为写成规范，但多数集成包仍在 0.0.x；0.x 与 1.0 并存期，互操作究竟由谁强制？
- **A2UI 与 AG-UI 的职责边界**：生成式 UI 应该走独立协议，还是直接作为 AG-UI 的活动/状态事件的一种内容类型？目前两种做法都有实现。
- **私有事件的逃生口**：passthrough 让框架私有事件能过去，但一旦前端依赖它们，可换框架的承诺就失效了。
- **注册中心归属**：MCP 的 Registry、A2A 的 Agent Card 目录、企业私有的 Nacos，三者是否会收敛，还是长期各自为政？
- **协议层是否过重**：对只跑聊天的场景，多一层协议就是净成本；判断点的位置（什么时候值得接）目前只有经验判据，没有可测量标准。
- **支付算不算第四条边界**：Agent↔资金（下单、支付、凭证回传）目前由各家产品自己承接（如支付宝 AI 付的 Agent Pay / Vibe Pay，见 [[vibe-pay]]），还没有 MCP/A2A/AG-UI 那样的跨厂商开放协议；若支付也标准化，「授权范围」会成为协议里最难写的一节。

## 相关页面

- [[ag-ui]] — 第三块拼图的实体页（1.0 规范、事件家族、中断语义）
- [[agentic-application-architecture]] — 责任划分框架，含可暂停/可恢复特征
- [[langchain-agent-harness]] — 框架层（LangGraph）的编排实践
- [[aliyun-ai-agent-handbook]] — MCP/A2A 边界与 HITL 的中文企业材料
- [[agent-evaluation-data-flywheel]] — 事件流的另一用途：轨迹即评估数据
