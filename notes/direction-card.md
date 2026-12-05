# Homing · 项目方向卡

**一句话**：监听用户登记过的每个钱包在 Ethereum Sepolia / Base Sepolia 上的 ERC-20 转出（`Transfer`，topic1 = 钱包地址），再用 Reactive 的 Cron 定时检查；某个钱包沉默超过设定时间，就在 Sepolia 上回调 Vault，把它的代币归集回主钱包；所有钱包都沉默太久，继承人可以领取。

**赛道**：2 · Set It and Forget It（个人自动化）

**目标用户和真实场景**

- 有多个钱包的普通用户：空投小号、测试钱包、换手机前的旧钱包，钱还在链上，人已经忘了。
- 想给家人留后路的人：自己不在了，家人不知道有哪些钱包，钱就永远丢了。
- 现在怎么解决：靠自己记、写在纸上，或者用托管 / 交出私钥的继承方案（Casa、Ledger Recover 等），或者交易所那种定时归集（Ripple Custody、BitGo），都不适合个人、且大多要交出控制权。

**最小 Demo（第 2 周结束前跑通的链路）**

1. 钱包在 WalletRegistry 自己登记 → Reactive 合约收到 `WalletAdded`，动态订阅它的转账。
2. 钱包转出代币 → `react()` → 回调 Vault `onActivity`，倒计时重置。
3. 钱包沉默超时 → Cron 触发 `react()` → 回调 Vault `onSweep` → Vault 复核后把代币搬回主钱包。

已在测试网跑通，交易见 [README（“一条完整链路，逐步看”一节）](../README.zh-CN.md)。

**组队**：3 人

| 成员 | GitHub | 分工 |
| --- | --- | --- |
| Yilin | sgxy975-bit | 项目负责人、产品设计；Reactive 合约、Vault v2 安全修复、部署与演示脚本、测试网运行、文档、网页联调 |
| bee | Monay69 | WalletRegistry 与 Vault 第一版 |
| 方瑜 | yufangyuri | 网页设计 |
