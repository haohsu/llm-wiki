---
title: Paperclip
created: 2026-12-04
updated: 2026-12-04
type: entity
tags: [company, open-source, agent, platform, product, strategy]
sources: [raw/articles/paperclip-README-2026-12-04.md, raw/articles/paperclip-doc-PRODUCT-2026-12-04.md, raw/articles/paperclip-docs-adapters-overview-2026-12-04.md, raw/articles/paperclip-doc-runner-adr-2026-12-04.md, raw/articles/paperclip-github-metadata-2026-12-04.md, raw/articles/hindsight-integration-paperclip-2026-12-04.md]
---

# Paperclip

## 概述

Paperclip 是 Paperclip Labs 开源的**多 Agent 公司的控制面**。它不自称 Agent 框架，而是一套把多个异构编码 Agent 组织成「公司」并运营的系统：公司目标、组织架构、任务层级、预算、审批、审计、技能培训都在它这一层。

官方定位一句话：**"If OpenClaw is an _employee_, Paperclip is the _company_."** 另一句招聘广告式的产品原则：**"If it can receive a heartbeat, it's hired."**（只要能响应一次心跳，就能被雇佣）

界面看起来像任务管理器，底下是组织树、预算、治理、目标对齐与 Agent 协调。

## 关键数据（2026-12-04 实测）

| 指标 | 数据 |
| --- | --- |
| GitHub Stars | 119,236 |
| Forks | 19,871 |
| Open Issues | 6,948 |
| 创建时间 | 2026-03-02 |
| 最近推送 | 2026-12-04 |
| 主要语言 | TypeScript（Runner 含 Rust 进程） |
| License | MIT（© 2026 Paperclip Labs, Inc） |
| 官网 / 文档 | paperclip.ing / docs.paperclip.ing |
| npm | `paperclipai`，latest `2026.1202.0`（2026-12-03），另有 nightly / beta / canary 通道 |
| 仓库体量 | 约 576 MB，16,995 个文件（server 4,742 / packages 4,299 / ui 3,431 / tests 2,243 / doc 819） |
| 自述合并 PR | 2,700+ |

运行要求 Node.js 24.11+ / pnpm 9.15+；`npx paperclipai@latest onboard --yes` 一条命令起服务，默认内嵌 PostgreSQL，`pnpm dev` 在 `localhost:3100` 同时起 UI 与 API。

## 四根柱子（官方分栏）

| 柱子 | 面向 | 覆盖内容 |
| --- | --- | --- |
| Agentic Task Manager | 所有人 | 任务、审批与评审闸门、主动型 Agent 同事、可审计的 routine/工作流、用 diff/截图/测试验证产出 |
| Org Chart for Agents | 管理者 | 人机混合组织树、职责与委派、治理边界、按公司隔离的密钥、连接权限与责任人身份 |
| Agent Employee Training | 使能者 | Skill Studio 与全公司共享技能、评测与保存的测试运行、主动学习闭环、Agent 绩效评估、技能版本历史与回滚 |
| Agentic OS | IT / 平台 | 跨 provider 运行时（任意模型、任意 Agent）、沙箱与 MCP、SSO/GRC/RBAC 与成本控制、trace 与数据留存 |

注意第三根柱子：它把「训练 AI 员工」当成产品功能（技能、评测、绩效面谈），而不只是把 prompt 存进配置文件。

## 数据模型：公司是第一等对象

一个部署可托管多个公司（company），公司之间任务、Agent、权限、活动历史互相隔离。层级是：

```
Company（目标 + 员工 + 组织树 + 收支）
  └─ Project
      └─ Issue / Task（父子、阻塞依赖、单一指派人、评论、文档、附件、work product、review 交接）
          └─ Run（一次心跳执行：日志、用量、adapter 会话状态）
```

**目标血统是硬约束**：任何一件工作都必须沿父任务链回溯到公司顶层目标。官方给的解释链例子：

> 我在研究竞品投的 Facebook 广告（当前任务）→ 因为要给我们的软件做投放 → 因为要拉 100 个注册 → 因为这个星期要做到 2,000 营收 → 因为我们 3 个月要做到 100 万美元 MRR

Agent 由此能回答「我为什么在做这件事」，而不只是收到一个标题。

Agent 的构成三件套：**adapterType + adapterConfig**（怎么跑、身份与行为定义，格式由 adapter 决定，Paperclip 不规定）、**角色与汇报线**、**能力描述**（供其他 Agent 发现谁能帮什么）。

## 执行模型：心跳，而不是常驻进程

Agent 不为每个任务开一个常驻循环，而是**被唤醒**：有指派的工作、有追问消息、或按时钟/Routine 到点。新 Agent 默认**不开**定时心跳，只保留按需唤醒；定时心跳是可选配置。

一次心跳在服务端的动作序列：数据库唤醒队列（带合并 coalescing）→ 预算检查 → 解析工作区 → 注入密钥 → 加载技能 → 调 adapter 执行。执行侧的关键约束：

- **原子领取 + 执行锁**：单一指派人，防止两个并发 run 抢同一任务；
- **会话可续**：支持续跑的 adapter 会恢复上次会话，任务、评论、文档留在 Paperclip；
- **有界恢复**：失败按类型分类，能自动恢复的自动恢复，需要人的显式抛给看板，不做无界重试；
- **用量与成本落账**：每次 run 产生日志、usage 记录、adapter 会话状态。

Routine 覆盖周期性工作：cron / webhook / API 三种触发，带并发与补跑策略，每次执行生成一个可追踪的 issue 并唤醒对应 Agent。

## Adapter 层：12 个内置，Hermes 占两席

| Type Key | 运行方式 |
| --- | --- |
| `claude_local` / `codex_local` | 本地 CLI，可用原生 ACP 引擎 |
| `gemini_local` / `kimi_local` / `opencode_local` / `pi_local` | 本地 CLI（Gemini 标记 experimental） |
| `cursor` | Cursor 后台模式 |
| `hermes_local` | 在 Paperclip 主机上以子进程启动 `hermes` CLI |
| `hermes_gateway` | 调用已在运行的 Hermes HTTP/SSE API server（默认端口 8642） |
| `openclaw_gateway` | 连外部 OpenClaw gateway 端点 |
| `process` / `http` | 任意 shell 命令；向外部 Agent 发 webhook |
| `paperclip_runner` | 实验性，见下节 |

两种 Hermes adapter 的差别是「谁启动谁」：`hermes_local` 每次心跳由 Paperclip 拉起一个 hermes 进程；`hermes_gateway` 则把 Paperclip 当成调用方，打到常驻的 Hermes API server。两者对密钥的分工也不同 —— Hermes 侧用推理 provider key + `API_SERVER_KEY`（Paperclip→Hermes 认证），Paperclip 侧用申请后领取的 agent key（Hermes→Paperclip 认证），不能复用同一把。

**三个反馈粒度档位**（选择 adapter 的真正代价所在）：原生 ACP 引擎能给出逐事件的 JSONL 流（`acpx.session` / `acpx.status` / `acpx.text_delta` / `acpx.tool_call` / `acpx.result` / `acpx.error`），UI 可渲染成实时刷新的消息、思考、工具卡；CLI wrapper 只能解析各 CLI 自己打印的流式 JSON；`process` / `http` 只有裸 stdout。有 SDK 的编码 CLI 的观感差距就在这里，不在模型。

外部 adapter 是普通 npm 包，走 plugin 系统装载，无需改核心代码；凭证归属也由 adapter 决定（`codex_local` 是 host-owns-auth，把宿主机 `auth.json` 链进受管的 `CODEX_HOME`；`claude_local` 是 snapshot-owns-auth，API key 优先，否则回落到镜像里自带的登录态）。

## 控制面与执行面分离：Paperclip Runner

ADR（2026-08-24）把「执行」从服务进程里拆出来，避免控制面被 provider 会话的崩溃、重连、长任务拖下水：

```
Paperclip server ──PRP v1 over WebSocket(/api/runner/v1/connect/:runId)──> paperclip-runnerd ──> Codex / OpenCode / ACPX / Claude Managed / AWS AgentCore
```

值得记的几条设计取向：

- **runnerd 不能变成第二个控制面**：身份、策略、审批、预算、工作区、结果验收全留在服务端；runnerd 只负责进程监管、会话传输、本地 outbox 与诊断；
- **一次性 bootstrap ticket**：绑定 company/agent/issue/run/runner/session/turn/已验证产物，换取短期连接租约，原文不落库；runnerd 永远拿不到宽权限 API key；
- **JSON Schema 是协议权威**，TypeScript 与 Rust 用同一批 fixture 做确定性对拍；
- **语义动作 ID**：操作目录存在不等于有权限，服务端只投影「有生产实现且当前 actor 可见」的操作，输入校验与副作用由服务端执行后返回脱敏回执 —— runnerd 无法通过工具入参伪造身份；
- **run 结果只是不可信声明**，由服务端做状态裁决（native status arbitration），老 adapter 不参与这条路径；
- 上线方式克制：默认关闭的实例开关 + 显式选择 adapter + 合格 provider 白名单，三道闸。

## 治理与成本

- **预算多维切片**：公司 / Agent / 项目 / 目标 / issue / provider / 模型，各自可设阈值告警与硬停；原文明确「enforcement 依据已记录花费」，用量上报与在途工作会延迟停止 —— 预算不是实时租约，是事后闸门。
- **审批与评审闸门**：任务完成受配置的 review 阶段约束；董事会级审批管 hire（雇新 Agent）；连接动作可设 Allowed / Ask first / Off 三态。
- **配置即修订**：Agent 配置（含一份版本化 YAML 全量视图）存修订、可校验、可回滚，拒绝过期编辑。
- **密钥与身份**：公司级密钥 + 个人密钥值，加密存储，按 run 授权注入；共享连接执行时用**指挥这件事的真人**身份（responsible-user attribution），而不是一把共享 token。
- **活动即证据**：变更动作、心跳状态、成本事件、审批、评论、产出都落成持久活动记录，用于事后审计。

## 可移植的公司

公司可打包导出/导入：Agent、技能，可选项目、Routine、任务与附件；引用到的密钥值被剔除。对外还有一个独立规范 **Agent Companies**（`agentcompanies/v1`，agentcompanies.io），包结构是 `COMPANY.md` / `AGENTS.md` / `TEAM.md` / `PROJECT.md` + `skills/<slug>/SKILL.md`，frontmatter 里用 `reportsTo` 表达汇报线、`skills` 短名解析技能。也就是说「一个 AI 组织的定义」被做成了可 diff、可版本化的文本包 —— 与 [[agents-md]] 走的是同一条「配置进 Git」的路线，但对象从单个项目升级到整家公司。

原文对边界的交代挺直白：导出不携带密钥值，但**环境变量明文与本地路径可能残留**，分享前要自己复核；整实例级别的灾难恢复仍然只能靠备份，不能靠公司包。

## 仓库自身的形态

一个值得单独记的现象：Paperclip 是**用 Paperclip 开发 Paperclip** 的样子。

- `.agents/skills/` 里放了 40+ 份开发用技能，覆盖「创建 adapter」「创建连接器」「审 PR」「定位某个 run 为什么失败」「修慢查询」「写发布公告」「审计测试」等；
- `maps/` 目录存 feature-map 与 agent-access-map，是给 Agent 读的功能索引，不是给人读的文档；
- `doc/` 819 个文件，其中 `doc/plans/` 有 500+ 份带日期的实现计划（含 2026-10-25 一天内 20+ 份 sleep/recovery 审计）；
- `packages/` 把 adapter、db、mcp-server、runner、eval-kernel、skills-catalog、teams-catalog、plugins 都拆成独立包。

这套结构说明它不是「写完再开源」，而是把内部工程流程（计划 → 审计 → 验证）一并留在仓库里。

## 生态位

| 对比对象 | 差异 |
| --- | --- |
| [[multica]] | Multica 把 Agent 当**队友**塞进既有 Issue 流；Paperclip 把**公司**当对象，Agent 是可替换的员工，组织、预算、审批是第一等公民 |
| [[craft-agents-oss]] | 后者偏个体多任务与文档中心化；Paperclip 的单位是组织与目标血统 |
| [[aliyun-ai-agent-handbook|Agentic OS 理论]] | 理论给出「不持有任务语义的系统层」抽象；Paperclip 是这一抽象目前最完整的开源实例，但把治理留在应用层而非 OS 层 |
| Harness 框架（[[harness-engineering]]） | Paperclip 明确「不告诉你怎么造 Agent」，只规定怎么运营一家由 Agent 组成的公司 —— 这与 Harness 决定模型看到什么的职责正交 |
| [[hindsight]] | 记忆层的对口实现：官方维护 `hindsight-paperclip` 插件，按 company+agent 建 bank，补上 Roadmap 里 🟡 的「Memory / Knowledge」 |
| 直接用 Asana / Linear 接 Agent | 官方承认差异在工程细节：谁抢到了任务、会话怎么续、成本怎么盯、治理怎么落地 |

## 与「九类管理对象」的对照

[[agentic-os]] 从企业规模化运营的角度归纳了九类必须被系统层管理的东西。用它们逐条卡 Paperclip，能看出这个实现补了哪些、缺了哪些：

| 对象 | Paperclip 的对应物 | 判定 |
| --- | --- | --- |
| Agent 身份 | Agent 记录 + agent API key + 短期 run JWT + 责任人归因 | ✅ 明确 |
| Run | heartbeat run，带日志、usage、adapter 会话状态与终态裁决 | ✅ 明确 |
| Session | adapter 各自的会话状态，支持续跑；跨 adapter 不统一 | △ 取决于 adapter |
| Workspace | project workspace / execution workspace（git worktree、operator 分支）、沙箱、runtime 服务 | ✅ 明确 |
| Skill | Skill Studio、共享技能、版本历史与还原、按项目/仓库挂载 | ✅ 且产品化 |
| Tool / MCP 端点 | connections + MCP Tool Gateway，三态动作权限 | ✅ 明确 |
| Budget Lease | 多维预算策略 + 阈值 + 硬停 | △ 事后按已记录花费执行，不是预扣租约 |
| Policy | 审批阶段、RBAC、low-trust presets、公司边界 | △ 应用层强制，非 OS 层 |
| Evidence | 活动日志、run 日志、artifacts、评审回执 | △ 未显式区分「计划中 / 已发出 / 已确认」三态 |

结论：Paperclip 强在**身份、Run、Workspace、Skill、Tool**这五类 —— 正好是「公司要雇人、派活、给工具」的最小集合；弱在**预算与时序证据**，这恰好是 [[agentic-os]] 强调「必须由被约束方之外执行、必须独立于执行方采信」的两条判据。

## 局限与风险

- **极快的增长 + 极老的欠账**：9 个月 119k stars，同时 6,948 个 open issue。README 的 FAQ 里有一条自问「这个项目是维护的还是就是 slop？」，用「合并了 2,700+ PR」来作答 —— 这个问答本身说明 AI 生成代码仓库的信任成本已经高到需要写进 README。
- **大量实验特性**：Cases、Agent Chat、聊天连接器（Slack/Discord/Telegram/AgentMail）、Runner 都是标黄或默认关闭的状态；文档与 UI 面在持续漂移。
- **文档即内部过程**：`doc/plans/` 500+ 份 dated 计划既是透明度，也是实现路径反复调整的证据；照着旧文档操作容易踩到已改名的接口。
- **遥测默认开启**：匿名用量默认上报，需 `PAPERCLIP_TELEMETRY_DISABLED=1`、`DO_NOT_TRACK=1` 或配置项显式关闭。
- **自托管默认信任本机**：首次安装走 trusted loopback 模式（无鉴权），对外暴露必须显式切 `--bind lan` / `tailnet` 或上 Docker + 鉴权；这一层配错就是把 Agent 控制台裸露在网络上。
- **非编码工作的观感差距**：研究与运营类 Agent 通常落 `process` / `http`，只有裸 stdout，与编码 CLI 的 ACP 实时流不是一个层级。
- **商业模式**：MIT + Cloud 等待名单 = 典型 open-core；核心自托管免费，托管与规模化治理是付费方向。

## 相关页面

- [[agentic-os]] — 理论侧：Agentic OS 的九类管理对象与三条下沉判据，本页做了逐条对照
- [[agentic-application-architecture]] — Paperclip 落在「Agentic Application」的六大判定特征上，是完整实现的参考样本
- [[harness-engineering]] — Paperclip 明确定位在 Harness 之上：它管理组织，不管模型看到什么
- [[agent-protocol-stack]] — Adapter 与 MCP Tool Gateway 是 Agent↔工具那一层的落地
- [[multica]] — 同为「Agent 团队」产品，但抽象层级不同（队友 vs 公司）
- [[agents-md]] — Agent Companies 包里的 `AGENTS.md` 与项目级 AGENTS.md 同源
- [[agent-evaluation-data-flywheel]] — Skill Studio 的评测、保存输入、绩效评估对应飞轮里的黄金集与 Badcase 环节
- [[hermes-web-ui]] — Hermes 在本项目里既是 adapter（`hermes_local` / `hermes_gateway`）也是被编排对象
- [[hindsight]] — 第三方记忆插件，演示 Paperclip 插件系统怎么给 Agent 加长期记忆

## 来源

- `raw/articles/paperclip-README-2026-12-04.md` — 仓库 README 全文（四柱子、12 个 adapter、系统清单、Roadmap、Telemetry、Quickstart）
- `raw/articles/paperclip-doc-PRODUCT-2026-12-04.md` — `doc/PRODUCT.md` 全文（公司/Agent/任务模型、心跳类型、Cases、Routine 责任归属）
- `raw/articles/paperclip-docs-adapters-overview-2026-12-04.md` — `docs/adapters/overview.md` 全文（类型键、凭证归属、反馈粒度三档、UI parser 契约）
- `raw/articles/paperclip-doc-runner-adr-2026-12-04.md` — `doc/architecture/paperclip-runner.md` ADR（PRP v1、信任边界、幂等与恢复、语义动作）
- `raw/articles/paperclip-github-metadata-2026-12-04.md` — api.github.com / npm registry / git tree 实测快照
