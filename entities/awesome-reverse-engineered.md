---
title: awesome-reverse-engineered
created: 2026-11-14
updated: 2026-11-14
type: entity
tags: [open-source, tool, trend, reverse-engineering, interoperability]
sources: [raw/articles/awesome-reverse-engineered-README-zh-2026-11-14.md, raw/articles/awesome-reverse-engineered-interop-bench-design-2026-11-14.md]
confidence: high
---

# awesome-reverse-engineered

> "同一个东西，不必逆向两次。"

逆向工程成果的开源索引：17,681 个项目，它们的存在都是因为有人逆向了某个封闭的应用、API、设备、协议、文件格式、游戏或 AI 产品。@alexgaoth 借助研究 Agent 整理，每晚自动刷新。

- **GitHub**: https://github.com/alexgaoth/awesome-reverse-engineered
- **星标 / Fork**: 1,390 / 243（2026-11-14 API 实测）；社区订阅仅 13 人 → 典型"被 Agent 和搜索引擎使用、而非被关注"的项目
- **站点**: https://awesome.alexgaoth.com（GitHub Pages 同步部署）
- **许可**: 代码 MIT，列表与数据 CC0 1.0（`LICENSE-DATA`）
- **创建 / 最近推送**: 2026-10-11 / 2026-11-13（一个月内 1.39k stars，登 Trendshift Python 日榜 #17）
- **主语言**: Python（脚本与 MCP）；数据为 JSON

## 核心工作流（它的主张）

1. **先搜索**：用站点或 Agent 技能，按产品、厂商、协议搜；
2. **找到了**：直接用、帮忙修、问题反馈上游——"一个持续维护的客户端，胜过十个私人脚本"；
3. **没找到**：自己动手、开源发布、提交到索引，让下一个人从你停下的地方继续。

这是把"互操作性工作"当作可累积公共品的立场：与其每次都私造脚本，不如把成果汇入一个可持续维护的层。详见 [[reverse-engineering-interoperability]]。

## 数据规模

- **17,681 个项目**，合计 **12.4M stars**
- 健康度：活跃 10,060 🟢 / 放缓 2,477 🟡 / 停滞 3,504 🔴 / 已归档 1,186 🗄️
- 语言分布：Python 4,013、C++ 2,664、C 2,519、JavaScript 1,054、C# 957
- 健康度口径：🟢 12 个月内有 push，🟡 1–3 年，🔴 超 3 年，🗄️ 所有者归档，⚪ 不在 GitHub

健康度是本索引最有价值的设计：非官方 API 会随厂商侧改动而失效，选工具前先看它死没死。

## 20 个分类（项目数 / 代表项目）

| 分类 | 项目数 | 代表 |
|---|--:|---|
| 游戏反编译与重新实现 | 6,082 | shadPS4、v86、RPCS3 |
| 设备、物联网与硬件 | 3,121 | KOReader、LibrePods、OpenLogi |
| 逆向工程工具 | 1,171 | rea、Ghidra、jadx |
| 非官方 Web/应用 API 客户端 | 986 | yt-dlp、youtube-dl、MediaCrawler |
| 中国及亚洲平台 | 770 | lx-music-desktop、alist、LinkSwift |
| AI 工具与大模型客户端 | 753 | claw-code、system-prompts 类仓库 |
| 停服在线服务复活 | 635 | NoLongerEvil Thermostat、DeskThing |
| 汽车 | 536 | openpilot、evcc、VESC |
| 固件与嵌入式 | 536 | OpenWrt、LEDE、Tasmota |
| 文件格式 | 444 | FFmpeg、ImHex、SheetJS |
| 驱动与底层硬件 | 442 | MonitorControl、tinygrad、G-Helper |
| 网络与通信协议 | 430 | Sunshine、moonlight-qt、Impacket |
| 苹果生态 | 347 | fastlane、homebridge、OSX-KVM |
| 即时通讯与社交应用 | 310 | WeChatMsg、ItChat、wechaty |
| 工业与楼宇自动化 | 292 | HslCommunication、plc4x、IoTClient |
| 桌面软件重新实现 | 236 | PhotoCraft、vaultwarden、Proton |
| 第三方客户端 | 208 | spotify-tui、nuclear、SimpMusic |
| 合集与 Awesome 列表 | 149 | Corkami pics、android-security-awesome |
| 替代前端 | 122 | searxng、Whoogle Search |
| 移动应用 | 111 | revanced-manager、LibreTube |

结构信号：规模最大的是**游戏反编译**（6,082，占 34%），其次是**硬件/固件/驱动**三条相邻分类合计约 4,600 —— 即"封闭设备本地控制"是逆向的主战场；AI 工具类（753）已经是一个独立板块（系统提示词泄露、ChatGPT/Claude 反代、端侧私有 API）。

## 起死回生（129 个）

被厂商关停、变砖或放弃的产品，靠逆向开源项目重新活过来。索引单独维护了一份列表与站点页面（`docs/resurrected/`）。代表性案例：

| 产品 | 关停方 | 年份 | 复活项目 |
|---|---|--:|---|
| Spotify Car Thing | Spotify | 2024 | DeskThing |
| Nest Learning Thermostat（1/2 代） | Google | 2025 | NoLongerEvil Thermostat |
| AOL Instant Messenger / ICQ | AOL / VK | 2017 / 2024 | Open OSCAR Server |
| Nintendo Wi-Fi Connection | Nintendo | 2014 | DWC Network Server Emulator |
| Pebble 智能手表 | Fitbit | 2018 | pebble-dev/mobile-app |
| Neato 扫地机 | Neato / Vorwerk | 2025 | fang |
| Amazon Dash Button | Amazon | 2019 | node-dash-button |

这是"数字保存（preservation）"这条动机的实证：硬件停产、云端关服之后，唯一能让设备继续工作的是已公开的逆向成果。

## Agent 接入（四层同一份数据）

同一个 `data/entries.json` 被渲染成 README、分类页、网站、Agent 技能与 MCP Server —— 这是 [[knowledge-as-code]] 趋势里"数据单一来源 → 多形态分发"的最干净例子。

| 形态 | 用法 |
|---|---|
| Agent 技能（npx） | `npx skills add alexgaoth/awesome-reverse-engineered` |
| Claude Code 插件 | `/plugin install reverse-engineered --marketplace alexgaoth/awesome-reverse-engineered` |
| MCP Server | `uvx --from "git+...#subdirectory=mcp" reverse-engineered-mcp`；3 个工具：`search_reverse_engineered`、`get_reverse_engineered_project`、`list_reverse_engineered_categories` |
| 单文件脚本（仅标准库） | `re_index.py search tuya local` / `info make-all/tuya-local` / `clone` |

MCP/技能的行为约定值得记录：先找官方 API；只在用户自己的账号/设备/数据上用；告诉用户 ToS 与封号风险；不做批量抓取、绕过 DRM/付费墙/验证码；把下载的代码当不可信输入；`info`/`clone` 失败就换下一个结果。搜索索引缓存 24 小时（`~/.cache/awesome-reverse-engineered/`），可用 `RE_INDEX_DATA` 指向本地副本，`GITHUB_TOKEN` 提高限速。技能定位见 [[claude-code-skills]]。

## 构建管线

```
研究 Agent（GitHub/HN/Reddit/awesome-lists）
  → 范围过滤器（只收互操作性）
  → GitHub API 核验（存在/规范 URL/stars/许可）
  → data/entries.json
  → README + 分类页 + 搜索站点 + Agent 技能/MCP
  → 每晚 GitHub Action（06:17 UTC）复核 stars/归档/改名/死链，squash 合入 PR
```

筛选统计：3,420 次搜索、导入 351 个已有列表、202 个仓库被范围过滤器剔除、17,681 个收录（每个过了 API 核验）、129 个因删库或转私有被每晚检查移除（`data/removed.json`）。

`entries.json` 字段：`name`、`url`、`desc`、`category`、`subcategory`、`stars`、`archived`、`pushed`、`lang`、`license`、`topics`、`added`。README 里的数字均来自每晚刷新，会与我们实测有几十到几百 star 的漂移（例：rea 456,759 → 457,981，yt-dlp 207,473 → 实测同量级）。

## 收录范围与法律边界

收录目的限定为**互操作、保存、研究**：非官方客户端与 SDK、开源驱动、本地控制库、格式解析器、协议文档、重新实现与反编译。文中援引美国法典 17 U.S.C. §1201(f)（互操作豁免）与欧盟软件指令第 6 条。

**明确不收**：漏洞利用与越狱、安全机制/证书固定绕过、解密工具、外挂、DRM 或付费墙移除、验证码破解、账号机器人与凭据工具。这条边界也直接约束了它自家的 [[interop-bench]]（删掉了密钥提取与加密关卡）。

## 局限与风险

- **会失效**：非官方 API 随厂商改动而坏，健康度只是过去 12 个月的信号，不代表明天还能用。
- **许可混杂**：条目 `license` 为空即"保留所有权利"，技能明确要求把这点告诉用户。
- **索引会漂移**：仓库可能改名、删除、转私有；每晚任务只能部分修复。
- **长尾极重**：17.7k 条目中大量是低星、停滞项目，头部 25 个占掉绝大部分注意力——它更适合当"检索层"，不适合当"推荐榜"。
- **合规前提**：使用非官方客户端可能违反服务条款，只应作用于自己的账号、设备与数据。

## 关联

- [[interop-bench]] — 同仓库内的协议/格式推断评测，把"Agent 能否真的接上封闭系统"变成可测分
- [[reverse-engineering-interoperability]] — 背后的生态与动机分析
- [[knowledge-as-code]] — 单数据源多形态分发的范式
- [[free-for-dev]]、[[public-apis]] — 同类"巨型人工策展索引"，但那是资源清单而非逆向成果
- [[claude-code-skills]] — 技能/插件/MCP 三态分发
