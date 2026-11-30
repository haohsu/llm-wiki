---
source_url: https://mp.weixin.qq.com/s/5VaU2YK8kzAPqz_wR2W93Q
ingested: 2026-11-29
sha256: 537157d8c629fc7882ad330892af6c4a86ebf5e5a1c764a8812b822b0943c444
capture: metadata-only (antibot)
---
> 抓取说明：该链接的正文由微信前端动态加载，curl 拿到的是反爬页（无 `js_content`），浏览器访问落到「环境异常」验证页（wappoc captcha）；因此本文件只保存可稳定获取的**元数据快照**（标题、作者页信息、摘要），不含逐段正文。事实性内容一律以同日镜像的官方文档（raw/articles/alipay-vibe-pay-*.md）为准。

# 个人开发者也能收款了！Vibe pay接入指南

- **文章 URL**: https://mp.weixin.qq.com/s/5VaU2YK8kzAPqz_wR2W93Q
- **og:url**: https://mp.weixin.qq.com/s/5VaU2YK8kzAPqz_wR2W93Q?nwr_flag=1
- **公众号**: 未解析出（页面为动态渲染，nickname 字段在运行时注入）
- **作者署名**: 空（`og:article:author` 为空）

## 官方摘要（og:description 原文）

支付宝现在能让 Agent 直接接入收款了，我昨天用 agy 跑通了全流程，还让真实用户付了 0.01 元，真收到了到账通知。

在官网选“VibePay AI 应用收款”，进项目目录敲一行命令装好 Skill。Agent 会自动梳理信息、建好沙箱环境，你按提示补一下网站备案分类，再发首页和支付页截图就行。

接着用密钥工具生成公私钥，把公钥发给 AI，它会给你一个链接，扫码授权后等审核。注意审核通过前每天只能收 1000 块。

最后在项目里配好生产环境的私钥和网关，自己掏一分钱测一笔，能查到真实订单号就算彻底走通了。

目前 Vibe Pay 写着支持符合条件的个人创作者，能占坑先占上。

## 备注

- `agy` 指 Google Antigravity CLI（命令名 `agy`），即作者用 Gemini 系编码 Agent 完成接入。
- 「审核通过前每天只能收 1000 块」这句在官方全量文档（llms-full.txt，1.38 MB）中检索不到对应限额条目，仅作作者个人经验记录，不作为规则采用。
