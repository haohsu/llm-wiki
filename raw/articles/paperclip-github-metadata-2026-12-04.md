---
source_url: https://api.github.com/repos/paperclipai/paperclip
ingested: 2026-12-04
capture: metadata-snapshot
note: api.github.com 实测快照（2026-12-04）+ npm registry + git tree 统计，非全文镜像
sha256: c0917b694df4cf0330309bff48096148a2352b152799e73616a74de14138e258
---
# Paperclip 实测元数据快照（2026-12-04）

## GitHub API：/repos/paperclipai/paperclip

| 字段 | 值 |
| --- | --- |
| full_name | paperclipai/paperclip |
| description | The open-source app everyone uses to manage agents at work |
| homepage | https://paperclip.ing |
| language | TypeScript |
| license | MIT |
| created_at | 2026-03-02T15:01:51Z |
| pushed_at | 2026-12-04T00:57:53Z |
| stargazers_count | 119,236 |
| forks_count | 19,871 |
| open_issues_count | 6,948 |
| subscribers_count | 528 |
| size | 590,156 KB（约 576 MB） |
| default_branch | master |
| archived | false |
| topics | acpx, agent-orchestration, agent-skills, agentic-ai, ai-agents, ai-engineering, ai-governance, ai-tools, autonomous-agents, claude, claude-code, claude-skills, codex, hermes, llm, mcp, multi-agent, openclaw, project-management, workflow-automation |

## npm registry：paperclipai

| 字段 | 值 |
| --- | --- |
| dist-tags.latest | 2026.1202.0（发布 2026-12-03T00:15:31Z） |
| dist-tags.beta | 2026.1203.0-beta.0 |
| dist-tags.nightly | 2026.1203.0-nightly.0 |
| dist-tags.canary | 2026.1204.0-canary.885200 |
| maintainers | dotta |

版本号形如 `YYYY.MMDD.N`，同时存在 nightly / beta / canary 三条预发布通道，说明按天滚动发布。

## git tree 统计（master, recursive, truncated=false）

blob 总数 16,995。顶层目录文件数：

| 目录 | 文件数 | 说明 |
| --- | --- | --- |
| server/ | 4,742 | 控制面服务端 |
| packages/ | 4,299 | 工作区包 |
| ui/ | 3,431 | React 前端 |
| tests/ | 2,243 | 测试 |
| doc/ | 819 | 内部文档（含 500+ 份 dated plans） |
| scripts/ | 497 | 脚本 |
| cli/ | 191 | `paperclipai` CLI |
| .agents/ | 172 | 40+ 份开发用 Agent 技能 |
| docs/ | 148 | 对外文档源 |
| maps/ | 74 | feature-map / agent-access-map |
| releases/ + skills-releases/ | 56 | 发布产物索引 |

### packages/ 子包

adapter-utils、adapters、db、google-sheets-mcp-server、kv-demo-mcp-server、mcp-server、paperclip-eval-kernel、paperclip-runner、plugins、shared、skills-catalog、tailscale-https-broker、teams-catalog

### doc/ 关键文件（节选）

AGENT-LIFECYCLE.md、AGENT-IDENTITY.md、AGENT-ARTIFACTS.md、CHANNELS-AND-QUEUES.md、DEPLOYMENT-MODES.md、DOCKER.md、GOAL.md、HERMES_GATEWAY_ONBOARDING.md、HERMES_GATEWAY_SMOKE.md、INSTALLING.md、MCP-ACCESS-GOVERNANCE.md、OPENCLAW_ONBOARDING.md、PRODUCT.md、TASK-WATCHDOG.md、TASKS.md、heartbeat-internals.md、harness-availability.md、prompt-injection-prevention.md、public-mcp.md、skill-package-storage.md、skills-and-teams-catalog.md、architecture/paperclip-runner.md、spec/{agent-runs,agents-runtime,invite-flow,ui}.md、connections/（60+ 份连接器文档：GITHUB/SLACK/GOOGLE-WORKSPACE/AWS/DAYTONA/RAILWAY/VERCEL/SUPABASE/SENTRY/POSTHOG/BROWSER-USE/…）

## 其他核查

- README 自述：累计合并 PR 2,700+；运行要求 Node.js 24.11+ / pnpm 9.15+；默认嵌入 PostgreSQL；`pnpm dev` 起 UI+API 于 `localhost:3100`。
- 快速开始：`npx paperclipai@latest onboard --yes`；隔离试用 `npx paperclipai test-drive`。
- 品牌与主体：Paperclip Labs, Inc（LICENSE 2026），官网 paperclip.ing，文档 docs.paperclip.ing，Cloud 等待名单。
- README 含 "Security posture verified by Superagent" 徽章、Discord、X (@papercliping)、awesome-paperclip 社区插件列表。
