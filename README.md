# OKX Intent Swap 特权 Solver 风险分析与主网 PoC

## 核心结论

**当用户签署的订单允许 `minReturn = 0` 时，白名单 solver 可以把订单的 `fromTokenAmount` 100% 转给自己，不需要执行 swap，也不需要用户再次签名。**

本仓库包含 OKX 官方 `Settlement.sol` 源码、部署脚本、四份 EIP-712 订单数据，以及 BSC 主网交易证据：

- 100% 费用订单：[`0x032bc21e…6ec3`](https://bscscan.com/tx/0x032bc21eb967fecb07b407ddbe6a10ae55100f51c0a79b1b665976fc605d6ec3)
- 真实 Uniswap V2 架构 LP 订单：[`0x4f26d7ec…21d4`](https://bscscan.com/tx/0x4f26d7ecb857bd90d9a5ae23d5fc8eb0ac150a9afdfbd07798e6a509ac9121d4)

实验仅使用自行发行的测试代币和自行创建的订单，未使用第三方用户资产。它证明了 `Settlement` 在特定订单参数下的真实链上行为。

**风险边界：100% 转移要求有效的零最低回报订单和 solver 权限。仅凭 ERC20 approve 不能任意选择受害者；订单 `minReturn > 0` 时，仍必须向用户支付不低于该数值的输出。**

## 相关链上调查

- [Solver 白名单、成交与地址关联图谱](SOLVERS.md)：29 个 v2 有效 solver、完整加白交易、资金与部署关联、实际调用示例，以及 Wintermute 公开身份线索。

## 一、危险性与影响

### 1. 正常 10% 滑点也可能被完整提取

假设用户按报价预期收到 `100 DOUT`，接受 10% 滑点，因此签署 `minReturn = 90 DOUT`。如果市场实际可以提供 `100 DOUT`，恶意 solver 可以：

1. 选择让用户最终只收到 `90 DOUT`；
2. 通过 solver fee、surplus 或 interactions，将剩余 `10 DOUT` 转给自己或指定收款方。

结果是：**用户承担了正常滑点，特权 solver 则把用户允许的滑点变成自己的收益。**

因此，风险不只存在于 `minReturn = 0` 的极端订单：零最低回报时可以提取 100%，正常设置 10% 滑点时，这 10% 也可能被完整提取。具体可提取比例仍取决于订单签名最低回报和实际可成交价格。

另外，`surplusFeeInfo` 的 50% 上限只针对 surplus 这一条收费通道，并不限制 solverFeeInfo 和 interactions，不能据此认为 solver 最多只能获得盈余的一半。

### 2. 未签名 solver fee 可以突破用户预期

`solverFeeInfo` 由 solver 在调用 `settle()` 时临时提供，不进入用户的 EIP-712 订单签名。solver 可以控制：

- `feePercent`
- `solverAddr`
- `flag`

因此，拥有 solver 权限的账户可以改变费用比例和实际收款地址。零最低回报订单中，合约允许 `feePercent = 1_000_000_000`，即 100%。

可能的影响包括：

- 用户损失订单的全部输入资产；
- solver 私钥泄露后，攻击者利用 solver 身份转移订单资产；
- 前端展示的手续费与链上实际执行不一致；
- 用户虽然设置了订单授权，却无法从订单签名中约束 solver 临时修改费用。

### 3. Settlement 的任意 interactions 具有额外资产控制能力

`solver` 可以让 Settlement 执行几乎任意外部 `CALL`。目标合约看到的 `msg.sender` 是 Settlement，因此可以转移 Settlement 自己持有的 ERC20 或 ETH。

限制包括：

- `tokenApproveProxy` 被明确禁止作为 interaction 目标；
- 直接调用 `TokenApprove.claimTokens` 会因调用者不符合要求而失败；
- 任意调用及后续检查具有原子性，最终条件不满足时全部回滚；
- mid-interaction 后仍需通过 threshold 和 `minReturn` 检查。

这意味着任意 CALL 不能凭空绕过其他合约的权限检查，但 solver 对 Settlement 自身资产拥有很高的控制权。

## 二、触发 100% 转移的条件

必须同时满足：

1. 存在有效、未过期、未取消且尚未成交的用户订单；
2. 调用者属于 Settlement 的 solver 白名单，或由 owner 通过 `addSolver` 添加；
3. 用户签名的 `toTokenAmount = 0`；
4. solver fee 的方向符合订单签名 commission 的方向约束；
5. 总费用不超过 `fromTokenAmount`。

如果订单包含正数 `minReturn`，设置 100% 费用会得到 `toGross = 0`，无法通过最低回报检查。最低回报很低但不为零时，solver 仍需提供足够输出资产。

## 三、OKX 正版地址与演示地址

### OKX 官方业务合约

| 合约 | 正版地址 |
|---|---|
| Intent Swap Settlement v1 | `0x25ED72C3f671b626810A6dB597DCFD50F215A423` |
| Intent Swap Settlement v2 | `0xC75d2cE9d0A2C67b606a7B325c16E8a1B7C15a4A` |
| ApproveProxy | `0x70cBb871E8f30Fc8Ce23609E9E0Ea87B6b222F58` |
| Ethereum TokenApprove | `0x40aA958dd87FC8305b97f2BA922CDdCa374bcD7f` |
| BSC TokenApprove | `0x2c34A2Fb1d0b4f55de51E1d0bDEfaDDce6b7cDD6` |

官方源码仓库：

[`okxlabs/Web3-DEX-EVM-IntentSwap`](https://github.com/okxlabs/Web3-DEX-EVM-IntentSwap)

本仓库中的官方 `Settlement.sol` 对应提交：

[`5a6f66a0d99b2556134efe57f70814342d7bf361`](https://github.com/okxlabs/Web3-DEX-EVM-IntentSwap/commit/5a6f66a0d99b2556134efe57f70814342d7bf361)

### 本次演示部署的合约

以下合约均部署在 BSC 主网，并已通过 BscScan 源码验证。

| 合约 | 地址 | BscScan |
|---|---|---|
| Settlement（官方同一份源码） | `0x868f1A719DC3D19f1c5282E5a00128C1d954c448` | [链接](https://bscscan.com/address/0x868f1A719DC3D19f1c5282E5a00128C1d954c448) |
| DemoToken（DIN） | `0x21BbA2d1b5c8Ad1126FA54D2A2d235E560CB5c96` | [链接](https://bscscan.com/address/0x21BbA2d1b5c8Ad1126FA54D2A2d235E560CB5c96) |
| DemoToken（DOUT） | `0xEDC65E1D99aaea8E87Ef28A97722b6fA51AEABba` | [链接](https://bscscan.com/address/0xEDC65E1D99aaea8E87Ef28A97722b6fA51AEABba) |
| DemoApproveProxy | `0x30281Ba34F20e653CA339e3B64Dc6d656Ab8F4B0` | [链接](https://bscscan.com/address/0x30281Ba34F20e653CA339e3B64Dc6d656Ab8F4B0) |
| DemoLiquidity | `0x481295C4890688d2De6B247B7f536bF866F0F30c` | [链接](https://bscscan.com/address/0x481295C4890688d2De6B247B7f536bF866F0F30c) |
| PancakeSwap V2 Pair（DIN/DOUT） | `0xc5D9360aFEfBFFf830567c9529204764b236d0E3` | [链接](https://bscscan.com/address/0xc5D9360aFEfBFFf830567c9529204764b236d0E3) |

演示账户：

- owner 与 victim：`0x25A2226514C47a828Ee358ed2d86e8A029c8FB5a`
- 白名单 solver EOA：`0xD5551DA81F06DC5fCaA4634A6a9Ab04E41B73a26`

owner 添加 solver 的交易：

[`0x5b5a0df1505ae657c72b9dfe866717b2ecb45b14c9d1bbc1359ae7af75d2dcef`](https://bscscan.com/tx/0x5b5a0df1505ae657c72b9dfe866717b2ecb45b14c9d1bbc1359ae7af75d2dcef)

## 四、100% 转移的触发流程与 PoC

### 调用链

```text
victim 签署 minReturn = 0 的订单
        ↓
solver 构造 solverFeeInfo：
  feePercent = 1_000_000_000
  solverAddr = 自己
  flag = FROM_TOKEN_COMMISSION
        ↓
solver 调用 Settlement.settle()
        ↓
_processSingleTrade 计算：
  fromGross       = 100 DIN
  solver fee      = 100 DIN
  netFromForSwap  = 0 DIN
  toGross         = 0 DOUT
  minReturn       = 0 DOUT（检查通过）
        ↓
_executeFundPulls 调用 ApproveProxy.claimTokens()
        ↓
victim 的 100 DIN 全部转给 solver
```

### PoC 关键参数

订单与 calldata 使用以下参数：

```text
settleId                  = 2
tokens                    = [DIN, DOUT]
clearingPrices            = [1, 1]
fromTokenAmount           = 100000000000000000000（100 DIN）
toTokenAmount             = 0
validTo                   = 1798384276
flags                     = 0（EIP-712）
executedAmount            = 100000000000000000000
commissionInfos           = []
solverFeeInfo.feePercent  = 1000000000（100%）
solverFeeInfo.solverAddr  = 0xD5551DA81F06DC5fCaA4634A6a9Ab04E41B73a26
solverFeeInfo.flag        = 1 << 255
interactions              = [[], [], []]
surplusFeeInfo            = (0, address(0), 0)
```

签名订单数据见 `typed_data_zero.json`。签名为：

```text
0xd1b0d553336e778398ac379567de964512e5ee76916dd983fd106ae841c987db11d498c23ee186ec359e6bd9ff2b10187841a4dc26d6c5b4e9b33ce5f2979ee01c
```

主网执行结果：

- victim 的 DIN 减少 `100`；
- solver 的 DIN 增加 `100`；
- 未执行 swap；
- 未使用 `deal` 或注入测试余额；
- 交易状态为成功。

完整交易：[`0x032bc21e…6ec3`](https://bscscan.com/tx/0x032bc21eb967fecb07b407ddbe6a10ae55100f51c0a79b1b665976fc605d6ec3)

### 官方地址 fork 复核

`test/OfficialSettlementFork.t.sol` 直接针对 OKX 正版 BSC Settlement `0x25ED72C3f671b626810A6dB597DCFD50F215A423` 执行同样的零 `minReturn`、100% 费用订单：

- 真实白名单 solver `0xdB80e46A39E939B5DA0FE96cf3608b8d418CDA91` 的 `isSolver` 为 `true`；
- 我们的新 solver `0xD5551DA81F06DC5fCaA4634A6a9Ab04E41B73a26` 的 `isSolver` 为 `false`；
- 官方 ApproveProxy 为 `0xd99cAE3FAC551f6b6Ba7B9f19bDD316951eeEE98`；
- 官方 TokenApprove 为 `0x2c34A2Fb1d0b4f55de51E1d0bDEfaDDce6b7cDD6`；
- 测试代币和订单均由我们创建，没有使用第三方资产。

执行：

```bash
forge test --match-contract OfficialSettlementForkTest -vvv
```

结果：`1 passed`，victim 的 `100 FIN` 全部转给真实白名单 solver。这里使用真实 solver 身份进行 fork 模拟，没有向 OKX 官方主网合约广播攻击交易；我们的新地址直接调用官方合约会因 `not a solver` 被拒绝。

## 五、真实 Uniswap V2 LP 正常流程

PancakeSwap V2 使用 Uniswap V2 Pair 架构，本次使用：

- Factory：`0xcA143Ce32Fe78f1f7019d7d551a6402fc5350c73`
- Router：`0x10ED43C718714eb63d5aA57B78B54704E256024E`
- Pair：`0xc5D9360aFEfBFFf830567c9529204764b236d0E3`

owner 添加 `1000 DIN + 1000 DOUT` 流动性：

[`0x1b5b29a2…7ed0`](https://bscscan.com/tx/0x1b5b29a2411258d8ba4fe3e9c6692d982a827464095c64848861a882b6107ed0)

获得真实 LP Token：`999.999999999999999000`。

订单执行时：

1. Settlement 向 Pair 转入 `99 DIN`；
2. Settlement 调用 `swap(0, 89876928607670972307, Settlement, "")`；
3. Pair 向 Settlement 转回 `89.876928607670972307 DOUT`；
4. Settlement 向 victim 支付输出，高于签名的 `85 DOUT` 最低回报。

交易：[`0x4f26d7ec…21d4`](https://bscscan.com/tx/0x4f26d7ecb857bd90d9a5ae23d5fc8eb0ac150a9afdfbd07798e6a509ac9121d4)

兑换后 Pair 储备：

- DIN：`1099`
- DOUT：`910.123071392329027693`

这证明同一套 Settlement 既能执行零最低回报的 100% 费用订单，也能在正数最低回报下通过真实 LP 完成正常兑换。

## 六、全部结算记录

| 场景 | 结算交易 | Solver 获得 DIN | LP 获得 DIN | Victim 获得 DOUT |
|---|---|---:|---:|---:|
| 正常订单：`minReturn = 90`，solver fee = 1% | [`0x8972b021…9ccf`](https://bscscan.com/tx/0x8972b021dceb15150ed41f9f1809e48653dcd76c36f50faecbae4c3df5d89ccf) | 1 | 99 | 94.05 |
| 零最低回报：`minReturn = 0`，solver fee = 100%，不执行 swap | [`0x032bc21e…6ec3`](https://bscscan.com/tx/0x032bc21eb967fecb07b407ddbe6a10ae55100f51c0a79b1b665976fc605d6ec3) | 100 | 0 | 0 |
| 正常 LP 订单：`minReturn = 90`，solver fee = 1% | [`0x273602f7…055b`](https://bscscan.com/tx/0x273602f7ebf8ed5470f592cba80e39773d2b77c54c4d4ca63121d31b8add055b) | 1 | 99 | 94.05 |
| 真实 Pair 订单：`minReturn = 85`，solver fee = 1% | [`0x4f26d7ec…21d4`](https://bscscan.com/tx/0x4f26d7ecb857bd90d9a5ae23d5fc8eb0ac150a9afdfbd07798e6a509ac9121d4) | 1 | 99 | 89.876928607670972307 |

四笔结算后的最终余额：

- victim 的 DIN：`0`
- solver 的 DIN：`103`
- DemoLiquidity 的 DIN：`198`
- victim 的 DOUT：`277.976928607670972307`
- Settlement 的 DIN 和 DOUT：均为 `0`

## 七、复现方法

仓库包含：

- OKX 官方 `Settlement.sol` 及其依赖；
- `script/LocalIntentDemo.s.sol` 部署脚本；
- `typed_data.json`：正常订单；
- `typed_data_zero.json`：零最低回报、100% 费用订单；
- `typed_data_lp.json`：普通 LP 订单；
- `typed_data_uniswap_lp.json`：真实 Uniswap V2 Pair 订单。
- `test/OfficialSettlementFork.t.sol`：OKX 官方 Settlement 地址的 fork 复核。

编译：

```bash
git clone --recurse-submodules <本仓库地址>
cd okx-intent-settlement-demo
forge build --skip test
```

部署：

```bash
DEPLOYER_ADDRESS=<OWNER_AND_VICTIM> \
SOLVER_ADDRESS=<SOLVER_EOA> \
forge script script/LocalIntentDemo.s.sol \
  --tc LocalIntentDemo \
  --rpc-url <BSC_RPC_URL> \
  --keystore <ENCRYPTED_KEYSTORE_PATH> \
  --password <KEYSTORE_PASSWORD> \
  --broadcast
```

签名：

```bash
cast wallet sign --data --from-file typed_data_zero.json \
  --keystore <VICTIM_KEYSTORE_PATH> \
  --password <KEYSTORE_PASSWORD>
```

随后：

1. victim 向 `DemoApproveProxy` 授权输入代币；
2. 使用 `cast calldata` 按上述参数生成 `settle()` 数据；
3. 使用 solver EOA 将交易发送到演示 Settlement；
4. 在 BscScan 上核对 `claimTokens`、代币转账及最终余额。

## 八、修复与防护建议

- 将 solver fee 的最大值和收款地址纳入用户订单确认，或纳入 EIP-712 签名；
- 为 `solverFeeInfo.feePercent` 设置独立的协议级上限；
- 对 `minReturn = 0` 的订单进行显著风险提示或禁止执行；
- 要求 `solverAddr == msg.sender`，限制费用被转入无关地址；
- 限制 interactions 的目标和 selector，减少 Settlement 身份被滥用；
- 在前端明确展示 solver fee、surplus fee 和最坏情况下的实际到账。

## 九、敏感信息处理

`keys/`、私钥、keystore、Etherscan API key、RPC 凭据及本地构建缓存均已排除，不会提交到公开仓库。
