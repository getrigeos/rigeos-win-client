# rigeos-win-flysheet

Flight sheets are organized into subfolders by coin. Each JSON file is a paste-ready flight sheet without a wallet. Every pool is the pool operator's own official TLS endpoint. A file is named after its sheet: `coin.miner.pool.win.miner-version.json`.

| Folder | File | Coin | Pool | Miner |
| --- | --- | --- | --- | --- |
| [PRL](PRL) | [PRL.pfminer.peryn.win.2.4.3.json](PRL/PRL.pfminer.peryn.win.2.4.3.json) | PEARL | [Peryn](https://peryn.ai/mine) | pfminer 2.4.3 |
| [PRL](PRL) | [PRL.pfminer.pearlfortune.win.2.4.3.json](PRL/PRL.pfminer.pearlfortune.win.2.4.3.json) | PEARL | [Pearl Fortune](https://pearlfortune.org/) | pfminer 2.4.3 |
| [PRL](PRL) | [PRL.pfminer.kryptex.win.2.4.3.json](PRL/PRL.pfminer.kryptex.win.2.4.3.json) | PEARL | [Kryptex](https://pool.kryptex.com/) | pfminer 2.4.3 |
| [PROX](PROX) | [PROX.INVminer.innovlab.win.2.2.0.53.json](PROX/PROX.INVminer.innovlab.win.2.2.0.53.json) | PROX | [InnovLab](https://innovlab.cc/) | INVminer 2.2.0.53 |
| [NEB](NEB) | [NEB.INVminer.innovlab.win.2.2.0.53.json](NEB/NEB.INVminer.innovlab.win.2.2.0.53.json) | NEB | [InnovLab](https://innovlab.cc/) | INVminer 2.2.0.53 |
| [QUAN](QUAN) | [QUAN.INVminer.innovlab.win.2.2.0.53.json](QUAN/QUAN.INVminer.innovlab.win.2.2.0.53.json) | QUAN | [InnovLab](https://innovlab.cc/) | INVminer 2.2.0.53 |
| [QUAN](QUAN) | [QUAN.INVminer.kryptex.win.2.2.0.53.json](QUAN/QUAN.INVminer.kryptex.win.2.2.0.53.json) | QUAN | [Kryptex](https://pool.kryptex.com/) | INVminer 2.2.0.53 |
| [NOID](NOID) | [NOID.INVminer.innovlab.win.2.2.0.53.json](NOID/NOID.INVminer.innovlab.win.2.2.0.53.json) | NOID | [InnovLab](https://innovlab.cc/) | INVminer 2.2.0.53 |

## Usage

1. Open the coin subfolder and copy the whole content of a JSON file.
2. In RigeOS Win Client, open the flight sheets page, click “Import flight sheet”, then “Paste clipboard”.
3. Pick a wallet, or click “New wallet” and enter your payout address, then click “Import”.
4. Select the imported sheet and click “Apply to this rig”.

RigeOS Win Client runs only wrapped miner packages built with RigeOS R-scripts:

- **pfminer** ([pfminer-rigeos-win](https://github.com/getrigeos/pfminer-rigeos-win-release/releases/latest)): the official [pearl-miner](https://github.com/pearlfortune/pearl-miner) release, unmodified, wrapped with RigeOS R-scripts. The installer already carries the current pfminer package, so PRL sheets start mining without a download. Requires RigeOS Win Client 0.1.37 or later.
- **INVminer** ([INVminer-rigeos-win](https://github.com/getrigeos/INVminer-rigeos-win-release/releases/latest)): the official [INVminer](https://github.com/getrigeos/INVminer-Release/releases/latest) Windows release, unmodified, wrapped with RigeOS R-scripts. Starting with RigeOS Win Client 0.1.57, the installer already carries the current INVminer package, so these sheets start mining without a download; older clients (0.1.39 or later) download the package automatically from `install_url`.

The worker name defaults to the rig name. You can also paste a sheet on the RigeOS web flight sheets page with “Import from clipboard” and link a wallet of the same coin (`PEARL`, `PROX`, `NEB`, `QUAN`, or `NOID`). To package another miner, see [rigeos-win-miner-sdk](https://github.com/getrigeos/rigeos-win-miner-sdk).

---

## 中文说明

飞行表按币种分目录存放。每个 JSON 是一个可粘贴的飞行表，不含钱包，矿池均为各矿池官方的 TLS 端点。文件名与飞行表名称一致：`币种.矿工.矿池.win.矿工版本号.json`。

| 目录 | 文件 | 币种 | 矿池 | 矿工 |
| --- | --- | --- | --- | --- |
| [PRL](PRL) | [PRL.pfminer.peryn.win.2.4.3.json](PRL/PRL.pfminer.peryn.win.2.4.3.json) | PEARL | [Peryn](https://peryn.ai/mine) | pfminer 2.4.3 |
| [PRL](PRL) | [PRL.pfminer.pearlfortune.win.2.4.3.json](PRL/PRL.pfminer.pearlfortune.win.2.4.3.json) | PEARL | [Pearl Fortune](https://pearlfortune.org/) | pfminer 2.4.3 |
| [PRL](PRL) | [PRL.pfminer.kryptex.win.2.4.3.json](PRL/PRL.pfminer.kryptex.win.2.4.3.json) | PEARL | [Kryptex](https://pool.kryptex.com/) | pfminer 2.4.3 |
| [PROX](PROX) | [PROX.INVminer.innovlab.win.2.2.0.53.json](PROX/PROX.INVminer.innovlab.win.2.2.0.53.json) | PROX | [InnovLab](https://innovlab.cc/) | INVminer 2.2.0.53 |
| [NEB](NEB) | [NEB.INVminer.innovlab.win.2.2.0.53.json](NEB/NEB.INVminer.innovlab.win.2.2.0.53.json) | NEB | [InnovLab](https://innovlab.cc/) | INVminer 2.2.0.53 |
| [QUAN](QUAN) | [QUAN.INVminer.innovlab.win.2.2.0.53.json](QUAN/QUAN.INVminer.innovlab.win.2.2.0.53.json) | QUAN | [InnovLab](https://innovlab.cc/) | INVminer 2.2.0.53 |
| [QUAN](QUAN) | [QUAN.INVminer.kryptex.win.2.2.0.53.json](QUAN/QUAN.INVminer.kryptex.win.2.2.0.53.json) | QUAN | [Kryptex](https://pool.kryptex.com/) | INVminer 2.2.0.53 |
| [NOID](NOID) | [NOID.INVminer.innovlab.win.2.2.0.53.json](NOID/NOID.INVminer.innovlab.win.2.2.0.53.json) | NOID | [InnovLab](https://innovlab.cc/) | INVminer 2.2.0.53 |

### 使用

1. 进入对应币种的子文件夹，复制 JSON 文件的全部内容。
2. 在 RigeOS Win Client 的飞行表页面点“导入飞行表”，再点“粘贴剪贴板”。
3. 选择钱包，或点“新建钱包”填写收款地址，然后点“导入”。
4. 选中导入的飞行表，点“应用到本机”。

RigeOS Win Client 只运行带 RigeOS R-脚本的矿工封装包：

- **pfminer**（[pfminer-rigeos-win](https://github.com/getrigeos/pfminer-rigeos-win-release/releases/latest)）：[pearl-miner](https://github.com/pearlfortune/pearl-miner) 官方发布的矿工原样不改，加 RigeOS R-脚本封装。安装包已预置当前版本，使用 PRL 飞行表开挖无需下载。需要 RigeOS Win Client 0.1.37 或更高版本。
- **INVminer**（[INVminer-rigeos-win](https://github.com/getrigeos/INVminer-rigeos-win-release/releases/latest)）：[INVminer](https://github.com/getrigeos/INVminer-Release/releases/latest) 官方 Windows 发布包原样不改，加 RigeOS R-脚本封装。从 RigeOS Win Client 0.1.57 起，安装包已预置当前版本，应用飞行表开挖无需下载；旧版客户端（0.1.39 及以上）首次应用时会自动从 `install_url` 下载安装。

Worker 名默认使用矿机名。也可以在 RigeOS 网页的飞行表页面点“从剪贴板导入”粘贴，再关联同币种（`PEARL`、`PROX`、`NEB`、`QUAN` 或 `NOID`）的钱包。封装其他矿工请参考 [rigeos-win-miner-sdk](https://github.com/getrigeos/rigeos-win-miner-sdk)。
