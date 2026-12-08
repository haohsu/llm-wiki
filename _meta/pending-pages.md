# 待建页队列（Pending Pages）

> 这些名字在 wiki 正文里被提到，但按 `SCHEMA.md` 的阈值（2+ 源或单源核心）还不该单独建页，因此当前写作**纯文本**而非 `[[链接]]`。
> 规则：当下列任一条目在**第二份独立来源**中出现，或成为某次 ingest 的主轴时，建页并把正文里的纯文本改回 wikilink。
> 维护：每次 lint/ingest 顺手核对一遍，建页后从此表删掉。

| 名字 | 出现在 | 为什么暂不建页 | 建页触发条件 |
|------|--------|----------------|--------------|
| Stripe | `entities/cloudflare-agent-customers.md`、`concepts/agents-as-customers.md`、`entities/vibe-pay.md`（支付通道对比） | 仅作“支付网关”背景提及，无独立材料 | 出现 Stripe 的 agent 支付（ACP / payment intents for agents）专文，或与 [[vibe-pay]] 做支付通道对比时 |
| browser-use | `entities/camofox-browser.md` | 单源对照物（Agent 驱动浏览器） | 出现 browser-use 自身 README/评测，或浏览器 Agent 横向对比 |
| askjo (jo-inc) | `entities/camofox-browser.md` | 作者团队署名，非主体 | 该团队第二个项目出现 |
| OpenRouter | `entities/freellmapi.md`、`entities/9router.md` | 只作上游提供商提及 | 出现 OpenRouter 定价/路由机制材料 |
| llama.cpp | `entities/freellmapi.md` | 只作可选后端提及 | 出现本地推理部署材料（量化/GGUF） |
| Hermes Agent | `entities/hermes-web-ui.md`、`entities/freellmapi.md`、`entities/hindsight.md` | 本 wiki 的运行环境本身，缺一手来源；Hindsight 的 Hermes 插件 README（2026-12-04）已含插件目录、`memory.provider` 激活、`kind: exclusive`、venv 依赖与 gateway 重启等机制描述，可作素材 | 官方文档/更新日志被单独 ingest 时；或需要对外解释「Hermes 记忆 provider 机制」时 |
| Archon | `entities/revfactory-harness.md` | 表格里的同层项目，无材料 | 出现 Archon 的 harness 材料 |
| youtube-content | `entities/moneyprinterv2.md` | 是 Hermes 内置技能，不是 wiki 实体 | 若技能本身被写成独立页（技能目录类页面） |
| xurl | `entities/moneyprinterv2.md` | 同上（Hermes 内置技能） | 同上 |
| llm-wiki | `entities/pmwiki-skill.md` | 指本 wiki 自身，自指页面价值低 | 只在需要对外解释“LLM Wiki 模式”时考虑，勿自指建页 |
| stable-diffusion-image-generation | `entities/awesome-gpt-image.md` | 内容已被 [[ai-image-generation]] 覆盖 | 出现 SD 专项（模型版本/生态/部署）材料 |
| lwn-using-llms-python-bugs | 曾长期列在 `index.md`（2026-12-08 移除） | 建过 index 条目却从未落页，属 phantom 断链；摘要在 log 与本表保留 | 出现 LWN 原文（《使用 LLMs 发现 Python C 扩展中的 Bug》）一手材料时建页 |
| talk-python-self-hosting | 曾长期列在 `index.md`（2026-12-08 移除） | 同上（《Self-hosting Apps for Python People》播客：Docker Compose + Tailscale 自托管） | 出现该集播客的一手材料（shownotes/转录）时建页 |
