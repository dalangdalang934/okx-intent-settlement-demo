# OKX Intent Swap Solver 白名单、成交与地址关联图谱

> 数据范围：Ethereum 主网，快照区块 `26719251`（2026-12-27）。
> 合约：[Intent Settlement v1](https://etherscan.io/address/0x25ED72C3f671b626810A6dB597DCFD50F215A423) · [Intent Settlement v2](https://etherscan.io/address/0xC75d2cE9d0A2C67b606a7B325c16E8a1B7C15a4A)
> 官方源码：[okxlabs/Web3-DEX-EVM-IntentSwap](https://github.com/okxlabs/Web3-DEX-EVM-IntentSwap)
> 返回：[特权 Solver 风险分析与主网 PoC](README.md)

## 结论摘要

- Settlement v2 当前有 **29 个有效 solver**：**20 个 EOA、5 个 EIP-7702 账户、4 个合约**。
- v2 最近 24 小时有 **25 笔结算、25 笔订单**；最近 7 天有 **388 笔结算、389 笔订单**。
- v1 当前有 **33 个有效 solver**，但上述两个时间窗口内均未检索到结算事件。
- **白名单不等于 OKX 自有账户名单。** `0x51c72848…2a7f` 被多个第三方标签源标为 Wintermute Market Maker。
- 链上还发现多个共用 gas 来源、直接资金转账和共同部署者的地址组。资金关联可以证明运营联系，不能单独证明最终受益人或私钥归属。

## 1. 合约与成交概览

两个 Settlement 版本的 owner 均为：

[`0xAcE2B3E7c752d5deBca72210141d464371b3B9b1`](https://etherscan.io/address/0xAcE2B3E7c752d5deBca72210141d464371b3B9b1)

| 合约 | 当前有效 solver | 24h `Settlement` | 24h `Trade` | 7d `Settlement` | 7d `Trade` |
|---|---:|---:|---:|---:|---:|
| v1 `0x25ED72C3…A423` | 33 | 0 | 0 | 0 | 0 |
| v2 `0xC75d2cE9…a4aA` | 29 | 25 | 25 | 388 | 389 |

统计口径：

- `Settlement(address indexed solver, uint256 indexed settleId)`：每次批量结算。
- `Trade(...)`：结算内包含的用户订单数量。
- 这里统计的是链上事件数量，不是美元名义成交额。
- 快照时最近一笔 v2 结算：[0x8efc98a6…8a42](https://etherscan.io/tx/0x8efc98a6cfa8d7b9729ffadd89a87fe3a1a7b0d7fe30fd297bff14675b0c8a42)。

最近 7 天最活跃的五个 solver：

| Solver | 类型 | 结算数 | 占 7 天结算比例 |
|---|---|---:|---:|
| `0xdb80e46a…da91` | EOA | 66 | 17.0% |
| `0xaaaaccce…e53c` | EIP-7702 | 58 | 14.9% |
| `0xbeea0146…4000` | EIP-7702 | 41 | 10.6% |
| `0x954d8b0b…1bcd` | EIP-7702 | 36 | 9.3% |
| `0xfbc546f2…575e` | 合约 | 35 | 9.0% |

## 2. 白名单中的外部机构线索

最明确的公开身份是：

**`0x51c72848c68a965f66fa7a88855f9f7784502a7f`**

- 公开标签：**Wintermute Market Maker**。
- 合约源码名称：`Bot`。
- 合约部署交易：[0xea71b7a0…fa64](https://etherscan.io/tx/0xea71b7a024ff0b40fcd4dcec4e03259c33819029cbc75857911d77741153fa64)。
- 部署者：`0x9f2a049145af1ee33ee1de8adc0e62041761cc5d`。
- 第三方身份来源：[RootData](https://www.rootdata.com/address/0x51c72848c68a965f66fa7a88855f9f7784502a7f)、[Dune 标签](https://dune.com/queries/3692628)、[Ethscanner](https://ethscanner.io/address/0x51c72848c68a965f66fa7a88855f9f7784502a7f)。

这说明至少白名单中存在被公开标记为外部做市商的合约。其余地址目前没有找到足够可靠的公开实名标签，因此不在本报告中强行归属机构。

## 3. 地址关联与交易证据

### 3.1 `0x428385d1…f549` 向四个 solver 分别充入 `0.01 ETH`

| 收款 solver | 金额 | 交易 |
|---|---:|---|
| `0xd61c1f5d88a0a911dc911bdba20e112243a6be43` | 0.01 ETH | [0xcecfbc1c…f18e](https://etherscan.io/tx/0xcecfbc1c178217e0081d48e039d5f910c9c465413abd01f264bf59be7234f18e) |
| `0x7310582ccb0870fca287f7a8252217aebb609310` | 0.01 ETH | [0x6e5d0a11…da00](https://etherscan.io/tx/0x6e5d0a11c236ab0fa01d691f366b8cd84987410ce13a0bb7eb0e036ea339da00) |
| `0x7e4c00bdf9dab0ca4b1d2d32337b82fe22d4bdd0` | 0.01 ETH | [0xf22bc456…e89e](https://etherscan.io/tx/0xf22bc456416609e2da5f1ece6418a2fc644a4063a3e5bccbacbc345df4b45e89) |
| `0x073bcbc0e5cf2b5163eee0d0c58b8f0dff3a3c19` | 0.01 ETH | [0x6e1226f8…c2c](https://etherscan.io/tx/0x6e1226f8e61e971f7856abeb036c7c6e2967e7382c7e2e3c37ea98a1a0790c2c) |

共同 gas 地址：[`0x428385d10488b9ed5c2b335c46ae27cacadbf549`](https://etherscan.io/address/0x428385d10488b9ed5c2b335c46ae27cacadbf549)。

### 3.2 `0x16575aad…eda9` 向三个 solver 供 gas

| 收款 solver | 金额 | 交易 |
|---|---:|---|
| `0x24fbbcb40ed604233fbc7983c587d5fbbdc19172` | 0.01 ETH | [0xa2c07dbb…a780](https://etherscan.io/tx/0xa2c07dbba141612c7d8dca5698d3b92e68e5538b8dcf4be8b6ae7f04e2a78066) |
| `0x8141b20a348ad9a38580413444bf562a354ef09a` | 0.008 ETH | [0xd7fe6514…4fa4](https://etherscan.io/tx/0xd7fe651487409be9bb558a2c7f39cc44ff93a935ff73daabd2085d85398a9fa4) |
| `0xce7098441f7eb495c51ab77a318c328a3656ba37` | 0.05 ETH | [0x3ef3498f…a0e](https://etherscan.io/tx/0x3ef3498f36b3adebaddc251f905196caa66d5c8dc101bb46ce0c2d45b745e60a) |

共同 gas 地址：[`0x16575aada6b1140f6c263f426764ffea08e3eda9`](https://etherscan.io/address/0x16575aada6b1140f6c263f426764ffea08e3eda9)。

### 3.3 `0xbf381e1c…3118` 向三个 solver 分别充入 `0.02 ETH`

| 收款 solver | 金额 | 交易 |
|---|---:|---|
| `0xfd13b2b7ab77ee42dd28df7dc07752efe5ac7e02` | 0.02 ETH | [0x51b74930…a0e](https://etherscan.io/tx/0x51b7493019baaa990b0ce60d52e699464d468a79d87622ebb05a1042336e0a4e) |
| `0x5a004142160a7efce1a14256e718f1a377ff8b80` | 0.02 ETH | [0x59669645…b4c2](https://etherscan.io/tx/0x59669645888d5a130a047bca06f9e2b55d339c494ad0204456e42d884274b4c2) |
| `0xf7100e7bbcbfedd3254fe0ff158952120ad2ea87` | 0.02 ETH | [0x9d99aa67…a6e](https://etherscan.io/tx/0x9d99aa672cccd25f535a2135b8fd531a29447ea73513bd58951ac6e655cd986f) |

共同 gas 地址：[`0xbf381e1cbfdb0d02f3800010e490130d3dc73118`](https://etherscan.io/address/0xbf381e1cbfdb0d02f3800010e490130d3dc73118)。

### 3.4 `0xabaa9dba…`、`0xc5dbd218…` 与 `0xdb80e46a…` 的资金联系

直接转账：

- `0xabaa9dba…` → `0xc5dbd218…`，`0.16 ETH`：[0x810e143e…33fd](https://etherscan.io/tx/0x810e143e586d67a30e1104a98186a20535901f1ec41ffa297480e6c4a43433fd)。

上游资金路径：

```text
0x00799bbc…079c
  ├─→ 0x28c6c062…1d60 → 0xdb80e46a…da91
  └─→ 0x21a31ee1…5549 → 0xabaa9dba…71c2 → 0xc5dbd218…f1b2
```

对应交易：

| 路径 | 交易 |
|---|---|
| `0x00799bbc…079c` → `0x28c6c062…1d60` | [0x7671e86a…f219](https://etherscan.io/tx/0x7671e86accfb3cd75a9000e2d7eabced7fedab72aadeb93a4232cf1729b4e219) |
| `0x00799bbc…079c` → `0x21a31ee1…5549` | [0x66f8ad7e…4f86](https://etherscan.io/tx/0x66f8ad7ed22c30a2cb36d8400a5fba2be3d3ad1e26b29ca95c7d200fc4544f86) |
| `0x28c6c062…1d60` → `0xdb80e46a…da91` | [0x8339e869…f57e](https://etherscan.io/tx/0x8339e869b8055dad54983db81c3f93d13165bf9712bb736120c793fda14e057e) |
| `0x21a31ee1…5549` → `0xabaa9dba…71c2` | [0x682b19ed…80dc](https://etherscan.io/tx/0x682b19ed16db14785d151eeb51c9379d45524eea2d87ac7e4d5fda42db9a9f80) |

这是间接资金关联，不能单独作为共同控制的证明。

### 3.5 两个 solver 合约由同一地址部署

部署者：[`0x896f1d08419f8cffad87b7c7f6eb17bc8da02685`](https://etherscan.io/address/0x896f1d08419f8cffad87b7c7f6eb17bc8da02685)。

| 合约 | 部署交易 |
|---|---|
| `0x6df7bd661daadbc9dcd7c04db50ee7dae72b6277` | [0x2746c4be…adc1](https://etherscan.io/tx/0x2746c4bec6a0b77698d7cd16cb1206875692a36f950f3e0cdcdcb4c8d566adc1) |
| `0xfbc546f2e6f6eab8596ed1f04a2b67d2b77b575e` | [0xf85f24c2…d9eb1](https://etherscan.io/tx/0xf85f24c290378be8f563b35ea5de18ed7bd9e79d4234461f6a74125247d99eb1) |

## 4. 实际结算调用路径示例

| Solver | 外部交易发送者 → 调用目标 | 示例交易 |
|---|---|---|
| `0xdb80e46a…da91` | EOA → Settlement v2 | [0x9955986b…9c0a](https://etherscan.io/tx/0x9955986b9a77b0062beece227e24eec6ce8b700bd5cf8da7a53bdd6fa9879c0a) |
| `0x000003086…abe1` | 7702 账户 → Settlement v2 | [0x2dbacec2…68c9](https://etherscan.io/tx/0x2dbacec24b24f9cc44d874c1d621016b83a036936dcfb47ce03fd52e7a1868c9) |
| `0xaaaaccce…e53c` | 7702 账户自身 → 7702 账户自身，再调用 Settlement | [0xda99cbdf…55d5](https://etherscan.io/tx/0xda99cbfddf9ecbf95d90020111526eb073c2f6dfef4508f5395ebb8f36e055d5) |
| `0xbeea0146…4000` | `0xbeea7d1e…4001` → 7702 solver 账户 | [0xbe8f8495…57f1](https://etherscan.io/tx/0xbe8f84955d271458495019d3cc32bc562b29ba60bbe00e1071c66b7d8ecf57f1) |
| `0xfbc546f2…575e` | `0x402bcd1b…1dda` → solver 合约 | [0xf6091639…f8c](https://etherscan.io/tx/0xf60916393775d4ad956d1735e9e331c41676dbc99a28b9f0c29c8db5a9615f8c) |

不同的调用路径说明这些 solver 使用了不同的账户与执行架构。

## 5. v2 完整有效白名单

以下 29 个地址在快照区块均通过 `isSolver(address) == true` 复核。
“加白交易”是 owner 调用 `addSolver(address)` 的交易；成交数为上述 7 天窗口内的 `Settlement` 事件数。

| Solver | 类型 / 7702 委托实现 | 公开身份 | 加白交易 | 7d 成交 |
|---|---|---|---|---:|
| `0xdb80e46a39e939b5da0fe96cf3608b8d418cda91` | EOA | — | [`0x6c5260bf…`](https://etherscan.io/tx/0x6c5260bf0a02bb57e0c6da86ae386e3e88164ad0da5de666697d9a7a2919848a) | 66 |
| `0xf7100e7bbcbfedd3254fe0ff158952120ad2ea87` | EOA | — | [`0x49d7ad7f…`](https://etherscan.io/tx/0x49d7ad7f8f67210e5ae2e83ad2b14766180367c8403cb3c04e48c7e355612680) | 20 |
| `0x5a004142160a7efce1a14256e718f1a377ff8b80` | EOA | — | [`0xc9710080…`](https://etherscan.io/tx/0xc971008050d23eb87c56f628fa217c731575252ed7ae387567431669f9e508b3) | 19 |
| `0xfd13b2b7ab77ee42dd28df7dc07752efe5ac7e02` | EOA | — | [`0xaab255b1…`](https://etherscan.io/tx/0xaab255b13d03b6a446a8df11b72210fa299a6cbfbbf8061bac81bb2ba889d9ea) | 19 |
| `0x0270ce9d9c8ae0bfb6333d216efed90042b877d6` | EOA | — | [`0x644a669b…`](https://etherscan.io/tx/0x644a669b45cec8d42444cf192871f3381a26df9ad4671db74a99a620a2e25009) | 15 |
| `0x52a46016fdc6b260332191dd4b17f823cfa2cd51` | EOA | — | [`0xe92c2b97…`](https://etherscan.io/tx/0xe92c2b97168df8520d653f5f2341a11d022a91f823ffc2a0d4c50bfdc07ed4b1) | 14 |
| `0x39419e2f124a2bff928c64494bff67bae96c83d3` | EOA | — | [`0x84e77d96…`](https://etherscan.io/tx/0x84e77d96ff17a53cffb0bb79545380f93539a5547721e990d8f499c44a88266e) | 6 |
| `0x24fbbcb40ed604233fbc7983c587d5fbbdc19172` | EOA | — | [`0xaf6706f4…`](https://etherscan.io/tx/0xaf6706f4b9374fc5d8b35a3fde20e986b47111bab33b89a9d283fa2b2ebfeda8) | 3 |
| `0x073bcbc0e5cf2b5163eee0d0c58b8f0dff3a3c19` | EOA | — | [`0x93f17f90…`](https://etherscan.io/tx/0x93f17f900b12056bb7b468b2b8531259df87c37000419281cd86e1045c85b745) | 2 |
| `0x7310582ccb0870fca287f7a8252217aebb609310` | EOA | — | [`0x92a3108c…`](https://etherscan.io/tx/0x92a3108c294c41c8da307fb893f20ea5e4f6240f0b2a3595e780bc7522c0b5e5) | 0 |
| `0x7e4c00bdf9dab0ca4b1d2d32337b82fe22d4bdd0` | EOA | — | [`0x25e0ea1b…`](https://etherscan.io/tx/0x25e0ea1b80cafa570c45ecaf868f3ccaa46d36d9b132918b24fbd4890d9c0169) | 0 |
| `0x8141b20a348ad9a38580413444bf562a354ef09a` | EOA | — | [`0x0169b31c…`](https://etherscan.io/tx/0x0169b31cb81502e925fa2c4d799e4044a1a6699fe2913116acc24173e4f2fd63) | 0 |
| `0x95a58c6c4e6ea421dd62e7b36dbb1d5469eed461` | EOA | — | [`0xf2e71ca4…`](https://etherscan.io/tx/0xf2e71ca42863cfb9989cfbbddd1a68a938f3289564f5da8c15173cd831979213) | 0 |
| `0xa4cfa583885f83cd19c067f42e32049e0dcfedd4` | EOA | — | [`0x0409059d…`](https://etherscan.io/tx/0x0409059dcc9b6853eced746b781312dea7b032da25858d10b4a9d42a6058a3d6) | 0 |
| `0xabaa9dba81ad2115804b3be702f39c14dcba71c2` | EOA | — | [`0x5f5b522c…`](https://etherscan.io/tx/0x5f5b522c3210ab99d1ddd064417b7262d4c3816f2a3574056887bb23e2b3d982) | 0 |
| `0xb4a0dcec526fb2d912645954849763a8f2608a11` | EOA | — | [`0xf742ccc6…`](https://etherscan.io/tx/0xf742ccc679ff49f46be8d3f9579318ba7e1e94810808566b9d7f8ce3c73905ee) | 0 |
| `0xc5dbd21858d47184f87757363e369b16097ef1b2` | EOA | — | [`0xa99b6e10…`](https://etherscan.io/tx/0xa99b6e1096ab9192422b8048efb0ccaac23bc91e6fa4e5b00f50e40923b282c1) | 0 |
| `0xce7098441f7eb495c51ab77a318c328a3656ba37` | EOA | — | [`0x414aa624…`](https://etherscan.io/tx/0x414aa624040daa28f3467f4337e79d7d0a44d46d501fcd2be95916524ff2b24a) | 0 |
| `0xd61c1f5d88a0a911dc911bdba20e112243a6be43` | EOA | — | [`0xccaa2303…`](https://etherscan.io/tx/0xccaa230355109ef9abc2643ceefc181d85fc4af6dde064f9f11a20f9af4d0519) | 0 |
| `0xdbb1699cc7dfbdb8cc860e34c0a7eba5f3510aff` | EOA | — | [`0x29ef5342…`](https://etherscan.io/tx/0x29ef5342dc538f5d5eeecb5ebbcbad1bd20d75b268e7b5b871bbde16faae39df) | 0 |
| `0xaaaaccce99c9e7dd8b85a25199d71c6ee16ea53c` | 7702 → `0xfd19fb0097f00c00690000ce081b000056072d9a` | — | [`0xadd078f5…`](https://etherscan.io/tx/0xadd078f51c1be3f016a8fc6b0fbba2e2725023657861040fa08d1e62113b566b) | 58 |
| `0xbeea0146555e22667f3e667b8162ec87a8104000` | 7702 → `0x55213298eac55a7458f75dae3cd98d0546a99744` | — | [`0x6d09feab…`](https://etherscan.io/tx/0x6d09feab57aee9b77797f18dab32e41f70b4d781098764a5f350546f79dae9fe) | 41 |
| `0x954d8b0b3f3f19532218a77364b80f118c1d1bcd` | 7702 → `0xb48c12a16d4b4700b7e7edf5188824d31b4a0c3d` | — | [`0x72889cec…`](https://etherscan.io/tx/0x72889cecd5a319eb33d1ca6f3dca9b2dfe82285c9b7f3e380ee13a9b92f6ebf0) | 36 |
| `0x000003086bb9bf65ab6ec8404ebd44f187b2abe1` | 7702 → `0x63c0c19a282a1b52b07dd5a65b58948a07dae32b` | — | [`0x9d17fcae…`](https://etherscan.io/tx/0x9d17fcae366f26d203f48251d53e3b0a2016dfe780d44f9fd61a94cd39e03c10) | 30 |
| `0xb498a677219d2c634dbea83f8b451fad33d9db9f` | 7702 → `0x9a8feeefdb96fbdca5cbb8c195501955c86918d7` | — | [`0x5f87d904…`](https://etherscan.io/tx/0x5f87d9044add523464d4e04786ea042f5d4e5aa42a8bd358c3120c176ac6c3e5) | 1 |
| `0xfbc546f2e6f6eab8596ed1f04a2b67d2b77b575e` | 合约 | — | [`0x513877e9…`](https://etherscan.io/tx/0x513877e991dd94f9c68b5630a3d5cbbf4d19c228172899766c392a5fe1af619a) | 35 |
| `0x41dee1855293e4450cd67459047f372d4d818143` | 合约 | — | [`0x8e3ca0ea…`](https://etherscan.io/tx/0x8e3ca0ea8379d909fa4914cf03b0784a894ac4f8937574579627fa08223f335f) | 23 |
| `0x51c72848c68a965f66fa7a88855f9f7784502a7f` | 合约 | Wintermute（公开标签） | [`0x6e20a99e…`](https://etherscan.io/tx/0x6e20a99e511cbd03f9d43f1d00493402cb084cc3cfdae9964cc77e81fc83bb9a) | 0 |
| `0x6df7bd661daadbc9dcd7c04db50ee7dae72b6277` | 合约 | — | [`0xab34556b…`](https://etherscan.io/tx/0xab34556bf1c04c2d778a17c9da0fcf58d9461bd195a4d4dd0678f6553bc22746) | 0 |

## 6. v1 白名单差异

v1 的 33 个有效地址相当于：上述 v2 列表移除 `0xfbc546f2…575e`，再加入以下 5 个地址。

| v1 额外有效地址 | 加白交易 |
|---|---|
| `0x2b58a81f110d574bc6b2d2388d370e7cdc994110` | [`0xafcde84c…`](https://etherscan.io/tx/0xafcde84ca06262cf9902061428ac848f79af79c2ff3356c188daf640f5556564) |
| `0xe374945aea24ce83d20150846202ad343d906810` | [`0x2d1d836e…`](https://etherscan.io/tx/0x2d1d836ed83e624d841f16eb80dcbec7cb6a66c63e1375043aee1b9b92e78605) |
| `0x7385655eb60047a25f30004af456f69f0bede52d` | [`0x46224012…`](https://etherscan.io/tx/0x462240129b8cb82cb3897c872b35644d5b51590a95542e6593cc66e158c5aba6) |
| `0xed807984326b2d5fd74a74d01ff7eaf032b03151` | [`0xb0c240ed…`](https://etherscan.io/tx/0xb0c240edc750470defd2d8f28623f27cf8fda7b5cc4d8b4cc556ede9f5388124) |
| `0x96658d4f26c5969af1cb59bbfe2cad1084df29c3` | [`0x0ddd7a28…`](https://etherscan.io/tx/0x0ddd7a2896d75d07caed5a55c5cceea442b27cabb625acab7f225526f0ae3901) |

已移除的 v1 地址：

| 地址 | 加白交易 | 移除交易 |
|---|---|---|
| `0x5abf80d2cb8f842ee536169818e1b8cd361949df` | [0x812bb8bc…](https://etherscan.io/tx/0x812bb8bc2459001dc9905a412ab689122827b0e5824ca46de69d2b63889680dc) | [0x0705535b…](https://etherscan.io/tx/0x0705535bb28ac46c368d931f887f6a268ad14a68d2d8ea2ab00d26facb73273e) |
| `0x2c0552e5dcb79b064fd23e358a86810bc5994244` | [0xe94d594a…](https://etherscan.io/tx/0xe94d594aa6efeffeda1a3293bbffba6bb94c9b5ae3ace6430abbfc208809ab33) | [0x2800ba9f…](https://etherscan.io/tx/0x2800ba9f00d279a19560456aeef1b4f24df5ce41b5f17b4a25bc11e1bc6fe727) |
| `0x31836721ae0bd143f324b86d9c6021bee6663855` | [0x7437d2d4…](https://etherscan.io/tx/0x7437d2d43f25c1c10c126b2469fa273706f95d7878219add800d8909a2c97cdb) | [0x77d3b7ef…](https://etherscan.io/tx/0x77d3b7efc2a95e0218e50f75e1aa01d2cc6a8970f07370d790a150a38815b508) |

## 7. 证据边界与复核方法

- 白名单状态：`SolverAdded` / `SolverRemoved` 事件与当前 `isSolver(address)` 联合判断。
- 成交数量：按 Settlement 合约的 `Settlement`、`Trade` 事件统计。
- 账户类型：通过 `eth_getCode` 区分 EOA、EIP-7702 委托账户与普通合约。
- 地址关联：只使用真实链上转账、合约部署及交易调用路径，不把共用协议接口直接当成共同所有权。
- 机构名称来自第三方公开标签，不等同于机构亲自签署的归属声明。
- 本报告仅覆盖 Ethereum 主网，未将 BSC 数据混入统计；白名单和成交数会随新区块变化。
