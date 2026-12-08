---
source_url: https://github.com/psylch/media-master
repo: psylch/media-master
capture: metadata-snapshot
title: psylch/media-master — 实测元数据快照
ingested: 2026-12-08
sha256: 0ba330b970e04755f92af36de94cd46f38de6c2d95a37796b576d649217e6c85
---

# 实测元数据快照：psylch/media-master（含三个子模块）

api.github.com 未受限流，元数据全部来自官方 API；目录树统计来自 /git/trees/<branch>?recursive=1（truncated=false），由本地脚本聚合。
取数时间 2026-12-08（CST）。

## 主仓元数据（api.github.com，实测）
| 字段 | 值 |
|---|---|
| stars | 6 |
| forks | 1 |
| open_issues_count | 0 |
| subscribers（watch） | 0 |
| language | Python |
| license | MIT |
| default_branch | master |
| created_at | 2026-02-20T04:45:42Z |
| pushed_at | 2026-02-25T23:19:49Z（ungh.cc） / updated_at 2026-11-15 |
| topics | claude-code, skill |

## 仓库页可见项（github.com 页面，实测）
- 12 commits；2 contributors（psylch、claude）；1 branch；0 tags；无 releases。
- 语言构成：Python 95.3% / Shell 4.7%。

## 目录树聚合（git tree，52 个 blob，正文合计约 233,758 bytes）
| 顶层路径 | 文件数 |
|---|---|
| skills | 44 |
| .claude-plugin | 2 |
| README.md / README.zh.md / LICENSE / sync.sh / .gitignore / .gitmodules | 各 1 |

- 全仓 .md 文件 8 个（README.md、README.zh.md 及 skills/ 下若干）。
- git tree 中 3 个 type=commit 条目（子模块）：hifi-download-skill@3dd1889、quark-download-skill@cce4065、zlib-download-skill@561aefc。
- .gitmodules 用 SSH 形式 URL（git@github.com:psylch/<name>.git）。

## 三个子模块仓（api.github.com，实测）
| 仓库 | stars | forks | license | language | size | default_branch |
|---|---|---|---|---|---|---|
| psylch/hifi-download-skill | 2 | 0 | MIT | Python | 79 KB | master |
| psylch/quark-download-skill | 12 | 1 | MIT | Python | 31 KB | master |
| psylch/zlib-download-skill | 13 | 5 | MIT | Python | 35 KB | main |

## 口径差异
- 三个被捆绑的独立技能仓（2 / 12 / 13 stars）都比总仓 media-master（6 stars）活跃或更受关注 —— 「打包仓」并非流量入口。
- 主仓最后一次 push 为 2026-02-25，此后 9 个多月无提交；README 未标注状态。
