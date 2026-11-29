---
title: AG-UI
created: 2026-11-29
updated: 2026-11-29
type: entity
tags: [agent, api, platform, open-source, architecture]
sources: [raw/articles/wechat-ag-ui-2026-11-29.md, raw/articles/ag-ui-spec-1.0-changelog-2026-11-29.md, raw/articles/ag-ui-spec-1.0-lifecycle-2026-11-29.md, raw/articles/ag-ui-spec-1.0-state-2026-11-29.md, raw/articles/ag-ui-spec-1.0-interrupt-resume-2026-11-29.md]
confidence: high
---

# AG-UI

AG-UI（Agent-User Interaction Protocol）规定 **Agent 与用户界面之间怎么说话**：Agent 每跑一次，就往前端推一串带类型的事件；前端只认事件，不关心后端是 LangGraph、CrewAI 还是 ADK。它被定位成 MCP（Agent↔工具）与 A2A（Agent↔Agent）之后的第三块拼图——Agent↔人。

- **GitHub**: https://github.com/ag-ui-protocol/ag-ui
- **官网 / 文档**: https://ag-ui.com · https://docs.ag-ui.com · 在线演示 https://dojo.ag-ui.com
- **语言**: TypeScript（另有 Python、.NET SDK）| **许可证**: MIT
- **创建 / 最近推送**: 2025-05-07 / 2026-11-27
- **快照（2026-11-29 API 实测）**: 22,095 stars / 2,199 forks / 633 open issues
- **同团队产品**: CopilotKit（39,039 stars，2023-06 创建，AG-UI 的可选 React 客户端）

> 注意数字漂移：原文标题写「18k star」，那是抓图时的旧数；API 当天实测已 22k。文章提到的「18k」应视为写作时快照，不是当前值。

## 1.0 规范的设计取向

[[ag-ui]] 的 1.0 不是又一份「事件名字表」，而是一份带 BCP 14 措辞的行为规范：

| 取向 | 做法 |
|------|------|
| 结构与行为分离 | JSON Schema 只管结构；行为（顺序、错误、告警、归属）写在规范正文里，Schema 是权威结构，正文是权威行为 |
| 未知 vs 畸形 | 不认识的**事件**被丢弃、不认识的**字段/联合成员**被剥离，都只发警告；认识的字段值畸形才是致命错误 |
| 两条传输一个管线 | HTTP+SSE 与 HTTP+Protobuf 都喂进同一条处理管线，解码差异不扩散到语义层 |
| 退役形状在边界翻译 | 0.x 的 `THINKING_*` 等在兼容边界转成 reasoning 家族，不是直接掉线 |
| 版本协商 | 生产者声明 `protocolVersion`；消费者不认的 outcome 按未知材料剥离，因此「新增终局状态」不能只靠 outcome 传播 |

## 事件家族（1.0）

| 家族 | 关键事件 | 用途 |
|------|----------|------|
| 生命周期 | `RUN_STARTED`、`RUN_FINISHED`、`RUN_ERROR`、`STEP_STARTED/FINISHED` | 流必须以 `RUN_STARTED` 或 `RUN_ERROR` 开头（`RUN_ERROR` 允许先行，因为传输层失败时还没有 run）；`RUN_FINISHED` 带 `outcome` |
| 文字消息 | `TEXT_MESSAGE_START/CONTENT/END` | 打字机效果，按 `messageId` 拼装 |
| 工具调用 | `TOOL_CALL_START/ARGS/END/RESULT` | 参数分段流式到达，前端可边收边画卡片；结果可带有序内容段 |
| 状态 | `STATE_SNAPSHOT`、`STATE_DELTA`、`MESSAGES_SNAPSHOT` | 整份替换 + RFC 6902 增量；消息快照对消费者已有消息原地更新、缺席的丢弃 |
| 活动 | `ACTIVITY_SNAPSHOT/DELTA` | 结构化进度，内容为对象，用 JSON Patch 修正 |
| 推理 | 推理 span 与流式推理消息、`REASONING_ENCRYPTED_VALUE` | 取代 0.x 的 thinking，加密值可存可返但不读 |
| 子 Agent | `SUBAGENT_STARTED/FINISHED/ERROR` + `subagentRunId` | 归属、嵌套、并行、终止规则 |
| 透传 | passthrough | 框架私有事件的逃生口 |

## 运行语义的三个硬点

**① 一次 run 必须报告它怎么结束。** `RUN_FINISHED` 的 `outcome` 有三态：缺省/成功、interrupt（等外部输入）、cancelled（被主动停下）。规范明确禁止把被停下的 run 报成成功——「消费者分不清时，会把半成品当成品」。`usage` 按 provider/model 逐条报，消费者自行求和。

**② 人在回路是协议级的。** 协议没有 run 内的反向通道，所以 run 不等待：它**结束**并说明在等什么（`Interrupt` 带 `reason`、`message`、`toolCallId`、`responseSchema`），下一次 run 在输入的 `resume` 列表里带答复，按 `interruptId` 对应。

- `resume` 必须**覆盖上一次 run 的每一个 interrupt**：要么答复，要么用 abandoned 显式放弃；**省略不等于放弃**，这条由消费者强制（只有消费者手上一定有全部 interrupt）。
- `expiresAt` 故意不限定格式，是否过期由判断方自行解读；**过期后不能答复，但仍可 abandoned**——这是线程越过没人及时回答的中断的方式。
- 跨中断的 thread/state/messages 连续，token usage 不连续。

**③ 状态是从远端写进来的。** 规范要求应用在**渲染、执行、授权之前**校验 state 里读出的值，就把它当跨信任边界的输入；并要求生产者不要把秘密放进 state，因为它每轮都会经消费者往返一次。

## 传输与集成面

- **传输**：1.0 规范列出 HTTP+SSE 与 HTTP+Protobuf（按 media type 协商、4 字节长度前缀帧、同 schema 生成、共享字节语料保跨实现一致）。原文另称可走 WebSocket、webhook——这属于 0.x 起的可选路径，1.0 规范目录里只列了两种。
- **仓库结构**：`spec/`（1.0 与 draft、代码生成器、conformance harness）、`sdks/`（typescript、python、dotnet、community、fixtures）、`middlewares/`（a2a、a2ui、mcp、mcp-apps、event-throttle、middleware-starter）、`integrations/`、`apps/dojo`（演示与 E2E）、`skills/ag-ui-a2ui-integration`（连它自己也发 Agent 技能）。
- **集成（仓库内目录实测）**：adk-middleware、microsoft-agent-framework、aws-strands、mastra、pydantic-ai、agno、llama-index、ag2、crew-ai、langgraph、langchain、openai-agents、vercel-ai-sdk、claude-agent-sdk、claude-managed-agents、watsonx、langroid、antigravity、a2a、agent-spec 等约 22 个，另有 community 目录；Bedrock AgentCore 可直接部署 AG-UI 服务。
- **上手**：`npx create-ag-ui-app my-agent-app`（可按 `--langgraph-py`、`--mastra`、`--adk`、`--pydantic-ai` 指定）；最小后端 ≈ 30 行 FastAPI + `EventEncoder`，前端 `@ag-ui/client` 的 `HttpAgent` 订阅 `onTextMessageContentEvent`。原文的操作步骤已在 [[agent-protocol-stack]] 中作背景引用，可执行版本见 raw。

## 1.0 的不兼容改动

原文点出的两处，都能在官方 Key Changes 页对上号：**可选字段要省略（不是传 null）**、**TypeScript 的 zod 校验移出主包**（迁到 `@ag-ui/core/schemas` 子路径）。0.x 生产者接 1.0 客户端会由客户端自动转换旧格式并打警告；各框架集成包仍在 0.0.x，升级要看迁移文档。1.0 的实质变化是「规范存在了」——0.x 只定义形状，行为活在 TypeScript 客户端里。

## 与既有页面的关系

- **[[agent-protocol-stack]]**：本页是其中「Agent↔人」那一层的实体；那边给出三分层与桥接的推理。
- **[[agentic-application-architecture]]**：书中把「可暂停、恢复、重试、移交」列为判定 Agentic Application 的特征之一；AG-UI 的 interrupt/resume 正是这一特征在 UI 协议上的落点。
- **[[langchain-agent-harness]]**：LangGraph 集成在 AG-UI 仓库里是合作伙伴级目录，Harness 负责编排，AG-UI 负责把编排过程外化成事件。
- **[[aliyun-ai-agent-handbook]]**：06 行动章有「Function Calling/MCP/A2A 边界」，6.5.3 一节讨论「AG-UI 与 A2UI」——中文企业视角的同题材料。
- **[[agents-as-customers]]**：另一条把人从界面里拿掉的路线（Agent 直接成为应用的使用者），与 AG-UI 的「人必须看得见」互为对照。

## 适用场景

- Agent 要接进自有产品界面，且需要展示工具调用、流式文字、进度
- 需要表单/筛选条件与 Agent 状态双向同步（前端改也能写回）
- 需要审批式敏感操作：把工具定义在前端，由前端执行
- 后端框架可能更换：前端只认事件，换 LangGraph → ADK 界面不动

## 局限性

- **只解决契约，不解决界面**：它给事件与状态语义，不给组件、布局或交互设计；生成式 UI 仍要靠 CopilotKit、A2UI 或自己写。
- **版本生态仍在迁移**：1.0 规范很严，但多数集成包在 0.0.x，0.x/1.0 并存会持续一段时间；仓库 633 个开放 issue 也说明规范还在被拉扯。
- **对简单场景是净成本**：原文自己给的判据——「只是在一个框架里跑个聊天，用框架自带界面就够了」。
- **中断语义有陷阱**：省略 resume 条目不等于放弃、过期只能 abandoned 不能答复，这两条容易被实现方漏掉，需按消费者侧规则实现。
- **协议不保证 UI 安全**：state 是远端写入，应用必须先校验；把授权信息塞进 state 等于把凭据每轮往返一次。

## 相关页面

- [[agent-protocol-stack]] — MCP / A2A / AG-UI 的分层与边界
- [[agentic-application-architecture]] — 可暂停/可恢复/可观测的 Agent 架构框架
- [[langchain-agent-harness]] — LangGraph 侧编排
- [[aliyun-ai-agent-handbook]] — 中文企业视角的协议边界讨论
