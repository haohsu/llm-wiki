---
source_url: https://github.com/kenneth-liao/ai-launchpad-marketplace
repo: kenneth-liao/ai-launchpad-marketplace
capture: metadata-snapshot
title: kenneth-liao/ai-launchpad-marketplace — 实测元数据快照
ingested: 2026-12-08
sha256: ec5e4671f5b545135957ea9f10a5d753c3aa1f8656bfbe758dbbd106bf60ad39
---

# 实测元数据快照：kenneth-liao/ai-launchpad-marketplace

api.github.com 未受限流，元数据全部来自官方 API；目录树统计来自 /git/trees/<branch>?recursive=1（truncated=false），由本地脚本聚合。
取数时间 2026-12-08（CST）。

## 仓库元数据（api.github.com，实测）
| 字段 | 值 |
|---|---|
| stars | 129 |
| forks | 31 |
| open_issues_count | 0 |
| subscribers（watch） | 5 |
| language | Python |
| license（API 字段） | null（仓库无 LICENSE 文件） |
| size | 3,133 KB |
| default_branch | main |
| created_at | 2025-11-20T02:18:38Z |
| pushed_at | 2026-10-30T17:58:56Z |
| updated_at | 2026-12-04T07:03:09Z |
| topics | （空） |
| has_discussions / has_wiki | false / true |

## 仓库页可见项（github.com 页面，实测）
- 292 commits；2 contributors（kenneth-liao、claude）；0 tags；无 releases；1 branch。
- 语言构成：Python 85% / HTML 7.3% / Shell 3% / PowerShell 2.5% / JavaScript 2.2%。

## 目录树聚合（git tree，160 个 blob，正文合计约 1,295,170 bytes）
| 顶层路径 | 文件数 |
|---|---|
| creator-stack | 65 |
| personal-assistant | 36 |
| scheduler | 19 |
| .tests | 16 |
| agent-teams | 9 |
| plugin-tools | 9 |
| 其它（.claude-plugin、README.md、CLAUDE.md、AGENTS.md、CONVENTIONS.md、.gitignore） | 各 1 |

- 全仓 .md 文件 107 个，分布在 agent-teams / creator-stack / personal-assistant / plugin-tools / scheduler 与仓根。

## 口径差异
- README 列出 5 个插件；仓内一次重构 commit 的说明写明「把 7 个内容插件合并进 creator-stack、Skillforge 退役」，即插件数由 12 降到 5，README 与 commit 说明一致但 README 不含这段历史。
- 仓内无 LICENSE 文件（API 的 license 字段为 null），README 也未声明许可。
