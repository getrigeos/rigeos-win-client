# rigeos-win-flysheet

Each JSON file is a paste-ready flight sheet without a wallet. Every pool is the pool operator's own official TLS endpoint. A file is named after its sheet: coin.miner.pool.win.miner version.

| File | Coin | Pool | Miner |
| --- | --- | --- | --- |
| [PRL.pfminer.peryn.win.2.4.3.json](PRL.pfminer.peryn.win.2.4.3.json) | PEARL | [Peryn](https://peryn.ai/mine) | pfminer 2.4.3 |
| [PRL.pfminer.pearlfortune.win.2.4.3.json](PRL.pfminer.pearlfortune.win.2.4.3.json) | PEARL | [Pearl Fortune](https://pearlfortune.org/) | pfminer 2.4.3 |
| [PRL.pfminer.kryptex.win.2.4.3.json](PRL.pfminer.kryptex.win.2.4.3.json) | PEARL | [Kryptex](https://pool.kryptex.com/) | pfminer 2.4.3 |

## Usage

1. Copy the whole content of a JSON file.
2. In RigeOS Win Client, open the flight sheets page, click “Import flight sheet”, then “Paste clipboard”.
3. Pick a wallet, or click “New wallet” and enter your payout address, then click “Import”.
4. Select the imported sheet and click “Apply to this rig”.

The miner is the official Windows package published by [pearl-miner](https://github.com/pearlfortune/pearl-miner/releases/latest), downloaded and run unmodified. The worker name defaults to the rig name. Requires RigeOS Win Client 0.1.34 or later. You can also paste a sheet on the RigeOS web flight sheets page with “Import from clipboard” and link a wallet of the same coin (PEARL).

---

## 中文说明

每个 JSON 是一个可粘贴的飞行表，不含钱包，矿池均为各矿池官方的 TLS 端点。文件名与飞行表名称一致：币种.矿工.矿池.win.矿工版本号。

| 文件 | 币种 | 矿池 | 矿工 |
| --- | --- | --- | --- |
| [PRL.pfminer.peryn.win.2.4.3.json](PRL.pfminer.peryn.win.2.4.3.json) | PEARL | [Peryn](https://peryn.ai/mine) | pfminer 2.4.3 |
| [PRL.pfminer.pearlfortune.win.2.4.3.json](PRL.pfminer.pearlfortune.win.2.4.3.json) | PEARL | [Pearl Fortune](https://pearlfortune.org/) | pfminer 2.4.3 |
| [PRL.pfminer.kryptex.win.2.4.3.json](PRL.pfminer.kryptex.win.2.4.3.json) | PEARL | [Kryptex](https://pool.kryptex.com/) | pfminer 2.4.3 |

### 使用

1. 复制 JSON 文件的全部内容。
2. 在 RigeOS Win Client 的飞行表页面点“导入飞行表”，再点“粘贴剪贴板”。
3. 选择钱包，或点“新建钱包”填写收款地址，然后点“导入”。
4. 选中导入的飞行表，点“应用到本机”。

矿工为 [pearl-miner](https://github.com/pearlfortune/pearl-miner/releases/latest) 官方发布的 Windows 包，原样下载运行。Worker 名默认使用矿机名。需要 RigeOS Win Client 0.1.34 或更高版本。也可以在 RigeOS 网页的飞行表页面点“从剪贴板导入”粘贴，再关联同币种（PEARL）的钱包。
