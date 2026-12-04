---
source_url: https://ungh.cc/repos/hindsightai/hindsight
ingested: 2026-12-04
capture: metadata-snapshot
note: api.github.com 本轮触发未认证限流（60/h），改用 ungh.dev 只读代理 + GitHub 仓库页 HTML + PyPI JSON + git tree 统计交叉取数
sha256: 9f32ec02c5ed128d71cb00330b608a2866c7e229fd12cf6e6960227d32634d3e
---
# Hindsight 实测元数据快照（2026-12-04）

## 仓库（ungh.dev 代理，等价于 /repos 接口字段）

| 字段 | 值 |
| --- | --- |
| full_name | hindsightai/hindsight |
| description | Hindsight: Agent Memory That Learns |
| repo id | 1086419061 |
| createdAt | 2025-10-30T11:49:48Z |
| pushedAt | 2026-12-03T12:24:37Z |
| stars | 64,602 |
| forks | 7,448 |
| watchers | 122 |
| default_branch | main |

## 仓库页 HTML（同日）

| 字段 | 值 |
| --- | --- |
| Topics | agentic-ai, agents, ai-memory, memory |
| License | MIT |
| Contributors | 294 |
| Releases | 80（最新 v1.3.1，2026-12-02） |
| Commits | 4,473 |
| Languages | Python 69.6% / TypeScript 16.9% / MDX 9.4% / Rust 1.6% / Shell 1.0% / JavaScript 0.6% / Other 0.9% |
| Stars / Forks（页面口径） | 64.7k / 7.5k（与 API 48 小时内的差异属正常漂移） |
| 官网 | https://hindsight.ai/oss（原 vectorize.io，2026 年品牌改为 Hindsight AI） |

## PyPI

| 包 | 最新版 | 发布数 | 备注 |
| --- | --- | --- | --- |
| `hindsight-api` | 1.3.1 | 86 | requires_python >=3.11 |
| `hindsight-client` | 1.3.1 | 85 | 客户端与 API 版本同步 |

## git tree 统计（main）

文件总数 5,651（ungh files 接口，非 truncated）。顶层目录文件数：

| 目录 | 文件数 | 说明 |
| --- | --- | --- |
| hindsight-docs/ | 1,506 | Docusaurus 文档站（blog / docs / docs-integrations / guides / plugins） |
| hindsight-api-slim/ | 1,202 | 服务端主体（`hindsight_api/` + tests） |
| hindsight-integrations/ | 1,061 | 48 个集成子目录 + 发布脚本 |
| hindsight-clients/ | 680 | Python / Node / Go / CLI 客户端 |
| hindsight-control-plane/ | 374 | Web 控制台（TS） |
| skills/ | 171 | Agent 技能：hindsight-docs、hindsight-architect、hindsight-cloud + changelog 引用 |
| hindsight-system-tests/ | 155 | 系统测试 |
| hindsight-system-evals/ | 99 | 系统评测（含 hermes / coding_agents / consolidation 套件） |
| hindsight-dev/ | 71 | 开发用工具与基准数据集 |
| hindsight-embed/ | 67 | 嵌入式运行时（pg0 + 守护进程） |
| hindsight-cli/ | 43 | CLI |
| docker/ + helm/ | 68 | 部署清单 |
| hindsight-extensions/ | 22 | 扩展点实现 |

根目录另有 `AGENTS.md`、`CLAUDE.md`、`pyproject.toml`、`uv.lock`、`package.json`、`vercel.json`、`.cursor-plugin/`、`.claude/skills/`。

### 集成子目录（48）

ag2, agent-framework, agent-plugin, agentcore, agno, ai-sdk, aider, autogen, chat, claude-agent-sdk, cloudflare-oauth-proxy, coding-agents, composio, continue, crewai, cursor, devin-desktop, dify, eliza, eve, flowise, gemini-spark, github-copilot, google-adk, grok-bot, haystack, **hermes**, langgraph, litellm, llamaindex, meta-muse, n8n, nemoclaw, obsidian, omo, openai-agents, openclaw, openhands, **paperclip**, pipecat, pydantic-ai, roo-code, smolagents, strands, superagent, vapi, zapier, zed

### 相关模型（HuggingFace，见 README）

| 模型 | 用途 | 体量 | License |
| --- | --- | --- | --- |
| `hindsight-ai/hs-decide-1-flash` | 决策模型（recall / consolidation / reflect / pages 里的小判断） | 0.8B | Apache 2.0 |
| `hindsight-ai/hs-rerank-1` | 重排序 | 114M | MIT |
| `hindsight-ai/hs-embed-1` | 嵌入（384 维） | 112M | MIT |
