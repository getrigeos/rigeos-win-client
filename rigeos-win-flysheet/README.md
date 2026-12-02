# rigeos-win-flysheet

每个 JSON 是一个可粘贴的飞行表，不含钱包，矿池均为 TLS 连接。

| 文件 | 币种 | 矿池 | 矿工 |
| --- | --- | --- | --- |
| [PEARL-Peryn-珍珠币-Peryn矿池.json](PEARL-Peryn-珍珠币-Peryn矿池.json) | PEARL | [Peryn](https://peryn.ai/mine) | pfminer |
| [PEARL-PearlFortune-珍珠币-PearlFortune矿池.json](PEARL-PearlFortune-珍珠币-PearlFortune矿池.json) | PEARL | [Pearl Fortune](https://pearlfortune.org/) | pfminer |
| [PEARL-Kryptex-珍珠币-Kryptex矿池.json](PEARL-Kryptex-珍珠币-Kryptex矿池.json) | PEARL | [Kryptex](https://pool.kryptex.com/) | pfminer |

## 使用

1. 复制 JSON 文件的全部内容。
2. 在 RigeOS Win Client 的飞行表页面点“导入飞行表”，再点“粘贴剪贴板”。
3. 选择钱包，或点“新建钱包”填写收款地址，然后点“导入”。
4. 选中导入的飞行表，点“应用到本机”。

矿工为 [pearl-miner](https://github.com/pearlfortune/pearl-miner/releases/latest) 官方发布的 Windows 包，原样下载运行。Worker 名默认使用矿机名。需要 RigeOS Win Client 0.1.34 或更高版本。也可以在 RigeOS 网页的飞行表页面点“从剪贴板导入”粘贴，再关联同币种（PEARL）的钱包。
