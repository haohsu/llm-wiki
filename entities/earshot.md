---
title: earshot
author: Leonxlnx
created: 2026-11-29
updated: 2026-11-29
type: entity
tags: [open-source, tool, agent, api, audio, game, procedural]
sources: [raw/articles/wechat-gamedev-vfx-sfx-2026-11-29.md, raw/articles/earshot-README-2026-11-29.md]
confidence: high
---

# earshot

earshot 是给「听不见声音的编码 Agent」做音效的工具：Agent 用一句话描述想要的声音，earshot 从 **922 个声音设计（384 个族）** 里挑一个，用代码渲染出一个新版本并写成 wav/ogg/mp3；目录里没有的，用录制片段按文字搭出来（`earshot build`）。全程 CPU、无音频生成模型——所有声音都是合成出来的，仓库里没有一个音频文件。

- **GitHub**: https://github.com/Leonxlnx/earshot
- **试听站**: https://leonxlnx.github.io/earshot-site/（922 个声音在浏览器里全部能播）
- **语言**: Python 3.10+（CPU）| **许可证**: MIT（代码）；它渲染出的每个声音归渲染者所有，商用免署名
- **创建 / 最后推送**: 2026-10-15 / 2026-11-22 | **快照**: 6,012 stars / 433 forks
- **安装**: `pip install "earshot @ git+https://github.com/Leonxlnx/earshot"`（PyPI 上的 `earshot` 属于另一个项目）

## 三个能力面

| 能力 | 命令 | 说明 |
|------|------|------|
| 做声音 | `make` / `make --set ui\|game\|arcade\|film` | 一句话 → 选设计 → 渲染新 take；一次调用出整套产品音效 + `manifest.json`，可再打成 sprite（howler.js 格式的 map） |
| 补缺口 | `build`、`recipe` | 目录没有的声音：Agent 用文字点出「部件」（几百个蹄声、渐强、低沉的轰鸣打底），earshot 为每部件找录音、写成 JSON 配方、渲染、再**用自己的耳朵**（听感模型）评分与调参 |
| 听声音 | `describe` / `match` / `rank` / `find` / `realness` / `timeline` / `sheet` / `critique` | 描述一个文件、判断一段描述有多贴合（给出 z 与 strong/plausible/weak 结论）、在长录音里找最佳片段、判断「像录的还是像合成的」、给影片音轨逐秒记账、出带注释的图 |

目录构成：309 个设计**从 692 段公有领域录音学习**（脚步、门、开关、键盘、玻璃、水、动物、街屋厨房声），29 个界面声、45 个音高图形（默认马林巴）、43 个环境床、69 个电影/动效声、40 个鼓、24 个 8-bit 芯片声、83 个按物理发明、51 个真实乐器单音、3 个短音乐床、252 个存成代码的电影音效库。学习型设计不是「回放录音」，而是把录音存成数字（每 2 ms 的 56 个频段电平、每段的音调性、立体声像），再带新噪声与请求参数重新渲染——所以同一设计能出无限多 take，且每段录音都在 `CREDITS.md` 里署名。

## 与 Agent 的接法

- **CLI**：`earshot make "a soft success sound" -o success.wav`；一行结果给出选中设计、时长、峰值位置、响度、是否无缝循环、体检结论与「决定这次选择的词」。
- **MCP server**：20 个工具（make/make_set/sounds/build/measure/describe/match/rank/find/compare/ab/realness/timeline/sheet/critique/doctor/llm_critique/sfx_list/sfx_render/kit_render）；模型首次听感调用时加载并常驻。
- **Claude Code 插件**：`/plugin marketplace add Leonxlnx/earshot`，带 `/earshot:make` 与 `/earshot:make-set` 两个命令 + 两个技能（`earshot` 教怎么做与怎么听、`real-sound` 教用真实授权录音给代码做的影片配音）。
- **Python**：`from earshot.make import make, make_set` / `from earshot import api`。

分工很明确：**没有一个模型负责生成音频**，合成是经典的 DSP（学习型重合成、拼接环境床、真实乐器模型、鼓、芯片、房间）；模型只负责「听与判」（CLAP 文本-音频嵌入 + AudioSet 打标器，约 1.1 GB 下载 / 2.2 GB 落盘），并用来在 `build` 里做带种子的参数搜索。

## 质量口径（自带验证数字）

| 指标 | 数字 |
|------|------|
| 理解请求（五个开发集，首选命中） | 91.8%–96.8%（前三 95.9%–99.1%） |
| 220 条留出请求（从未见过目录的人写） | 69.1%（前三 76.4%）——描述心情的请求明显差于点名声音/用途 |
| 描述匹配（125 段留出真实录音） | strong 结论里「类别对」98%、「变体也对」61% |
| 真实 vs 合成判别 | 留出 ROC-AUC 0.92；置信结论误判 6.7% / 5.5% |
| 听穿混音 | 60 s 影片里 93% 音效被找出为事件（音乐下 89%） |
| forge 盲测 | 五个锻造声与真实录音并听，一位听者 15 次里挑对 8 次——等于碰运气 |

最后一行是关键自评：`forge`（用进化搜索让配方通过 earshot 自己模型的评审）可以「取悦模型而声音没变好」，因此作者建议用无模型测量 + 频谱图对比 + 人耳盲测来判定。同理，「made sounds 是否好听」也不交由模型评：作者人工听过，结论是学习型 take 与录音本身同档，而用公式发明的真实物声（脚步、拳、爆炸、门）多数失败——这也正是现在真实声全部转向「从录音学习」的原因。

## 与 [[pixelfx]]、[[elemental-sandbox]] 的关系

- 三者构成「素材即代码」的三条腿：**2D 像素动画**（[[pixelfx]]）、**3D 实时特效**（[[elemental-sandbox]]）、**声音**（本文）。共同公式：仓库里不存二进制素材 + 一切随机来自 seed + 参数是公开接口 + Agent 可直接调用。
- 与另两者不同，earshot 依赖一个可选的重型依赖（听感模型）才有 `build` 与 `describe`；`make` 本身无模型、几秒出结果。
- 与 [[knowledge-as-code]] 的呼应：连「声音的质感」也被压缩成了可读数字与 JSON 配方。

## 适用场景

- 网页/小游戏缺音效：一次 `make --set game` 得到菜单、奖励、动作 22 个声音 + sprite
- 动效影片（launch film）配音：`kit init --preset launch` + 按测量数据摆位
- 给 Agent 一条「听」的回路：判断生成的声音是否真的像要求的那种声音

## 局限性

- `make` 只是在固定目录里挑与塑形：不做语音、唱歌、旋律，乐器只出单音和短句；真实物声只覆盖有人录过并放入公有领域的那些。
- `build` 不是万能：适合「大量相似事件的质感」与脉冲类（蜂群、篝火、呼噜），掌声仍是 sketch；雨/冰雹落在新表面、用别的马达造经过的车辆、人声与纯音都不行。
- `fit` 出来的东西是原录音的衍生物，继承原录音许可——不能当原创素材卖。
- 听感模型能给的是响度、时序、「是不是这类声音」；混音里的标签、流派、情绪只是提示，品味与许可判断不了。
- CLI 每次听感调用都要新进程加载模型（20–40 s），多调用应走 MCP 或单脚本。

## 相关页面

- [[procedural-game-assets]] — 程序化素材三条路线的共同前提
- [[pixelfx]] — 2D 像素特效库
- [[elemental-sandbox]] — 3D 技能特效试玩场
- [[knowledge-as-code]] — 知识/素材结构化为可读文本的趋势
