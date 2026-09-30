---
title: Market Research Cockpit (mrd)
created: 2026-09-30
updated: 2026-09-30
type: entity
tags: [product, platform, market, open-source, agent]
sources: [raw/articles/marketing-dashboard-README-2026-09-30.md]
---

# Market Research Cockpit (mrd)

> 面向金融与产业研究的**一屏式实时行情大屏**（聚合型面板）：A股 / 港股 / 美股指数、大宗商品、美债收益率、板块热点、主力资金流、7×24 快讯、产业链自选股、AI 大模型 Token 追踪。仓库 `theBigGavin/marketingdashboard`，MIT，TypeScript。

## 关键事实（2026-09-30 快照）

| 项 | 值 |
|---|---|
| 仓库 | https://github.com/theBigGavin/marketingdashboard |
| Stars / Fork | ★306 / 53（创建 2026-07-17，最近推送 2026-09-28） |
| 许可 | MIT（开源自托管永久免费，官方表态不会变更） |
| 在线 Demo | https://mrd.hermes.cc.cd — **无需 API Key、无需登录** |
| 作者 | Gavin's Lab —— 自称"一人公司"，由 **7 个 AI agent 通过 kanban board 协作运转**（[公司官网](https://www.hermes.cc.cd) / 透明办公室 opc.hermes.cc.cd） |
| 技术栈 | React 19 · Vite 7 · TypeScript · Tailwind 3.4 · lucide-react（图表为手写 SVG）；后端 Node 原生 `http`，无框架 |
| 托管版 | 筹备中，无定价/上线日期（官方在 issues 征集需求） |

## 功能面

- **全球市场一屏**：沪深/恒生/道指/纳指/标普/VIX/美元人民币，分钟级指数走势同屏；大宗商品与加密（纽约金银、伦敦金、沪金、伦铜、原油、BTC）
- **美债监控**：10Y/2Y 收益率、2s10s 利差、收益率曲线形态 + **2001 年至今**月度历史（本地存档 + 当年在线补）
- **板块热点雷达 / 资金流**：行业与概念板块排行 → 下钻成分股、龙头股、资金流；主力净流入 TOP 榜、板块分钟级累计资金曲线
- **产业链全景**：半导体、AI 算力、新能源车、机器人、创新药等，上中下游标的分层联动行情，股票列表可手编或从**问财**自动拉取
- **AI 观察 + 大模型价格竞争**（2×3 网格）：OpenRouter 日度榜单追踪 50+ 厂商 token 消耗（7d~1y，按厂商/国家/地区份额堆叠图）；TTSI 支出指数（加权/闭源/开源三线）、~400 模型价格表可排序、智能指数×任务成本性价比散点、降价与份额变动事件流
- **财报窗口（/fin）**：披露日历、业绩预告预喜预悲统计、行业盈利榜（规模×景气度双编码）、个股盈利榜、单公司近 12 期营收/净利/ROE/毛利率趋势
- **商品价格页（/goods）**：6 大分组期货主力日线（30d~365d）、生意社现货报价与现期基差表
- **多端形态**：PWA 可安装桌面应用；Android TV 原生 WebView 壳（D-pad 空间导航、面板全屏放大、翻牌跑马灯、弱 GPU 优化）；macOS Swift WKWebView 薄壳；iOS Scripting 脚本（镜像仓库 theBigGavin/mrd-scripting）

## 架构与工程取舍

```
外部数据源（腾讯/新浪/东财/见闻/CNBC/Binance/问财/OpenRouter/Artificial Analysis/TrakToken/生意社）
        ↓
Node 数据代理（内存 TTL 缓存，无数据库、无外部存储）── /api/* ──> React 19 前端（轮询刷新）→ 一屏驾驶舱
```

- **统一客户端报价中心**（`src/lib/market.ts`）：5s 批量拉取一次快照分发，同一代码全站同帧；服务端按 code 缓存 5s 与轮询周期对齐
- **缓存策略**：按接口粒度 TTL（行情 5s ~ 板块成分 24h），LRU + 定时清扫容量有界；**上游失败走 5s→2min 负缓存退避**，宕机时返回最近一次可用数据而非报错；腾讯/见闻类接口可降级为浏览器直连（按 code 节流）
- **观测**：`/api/stats` 暴露请求数 / 上游调用数 / 429 计数
- **现货历史**：服务端每 4 小时采集落本地文件，前端不在线也持续积累
- **部署**：单进程同时提供 API 与前端静态文件；Docker 一条命令
- **产品边界红线**：本仓库**仅**承载 mrd；OPC 透明办公室、公司官网、营销、客服的代码与凭据分别在各自仓库，合并前用 `scripts/check_product_boundary.sh` 做闸门

## API 与 MCP（给 agent 用的部分）

- REST：`/api/quotes`、`/api/boards`、`/api/moneyflow`、`/api/news`、`/api/treasuries`、`/api/finance-main|board|forecast`、`/api/aa-models`、`/api/spend-index`、`/api/mystery-select`（问财筛选）等约 25 个端点；公开端点 2400 req/min，私有端点 30 req/min（同源限制，跨源 403）
- **内置 MCP server**（无额外依赖，同进程复用缓存）：JSON-RPC 2.0 over Streamable HTTP，`GET /mcp` 元数据 / `POST /mcp` 调用 / `GET /mcp/stream` SSE；**公开工具无需 Key**
- 5 个公开工具：`get_quotes`（多市场报价）、`get_boards`（板块热度，type 01沪深行业/02沪深概念/03港股行业/05美股）、`get_futures`、`get_money_flow`、`get_news`；资源 `mrd://health`、`mrd://stats`
- **DeepSeek Harness 一键装**：`dsh plugin --profile web add github:theBigGavin/marketingdashboard` — 通过 dsh.bundle 桥接远程 `/mcp`，工具以 `mcp__mrd__*` 出现（零 Key、无需本地起服务）

## 定位与局限

- 与"单一官方数据源"（注册申请 Key、API 形态）相对，mrd 属**聚合型面板**：优势是数据广度（十余个公开源同屏）、上游抖动时的缓存降级、零 Key 开箱即用；代价是**数据非官方授权**，延迟与精度不可保证
- 无 tick / Level-2 数据；本质是**盯盘与研究看板**，不适合批量历史落库或合规审计级数据血缘场景
- 免责声明（项目原文）：仅学习研究用途，数据来自公开接口，可能延迟或有误，不构成投资建议

## 相关页面

- [[a-share-trading-tech-routes]] — mrd 可作路线 E「数据层/盯盘层」的现成看板，但**不能替代**落库管线
- [[llm-trading-ecosystem]] — 同属"市场数据 + agent 可消费接口"生态；mrd 的 MCP 是"agent 直接消费行情"的一种形态
- [[public-apis]] — 免费 API 目录（A 股缺口对照，mrd 恰好补上盯盘类需求）
- [[baostock]] / [[pandas-datareader]] — 历史数据落库侧的自由数据源（与 mrd 的实时看板互补）
- [[agents-as-customers]] — agent 直接消费/调用服务的趋势（MCP 工具化、DSH 插件分发）
