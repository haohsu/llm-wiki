---
title: 程序化游戏素材（素材即代码）
created: 2026-11-29
updated: 2026-11-29
type: concept
tags: [game, vfx, audio, procedural, creative, agent, trend]
sources: [raw/articles/wechat-gamedev-vfx-sfx-2026-11-29.md, raw/articles/elemental-sandbox-README-2026-11-29.md, raw/articles/pixelfx-README-2026-11-29.md, raw/articles/earshot-README-2026-11-29.md]
confidence: medium
---

# 程序化游戏素材（素材即代码）

一类正在成形的游戏/影片素材生产范式：**素材不是二进制文件（贴图、精灵图、音频、网格），而是一段可运行、可参数化的代码**。仓库里不存美术资源，运行时按参数与 seed 当场生成；Agent 通过技能/插件/MCP 直接调用这套代码，改一个色板或一个系数就得到新素材。

同一篇公众号文章介绍的三件开源项目恰好覆盖了三种媒介，可作为这条路线的最小样本：

| 项目 | 媒介 | 生成方式 | 交付形态 | 出口 |
|------|------|----------|----------|------|
| [[elemental-sandbox]] | 3D 实时特效 | Three.js + 手写 GLSL，程序化几何 + SDF/噪声着色器 + GPU 粒子 | 网页试玩 + 938 个实时滑块 + 预设 JSON | 只有浏览器（无引擎导出，角色 FBX 反而是唯一外部素材） |
| [[pixelfx]] | 2D 像素动画 | JS 逐像素绘制，color + light 双缓冲 | `src/fx/<类>/<名>.js` 单文件 + Claude Code 插件 | JS 运行时（canvas/Phaser/Pixi/Kaplay/three）或 sprite sheet + Aseprite JSON |
| [[earshot]] | 声音 | Python DSP 合成：学习型重合成、拼接环境床、乐器/鼓/芯片模型、JSON 配方 | CLI + Python 包 + MCP（20 工具）+ 插件 + 2 技能 | wav/flac/ogg/webm/m4a/mp3 + 声音 sprite |

## 共同公式

1. **仓库里没有素材**。pixelfx 明文「no images anywhere」，earshot「no audio file is in the repository，每个声音都是被请求时渲染出来的」，Elemental Sandbox 除了 Mixamo 角色与一张 HDR 外全部程序化。省掉的不只是体积，更是「素材在版本库里不可 diff」这个问题。
2. **seed 决定一切**。三者的随机数都来自各自的 seed：pixelfx 第 40 帧每次跑都一样，earshot 同参数同采样、`--seed` 换 take，Elemental Sandbox 每次施法只捕获一个 seed 就得到不同的闪电。可复现是这类素材能被程序化引用的前提。
3. **参数即 API**。Elemental Sandbox 把 `settings.js` 当唯一真相源并做到「暂停中拖动滑块仍然生效」（记录里只存无量纲量，尺寸每帧对着设置求解）；pixelfx 用一条从暗到亮的 `palette` 换整套配色；earshot 把八条共享轴（bright/hard/ring/size/space/width/energy/motion）翻译成形容词请求。三者的调参界面分别是滑块、色阶、自然语言——但底层是同一件事：素材的「造型自由度」被显式编码。
4. **Agent 是一等用户**。pixelfx 与 earshot 都以 Claude Code 插件 + 技能为主要交付形态（`/plugin marketplace add ...`、`npx skills add ...`），earshot 另给 20 工具的 MCP server，Elemental Sandbox 的结构（`config/settings.js` + 能力基类 + 编辑器文件夹 + 键位绑定五步）本身就是为「再加一个技能」写的说明书。技能在这里不是附件，而是把「怎么做出好素材」的过程（pixelfx：草稿→渲染→看图→修最丑的一处；earshot：点部件→写配方→听→调参）编码进工作流。

## 三条路线的分歧

- **依赖边界**：pixelfx 零依赖；Elemental Sandbox 需要 Node + Three.js，并保留一个不可程序化的角色 FBX；earshot 的 `make` 无模型，但 `build`/`describe` 需要约 2.2 GB 的 CLAP + AudioSet 听感模型。
- **出口策略**：能留在 JS 运行时的（pixelfx、Elemental Sandbox）可以直接跑；要进 Godot/Unity 的必须导出通用格式——pixelfx 出 sprite sheet + Aseprite JSON，earshot 出 wav 与声音 sprite（howler 格式 map）。「代码态」与「文件态」是两条并行出口，不是替代关系。
- **评审闭环**：pixelfx 用 `check.mjs` 查溢出/接缝/未播种随机，靠人看图定好坏；earshot 走到「用模型当耳朵」——并诚实记录了这条闭环的失效面：forge 的搜索可以让模型满意而声音没变好（盲测 8/15 等于碰运气），作者由此要求用无模型测量 + 频谱图 + 人耳盲测判定。

## 与生成模型路线的关系

[[ai-image-generation]] 那一类是概率采样：给定 prompt 得到一张图/一段音频，参数空间不可读、结果不可复现、协作靠重抽样。素材即代码这一派几乎站在反面：确定性、可 diff、可参数化搜索、可被 Agent 以代码方式编辑。两者的交点在于**评审**——earshot 用文本-音频嵌入模型判断「这是不是我说的那种声音」，pixelfx 与 Elemental Sandbox 则仍然把最终判断交给人的眼睛。可以预期的是分工：生成模型负责创意起点与参考图，代码负责可复现的生产与调参。

这也是 [[knowledge-as-code]] 在素材层的延伸：知识被写成 Markdown 与技能，素材被写成 JS 模块与 DSP 配方，接受同一套「读、改、链接、版本化」的操作。

## 未解问题

- **品味能否编码**：三个项目都把审美判断留给了流程中的人（看图、盲测、人耳），Agent 只能加速迭代、不能替代验收。这是当前「Agent 做美术」的真实上限。
- **规模化后的可维护性**：244 个单文件特效、922 个声音设计、938 个滑块——数量一大，命名、分类与发现机制就变成产品问题（pixelfx 用 CATALOG.md + 演示站，earshot 用 `earshot sounds --search`）。
- **许可的传导**：earshot 的 `fit` 产物是原录音的衍生物，继承原录音许可；Elemental Sandbox 的 HDR 与 FBX 保留各自许可。素材即代码并没有消除素材的版权链，只是把它从文件层挪到了输入层。
- **引擎互操作**：只有 sprite sheet / 声音 sprite 这类「已经定格的产物」能进传统引擎；实时参数化特效一旦导出就失去可调性。这与 [[reverse-engineering-interoperability]] 里「漂移的供应商 + 需要通用格式」是同一类张力。
- **可调性与可复现的取舍**：Elemental Sandbox 的「暂停可编辑」靠的是「记录里不存尺寸」这一强约束；一旦某个参数无法写成无量纲比例（如 `facets`），就必须烘进几何体重建。可编辑边界是一个需要设计的架构决策，不是默认能力。

## 相关页面

- [[elemental-sandbox]] — 3D 技能特效试玩场（程序化几何 + 938 滑块）
- [[pixelfx]] — 2D 像素特效库与 Claude Code 插件
- [[earshot]] — 程序化音效生成与听感评审
- [[knowledge-as-code]] — 知识与素材结构化为可读文本的更大趋势
- [[ai-image-generation]] — 与之相反的生成模型路线
- [[claude-code-skills]] — 技能/插件作为分发通道
