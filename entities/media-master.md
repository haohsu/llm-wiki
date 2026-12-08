---
title: media-master
created: 2026-12-08
updated: 2026-12-08
type: entity
tags: [open-source, agent, tool]
sources: [raw/articles/media-master-readme-2026-12-08.md, raw/articles/media-master-readme-zh-2026-12-08.md, raw/articles/media-master-metadata-2026-12-08.md]
---

# media-master

## 概述

面向 Claude Code 的「一站式媒体获取工具箱」：用 **git submodule** 把三个各自独立的下载技能捆成一次安装——音乐（Hi-Res）、网盘资源、电子书。它自己不写技能逻辑，只做打包与同步。

- 仓库：<https://github.com/psylch/media-master>（默认分支 `master`）
- 作者：psylch —— 也是 [[better-lark-skill]]（19 个 lark-* 技能合并成 1 个 CLI 技能）的作者
- 许可：MIT

## 关键数据（截至 2026-12-08 实测）

| 项 | 值 |
|---|---|
| stars / forks / watchers | 6 / 1 / 0 |
| open issues | 0 |
| 创建 / 最近 push | 2026-02-20 / 2026-02-25（此后 9 个多月无提交） |
| commits / contributors | 12 / 2（psylch 与 claude 机器人） |
| 语言构成 | Python 95.3% / Shell 4.7% |
| 仓库体量 | 52 个文件、正文约 234 KB、8 个 .md |
| tags / releases | 0 / 无 |

**一个反直觉的事实**：三个被捆绑的子技能仓各自都比总仓热——`zlib-download-skill` ★13（fork 5）、`quark-download-skill` ★12（fork 1）、`hifi-download-skill` ★2，而 `media-master` 只有 ★6。打包仓不是流量入口，用户是按单技能安装的。

## 三个技能

| 技能 | 做什么 | 依赖的外部服务 | 子模块仓（实测） |
|---|---|---|---|
| `hifi-download` | 音乐发现 + 无损（Hi-Res FLAC）下载 | Spotify、Last.fm、Qobuz、TIDAL | `psylch/hifi-download-skill` ★2，MIT，79 KB |
| `quark-download` | 网盘资源搜索、校验、保存 | PanSou 盘搜 API + 本地夸克（Quark）桌面 APP | `psylch/quark-download-skill` ★12，MIT，31 KB |
| `zlib-download` | 书籍搜索与下载 | Z-Library、Anna's Archive | `psylch/zlib-download-skill` ★13，MIT，35 KB |

触发靠自然语言，中英文都行：`find music like Radiohead` / `下载 Hi-Res FLAC 专辑`、`搜资源 星际穿越` / `帮我找片 4K`、`find book "Deep Learning"` / `搜书 三体`。安装后需重启 Claude Code。

## 机制：submodule 打包 + rsync 同步

```
media-master/
├── hifi-download-skill/    @3dd1889  → psylch/hifi-download-skill
├── quark-download-skill/   @cce4065  → psylch/quark-download-skill
├── zlib-download-skill/    @561aefc  → psylch/zlib-download-skill
└── skills/                 → 指向子模块技能的 symlink（git tree 里 44 个文件）
```

- 三个子模块在 git tree 里是 `type=commit` 条目，`.gitmodules` 用的是 **SSH 形式 URL**（`git@github.com:psylch/*.git`）——没配 key 的环境 clone 子模块会失败。
- `sync.sh` 用 `rsync` 带排除项（`.venv`、`__pycache__`、`.env`）从子模块仓同步到主仓，commit 说明写明**是为了防止把多 GB 的 venv 拷进 `skills/`**。
- 每个技能可单独安装，不必整包：
  `npx skills add psylch/hifi-download-skill -g -y`（另两个同理）；整包走 `npx skills add psylch/media-master -g -y`，或 Claude Code 插件市场 `/plugin marketplace add psylch/media-master` + `/plugin install media-master@psylch-media-master`。

## 凭证与安全（最后一次提交专门做这件事）

最后一次提交「Harden setup flow integrity (5.6) for all 3 skills」把三个技能的凭证流程统一收紧，可读到的具体动作：

- **`hifi-download`**：删掉 `--qobuz-password` 命令行参数（改用 `getpass`，避免密码进 shell 历史）；把凭证路径统一到 `.env`（6 个文件改动）；对 Last.fm / Spotify / Qobuz 增加实时校验；修掉 `status.py` 在只读检查时偷偷改配置的问题；`verify_setup.py` 增加 TIDAL token 自动刷新。
- **`quark-download`**：加技能级 `.gitignore`；删掉冗余的 `check` 子命令（只留 `preflight`）；保存前先探测夸克 APP 是否可用；补上会话中断后的恢复指引。
- **`zlib-download`**：加覆盖 `.env` 与 `config.json` 的技能级 `.gitignore`；从 `config set` 删除凭证类命令行参数（只保留单一规范路径）；`.env` 覆盖保护；Check-Fix 表补「token 过期」一行。

三个技能都带「Check-Fix 表」（现象 → 修复命令）与 setup 校验脚本，这是这套技能里工程上比较扎实的部分。

## 生态位与对照

| 判据 | 本实现 | 同类对照 |
|---|---|---|
| 打包方式 | git submodule（3 个独立仓） | [[better-lark-skill]] 是「19 合一」的单一仓模块化技能；[[ai-launchpad-marketplace]] 是插件市场（5 个插件） |
| 分发渠道 | skills.sh（`npx skills add`）+ Claude Code 插件市场 | 与 [[claude-code-skills]] 记录的路径一致 |
| 内容域 | 媒体资源获取（音乐 / 网盘 / 电子书） | 生态内多数技能做「生成」（图、文、视频），做「获取」的很少 |
| 依赖形态 | 重度依赖**外部账号 + 本地桌面 APP + 第三方 API** | 多数技能是纯本地脚本，无外部状态 |
| 维护状态 | 停更 9 个多月 | 同类活跃技能多为周更 |

**独立判断**：它值得入库的理由不是热度（★6，且已停更），而是两点：① **submodule 打包 + rsync 同步 + symlink 暴露**是一套少见的技能分发形态，和同作者的 `better-lark-skill`（合仓模块化）正好是「多仓捆绑 vs 一仓合并」两条路；② 它的 setup 硬化提交（`getpass` 替代命令行密码、单一 `.env` 路径、`.gitignore` 覆盖凭证、只读检查不产生副作用）是技能类项目里少见的、可直接照抄的凭证处理范式。

## 局限与风险

- **法律与合规风险是首要问题**：`zlib-download` 面向 Z-Library / Anna's Archive，`quark-download` 面向网盘资源搜索（PanSou）——都在盗版内容分发的灰区；`hifi-download` 从 Qobuz / TIDAL 拉 Hi-Res FLAC 绕过其订阅与授权体系。README 对此只字未提，也没有任何使用边界声明。
- **停更**：最后一次 push 是 2026-02-25，之后无提交、无 issue、无 release；依赖的外部站点（Z-Library 镜像、PanSou 实例）与桌面 APP（夸克）的接口都可能已经漂移。
- **SSH 子模块**：`.gitmodules` 用 `git@github.com:`，无 SSH key 的机器 `git clone --recursive` 直接失败。
- **外部单点依赖**：`quark-download` 依赖本地夸克桌面 APP 与第三方 PanSou API，二者任一不可用即技能失效；这类依赖无法在 CI 里验证。
- **凭证集中**：三个技能都把凭证收敛到 `.env`，路径统一是好事，但也意味着单个 `.env` 泄露等于三个服务的账号同时暴露。
- **体量小、文档薄**：主仓只有 8 个 .md，没有 LICENSE 之外的法律文本，没有架构文档，`skills/` 目录的 44 个文件是同步产物而非独立设计。

## 相关页面

- [[claude-code-skills]] — 所属技能生态总览（本页是「submodule 捆绑」这一分发形态的实例）
- [[better-lark-skill]] — 同作者作品，另一种打包思路（19 技能合并为 1）
- [[baoyu-skills]] — 生态内另一类技能集合（内容生成方向），可对比「获取型」与「生成型」技能的差异

## 来源

- `raw/articles/media-master-readme-2026-12-08.md`（README 逐字镜像）
- `raw/articles/media-master-readme-zh-2026-12-08.md`（README.zh.md 逐字镜像）
- `raw/articles/media-master-metadata-2026-12-08.md`（实测元数据快照：主仓 + 三个子模块仓）
