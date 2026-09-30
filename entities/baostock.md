---
title: Baostock（证券宝）
created: 2026-09-30
updated: 2026-09-30
type: entity
tags: [data, open-source, tool, market]
sources: [raw/articles/zhihu-baostock-quant-data-2025.md]
---

# Baostock（证券宝）

> 国内**完全免费、开源友好、零门槛接入**的 A 股历史行情数据平台，Python 接口（`pip install baostock`），返回 pandas DataFrame 可直接分析——被个人投资者与学术研究者当作量化"入门数据源"。

## 能力与边界（据 2025-11 知乎文章）

| 维度 | 内容 |
|---|---|
| 费用 | 全部数据接口免费，无免费额度/试用期概念，可无限制调用、回测 |
| 接入方式 | `pip install baostock` → **登录 / 查询 / 登出** 三步；API 简洁，返回 DataFrame |
| 历史覆盖 | **1990 年中国股市成立至今**的 A 股历史行情：日线 / 周线 / 月线，以及 **5 / 15 / 30 / 60 分钟线**（低频到中频策略够用） |
| 基本面维度 | 复权因子、市值、行业分类、资产负债表、利润表、现金流量表 → 可支撑基础多因子研究 |
| 数据更新 | 日线当日在**收盘后（约 17:30）更新**，非实时 |

典型用法（文章示例，查询贵州茅台日 K）：

```python
import baostock as bs, pandas as pd
lg = bs.login()
rs = bs.query_history_k_data_plus("sh.600519",
        "date,open,high,low,close,volume", start_date='2020-01-01')
data_list = []
while (rs.error_code == '0') & rs.next():
    data_list.append(rs.get_row_data())
result = pd.DataFrame(data_list, columns=rs.fields)
bs.logout()
```

## 适用场景

1. **量化初学者**：消除资金门槛，把精力放在策略逻辑而非数据预算
2. **学术研究/教学**：数据可及性与可复现性高，便于实证研究与论文复现
3. **策略原型与因子挖掘**：先免费历史数据充分回测，再决定是否为 Tick 数据付费
4. **个人开发者 / 小规模私募**：作为核心数据源支撑完整**低频**策略体系

## 已知限制（原文"理性认识"部分）

- **不提供实时 Tick（逐笔成交）与 Level-2 深度行情** → 无法用于 HFT 或秒级超短线策略
- 日线非实时更新，盘中监控需另找方案
- 相对 Wind（万得）/ 通联（DataYes）：**另类数据、宏观数据、海外市场数据覆盖不足**
- 免费开源项目的 **SLA 无保障**：稳定性长期不错，但故障恢复与支持响应不如付费服务

## 最佳实践

- **本地化存储**：一次性把历史数据落到 SQLite / MySQL / CSV，后续从本地读，避免反复调同一接口（高效且"礼貌"）
- **异常捕获 + 重试**：网络请求包一层 retry（如 3 次、间隔 2s），提升脚本鲁棒性
- **多源交叉验证**：复权价格、财务数据等关键指标用第二数据源核对，防单源错误

## 在 wiki 中的位置

- 是 [[a-share-trading-tech-routes]] 路线 E 数据层里 **Tushare Pro / AkShare 之外的第三个免费选项**：覆盖更长历史（1990 起）且完全免费，代价是没有实时与另类数据
- 与 [[pandas-datareader]] 形成"国内 vs 海外/宏观"对照：Baostock 管 A 股历史，pandas-datareader 管 FRED / Stooq / Naver 等海外与宏观
- 与 [[market-research-cockpit]] 互补：mrd 负责实时一屏盯盘，Baostock 负责历史落库与回测原料
- 参见 [[llm-trading-ecosystem]] 里 A 股数据 MCP 生态（FinanceMCP / mcp-aktools 等）——注意那些多包 AkShare / Tushare，Baostock 侧的 MCP 封装相对少见

> 待核实：该文章发布方为个人专栏（2025-11），Baostock 的接口清单与更新策略以官方文档 `baostock.com` 为准；本页不引用未验证的字段级细节。
