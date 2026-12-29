<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./galen-dark.svg">
  <img src="./galen-light.svg" alt="Galen · Fintech Architect" width="100%">
</picture>

你好，我是 **Galen**，在北京做金融系统架构设计。我关注交易一致性、故障恢复和系统演进。

### 一笔转账超时了，能再试一次吗？

超时只说明调用方没等到响应。假如账已经记了，回执却在路上丢了，第二次请求该怎么处理？

<details>
<summary>展开看一个幂等设计的例子</summary>

假设转账只涉及同一个数据库里的两个账户。目标是让**同一笔转账最多记一次账**。

1. **认出同一笔交易。** 客户端首次提交前生成请求号，重试时沿用它。服务端对「调用方 ID + 请求号」设置唯一约束，同时保存收款方、金额和币种，用来核对重试请求。
2. **让结果和账一起落库。** 在同一个数据库事务中登记请求、完成借贷记账并保存结果。遇到重复请求时，先核对参数。参数不同就拒绝，参数相同且原交易已成功就返回原结果。
3. **故意丢一次回执。** 在事务提交后、响应发出前断开连接，再用原请求号并发重试。检查所有成功响应是否指向同一笔交易，账本上是否只有一组借贷记录。

如果记账由外部渠道完成，本地事务无法保证对方只记一次账。这时还要考虑渠道的幂等约定、交易查询和对账。

</details>

[和我聊聊系统设计 ↗](https://github.com/gjmhandsome/gjmhandsome/issues/new)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./trail-dark.svg">
  <img src="./trail-light.svg" alt="2018–2026 公开贡献按周和星期叠加。绿色代表贡献，橙色是贪吃蛇轨迹，最终拼出 GALEN。" width="100%">
</picture>

<sub>按周和星期叠加历年公开贡献。绿色代表贡献，橙色是蛇的轨迹。</sub>
