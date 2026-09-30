---
title: pandas_datareader
created: 2026-09-30
updated: 2026-09-30
type: entity
tags: [data, open-source, tool, api]
sources: [raw/articles/zhihu-pandas-datareader-2021.md]
---

# pandas_datareader

> pandas 生态的**统一金融/经济数据读取库**：用同一个 `DataReader(source)` 接口从多个在线数据源取数，直接返回 DataFrame。适合快速取海外股指、宏观与汇率数据做研究与教学。

## 为什么出现（原文动机，2021-01）

《Python金融大数据分析》用 FXCM 的 `fxcmpy`，但该包与 demo 账号**只对部分国家开放**，国内装不上；tushare 已"变相收费"。作者转向 pandas_datareader——"名字带 pandas，读回来估计就是 DataFrame"。

## 数据源覆盖

文章列出的来源类型：

- **金融资产交易数据**：Stooq（指数，**无需申请 Token**）、Naver Finance（韩股）、Alpha Vantage、Tiingo、IEX 等
- **货币/利率**：FRED（美联储经济数据，含美债收益率）
- **宏观**：OECD、World Bank、Econdb 等

> 原文该处是一张来源列表截图，具体源清单以官方文档 `pandas-datareader.readthedocs.io/en/latest/remote_data.html` 为准。

## 用法示例（原文）

```python
import pandas_datareader as pdr

# FRED：最近 5 年月度美国 10 年期国债固定收益（官方示例）
gs10 = pdr.get_data_fred('GS10')
gs10.head()

import pandas_datareader.data as web
dji = web.DataReader('^DJI', 'stooq')            # 道琼斯指数，默认近 5 年 → DataFrame
hyundai = web.DataReader('005380', 'naver',      # 韩国现代汽车，可指定 start/end
                         start='2020-01-01', end='2021-01-01')

import matplotlib.pyplot as plt
plt.plot(gs10)
dji.plot(figsize=(16, 20), subplots=True)        # DataFrame 直接画图
```

- 返回值统一是 `pandas.core.frame.DataFrame`（OHLCV 五列），**因此天然兼容 matplotlib / pandas 的整套可视化与统计工具链**
- 指数数据（Stooq）不必申请 token，适合"替身数据"演练策略与模型

## 局限

- **不覆盖 A 股**（A 股需 TuShare / AkShare / [[baostock]]）
- 各数据源质量与可用性参差：部分源需注册 API Key，部分源接口随上游变动而失效——取数脚本要有降级方案
- 国内访问部分海外数据源可能不稳，需自备网络条件

## 在 wiki 中的位置

- 与 [[baostock]] 互补：一个管海外指数/宏观/汇率，一个管 A 股历史行情与基本面
- 用于 [[a-share-trading-tech-routes]] 路线 E 的**对照实验数据**：在 A 股策略之外拿美股/宏观数据做因子稳健性检验
- 与 [[market-research-cockpit]] 的实时聚合面板不同，本库是**离线取数**工具，适合落库后做回测
