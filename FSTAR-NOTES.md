# FStar / FTS STAR — 子生态（"子币"）观察记录

采集：2026-12-11，来源 fatris.fans 主 bundle（index-BGuEII4o.js）。

## 现状

- 官网 V9 代码中存在子生态入口：路由 `/dapp/v9/fstar`，页面标题 **「FStar / FTS STAR」**，页面内提供「返回**母币** FTS」链接——母币/子生态结构即社区所称"子币"概念的实际形态。
- 页面自述：「双生态前端模块已开启。**真实合约、报价和风控配置完成前**，不展示资产操作，也不发送交易。」
- 入口开关当前硬编码关闭（`K=false`），访问 `/fstar` 会被立即重定向回 `/dapp/v9`。
- 模拟数据壳（V9Shell/V9MockPage）中出现 `fstar` 钱包字段与 `fstar` 独立熔断（`breakers.fstar.tripped`，提示语「FStar 全局熔断期间暂停领取/暂停资金退回」），但所带地址（0x228d875D…、0xDDfbB771…）链上**无字节码**，属演示数据。

## 链上核查结论

- 全站环境键中**不存在**任何 FSTAR/子币代币地址键。
- 9 个 V9/登记表合约字节码均**无 ERC20 特征**（name/symbol/totalSupply/approve/transfer 选择器缺失或非代币结构）。
- 「子币」「紫币」字样（含 Unicode 转义形式）全站零命中。
- 公开网络检索无任何 Fatris 子币讨论；出现的同名 FSTAR（Future Star，0x6f8f…7d39c4，100T 总量）为**无关同名项目**，勿混淆。

## 结论

FStar 子生态 = 前端已预留、合约未配置。当前**没有任何子币合约可以存档**；待官网公布 FStar 真实合约地址与 ABI 后再行核验归档。
