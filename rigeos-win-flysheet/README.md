# rigeos-win-flysheet

Flight sheets are organized into subfolders by coin. Each JSON file is a paste-ready flight sheet without a wallet. Every pool is the pool operator's own official TLS endpoint. InnovLab Pool flight sheets are separated into **HK (Asia)** and **EU (Europe)**, with **low-latency `fast-*` endpoints first and DDoS-protected endpoints as failover**.

| Folder | File | Coin | Region / Pool | Miner |
| --- | --- | --- | --- | --- |
| [PRL](PRL) | [PRL.pfminer.peryn.win.2.4.5.json](PRL/PRL.pfminer.peryn.win.2.4.5.json) | PEARL | [Peryn](https://peryn.ai/mine) | pfminer 2.4.5 |
| [PRL](PRL) | [PRL.pfminer.pearlfortune.win.2.4.5.json](PRL/PRL.pfminer.pearlfortune.win.2.4.5.json) | PEARL | [Pearl Fortune](https://pearlfortune.org/) (0% fee) | pfminer 2.4.5 |
| [PRL](PRL) | [PRL.pfminer.kryptex.win.2.4.5.json](PRL/PRL.pfminer.kryptex.win.2.4.5.json) | PEARL | [Kryptex](https://pool.kryptex.com/) | pfminer 2.4.5 |
| [PROX](PROX) | [PROX.INVminer.innovlab.win.hk.2.2.0.54.json](PROX/PROX.INVminer.innovlab.win.hk.2.2.0.54.json) | PROX | HK · [InnovLab](https://innovlab.cc/) (`fast` → DDoS) | INVminer 2.2.0.54 |
| [PROX](PROX) | [PROX.INVminer.innovlab.win.eu.2.2.0.54.json](PROX/PROX.INVminer.innovlab.win.eu.2.2.0.54.json) | PROX | EU · [InnovLab](https://innovlab.cc/) (`fast` → DDoS) | INVminer 2.2.0.54 |
| [NEB](NEB) | [NEB.INVminer.innovlab.win.hk.2.2.0.54.json](NEB/NEB.INVminer.innovlab.win.hk.2.2.0.54.json) | NEB | HK · [InnovLab](https://innovlab.cc/) (`fast` → DDoS) | INVminer 2.2.0.54 |
| [NEB](NEB) | [NEB.INVminer.innovlab.win.eu.2.2.0.54.json](NEB/NEB.INVminer.innovlab.win.eu.2.2.0.54.json) | NEB | EU · [InnovLab](https://innovlab.cc/) (`fast` → DDoS) | INVminer 2.2.0.54 |
| [QUAN](QUAN) | [QUAN.pfminer.pearlfortune.win.2.4.5.json](QUAN/QUAN.pfminer.pearlfortune.win.2.4.5.json) | QUAN | [Pearl Fortune](https://pearlfortune.org/) (0% Miner Fee, `stratum+ssl-login://`) | pfminer 2.4.5 |
| [QUAN](QUAN) | [QUAN.pfminer.kryptex.win.2.4.5.json](QUAN/QUAN.pfminer.kryptex.win.2.4.5.json) | QUAN | [Kryptex](https://pool.kryptex.com/) (2% Miner Fee) | pfminer 2.4.5 |
| [QUAN](QUAN) | [QUAN.INVminer.innovlab.win.hk.2.2.0.54.json](QUAN/QUAN.INVminer.innovlab.win.hk.2.2.0.54.json) | QUAN | HK · [InnovLab](https://innovlab.cc/) (`fast` → DDoS) | INVminer 2.2.0.54 |
| [QUAN](QUAN) | [QUAN.INVminer.innovlab.win.eu.2.2.0.54.json](QUAN/QUAN.INVminer.innovlab.win.eu.2.2.0.54.json) | QUAN | EU · [InnovLab](https://innovlab.cc/) (`fast` → DDoS) | INVminer 2.2.0.54 |
| [QUAN](QUAN) | [QUAN.INVminer.kryptex.win.2.2.0.54.json](QUAN/QUAN.INVminer.kryptex.win.2.2.0.54.json) | QUAN | [Kryptex](https://pool.kryptex.com/) | INVminer 2.2.0.54 |
| [NOID](NOID) | [NOID.INVminer.innovlab.win.hk.2.2.0.54.json](NOID/NOID.INVminer.innovlab.win.hk.2.2.0.54.json) | NOID | HK · [InnovLab](https://innovlab.cc/) | INVminer 2.2.0.54 |
| [NOID](NOID) | [NOID.INVminer.innovlab.win.eu.2.2.0.54.json](NOID/NOID.INVminer.innovlab.win.eu.2.2.0.54.json) | NOID | EU · [InnovLab](https://innovlab.cc/) | INVminer 2.2.0.54 |

## Usage

1. Open the coin subfolder and copy the whole content of your region's JSON file.
2. In RigeOS Win Client, open the flight sheets page, click “Import flight sheet”, then “Paste clipboard”.
3. Pick a wallet, or click “New wallet” and enter your payout address, then click “Import”.
4. Select the imported sheet and click “Apply to this rig”.

RigeOS Win Client runs only wrapped miner packages built with RigeOS R-scripts:

- **pfminer** ([pfminer-rigeos-win](https://github.com/getrigeos/pfminer-rigeos-win-release/releases/latest)): the official [pearl-miner](https://github.com/pearlfortune/pearl-miner) release, unmodified, wrapped with RigeOS R-scripts. Supports PEARL and Quantus (`QUAN`, 0% miner fee on PF Pool), multi-server failover, and SOCKS5 proxy via extra arguments (`--socks5 socks5://USER:PASS@HOST:PORT`). Requires RigeOS Win Client `0.1.59` or later for `stratum+ssl-login://`.
- **INVminer** ([INVminer-rigeos-win](https://github.com/getrigeos/INVminer-rigeos-win-release/releases/latest)): the official [INVminer](https://github.com/getrigeos/INVminer-Release/releases/latest) Windows release, unmodified, wrapped with RigeOS R-scripts. RigeOS Win Client (`0.1.39+`) automatically downloads and verifies the package from `install_url`.

The worker name defaults to the rig name. You can also paste a sheet on the RigeOS web flight sheets page with “Import from clipboard” and link a wallet of the same coin (`PEARL`, `PROX`, `NEB`, `QUAN`, or `NOID`). To package another miner, see [rigeos-win-miner-sdk](https://github.com/getrigeos/rigeos-win-miner-sdk).

---

## 中文说明

飞行表按币种分目录存放。每个 JSON 是一个可粘贴的飞行表，不含钱包，矿池均为各矿池官方的 TLS 端点。InnovLab 矿池按区域分为 **HK（亚洲）** 与 **EU（欧洲/俄区）**，并按 **`fast` 节点在前、高防节点在后** 排序。

| 目录 | 文件 | 币种 | 区域 / 矿池 | 矿工 |
| --- | --- | --- | --- | --- |
| [PRL](PRL) | [PRL.pfminer.peryn.win.2.4.5.json](PRL/PRL.pfminer.peryn.win.2.4.5.json) | PEARL | [Peryn](https://peryn.ai/mine) | pfminer 2.4.5 |
| [PRL](PRL) | [PRL.pfminer.pearlfortune.win.2.4.5.json](PRL/PRL.pfminer.pearlfortune.win.2.4.5.json) | PEARL | [Pearl Fortune](https://pearlfortune.org/)（0% 抽水） | pfminer 2.4.5 |
| [PRL](PRL) | [PRL.pfminer.kryptex.win.2.4.5.json](PRL/PRL.pfminer.kryptex.win.2.4.5.json) | PEARL | [Kryptex](https://pool.kryptex.com/) | pfminer 2.4.5 |
| [PROX](PROX) | [PROX.INVminer.innovlab.win.hk.2.2.0.54.json](PROX/PROX.INVminer.innovlab.win.hk.2.2.0.54.json) | PROX | HK · [InnovLab](https://innovlab.cc/)（`fast` → 高防） | INVminer 2.2.0.54 |
| [PROX](PROX) | [PROX.INVminer.innovlab.win.eu.2.2.0.54.json](PROX/PROX.INVminer.innovlab.win.eu.2.2.0.54.json) | PROX | EU · [InnovLab](https://innovlab.cc/)（`fast` → 高防） | INVminer 2.2.0.54 |
| [NEB](NEB) | [NEB.INVminer.innovlab.win.hk.2.2.0.54.json](NEB/NEB.INVminer.innovlab.win.hk.2.2.0.54.json) | NEB | HK · [InnovLab](https://innovlab.cc/)（`fast` → 高防） | INVminer 2.2.0.54 |
| [NEB](NEB) | [NEB.INVminer.innovlab.win.eu.2.2.0.54.json](NEB/NEB.INVminer.innovlab.win.eu.2.2.0.54.json) | NEB | EU · [InnovLab](https://innovlab.cc/)（`fast` → 高防） | INVminer 2.2.0.54 |
| [QUAN](QUAN) | [QUAN.pfminer.pearlfortune.win.2.4.5.json](QUAN/QUAN.pfminer.pearlfortune.win.2.4.5.json) | QUAN | [Pearl Fortune](https://pearlfortune.org/)（PF 池免费 0% 抽水，`stratum+ssl-login://`） | pfminer 2.4.5 |
| [QUAN](QUAN) | [QUAN.pfminer.kryptex.win.2.4.5.json](QUAN/QUAN.pfminer.kryptex.win.2.4.5.json) | QUAN | [Kryptex](https://pool.kryptex.com/)（2% 抽水） | pfminer 2.4.5 |
| [QUAN](QUAN) | [QUAN.INVminer.innovlab.win.hk.2.2.0.54.json](QUAN/QUAN.INVminer.innovlab.win.hk.2.2.0.54.json) | QUAN | HK · [InnovLab](https://innovlab.cc/)（`fast` → 高防） | INVminer 2.2.0.54 |
| [QUAN](QUAN) | [QUAN.INVminer.innovlab.win.eu.2.2.0.54.json](QUAN/QUAN.INVminer.innovlab.win.eu.2.2.0.54.json) | QUAN | EU · [InnovLab](https://innovlab.cc/)（`fast` → 高防） | INVminer 2.2.0.54 |
| [QUAN](QUAN) | [QUAN.INVminer.kryptex.win.2.2.0.54.json](QUAN/QUAN.INVminer.kryptex.win.2.2.0.54.json) | QUAN | [Kryptex](https://pool.kryptex.com/) | INVminer 2.2.0.54 |
| [NOID](NOID) | [NOID.INVminer.innovlab.win.hk.2.2.0.54.json](NOID/NOID.INVminer.innovlab.win.hk.2.2.0.54.json) | NOID | HK · [InnovLab](https://innovlab.cc/) | INVminer 2.2.0.54 |
| [NOID](NOID) | [NOID.INVminer.innovlab.win.eu.2.2.0.54.json](NOID/NOID.INVminer.innovlab.win.eu.2.2.0.54.json) | NOID | EU · [InnovLab](https://innovlab.cc/) | INVminer 2.2.0.54 |

### 使用

1. 进入对应币种的子文件夹，复制对应区域 JSON 文件的全部内容。
2. 在 RigeOS Win Client 的飞行表页面点“导入飞行表”，再点“粘贴剪贴板”。
3. 选择钱包，或点“新建钱包”填写收款地址，然后点“导入”。
4. 选中导入的飞行表，点“应用到本机”。

RigeOS Win Client 只运行带 RigeOS R-脚本的矿工封装包：

- **pfminer**（[pfminer-rigeos-win](https://github.com/getrigeos/pfminer-rigeos-win-release/releases/latest)）：[pearl-miner](https://github.com/pearlfortune/pearl-miner) 官方发布的矿工原样不改，加 RigeOS R-脚本封装。支持 PEARL 与 Quantus（`QUAN`，PF 池 0% 抽水）、多服务器故障切换与附加参数 SOCKS5 代理（`--socks5 socks5://USER:PASS@HOST:PORT`）。使用 `stratum+ssl-login://` 需要 RigeOS Win Client `0.1.59` 或更高版本。
- **INVminer**（[INVminer-rigeos-win](https://github.com/getrigeos/INVminer-rigeos-win-release/releases/latest)）：[INVminer](https://github.com/getrigeos/INVminer-Release/releases/latest) 官方 Windows 发布包原样不改，加 RigeOS R-脚本封装。RigeOS Win Client（`0.1.39` 及以上）应用时会自动从 `install_url` 下载校验并安装。

Worker 名默认使用矿机名。也可以在 RigeOS 网页的飞行表页面点“从剪贴板导入”粘贴，再关联同币种（`PEARL`、`PROX`、`NEB`、`QUAN` 或 `NOID`）的钱包。封装其他矿工请参考 [rigeos-win-miner-sdk](https://github.com/getrigeos/rigeos-win-miner-sdk)。
