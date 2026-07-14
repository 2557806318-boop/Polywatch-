# PolyWatch + ChainPulse

本地运行的双引擎交易情报工具：

- **PolyWatch**：从 Polymarket 公开数据中筛选高体量、高历史正收益率账户，只提醒其擅长领域的新公开交易。
- **ChainPulse**：扫描多条链的新交易池，检测 5 分钟涨幅，并在流动性、成交量、买卖活跃度与免费风险检测全部通过后提醒。

两套服务互不覆盖：PolyWatch 使用端口 `8788`，ChainPulse 使用端口 `8789`；规则、状态和提醒历史也分别保存。

## 启动

1. 复制 `.env.example` 为 `.env`，填写 CoinGecko 免费 Demo Key 与邮箱 SMTP 授权码。
2. 启动全部服务：

```powershell
npm run all
```

3. 打开任一页面：

- PolyWatch：`http://127.0.0.1:8788`
- ChainPulse：`http://127.0.0.1:8789`

两个页面顶部可以互相切换。也可以分别运行 `npm run polywatch` 和 `npm run chainpulse`。

## 默认 ChainPulse 规则

- 5 分钟涨幅至少 200%
- 流动性至少 50,000 美元
- 5 分钟成交额至少 10,000 美元
- 5 分钟至少 20 笔交易，且买卖双方各至少 5 笔
- GoPlus 风险分不得高于 39；Ethereum、BSC、Base 额外进行 Honeypot.is 卖出模拟
- 相同代币提醒冷却 120 分钟

风险 API 未覆盖、检测失败或出现明显合约权限风险时，默认不提醒。

## 数据与安全

- PolyWatch 使用 Polymarket 公开 Data API。
- ChainPulse 使用 CoinGecko Onchain Demo API；Robinhood Chain 使用官方公共 RPC 做在线探测。
- 邮箱授权码和数据 Key 仅保存在被 Git 忽略的本地 `.env`。
- 两套服务都不会下单、连接钱包或访问交易账户。
- 自动风险检测不能保证代币安全，提醒不构成投资建议。
