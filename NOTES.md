# 档案说明

- 本仓库仅存档 fatris.fans 前端 bundle 中已出现的 **V9 合约 ABI 与前端业务规则**，不含任何合约部署代码。
- 采集时间：2026-12-06。采集时 V9 尚未开放：`VITE_P2_V9` 开关未置 1，五个 V9 合约地址（QUEUE / POSITION_VAULT / QUOTA_MARKET / MIGRATION_HELPER / READ_ADAPTER）均未公布，页面提示「合约部署和公开配置完成后开放」。
- `raw-abi-chunk.js` 为站点原始压缩 chunk（`https://fatris.fans/assets/abi-DJNibkJD.js`）；六个 `V9-*.abi.json` 是其中按用途拆分的人读 ABI（ethers.js human-readable 格式）。
- `v9-contracts.json` 记录环境变量键名、当前状态、共享地址与前端可见的业务规则。
- ABI 为前端声明，合约实际部署后需以链上字节码与浏览器验证源码为准。
