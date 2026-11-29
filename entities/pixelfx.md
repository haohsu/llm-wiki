---
title: pixelfx
author: patch-gg
created: 2026-11-29
updated: 2026-11-29
type: entity
tags: [open-source, creative, skill, product, game, vfx, procedural]
sources: [raw/articles/wechat-gamedev-vfx-sfx-2026-11-29.md, raw/articles/pixelfx-README-2026-11-29.md]
confidence: high
---

# pixelfx

pixelfx 是 Patch（patch.gg）出品的开源像素特效库：**244 个像素动画，每一个都是一小段代码**。没有图片、没有图集，全部用 JavaScript 逐像素画出来，因此换配色、镜像、旋转都是改参数而不是重画。GitHub 在 2026-11-29 的快照为 **9,780 stars / 1,251 forks**。

- **GitHub**: https://github.com/patch-gg/pixelfx
- **演示站**: https://patch-gg.github.io/pixelfx/
- **语言**: JavaScript（零依赖）| **许可证**: MIT（代码与特效；Patch Pixel 字体除外，见 `NOTICE.md`）
- **创建 / 最后推送**: 2026-10-30 / 2026-11-13
- **安装**: `npm i github:patch-gg/pixelfx`，或直接拷贝 `src/core` 与想要的特效

## 内容规模

21 个分类共 244 个特效，每个是 `src/fx/<category>/<name>.js` 一个文件：

| 分类 | 数量 | 例子 |
|------|------|------|
| moves（完整招式） | 12 | 射箭、突进斩、踏地、扔火球、神圣打击 |
| fire / explosions / water / ice | 12 / 12 / 12 / 10 | 篝火、木桶爆炸、喷泉、暴风雪漩涡 |
| lightning / sci-fi / melee / impacts | 11 / 12 / 12 / 11 | 球状闪电、EMP、爪击、暴击闪光 |
| projectiles / spawn & death / arcane / holy | 13 / 10 / 12 / 10 | 箭矢、孵蛋、奥术飞弹、治疗环 |
| shadow / status / nature / weather | 12 / 13 / 13 / 12 | 黑洞、燃烧、毒云、极光 |
| ui / pickups / transitions / critters | 12 / 11 / 10 / 12 | 成就弹出、金币旋转、故障转场、鱼群 |

## 「演出来」而不只是「特效」

单独一个特效看起来像贴纸；真正卖出击打感的是**身体**：起手、命中瞬间定帧、目标后仰、收招。所以 61 个带角色的特效与 12 个完整招式会把身体的动作和时机写成数据：

```js
export const act = {
  target: { x: 58 },
  poses: [ [-0.55, GUARD], [-0.3, WIND_UP], [0, CUT, "snap"],
           [0.06, FOLLOW_THROUGH, "snap"], [0.86, GUARD] ],
  hits: [{ t: 0.06, stop: 0.14, shake: 0.18, amp: 2, push: 2.8, straw: 18 }],
};
```

`-0.55` 表示他比特效本身更早起手（`t=0` 是特效第一帧），`stop: 0.14` 是命中后整幅画面冻结 0.14 秒不更新。把 `createFx` 换成 `createAct` 就能连角色和目标一起播；不想要角色时 `draw(frame, { body: false, target: false })`。灰阶小人是有固定骨长的 3D 骨架（骨盆→脊柱→肩），按 Dead Cells 的方式渲染成几档平涂 + 一条干净墨线，姿势按 12 fps 跳帧、粒子按全速跑——这就是手绘精灵的节奏感。

## 实现要点

- **两类特效、零图片**：纯特效导出 `draw(p, t, o)`，只由 `t` 决定那一帧，循环天然无缝；模拟类导出 `create(o)`，粒子/碎片/光以 120 Hz 真实步进，所以不同帧率下火花弹跳与烟雾翻滚一致。
- **两块缓冲**：`color` 存像素（不透明、抖动或真半透明），`light` 存加法辉光叠加在上层——热的东西看起来热，靠的是光缓冲。
- **全部播种**：任何随机数都来自特效自己的 seed，第 40 帧每次跑都一样。
- **局部空间**：特效围绕自身原点绘制，由 painter 负责摆位、镜像、旋转；方向性特效一律朝右。
- **帧结构与 Sprite Fusion 的 VFX 同形**（`{ w, h, ox, oy, color, light }`），两个库可以画进同一帧。
- **换色不改码**：任何特效都接受 `palette`（由暗到亮的十六进制色阶），火可以烧成蓝色、治疗可以发粉光。
- **出口是通用格式**：`node tools/render.mjs ice/frost-nova --sheet` 输出透明 PNG 网格 + Aseprite 风格 JSON（帧矩形、时长、`meta.pixelfx` 含 fps/loop/columns/pivot），Phaser 的 atlas loader 与 Godot/Unity 的 Aseprite 导入器直接能读；`node tools/sheets.mjs` 整库导出。

## 配套 Agent 技能

仓库本身是 Claude Code 插件兼 marketplace：

```
/plugin marketplace add patch-gg/pixelfx
/plugin install pixelfx@pixelfx
```

`skills/pixelfx` 教 Agent 查找、使用、导出、创作特效；创作流程是 `tools/new.mjs` 生成起点 → `tools/render.mjs` 出 contact sheet → `tools/check.mjs` 查溢出/接缝/未播种随机/慢帧 → 看图 → 修最丑的一处 → 再渲染。`tools/act.mjs` 把整段动作按 12 fps 逐格看，因为动作 bug 在采样里看不出来。

## 方法论来源

方法本身来自 Hugo Duprez 的《How to make (good) pixel art effects with Claude》——代码是黏土、相信眼睛、喂参考；`src/core/sim.js` 与部分特效明确改编自他那套 MIT 像素特效，本仓库是在库的尺度上做这件事，并附一个能继续做的技能。

## 与 [[elemental-sandbox]]、[[earshot]] 的关系

- **[[elemental-sandbox]]**：同为「素材即代码」，但那边是 3D/WebGL 着色器与实例化几何，没有引擎导出，只能留在浏览器。
- **[[earshot]]**：声音侧的同一思路（合成代码而非音频文件），并且同样以 Agent 技能/插件为一等交付物。
- **[[claude-code-skills]]**：pixelfx 是「库 + 技能 + 插件市场」三合一分发的典型样本。

## 适用场景

- 像素风动作游戏要现成的打击/拾取/UI 特效，且想按项目色板统一换色
- 用 Godot/Unity/GameMaker 等引擎，需要 sprite sheet 而不是 JS 运行时
- 研究「代码生成的动画如何既确定性又可循环」

## 局限性

- 244 个特效的作者自评口径与美术一致性未经第三方评审；不同分类的完成度不均（需求方仍需挑）。
- 带角色的特效画的是内置灰阶小人，换成自家角色后需重新导出（`meta.pixelfx.act` 里的 windup/recovery/hits 数据是可直接复用的纯数据）。
- 只有 12 fps 姿势跳帧 + 全速粒子的混合体系，不适合需要骨骼动画与物理驱动的写实风项目。
- 发布到 Patch 需要 Windows 上的 Patch Desktop 先试玩一次，跨平台工作流并不完整。

## 相关页面

- [[procedural-game-assets]] — 程序化素材的三条路线与共同前提
- [[elemental-sandbox]] — 3D 技能特效试玩场
- [[earshot]] — 程序化音效生成
- [[claude-code-skills]] — Claude Code 技能/插件生态
