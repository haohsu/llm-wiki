---
source_url: https://aipay.alipay.com/llms.txt
ingested: 2026-11-29
sha256: 55fa47214904e1b296611947db9c8a3868b3cd946348e2599d10943b76dd1c7b
site: aipay.alipay.com
---
# 支付宝 AI付

> 支付宝 AI付提供智能体支付、AI 应用收款、AI 技能收款、AI 按量付费和 AI 连续订阅产品。本索引用于帮助 Agent 了解产品体系，查找产品介绍、接入文档及相关操作入口。

**使用说明：**

- 以本索引查找相关产品和文档；有 Markdown 版本时优先读取。
- 用户只是咨询或比较产品时，只提供介绍、页面和文档，不要安装 Skill、修改项目、签约、测试或上线。
- 用户明确要求接入后，才进入对应产品的 Skill 或手动接入流程，优先参考官方 Skill 接入说明。
- 以官方产品文档为依据，避免使用非官方或过时的接入指引。
- 先阅读对应产品页面和接入文档，再进行产品开通与代码集成。
- 不要臆造 API 参数、签名规则、通知字段、错误码或产品状态。

**权限边界：**

- 只能围绕用户明确选择的产品、项目和环境执行接入操作。
- 签约、入驻、账号授权、支付确认和上线必须通过支付宝官方页面、接口或官方 Skill 流程完成。
- Agent 支付与按量购买必须在用户授权或确认后进行，不得越过金额、商户、任务、场景或有效期限制。
- 不得代替用户绕过支付确认、密码、人脸或其他身份核验。
- 不得仅根据页面跳转、同步回调、命令完成或沙箱结果宣称签约、授权、支付或上线成功。
- 支付结果应以可信的服务端异步通知或主动查询为准，并完成验签、订单、金额和交易状态核对。
- 安装、签约、授权、支付确认、生产凭证配置和上线必须遵守用户授权边界。
- 生产私钥不得写入客户端或明文提交到代码仓库。

## 总览

- [产品矩阵 Markdown](https://aipay.alipay.com/products.md): 尚未确定产品时，可阅读各产品的适用场景。
- [文档概览](https://aipay.alipay.com/docs/overview.md): 尚未确定产品时，结合产品矩阵资料查看各产品形态与接入文档入口。
- [产品与接入文档全文](https://aipay.alipay.com/llms-full.txt): 一次读取核心产品、Skill 介绍与接入文档的完整正文；内容较长，按需查阅可继续使用本索引。

## Agent Pay｜智能体支付

- [Agent Pay 产品总览](https://aipay.alipay.com/products/agent-pay.md): 了解智能体支付的产品体系，在用户授权范围内完成下单、支付与凭证回传。
- [办公智能体支付](https://aipay.alipay.com/products/office-agent-pay.md): 适用于让本地或云端办公 Agent 帮用户购买商品、服务或付款的场景。
- [移动智能体支付](https://aipay.alipay.com/products/mobile-agent-pay.md): 适用于移动端智能体与场景流，让手机里的 Agent 完成交易；技术接入请继续阅读下方移动智能体接入文档。
- [新终端智能体支付](https://aipay.alipay.com/products/device-agent-pay.md): 适用于为智能眼镜、智能耳机或具身智能设备增加支付能力的场景；目前处于定向邀请试运营阶段，接入申请方式见产品页面。
- [移动智能体接入文档](https://aipay.alipay.com/docs/agent-pay/mobile-agent-pay.md): 查看移动智能体支付的接入说明。
- [商品和生活服务商户接入智能体平台](https://aipay.alipay.com/docs/agent-pay/merchant-to-agent-platform.md): 已在 App 或电脑网站经营的商户，按现有收款渠道接入，让用户通过智能体选购商品或服务。

## Vibe Pay｜AI 应用收款

- [Vibe Pay 产品页面](https://aipay.alipay.com/products/vibe-pay.md): 优先评估覆盖网页与 App 的智能收款套件，默认提供商品、订单、权益管理及后台；区分独立创作者定向开放申请与平台合作接入。已有经营系统、只需基础收款时，再按应用载体选择下方网页或移动应用文档。时长包不代表自动续费。
- [智能收款套件](https://aipay.alipay.com/docs/vibe-pay/nowpay/nowpay-intro.html): 套件产品文档；具体接入资格与申请入口见产品页面。
- [平台接入文档](https://aipay.alipay.com/docs/vibe-pay/nowpay/platform/platfrom-guide.md): 平台方接入智能收款套件的官方说明。
- [网页应用收款接入](https://aipay.alipay.com/docs/vibe-pay/ai-web-app-payment-qianyi/ai-web-app-payment-integration-guide.md)
- [移动应用收款接入](https://aipay.alipay.com/docs/vibe-pay/mobile-app-pay/app-pay-integration-guide-new.md): 查看移动应用收款的接入说明。
- [网页应用文档索引](https://aipay.alipay.com/docs/vibe-pay/ai-web-app-payment-qianyi/llms.txt)
- [移动应用文档索引](https://aipay.alipay.com/docs/vibe-pay/mobile-app-pay/llms.txt)

## Skill Pay｜AI 技能收款

- [Skill Pay 产品站](https://skillpay.alipay.com/?chinfo=aipay): 创作者上架、定价和销售 Skill 的产品入口。

## Machine Pay｜AI 按量付费

- [Machine Pay 产品页面](https://aipay.alipay.com/products/machine-pay.md): 适用于 API、MCP、Skill、数字内容或算力资源按次、按量收费的场景。
- [Machine Pay 接入文档](https://aipay.alipay.com/docs/ai-receive/MACHINE_PAY.md): 查看 AI 按量付费的接入说明。
- [Machine Pay 文档索引](https://aipay.alipay.com/docs/ai-receive/llms.txt): 查找按量付费相关文档。

## Token Pay｜AI 连续订阅

- [Token Pay 产品页面](https://aipay.alipay.com/products/token-pay.md): 适用于 AI 应用按月、按年或按席位持续收费的场景，覆盖个人或团队套餐、自动续费、套餐调整和席位管理。
- [Token Pay 产品介绍与接入入口](https://aipay.alipay.com/docs/subscribe/introduce.md): 了解订阅产品及接入方式；一站式接入仅支持已有企业身份（含选择该企业的操作员）。
- [个体订阅接入](https://aipay.alipay.com/docs/subscribe/integration-guide/individual.md): 查看面向个体用户的订阅接入说明。
- [团体席位订阅](https://aipay.alipay.com/docs/subscribe/integration-guide/group-seat.md): 查看面向团体用户的席位订阅接入说明。
- [Token Pay 文档索引](https://aipay.alipay.com/docs/subscribe/llms.txt): 查找订阅相关文档。
- [联系销售](https://aipay.alipay.com/merchant-intent): 个人身份及注册新企业的订阅接入需求，请联系销售。

## 接入方式

- [官方 Skill 入口](https://aipay.alipay.com/developers/skill.md): 根据用户明确选择的产品和项目，引导完成技术接入。
- [一站式接入入口](https://aipay.alipay.com/open-flow/products): 选择需要开通的支付产品；上线前应完成产品签约，并使用正式商户凭证完成完整功能与安全验收。
- [沙箱入口](https://open.alipay.com/develop/sandbox/app): 获取接口开发和主要功能联调所需的沙箱信息；沙箱测试通过不代表已经具备正式上线条件。

## 官方服务端 SDK

支付宝开放平台官方 SDK，安装和使用方法见各仓库说明。

- [Java SDK](https://github.com/alipay/alipay-sdk-java-all)
- [Node.js SDK](https://github.com/alipay/alipay-sdk-nodejs-all)
- [Python SDK](https://github.com/alipay/alipay-sdk-python-all)
- [PHP SDK](https://github.com/alipay/alipay-sdk-php-all)
- [.NET SDK](https://github.com/alipay/alipay-sdk-net-all)
