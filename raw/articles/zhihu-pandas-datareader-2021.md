# 【Python搞量化】pandas_datareader 经济和金融数据读取API介绍（知乎原文归档）

- 原文: https://zhuanlan.zhihu.com/p/341254102
- 作者: 王几行XING（北京大学 计算机技术硕士）· 专栏「AI时代的暴富密码」
- 发布/编辑: 2021-01-05 · 赞同 33 · 评论 7
- 抓取时间: 2026-09-30（知乎正文直连被 403 反爬拦截，经 web_extract 提取）
- 说明: 原文为公开文章镜像，zhida 搜索跳转链接已扁平化为纯文本；新增分析写入 wiki 页面。

---

《Python金融大数据分析》一书用的是FXCM的数据，具体API包是 **fxcmpy**。试了几次，这个包在直接装装不上，换国内镜像同样装不上。

一看书上，说这个包以及demo账号只对部分国家开放。饿合。无奈，只能转向其它数据下载包。

像国内金融数据包的话，tushare和baostock比较流行，可惜tushare已经开始变相收费。国外的金融数据Python API 倒是非常多，搜了一下看到这个pandas\_datareader，觉得名字带个pandas，读回来的估计就是DataFrame了，应该会很方便。那就试试咯~

## 一、安装pandas\_datareader和简单演示

安装pandas\_datareader包：

```python
pip3 install pandas_datareader ## 很快就装成功了
```

按照官网给的说明，简单导入数据。成功。

```python
import pandas_datareader as pdr ## 导入包

## 以下是官方的演示命令
## This example reads 5-years of 10-year
## constant maturity yields on U.S. government bonds.

gs10 = pdr.get_data_fred('GS10') #最近5年月度的美国10年期国债固定收益

gs10.head() ##查看前6行数据
Out[24]:
            GS10
DATE
2016-02-01  1.78
2016-03-01  1.89
2016-04-01  1.81
2016-05-01  1.81
2016-06-01  1.64
```

## 二、pandas\_datareader的多个经济金融数据来源

目前pandas\_datareader支持的数据来源有：

**这里面不仅有常见的股票和基金等常见金融资产的交易数据来源，也有货币交易数据（FRED），以及常见的宏观经济数据（OECD和World Bank），以及下面我们要演示的股指数据读取（Stooq）。**

## **三、利用** pandas\_datareader 读取股指和股票交易数据

### 3.1 Stooq 股指数据

考虑到使用的便捷性（不需要申请TOKEN），下面我们以Stooq为例，读取金融历史数据。不过这个 **Stooq**，提供的都是 **指数 inde** x 的历史数据。指数数据长得和金融资产的数据也很像，适合我们用来实践各种金融策略和模型。或者，用来替代《Python金融大数据分析》书中汤普森路透社FXCM数据源。

这里我们尝试导入最近5年 **DJI道琼斯工业股指** 的最近5年数据。

```python
##修改数据源
import pandas_datareader.data as web
dji = web.DataReader('^DJI', 'stooq') ##默认导入的是最近5年的数据

dji
Out[45]:
                Open      High       Low     Close     Volume
Date
2020-12-31  30417.64  30637.47  30344.50  30606.48  335786326
2020-12-30  30415.09  30525.35  30393.04  30409.56  342086138
2020-12-29  30492.07  30588.79  30274.24  30335.67  397646925
2020-12-28  30283.23  30525.56  30283.23  30403.97  350368362
2020-12-24  30155.92  30209.67  30099.30  30199.87  163374349
             ...       ...       ...       ...        ...
2016-01-08  16519.17  16651.89  16314.57  16346.45  141868869
2016-01-07  16888.36  16888.36  16463.63  16514.10  176202019
2016-01-06  17154.83  17154.83  16817.62  16906.51  120212925
2016-01-05  17147.50  17195.84  17038.61  17158.66  105778490
2016-01-04  17405.48  17405.48  16957.63  17148.94  148041132

[1259 rows x 5 columns]

type(dji) #3查看dji的数据类型
Out[46]: pandas.core.frame.DataFrame
```

在Spyder中查看

### 3.2 Naver Finance Data：韩国股票交易数据

```python
## 以现代汽车 005380 为例，导入2020年全年交易数据
hyundai = web.DataReader('005380', 'naver', start='2020-01-01', end='2021-01-01')
hyundai
Out[48]:
              Open    High     Low   Close   Volume
Date
2020-01-02  121000  121000  118000  118000   556532
2020-01-03  118500  119000  115000  116000  1145187
2020-01-06  116000  117000  115500  116000   334574
2020-01-07  116500  117000  115500  115500   674196
2020-01-08  115000  115500  111500  112000  1044825
           ...     ...     ...     ...      ...
2020-12-23  183000  188500  183000  185000  1301433
2020-12-24  185000  189000  185000  187000  1061140
2020-12-28  189000  193000  187500  189500  2410348
2020-12-29  191000  191500  188000  190500  1488327
2020-12-30  190500  193500  189000  192000  1352540

[248 rows x 5 columns]
```

这个数据和上面的股指数据结构是非常像的。两个我们都可以在普通的网络环境下成功进行读取，方便我们用来进行模型和算法的研究。

## 四、简单的数据可视化

```python
import matplotlib.pyplot as plt
plt.plot(gs10)
```

plt.plot(gs10)

```python
## 可视化最近5年道琼斯指数的历史变动

dji.plot(figsize=(16,20), subplots=True)
```

dji.plot(figsize=(16,20), subplots=True)

## References

1. [https://pandas-data](https://pandas-datareader.readthedocs.io/en/latest/remote_data.html) reader.readthedocs.io/en/latest/remote\_data.html.
2. 伊夫·希尔皮斯科，2020年，《Python大数据分析》.

\-\-\---- _全文结束_\-\-\---

编辑于 2021-01-05 12:26

[Python](https://www.zhihu.com/topic/19552832)

[量化交易](https://www.zhihu.com/topic/19815465)

[数据分析](https://www.zhihu.com/topic/19559424)

​赞同 33​​7 条评论​104 ​9

​分享

​申请转载​

​

暂无评论

关于作者

[![王几行XING](https://picx.zhimg.com/v2-116fdf676fa3d6a4f718e79e1cdbc326_l.jpg?source=172ae18b)](https://www.zhihu.com/people/brycewang1898)

[王几行XING](https://www.zhihu.com/people/brycewang1898)

Go fast or go home.

[​](https://zhuanlan.zhihu.com/p/96956163)

北京大学 计算机技术硕士

[回答](https://www.zhihu.com/people/brycewang1898/answers) [文章](https://www.zhihu.com/people/brycewang1898/posts) [关注者](https://www.zhihu.com/people/brycewang1898/followers)

​关注他​发私信

_想来知乎工作？请发送邮件到 jobs@zhihu.com_