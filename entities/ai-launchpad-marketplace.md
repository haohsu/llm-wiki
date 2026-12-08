---
title: ai-launchpad-marketplace
created: 2026-12-08
updated: 2026-12-08
type: entity
tags: [open-source, agent, tool, product]
sources: [raw/articles/ai-launchpad-marketplace-readme-2026-12-08.md, raw/articles/ai-launchpad-marketplace-conventions-2026-12-08.md, raw/articles/ai-launchpad-marketplace-elle-readme-2026-12-08.md, raw/articles/ai-launchpad-marketplace-metadata-2026-12-08.md]
---

# ai-launchpad-marketplace

## 概述

Kennen Liao（YouTube 频道 The AI Launchpad）维护的 Claude Code **第三方 plugin marketplace**：一个仓库同时是「插件市场」和「若干插件的宿主」。用 `/plugin marketplace add https://github.com/kenneth-liao/ai-launchpad-marketplace.git` 注册，之后在 `/plugin` 里交互式浏览安装。

- 仓库：<https://github.com/kenneth-liao/ai-launchpad-marketplace>
- 依赖：Claude Code + [uv](https://docs.astral.sh/uv/)（用于其中的 MCP server 与 CLI 工具）
- 许可：**仓库内没有 LICENSE 文件**（GitHub API 的 `license` 字段为 `null`）

## 关键数据（截至 2026-12-08 实测）

| 项 | 值 |
|---|---|
| stars / forks / watchers | 129 / 31 / 5 |
| open issues | 0 |
| 创建 / 最近 push | 2025-11-20 / 2026-10-30 |
| commits / contributors | 292 / 2（kenneth-liao 与 claude 机器人） |
| tags / releases | 0 / 无 |
| 语言构成 | Python 85% / HTML 7.3% / Shell 3% / PowerShell 2.5% / JavaScript 2.2% |
| 仓库体量 | 160 个文件、正文约 1.3 MB、107 个 .md |

> README 自述与实测一致，但**插件数有历史落差**：README 列 5 个插件，而仓内一条重构 commit 的说明写着「把 7 个内容插件合并进 `creator-stack`、Skillforge 退役」，插件总数由 12 降到 5。README 不含这段历史。

## 五个插件

| 插件 | 定位 |
|---|---|
| `personal-assistant`（Elle） | 带持久记忆的个人助理：学习偏好、跟踪项目、记住关键人物；v2 改为原生上下文投递 + 主动触发器 + 压缩韧性 + 自审计 |
| `creator-stack` | 内容创作全家桶：写作、内容策略、视觉设计、AI 图像生成、品牌、YouTube、Substack；**含 21 个技能、2 个 agent**，仓内 65 个文件 |
| `plugin-tools` | 维护 Claude Code 插件本身的开发工具（升级技能、审计结构、对齐平台能力）；v1.4.0 时把自研 `test-skill` 归档，理由是评测后不如 Anthropic 官方 `skill-creator` |
| `agent-teams` | agent 团队会话的查看与分析 |
| `scheduler` | 跨平台计划任务：重复的技能 / prompt / 脚本（`launchctl` / `systemctl` / `schtasks` 三种后端） |

## 分发方式（一个易被忽略的默认值）

第三方 marketplace **默认不自动更新**。要收新插件与更新，得手动 `/plugin` → Marketplaces → 选中本市场 → Enable auto-update；或手动 `/plugin marketplace update ai-launchpad-marketplace`。这一点 README 专门用一节强调。

## `CONVENTIONS.md`：把插件规范写成仓库内文档

这个仓库的额外价值不在插件本身，而在它把「插件该怎么组织」写成了 `CONVENTIONS.md`（Skillforge 插件退役后，规范留在仓根）：

- **两类插件**：Domain bundle（技能彼此依赖、互相调用 → 合成一个，如 `creator-stack`）vs Standalone（自洽、无跨插件依赖）。新建插件的判据只有一条：新技能对既有插件零运行期依赖，且用户会想单独用它。
- **三类技能，必须唯一归类**：Task（做一件事并产出）/ Orchestrator（只排序任务技能，**永不生产内容**）/ Knowledge-Personality（影响别的技能输出，如品牌与语气）。判据按序问：「定义品牌/语气？→ 第二类；做一件事并产出？→ Task；排序多个任务技能？→ Orchestrator」；若「既是 Task 又是 Orchestrator」就拆开。
- **两个 hook 约定**：面向用户的书面产出必须调 `creator-stack:voice`（数据输出、系统配置、纯视觉技能跳过）；品牌资产必须调 `creator-stack:brand-guidelines`。
- **`SKILL.md` 不得超过 500 行**，超出部分移到 `references/`；扁平目录 `skills/[name]/`，子目录里不得再放 `SKILL.md`。调用统一写 `plugin:skill`。

## Elle 的持久记忆机制（最值得抄的一处）

`personal-assistant` v2 把「持久记忆」从每轮注入改成**原生上下文投递**：

```
会话开始
 ├─ Claude Code 原生加载 ~/.claude/rules/elle-core.md（零 per-message 开销）
 │   （身份摘要、偏好、全部规则、在跑项目）
 ├─ SessionStart hook 触发
 │   └─ 检查 triggers.md 中 7 天内的事件；缺失则引导生成 elle-core.md
 └─ Elle 在需要时按需读全文（~/.claude/.context/core/）
```

配套四个 skill 形成自维护闭环：`sync-context`（从源文件重生成 `elle-core.md`）、`context-health`（审计陈旧/膨胀/自相矛盾）、`retrospective`（捕获摩擦与纠正）、`evolve`（对照 Claude Code 新能力检查 Elle 架构）。v1→v2 提供 `migrate` 并声称保留 100% 个人数据。

## 生态位

| 维度 | 本仓库 | 对照 |
|---|---|---|
| 分发单位 | 市场（多插件） | [[baoyu-skills]] 是单仓库多技能集合，[[better-lark-skill]] 是「19 合一」的单一 CLI 技能 |
| 内容创作 | `creator-stack`（21 技能） | [[baoyu-skills]] 的内容技能矩阵更细（信息图 21 布局 × 17 风格、漫画 5 画风等） |
| 卖点 | **持久记忆的个人助理** + 插件工程规范 | 多数同类仓库只卖技能本身 |
| 作者动机 | YouTube 频道导流（仓库即内容资产） | 与 baoyu-skills（[[jim-liu]]）类似的创作者驱动路线 |

## 与既有概念的对照（按 [[claude-code-skills]] 的三条安装路径判据）

| 判据 | 本实现 | 判定 |
|---|---|---|
| `npx skills add author/repo` | ✗ 未提供该路径，只走 `/plugin marketplace add` | △ 只覆盖一条渠道 |
| Claude Code Plugin Marketplace | ✅ `/plugin marketplace add` + `/plugin install` | ✅ |
| 独立安装单个 skill | △ 按插件粒度安装（5 个插件），不是按单技能 | △ |
| 技能格式同源（文件夹 + `SKILL.md`） | ✅ 且把格式约束写进 `CONVENTIONS.md`（500 行上限等） | ✅ 超出 |
| 自动更新 | ✗ 第三方市场默认关闭，需手动开 | △ 默认值反直觉 |

**独立判断**：按体量与更新频率（292 commits、最近 push 2026-10-30），这是一个**个人品牌驱动的第三方市场**，不是社区共建项目；它真正可迁移的产出是 `CONVENTIONS.md` 那套「插件/技能分类 + hook + 行数上限」的规范，以及 Elle 的「原生上下文投递 + 自审计」记忆写法——两者都可以脱离这个仓库单独抄走。

## 局限与风险

- **无许可证**：仓内没有 LICENSE，API `license` 为 `null`。默认版权保留，复用其技能正文存在授权不确定性。
- **单点维护**：2 个 contributor，其中一个是 `claude` 机器人；292 次提交集中在作者一人。0 open issues 更像「无人提问」而不是「无问题」。
- **插件粒度粗**：`creator-stack` 一个插件塞 21 个技能 + 2 个 agent，只想用其中一两个技能也得整包安装。
- **默认不自动更新**，而作者又在 README 里强调要手动开启——说明「装了却拿不到更新」是真实发生过的用户困惑。
- **依赖 uv**：MCP server 与 CLI 工具需要 uv 在场，纯 Claude Code 环境不一定满足。
- **仓库定位漂移**：`AGENTS.md` / `CLAUDE.md` 的 commit 说明要求 agent 去 `kenneth-liao/ai-launchpad-content`（业务规则、品牌、规范链接的「business home」）与 `ai-launchpad-business` 两处取信息——**非代码信息散落在同作者的其它仓库**，本仓库不是自足文档。

## 相关页面

- [[claude-code-skills]] — 所属技能/插件生态总览（本仓库是「市场」这一形态的实例）
- [[baoyu-skills]] — 同样由内容创作者维护的技能集合，可对比技能矩阵的细度
- [[better-lark-skill]] — 另一种打包思路：19 个技能合并为一个模块化 CLI 技能

## 来源

- `raw/articles/ai-launchpad-marketplace-readme-2026-12-08.md`（README 逐字镜像）
- `raw/articles/ai-launchpad-marketplace-conventions-2026-12-08.md`（`CONVENTIONS.md` 逐字镜像）
- `raw/articles/ai-launchpad-marketplace-elle-readme-2026-12-08.md`（`personal-assistant/README.md` 逐字镜像）
- `raw/articles/ai-launchpad-marketplace-metadata-2026-12-08.md`（实测元数据快照）
