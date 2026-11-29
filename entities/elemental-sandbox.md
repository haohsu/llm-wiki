---
title: Elemental Sandbox
author: achrefelouafi
created: 2026-11-29
updated: 2026-11-29
type: entity
tags: [open-source, creative, design, game, vfx, procedural]
sources: [raw/articles/wechat-gamedev-vfx-sfx-2026-11-29.md, raw/articles/elemental-sandbox-README-2026-11-29.md]
confidence: high
---

# Elemental Sandbox

Elemental Sandbox 是一个用 Three.js + Vite + 手写 GLSL 做的「技能弹道」特效试玩场：六种元素技能、两种瞄准形状、938 个可实时拖动的参数，以及一个暂停后仍能继续改画面的编辑器。仓库名沿用作者拼写 `LinearAbiltyCastingThreeJS`（Abilty 少一个 i）。GitHub 在 2026-11-29 的快照为 **1,254 stars / 240 forks**。

- **GitHub**: https://github.com/achrefelouafi/LinearAbiltyCastingThreeJS
- **语言**: JavaScript | **许可证**: MIT（README 另注：随附的 HDR 探针与角色 FBX 保留各自原始许可）
- **创建 / 最后推送**: 2026-08-06 / 2026-09-23
- **运行**: `npm install` → `npm run dev`（默认 `127.0.0.1:5173`）

## 核心能力

| 技能 | 键 | 类型 | 视觉读法 |
|------|----|------|----------|
| Frost Lance | Q | 直线 | 断裂前锋沿直线推进，冰晶从地面撕出，越远越密、成刀墙，末端再爆一簇 |
| Storm Lance | E | 直线 | 电弧束从手飞出，后方拖出闪电丝束、闪烁重击，地面留下分叉灼痕 |
| Cinder Fall | R | 直线 | 燃烧陨石抛物线下坠，尾迹为 raymarch 燃气，落地后地裂成熔岩网络 |
| Nova Beam | F | 直线 | 双手蓄能 → 光柱沿直线喷出（白核/青鞘/金环/激波盘），落地后仍持续燃烧 |
| Voltaic Snare | V | 范围 | 电流鞭甩出、落地成环；环先撑过半径再收回，紫色柱体从中心撕起 |
| Glacial Crown | X | 范围 | 冷锋推进、圆盘冻结，环状冰刃沿两侧合围，中间留空 |

直线技能用地面箭头瞄准（随鼠标摆动），范围技能用带厚边界的圆盘瞄准——边界刻意加粗，因为「这一下要占多大地方」是 AoE 出手前唯一必须回答的问题。`range` / `minRange` / `cooldown` 按技能独立，`Esc` 或右键取消。

编辑器：按 **P** 暂停，再按 **G** 打开面板；**暂停期间滑块照旧生效**——这是整个项目的核心卖点（把爆发中段冻住，对着静止画面改轮廓、配色和节奏）。面板按技能分文件夹（Frost Lance 113 项、Storm Lance 123 项、Nova Beam 176 项、Voltaic Snare 174 项、范围圆盘 40 项），预设存 `localStorage`，可导出/导入 JSON。

## 实现要点

- **「设置即 API」**：`src/config/settings.js` 是唯一真相源，着色器、粒子、灯光、后处理每帧读取这些对象；预设是深合并进同一对象，所以所有实时绑定都不会失效。`settings.ice.height = 7` 下一帧就能长高一片已经立着的冰。
- **「CPU 上不留尺寸」**：冰刺记录只存骰子决定的无量纲量（沿线位置比例、侧向比例、少量抖动），米/弧度/秒全部在 update 循环里对着 `settings.ice` 求解——这才让暂停改参数重新生长成为可能；记录里唯一捕获的是时间戳。`facets / taper / roughness / bend` 这四个形状参数无法用单实例变换表达，于是烘进几何体：六棱冰晶 60 个三角形，按哈希变化重建三张 `InstancedMesh`。
- **闪电没有路径对象**：一条 `InstancedBufferGeometry` 的四边形梯子在参数空间里只携带 `(t, side)`，顶点着色器每帧把它映射成世界坐标；直线轴 + 每丝横向扇形偏移 + 线性插值（而非 smoothstep）的折线噪声，最后按切线 × 视线转向相机，所以任意角度看粗细不变。画两遍（宽软光晕 + 热核）让辉光贴住每个折角。
- **光束是三次绘制的同一根管**：`(t, a)` 参数化圆管，halo 只取轮缘项、sheath 轮缘加权（读作空心）、core 反向按视线穿过管子的最长路径加权——外环内轴、两面相加，等于一次廉价的体积积分；反向加权正是「中间读作实心光棒而不是被照亮的管子」的原因。线圈和激波盘也是同一 ribbon 带，相位是 `fract(index/count + time*speed)`，纯函数、CPU 无队列。
- **范围技能五处共用 `zoneRadius`**：指示圆、触须、轮缘弧、地面燃烧场、柱体喉部都是它的分数，拖动一个数字五者同动，无需重启、暂停中亦然。整个笼子（鞭、柱、触须、轮缘弧）是同一条实例化 ribbon，角色由顶点着色器按实例序号对四个实时计数取模决定。
- **渲染管线**：半分辨率深度预通道（所有 VFX 采样它做软相交）→ 畸变通道（当前无人写入，留作折射钩子）→ Composer（折射 → bloom → ACES tonemap → grade，一次重采样折进色差/升降/对比/饱和/色温/暗角/颗粒/冲击闪光）。单一平行光，正交阴影相机每帧重新对准角色、52 m 盒 @4096²（约 1.3 cm/texel）；接触阴影是真实渲染（从下方捕获角色深度 → 两次模糊 → 投影）。
- **性能**：技能/贴花/爆点/粒子按类型池化，连放 12 次最多只建 4 个实例；整片冰晶 3 个 draw call（上限 288 颗）、整条闪电 2 个（上限 24 丝 × 72 段）、整个范围笼 2+1 个（上限 56 丝）；六盏动态点光在启动时建好、常驻零强度（改灯数会强制 three 重编译全部材质）；`compileAsync()` 预热着色器。实测：空转 32 draw call，满冰场约 69，闪电在空约 49 + 约 1150 活粒子，四发并发峰值约 186。
- **素材依赖**：`public/models/` 四个 Mixamo FBX（同一骨架 + 各一个动画栈，按骨骼名绑定，所以不需要重定向）+ `diffuse.png` + `spruit_sunrise.hdr`（只作 IBL 与冰面反射，从不画成天空）。除角色外的一切——冰晶、陨石、光束、笼子、瞄准箭头、霜与灼痕——都是程序化几何、SDF/噪声着色器或 GPU 粒子，仓库里没有贴图、精灵图或网格。

## 与 [[pixelfx]]、[[earshot]] 的关系

三者同属「素材即代码」路线，但处在完全不同的分辨率和媒介上：

- **[[pixelfx]]**：2D 像素、Canvas 逐像素绘制、以 sprite sheet 出口进 Godot/Unity；Elemental Sandbox 是 3D/WebGL、着色器与实例化，只能留在浏览器里（有 FBX 导入，但没有引擎导出）。
- **[[earshot]]**：补齐第三条腿——声音同样用代码合成，而不是音频文件。
- **[[anatomy-atelier]]**：同样是以 Three.js 为核心的具体产品型项目，但那边重点在模型加载、热点标注与多语言内容模型；这边重点在参数化 VFX 与「暂停可编辑」的状态设计。

## 适用场景

- 网页游戏想做 LoL 式技能特效、又不想买美术素材
- 学习「参数即几何」的写法：无量纲记录 + 每帧求解，是实时调参型编辑器的通用范式
- 研究 GPU 驱动特效的 draw call 预算（实例化 ribbon、环形缓冲粒子、池化动态光）

## 局限性

- 平地面假设写死两处：爆发前锋是直线、瞄准射线只打 `y=0` 单平面；范围技能的圆盘与触须也贴在同一平面上，地面有台阶就会穿帮。
- 冰晶用 `transparent: true` + `depthWrite: true`，低不透明度时重叠冰刺之间会出现排序瑕疵。
- 瞄准圆与笼子地面场都是加法混合，浅色地面上边界会读不清（需要额外一遍非加法底）。
- README 的「Licence」一节写的是 "as-is"，与 GitHub 元数据里的 MIT 存在措辞落差；商用前需自行核对随附 HDR 与 FBX 的许可。
- 仓库已归档一个旧版本（四元素自由手绘曲线 + 行走模式），`src/archive/` 不被构建，但说明项目方向换过一次。

## 相关页面

- [[procedural-game-assets]] — 三条程序化素材路线的共同点与分歧
- [[pixelfx]] — 2D 像素特效库，同一「代码即素材」思路的另一种分辨率
- [[earshot]] — 程序化音效，第三条腿
- [[anatomy-atelier]] — 另一个 Three.js 产品型项目
