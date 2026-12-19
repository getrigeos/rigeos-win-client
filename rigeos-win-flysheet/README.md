# rigeos-win-flysheet

Flight sheets are organized into subfolders by coin. Each JSON file is a paste-ready flight sheet without a wallet. Every pool is the pool operator's own official TLS endpoint with multiple failover hostnames configured in `pool_urls`. InnovPool (innovpool.com) flight sheets are separated into **HK (Asia)** and **EU (Europe)**, with **low-latency `fast-*` endpoints first and DDoS-protected endpoints as failover**.

| Folder | File | Coin | Region / Pool | Miner | `algo` · `user_config` |
| --- | --- | --- | --- | --- | --- |
| [PRL](PRL) | [PRL.pfminer.peryn.win.2.4.8.json](PRL/PRL.pfminer.peryn.win.2.4.8.json) | PEARL | [Peryn](https://peryn.ai/mine) | pfminer 2.4.8 | `pearlhash` |
| [PRL](PRL) | [PRL.pfminer.pearlfortune.win.2.4.8.json](PRL/PRL.pfminer.pearlfortune.win.2.4.8.json) | PEARL | [Pearl Fortune](https://pearlfortune.org/) (0% fee) | pfminer 2.4.8 | `pearlhash` |
| [PRL](PRL) | [PRL.pfminer.kryptex.win.2.4.8.json](PRL/PRL.pfminer.kryptex.win.2.4.8.json) | PEARL | [Kryptex](https://pool.kryptex.com/) | pfminer 2.4.8 | `pearlhash` |
| [PRL](PRL) | [PRL.pfminer.f2pool.win.2.4.8.json](PRL/PRL.pfminer.f2pool.win.2.4.8.json) | PEARL | [F2Pool](https://www.f2pool.com/coin/pearl) (TCP, enter F2Pool account name as wallet) | pfminer 2.4.8 | `pearlhash` |
| [PRL](PRL) | [PRL.onezerominer.peryn.win.1.8.7-r1.json](PRL/PRL.onezerominer.peryn.win.1.8.7-r1.json) | PEARL | [Peryn](https://peryn.ai/mine) | onezerominer 1.8.7-r1 | `pearlhash` |
| [PRL](PRL) | [PRL.onezerominer.kryptex.win.1.8.7-r1.json](PRL/PRL.onezerominer.kryptex.win.1.8.7-r1.json) | PEARL | [Kryptex](https://pool.kryptex.com/) | onezerominer 1.8.7-r1 | `pearlhash` |
| [PRL](PRL) | [PRL.SRBMiner-Multi.peryn.win.3.9.3-r1.json](PRL/PRL.SRBMiner-Multi.peryn.win.3.9.3-r1.json) | PEARL | [Peryn](https://peryn.ai/mine) | SRBMiner-Multi 3.9.3-r1 | `pearlhash` |
| [PRL](PRL) | [PRL.SRBMiner-Multi.kryptex.win.3.9.3-r1.json](PRL/PRL.SRBMiner-Multi.kryptex.win.3.9.3-r1.json) | PEARL | [Kryptex](https://pool.kryptex.com/) | SRBMiner-Multi 3.9.3-r1 | `pearlhash` |
| [PRL](PRL) | [PRL.PeakMiner.peryn.win.2.22.5-r1.json](PRL/PRL.PeakMiner.peryn.win.2.22.5-r1.json) | PEARL | [Peryn](https://peryn.ai/mine) | PeakMiner 2.22.5-r1 | `pearl` |
| [PRL](PRL) | [PRL.PeakMiner.kryptex.win.2.22.5-r1.json](PRL/PRL.PeakMiner.kryptex.win.2.22.5-r1.json) | PEARL | [Kryptex](https://pool.kryptex.com/) | PeakMiner 2.22.5-r1 | `pearl` |
| [PRL](PRL) | [PRL.ForgeMiner.peryn.win.2.1.4-r1.json](PRL/PRL.ForgeMiner.peryn.win.2.1.4-r1.json) | PEARL | [Peryn](https://peryn.ai/mine) | ForgeMiner 2.1.4-r1 | `pearlhash` |
| [PRL](PRL) | [PRL.ForgeMiner.kryptex.win.2.1.4-r1.json](PRL/PRL.ForgeMiner.kryptex.win.2.1.4-r1.json) | PEARL | [Kryptex](https://pool.kryptex.com/) | ForgeMiner 2.1.4-r1 | `pearlhash` |
| [PROX](PROX) | [PROX.INVminer.innovlab.win.hk.2.3.0.11.json](PROX/PROX.INVminer.innovlab.win.hk.2.3.0.11.json) | PROX | HK · [InnovPool](https://innovpool.com/) (`fast` → DDoS) | INVminer 2.3.0.11 | `proxima` · `--coin proxima --pool-failover-mode primary` |
| [PROX](PROX) | [PROX.INVminer.innovlab.win.eu.2.3.0.11.json](PROX/PROX.INVminer.innovlab.win.eu.2.3.0.11.json) | PROX | EU · [InnovPool](https://innovpool.com/) (`fast` → DDoS) | INVminer 2.3.0.11 | `proxima` · `--coin proxima --pool-failover-mode primary` |
| [PROX](PROX) | [PROX.ForgeMiner.innovlab.win.hk.2.1.4-r1.json](PROX/PROX.ForgeMiner.innovlab.win.hk.2.1.4-r1.json) | PROX | HK · [InnovPool](https://prox.innovpool.com/) (`fast` → DDoS) | ForgeMiner 2.1.4-r1 | `prox` |
| [PROX](PROX) | [PROX.ForgeMiner.innovlab.win.eu.2.1.4-r1.json](PROX/PROX.ForgeMiner.innovlab.win.eu.2.1.4-r1.json) | PROX | EU · [InnovPool](https://prox.innovpool.com/) (`fast` → DDoS) | ForgeMiner 2.1.4-r1 | `prox` |
| [NEB](NEB) | [NEB.INVminer.innovlab.win.hk.2.3.0.11.json](NEB/NEB.INVminer.innovlab.win.hk.2.3.0.11.json) | NEB | HK · [InnovPool](https://innovpool.com/) (`fast` → DDoS) | INVminer 2.3.0.11 | `neb` · `--coin neb --pool-failover-mode primary` |
| [NEB](NEB) | [NEB.INVminer.innovlab.win.eu.2.3.0.11.json](NEB/NEB.INVminer.innovlab.win.eu.2.3.0.11.json) | NEB | EU · [InnovPool](https://innovpool.com/) (`fast` → DDoS) | INVminer 2.3.0.11 | `neb` · `--coin neb --pool-failover-mode primary` |
| [NEB](NEB) | [NEB.ForgeMiner.innovlab.win.hk.2.1.4-r1.json](NEB/NEB.ForgeMiner.innovlab.win.hk.2.1.4-r1.json) | NEB | HK · [InnovPool](https://neb.innovpool.com/) (`fast` → DDoS) | ForgeMiner 2.1.4-r1 | `neb` |
| [NEB](NEB) | [NEB.ForgeMiner.innovlab.win.eu.2.1.4-r1.json](NEB/NEB.ForgeMiner.innovlab.win.eu.2.1.4-r1.json) | NEB | EU · [InnovPool](https://neb.innovpool.com/) (`fast` → DDoS) | ForgeMiner 2.1.4-r1 | `neb` |
| [QUAN](QUAN) | [QUAN.pfminer.pearlfortune.win.2.4.8.json](QUAN/QUAN.pfminer.pearlfortune.win.2.4.8.json) | QUAN | [Pearl Fortune](https://pearlfortune.org/) (0% Miner Fee, `stratum+ssl-login://`) | pfminer 2.4.8 | `quantus` |
| [QUAN](QUAN) | [QUAN.pfminer.kryptex.win.2.4.8.json](QUAN/QUAN.pfminer.kryptex.win.2.4.8.json) | QUAN | [Kryptex](https://pool.kryptex.com/) (2% Miner Fee) | pfminer 2.4.8 | `quantus` |
| [QUAN](QUAN) | [QUAN.pfminer.innovlab.win.hk.2.4.8.json](QUAN/QUAN.pfminer.innovlab.win.hk.2.4.8.json) | QUAN | HK · [InnovPool](https://innovpool.com/) (`fast` → DDoS) | pfminer 2.4.8 | `quantus` |
| [QUAN](QUAN) | [QUAN.pfminer.innovlab.win.eu.2.4.8.json](QUAN/QUAN.pfminer.innovlab.win.eu.2.4.8.json) | QUAN | EU · [InnovPool](https://innovpool.com/) (`fast` → DDoS) | pfminer 2.4.8 | `quantus` |
| [QUAN](QUAN) | [QUAN.INVminer.kryptex.win.2.3.0.11.json](QUAN/QUAN.INVminer.kryptex.win.2.3.0.11.json) | QUAN | [Kryptex](https://pool.kryptex.com/) (2% Miner Fee) | INVminer 2.3.0.11 | `quan` · `--coin quan` |
| [QUAN](QUAN) | [QUAN.INVminer.innovlab.win.hk.2.3.0.11.json](QUAN/QUAN.INVminer.innovlab.win.hk.2.3.0.11.json) | QUAN | HK · [InnovPool](https://innovpool.com/) (`fast` → DDoS) | INVminer 2.3.0.11 | `quan` · `--coin quan` |
| [QUAN](QUAN) | [QUAN.INVminer.innovlab.win.eu.2.3.0.11.json](QUAN/QUAN.INVminer.innovlab.win.eu.2.3.0.11.json) | QUAN | EU · [InnovPool](https://innovpool.com/) (`fast` → DDoS) | INVminer 2.3.0.11 | `quan` · `--coin quan` |
| [QUAN](QUAN) | [QUAN.onezerominer.kryptex.win.1.8.7-r1.json](QUAN/QUAN.onezerominer.kryptex.win.1.8.7-r1.json) | QUAN | [Kryptex](https://pool.kryptex.com/) (2% Miner Fee) | onezerominer 1.8.7-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.onezerominer.innovlab.win.hk.1.8.7-r1.json](QUAN/QUAN.onezerominer.innovlab.win.hk.1.8.7-r1.json) | QUAN | HK · [InnovPool](https://quan.innovpool.com/) (`fast` → DDoS) | onezerominer 1.8.7-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.onezerominer.innovlab.win.eu.1.8.7-r1.json](QUAN/QUAN.onezerominer.innovlab.win.eu.1.8.7-r1.json) | QUAN | EU · [InnovPool](https://quan.innovpool.com/) (`fast` → DDoS) | onezerominer 1.8.7-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.SRBMiner-Multi.kryptex.win.3.9.3-r1.json](QUAN/QUAN.SRBMiner-Multi.kryptex.win.3.9.3-r1.json) | QUAN | [Kryptex](https://pool.kryptex.com/) (2% Miner Fee) | SRBMiner-Multi 3.9.3-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.SRBMiner-Multi.innovlab.win.hk.3.9.3-r1.json](QUAN/QUAN.SRBMiner-Multi.innovlab.win.hk.3.9.3-r1.json) | QUAN | HK · [InnovPool](https://quan.innovpool.com/) (`fast` → DDoS) | SRBMiner-Multi 3.9.3-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.SRBMiner-Multi.innovlab.win.eu.3.9.3-r1.json](QUAN/QUAN.SRBMiner-Multi.innovlab.win.eu.3.9.3-r1.json) | QUAN | EU · [InnovPool](https://quan.innovpool.com/) (`fast` → DDoS) | SRBMiner-Multi 3.9.3-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.PeakMiner.kryptex.win.2.22.5-r1.json](QUAN/QUAN.PeakMiner.kryptex.win.2.22.5-r1.json) | QUAN | [Kryptex](https://pool.kryptex.com/) (2% Miner Fee) | PeakMiner 2.22.5-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.PeakMiner.innovlab.win.hk.2.22.5-r1.json](QUAN/QUAN.PeakMiner.innovlab.win.hk.2.22.5-r1.json) | QUAN | HK · [InnovPool](https://quan.innovpool.com/) (`fast` → DDoS) | PeakMiner 2.22.5-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.PeakMiner.innovlab.win.eu.2.22.5-r1.json](QUAN/QUAN.PeakMiner.innovlab.win.eu.2.22.5-r1.json) | QUAN | EU · [InnovPool](https://quan.innovpool.com/) (`fast` → DDoS) | PeakMiner 2.22.5-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.ForgeMiner.kryptex.win.2.1.4-r1.json](QUAN/QUAN.ForgeMiner.kryptex.win.2.1.4-r1.json) | QUAN | [Kryptex](https://pool.kryptex.com/) (2% Miner Fee) | ForgeMiner 2.1.4-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.ForgeMiner.innovlab.win.hk.2.1.4-r1.json](QUAN/QUAN.ForgeMiner.innovlab.win.hk.2.1.4-r1.json) | QUAN | HK · [InnovPool](https://quan.innovpool.com/) (`fast` → DDoS) | ForgeMiner 2.1.4-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.ForgeMiner.innovlab.win.eu.2.1.4-r1.json](QUAN/QUAN.ForgeMiner.innovlab.win.eu.2.1.4-r1.json) | QUAN | EU · [InnovPool](https://quan.innovpool.com/) (`fast` → DDoS) | ForgeMiner 2.1.4-r1 | `quantus` |
| [NOID](NOID) | [NOID.INVminer.innovlab.win.hk.2.3.0.11.json](NOID/NOID.INVminer.innovlab.win.hk.2.3.0.11.json) | NOID | HK · [InnovPool](https://innovpool.com/) (`fast` → DDoS) | INVminer 2.3.0.11 | `noid` · `--coin noid --pool-failover-mode primary` |
| [NOID](NOID) | [NOID.INVminer.innovlab.win.eu.2.3.0.11.json](NOID/NOID.INVminer.innovlab.win.eu.2.3.0.11.json) | NOID | EU · [InnovPool](https://innovpool.com/) (`fast` → DDoS) | INVminer 2.3.0.11 | `noid` · `--coin noid --pool-failover-mode primary` |
| [NOID](NOID) | [NOID.SRBMiner-Multi.innovlab.win.hk.3.9.3-r1.json](NOID/NOID.SRBMiner-Multi.innovlab.win.hk.3.9.3-r1.json) | NOID | HK · [InnovPool](https://noid.innovpool.com/) (`fast` → DDoS) | SRBMiner-Multi 3.9.3-r1 | `noid` |
| [NOID](NOID) | [NOID.SRBMiner-Multi.innovlab.win.eu.3.9.3-r1.json](NOID/NOID.SRBMiner-Multi.innovlab.win.eu.3.9.3-r1.json) | NOID | EU · [InnovPool](https://noid.innovpool.com/) (`fast` → DDoS) | SRBMiner-Multi 3.9.3-r1 | `noid` |
| [NOID](NOID) | [NOID.PeakMiner.innovlab.win.hk.2.22.5-r1.json](NOID/NOID.PeakMiner.innovlab.win.hk.2.22.5-r1.json) | NOID | HK · [InnovPool](https://noid.innovpool.com/) (`fast` → DDoS) | PeakMiner 2.22.5-r1 | `parano1d` |
| [NOID](NOID) | [NOID.PeakMiner.innovlab.win.eu.2.22.5-r1.json](NOID/NOID.PeakMiner.innovlab.win.eu.2.22.5-r1.json) | NOID | EU · [InnovPool](https://noid.innovpool.com/) (`fast` → DDoS) | PeakMiner 2.22.5-r1 | `parano1d` |
| [NOID](NOID) | [NOID.ForgeMiner.innovlab.win.hk.2.1.4-r1.json](NOID/NOID.ForgeMiner.innovlab.win.hk.2.1.4-r1.json) | NOID | HK · [InnovPool](https://noid.innovpool.com/) (`fast` → DDoS) | ForgeMiner 2.1.4-r1 | `noid` |
| [NOID](NOID) | [NOID.ForgeMiner.innovlab.win.eu.2.1.4-r1.json](NOID/NOID.ForgeMiner.innovlab.win.eu.2.1.4-r1.json) | NOID | EU · [InnovPool](https://noid.innovpool.com/) (`fast` → DDoS) | ForgeMiner 2.1.4-r1 | `noid` |
| [MCA](MCA) | [MCA.INVminer.innovlab.win.hk.2.3.0.11.json](MCA/MCA.INVminer.innovlab.win.hk.2.3.0.11.json) | MCA | HK · [InnovPool](https://mca.innovpool.com/) (`fast` → DDoS) | INVminer 2.3.0.11 | `mca` · `--coin mca` |
| [MCA](MCA) | [MCA.INVminer.innovlab.win.eu.2.3.0.11.json](MCA/MCA.INVminer.innovlab.win.eu.2.3.0.11.json) | MCA | EU · [InnovPool](https://mca.innovpool.com/) (`fast` → DDoS) | INVminer 2.3.0.11 | `mca` · `--coin mca` |
| [Z0](Z0) | [Z0.INVminer.innovlab.win.hk.2.3.0.11.json](Z0/Z0.INVminer.innovlab.win.hk.2.3.0.11.json) | Z0 | HK · [InnovPool](https://z0.innovpool.com/) (`fast` → DDoS) | INVminer 2.3.0.11 | `z0` · `--coin z0` |
| [Z0](Z0) | [Z0.INVminer.innovlab.win.eu.2.3.0.11.json](Z0/Z0.INVminer.innovlab.win.eu.2.3.0.11.json) | Z0 | EU · [InnovPool](https://z0.innovpool.com/) (`fast` → DDoS) | INVminer 2.3.0.11 | `z0` · `--coin z0` |
| [TRAI](TRAI) | [TRAI.INVminer.innovlab.win.hk.2.3.0.11.json](TRAI/TRAI.INVminer.innovlab.win.hk.2.3.0.11.json) | TRAI | HK · [InnovPool](https://trai.innovpool.com/) (`fast` → DDoS) | INVminer 2.3.0.11 | `trai` · `--coin trai` |
| [TRAI](TRAI) | [TRAI.INVminer.innovlab.win.eu.2.3.0.11.json](TRAI/TRAI.INVminer.innovlab.win.eu.2.3.0.11.json) | TRAI | EU · [InnovPool](https://trai.innovpool.com/) (`fast` → DDoS) | INVminer 2.3.0.11 | `trai` · `--coin trai` |

Every sheet states its mining parameters explicitly. `algo` is the miner's own algorithm name, and parameters that RigeOS Win Client or the R-scripts used to add silently are written in `user_config` (for example INVminer `--coin quan` and `--pool-failover-mode primary`, the same as the Linux flight sheets). When `user_config` sets a parameter the R-scripts would otherwise generate (coin or algorithm, pool, user, worker, password, devices, failover), the R-scripts no longer generate it, so each parameter appears once. RigeOS Win Client 0.1.68 and later shows the final parameters and where each one comes from before you apply a sheet; extra arguments follow Windows command-line rules, so backslashes in paths are kept.

## Usage

1. Open the coin subfolder and copy the whole content of your region's JSON file.
2. In RigeOS Win Client, open the flight sheets page, click “Import flight sheet”, then “Paste clipboard”.
3. Pick a wallet, or click “New wallet” and enter your payout address, then click “Import”.
4. Select the imported sheet and click “Apply to this rig”.

RigeOS Win Client runs only wrapped miner packages built with RigeOS R-scripts:

- **pfminer** ([pfminer-rigeos-win](https://github.com/getrigeos/pfminer-rigeos-win-release/releases/latest)): the official [pearl-miner](https://github.com/pearlfortune/pearl-miner) release, unmodified, wrapped with RigeOS R-scripts. Supports PEARL and Quantus (`QUAN`, 0% miner fee on PF Pool), multi-server failover, and SOCKS5 proxy via extra arguments (`--socks5 socks5://USER:PASS@HOST:PORT`). Requires RigeOS Win Client `0.1.59` or later for `stratum+ssl-login://`.
- **INVminer** ([INVminer-rigeos-win](https://github.com/getrigeos/INVminer-rigeos-win-release/releases/latest)): the official [INVminer](https://github.com/getrigeos/INVminer-Release/releases/latest) Windows release, unmodified, wrapped with RigeOS R-scripts. RigeOS Win Client (`0.1.39+`) automatically downloads and verifies the package from `install_url`.
- **onezerominer** ([onezerominer-rigeos-win](https://github.com/getrigeos/onezerominer-rigeos-win-release/releases/latest)): the official [OneZeroMiner](https://github.com/OneZeroMiner/onezerominer/releases) Windows release, unmodified, wrapped with RigeOS R-scripts. Supports `PEARL` (`PRL`), `QUAN`, `NOID`, and other algorithms, with full extra-argument passthrough.
- **SRBMiner-Multi** ([SRBMiner-Multi-rigeos-win](https://github.com/getrigeos/SRBMiner-Multi-rigeos-win-release/releases/latest)): the official [SRBMiner-Multi](https://github.com/doktor83/SRBMiner-Multi/releases) Windows release, unmodified, wrapped with RigeOS R-scripts. Supports `PEARL` (`PRL`), `QUAN`, `NOID`, and many GPU/CPU algorithms, with automatic TLS pool translation and full extra-argument passthrough.
- **PeakMiner** ([PeakMiner-rigeos-win](https://github.com/getrigeos/PeakMiner-rigeos-win-release/releases/latest)): the official [PeakMiner](https://github.com/peakminer/peakminer/releases) Windows release, unmodified, wrapped with RigeOS R-scripts. Supports `PEARL` (`PRL`), `NEB`, `QUAN`, `NOID`, and more, with full extra-argument passthrough.
- **ForgeMiner** ([ForgeMiner-rigeos-win](https://github.com/getrigeos/ForgeMiner-rigeos-win-release/releases/latest)): the official [ForgeMiner](https://github.com/0xHashRaptor/ForgeMiner/releases) Windows release (`forge.exe` + `neb-datasets.bin`), unmodified, wrapped with RigeOS R-scripts. Supports `PROX`, `QUAN`, `PEARL` (`PRL`), `NEB`, `NOID`, and more, with native comma-separated SSL failover and full extra-argument passthrough.

Every sheet writes the worker in its wallet template (`%WAL%.%WORKER_NAME%`); RigeOS fills in the rig name. You can also paste a sheet on the RigeOS web flight sheets page with “Import from clipboard” and link a wallet of the same coin (`PEARL`, `PROX`, `NEB`, `QUAN`, `NOID`, `MCA`, `Z0`, or `TRAI`). To package another miner, see [rigeos-win-miner-sdk](https://github.com/getrigeos/rigeos-win-miner-sdk).

---

## 中文说明

飞行表按币种分目录存放。每个 JSON 是一个可粘贴的飞行表，不含钱包，矿池均为各矿池官方的 TLS 端点，并在 `pool_urls` 中配置了多个备用域名实现自动故障切换。InnovPool（innovpool.com）矿池按区域分为 **HK（亚洲）** 与 **EU（欧洲/俄区）**，并按 **`fast` 节点在前、高防节点在后** 排序。

| 目录 | 文件 | 币种 | 区域 / 矿池 | 矿工 | `algo` · `user_config` |
| --- | --- | --- | --- | --- | --- |
| [PRL](PRL) | [PRL.pfminer.peryn.win.2.4.8.json](PRL/PRL.pfminer.peryn.win.2.4.8.json) | PEARL | [Peryn](https://peryn.ai/mine) | pfminer 2.4.8 | `pearlhash` |
| [PRL](PRL) | [PRL.pfminer.pearlfortune.win.2.4.8.json](PRL/PRL.pfminer.pearlfortune.win.2.4.8.json) | PEARL | [Pearl Fortune](https://pearlfortune.org/)（0% 抽水） | pfminer 2.4.8 | `pearlhash` |
| [PRL](PRL) | [PRL.pfminer.kryptex.win.2.4.8.json](PRL/PRL.pfminer.kryptex.win.2.4.8.json) | PEARL | [Kryptex](https://pool.kryptex.com/) | pfminer 2.4.8 | `pearlhash` |
| [PRL](PRL) | [PRL.pfminer.f2pool.win.2.4.8.json](PRL/PRL.pfminer.f2pool.win.2.4.8.json) | PEARL | [F2Pool](https://www.f2pool.com/coin/pearl)（TCP，钱包栏填写 F2Pool 账户名） | pfminer 2.4.8 | `pearlhash` |
| [PRL](PRL) | [PRL.onezerominer.peryn.win.1.8.7-r1.json](PRL/PRL.onezerominer.peryn.win.1.8.7-r1.json) | PEARL | [Peryn](https://peryn.ai/mine) | onezerominer 1.8.7-r1 | `pearlhash` |
| [PRL](PRL) | [PRL.onezerominer.kryptex.win.1.8.7-r1.json](PRL/PRL.onezerominer.kryptex.win.1.8.7-r1.json) | PEARL | [Kryptex](https://pool.kryptex.com/) | onezerominer 1.8.7-r1 | `pearlhash` |
| [PRL](PRL) | [PRL.SRBMiner-Multi.peryn.win.3.9.3-r1.json](PRL/PRL.SRBMiner-Multi.peryn.win.3.9.3-r1.json) | PEARL | [Peryn](https://peryn.ai/mine) | SRBMiner-Multi 3.9.3-r1 | `pearlhash` |
| [PRL](PRL) | [PRL.SRBMiner-Multi.kryptex.win.3.9.3-r1.json](PRL/PRL.SRBMiner-Multi.kryptex.win.3.9.3-r1.json) | PEARL | [Kryptex](https://pool.kryptex.com/) | SRBMiner-Multi 3.9.3-r1 | `pearlhash` |
| [PRL](PRL) | [PRL.PeakMiner.peryn.win.2.22.5-r1.json](PRL/PRL.PeakMiner.peryn.win.2.22.5-r1.json) | PEARL | [Peryn](https://peryn.ai/mine) | PeakMiner 2.22.5-r1 | `pearl` |
| [PRL](PRL) | [PRL.PeakMiner.kryptex.win.2.22.5-r1.json](PRL/PRL.PeakMiner.kryptex.win.2.22.5-r1.json) | PEARL | [Kryptex](https://pool.kryptex.com/) | PeakMiner 2.22.5-r1 | `pearl` |
| [PRL](PRL) | [PRL.ForgeMiner.peryn.win.2.1.4-r1.json](PRL/PRL.ForgeMiner.peryn.win.2.1.4-r1.json) | PEARL | [Peryn](https://peryn.ai/mine) | ForgeMiner 2.1.4-r1 | `pearlhash` |
| [PRL](PRL) | [PRL.ForgeMiner.kryptex.win.2.1.4-r1.json](PRL/PRL.ForgeMiner.kryptex.win.2.1.4-r1.json) | PEARL | [Kryptex](https://pool.kryptex.com/) | ForgeMiner 2.1.4-r1 | `pearlhash` |
| [PROX](PROX) | [PROX.INVminer.innovlab.win.hk.2.3.0.11.json](PROX/PROX.INVminer.innovlab.win.hk.2.3.0.11.json) | PROX | HK · [InnovPool](https://innovpool.com/)（`fast` → 高防） | INVminer 2.3.0.11 | `proxima` · `--coin proxima --pool-failover-mode primary` |
| [PROX](PROX) | [PROX.INVminer.innovlab.win.eu.2.3.0.11.json](PROX/PROX.INVminer.innovlab.win.eu.2.3.0.11.json) | PROX | EU · [InnovPool](https://innovpool.com/)（`fast` → 高防） | INVminer 2.3.0.11 | `proxima` · `--coin proxima --pool-failover-mode primary` |
| [PROX](PROX) | [PROX.ForgeMiner.innovlab.win.hk.2.1.4-r1.json](PROX/PROX.ForgeMiner.innovlab.win.hk.2.1.4-r1.json) | PROX | HK · [InnovPool](https://prox.innovpool.com/)（`fast` → 高防） | ForgeMiner 2.1.4-r1 | `prox` |
| [PROX](PROX) | [PROX.ForgeMiner.innovlab.win.eu.2.1.4-r1.json](PROX/PROX.ForgeMiner.innovlab.win.eu.2.1.4-r1.json) | PROX | EU · [InnovPool](https://prox.innovpool.com/)（`fast` → 高防） | ForgeMiner 2.1.4-r1 | `prox` |
| [NEB](NEB) | [NEB.INVminer.innovlab.win.hk.2.3.0.11.json](NEB/NEB.INVminer.innovlab.win.hk.2.3.0.11.json) | NEB | HK · [InnovPool](https://innovpool.com/)（`fast` → 高防） | INVminer 2.3.0.11 | `neb` · `--coin neb --pool-failover-mode primary` |
| [NEB](NEB) | [NEB.INVminer.innovlab.win.eu.2.3.0.11.json](NEB/NEB.INVminer.innovlab.win.eu.2.3.0.11.json) | NEB | EU · [InnovPool](https://innovpool.com/)（`fast` → 高防） | INVminer 2.3.0.11 | `neb` · `--coin neb --pool-failover-mode primary` |
| [NEB](NEB) | [NEB.ForgeMiner.innovlab.win.hk.2.1.4-r1.json](NEB/NEB.ForgeMiner.innovlab.win.hk.2.1.4-r1.json) | NEB | HK · [InnovPool](https://neb.innovpool.com/)（`fast` → 高防） | ForgeMiner 2.1.4-r1 | `neb` |
| [NEB](NEB) | [NEB.ForgeMiner.innovlab.win.eu.2.1.4-r1.json](NEB/NEB.ForgeMiner.innovlab.win.eu.2.1.4-r1.json) | NEB | EU · [InnovPool](https://neb.innovpool.com/)（`fast` → 高防） | ForgeMiner 2.1.4-r1 | `neb` |
| [QUAN](QUAN) | [QUAN.pfminer.pearlfortune.win.2.4.8.json](QUAN/QUAN.pfminer.pearlfortune.win.2.4.8.json) | QUAN | [Pearl Fortune](https://pearlfortune.org/)（PF 池免费 0% 抽水，`stratum+ssl-login://`） | pfminer 2.4.8 | `quantus` |
| [QUAN](QUAN) | [QUAN.pfminer.kryptex.win.2.4.8.json](QUAN/QUAN.pfminer.kryptex.win.2.4.8.json) | QUAN | [Kryptex](https://pool.kryptex.com/)（2% 抽水） | pfminer 2.4.8 | `quantus` |
| [QUAN](QUAN) | [QUAN.pfminer.innovlab.win.hk.2.4.8.json](QUAN/QUAN.pfminer.innovlab.win.hk.2.4.8.json) | QUAN | HK · [InnovPool](https://innovpool.com/)（`fast` → 高防） | pfminer 2.4.8 | `quantus` |
| [QUAN](QUAN) | [QUAN.pfminer.innovlab.win.eu.2.4.8.json](QUAN/QUAN.pfminer.innovlab.win.eu.2.4.8.json) | QUAN | EU · [InnovPool](https://innovpool.com/)（`fast` → 高防） | pfminer 2.4.8 | `quantus` |
| [QUAN](QUAN) | [QUAN.INVminer.kryptex.win.2.3.0.11.json](QUAN/QUAN.INVminer.kryptex.win.2.3.0.11.json) | QUAN | [Kryptex](https://pool.kryptex.com/)（2% 抽水） | INVminer 2.3.0.11 | `quan` · `--coin quan` |
| [QUAN](QUAN) | [QUAN.INVminer.innovlab.win.hk.2.3.0.11.json](QUAN/QUAN.INVminer.innovlab.win.hk.2.3.0.11.json) | QUAN | HK · [InnovPool](https://innovpool.com/)（`fast` → 高防） | INVminer 2.3.0.11 | `quan` · `--coin quan` |
| [QUAN](QUAN) | [QUAN.INVminer.innovlab.win.eu.2.3.0.11.json](QUAN/QUAN.INVminer.innovlab.win.eu.2.3.0.11.json) | QUAN | EU · [InnovPool](https://innovpool.com/)（`fast` → 高防） | INVminer 2.3.0.11 | `quan` · `--coin quan` |
| [QUAN](QUAN) | [QUAN.onezerominer.kryptex.win.1.8.7-r1.json](QUAN/QUAN.onezerominer.kryptex.win.1.8.7-r1.json) | QUAN | [Kryptex](https://pool.kryptex.com/)（2% 抽水） | onezerominer 1.8.7-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.onezerominer.innovlab.win.hk.1.8.7-r1.json](QUAN/QUAN.onezerominer.innovlab.win.hk.1.8.7-r1.json) | QUAN | HK · [InnovPool](https://quan.innovpool.com/)（`fast` → 高防） | onezerominer 1.8.7-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.onezerominer.innovlab.win.eu.1.8.7-r1.json](QUAN/QUAN.onezerominer.innovlab.win.eu.1.8.7-r1.json) | QUAN | EU · [InnovPool](https://quan.innovpool.com/)（`fast` → 高防） | onezerominer 1.8.7-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.SRBMiner-Multi.kryptex.win.3.9.3-r1.json](QUAN/QUAN.SRBMiner-Multi.kryptex.win.3.9.3-r1.json) | QUAN | [Kryptex](https://pool.kryptex.com/)（2% 抽水） | SRBMiner-Multi 3.9.3-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.SRBMiner-Multi.innovlab.win.hk.3.9.3-r1.json](QUAN/QUAN.SRBMiner-Multi.innovlab.win.hk.3.9.3-r1.json) | QUAN | HK · [InnovPool](https://quan.innovpool.com/)（`fast` → 高防） | SRBMiner-Multi 3.9.3-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.SRBMiner-Multi.innovlab.win.eu.3.9.3-r1.json](QUAN/QUAN.SRBMiner-Multi.innovlab.win.eu.3.9.3-r1.json) | QUAN | EU · [InnovPool](https://quan.innovpool.com/)（`fast` → 高防） | SRBMiner-Multi 3.9.3-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.PeakMiner.kryptex.win.2.22.5-r1.json](QUAN/QUAN.PeakMiner.kryptex.win.2.22.5-r1.json) | QUAN | [Kryptex](https://pool.kryptex.com/)（2% 抽水） | PeakMiner 2.22.5-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.PeakMiner.innovlab.win.hk.2.22.5-r1.json](QUAN/QUAN.PeakMiner.innovlab.win.hk.2.22.5-r1.json) | QUAN | HK · [InnovPool](https://quan.innovpool.com/)（`fast` → 高防） | PeakMiner 2.22.5-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.PeakMiner.innovlab.win.eu.2.22.5-r1.json](QUAN/QUAN.PeakMiner.innovlab.win.eu.2.22.5-r1.json) | QUAN | EU · [InnovPool](https://quan.innovpool.com/)（`fast` → 高防） | PeakMiner 2.22.5-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.ForgeMiner.kryptex.win.2.1.4-r1.json](QUAN/QUAN.ForgeMiner.kryptex.win.2.1.4-r1.json) | QUAN | [Kryptex](https://pool.kryptex.com/)（2% 抽水） | ForgeMiner 2.1.4-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.ForgeMiner.innovlab.win.hk.2.1.4-r1.json](QUAN/QUAN.ForgeMiner.innovlab.win.hk.2.1.4-r1.json) | QUAN | HK · [InnovPool](https://quan.innovpool.com/)（`fast` → 高防） | ForgeMiner 2.1.4-r1 | `quantus` |
| [QUAN](QUAN) | [QUAN.ForgeMiner.innovlab.win.eu.2.1.4-r1.json](QUAN/QUAN.ForgeMiner.innovlab.win.eu.2.1.4-r1.json) | QUAN | EU · [InnovPool](https://quan.innovpool.com/)（`fast` → 高防） | ForgeMiner 2.1.4-r1 | `quantus` |
| [NOID](NOID) | [NOID.INVminer.innovlab.win.hk.2.3.0.11.json](NOID/NOID.INVminer.innovlab.win.hk.2.3.0.11.json) | NOID | HK · [InnovPool](https://innovpool.com/)（`fast` → 高防） | INVminer 2.3.0.11 | `noid` · `--coin noid --pool-failover-mode primary` |
| [NOID](NOID) | [NOID.INVminer.innovlab.win.eu.2.3.0.11.json](NOID/NOID.INVminer.innovlab.win.eu.2.3.0.11.json) | NOID | EU · [InnovPool](https://innovpool.com/)（`fast` → 高防） | INVminer 2.3.0.11 | `noid` · `--coin noid --pool-failover-mode primary` |
| [NOID](NOID) | [NOID.SRBMiner-Multi.innovlab.win.hk.3.9.3-r1.json](NOID/NOID.SRBMiner-Multi.innovlab.win.hk.3.9.3-r1.json) | NOID | HK · [InnovPool](https://noid.innovpool.com/)（`fast` → 高防） | SRBMiner-Multi 3.9.3-r1 | `noid` |
| [NOID](NOID) | [NOID.SRBMiner-Multi.innovlab.win.eu.3.9.3-r1.json](NOID/NOID.SRBMiner-Multi.innovlab.win.eu.3.9.3-r1.json) | NOID | EU · [InnovPool](https://noid.innovpool.com/)（`fast` → 高防） | SRBMiner-Multi 3.9.3-r1 | `noid` |
| [NOID](NOID) | [NOID.PeakMiner.innovlab.win.hk.2.22.5-r1.json](NOID/NOID.PeakMiner.innovlab.win.hk.2.22.5-r1.json) | NOID | HK · [InnovPool](https://noid.innovpool.com/)（`fast` → 高防） | PeakMiner 2.22.5-r1 | `parano1d` |
| [NOID](NOID) | [NOID.PeakMiner.innovlab.win.eu.2.22.5-r1.json](NOID/NOID.PeakMiner.innovlab.win.eu.2.22.5-r1.json) | NOID | EU · [InnovPool](https://noid.innovpool.com/)（`fast` → 高防） | PeakMiner 2.22.5-r1 | `parano1d` |
| [NOID](NOID) | [NOID.ForgeMiner.innovlab.win.hk.2.1.4-r1.json](NOID/NOID.ForgeMiner.innovlab.win.hk.2.1.4-r1.json) | NOID | HK · [InnovPool](https://noid.innovpool.com/)（`fast` → 高防） | ForgeMiner 2.1.4-r1 | `noid` |
| [NOID](NOID) | [NOID.ForgeMiner.innovlab.win.eu.2.1.4-r1.json](NOID/NOID.ForgeMiner.innovlab.win.eu.2.1.4-r1.json) | NOID | EU · [InnovPool](https://noid.innovpool.com/)（`fast` → 高防） | ForgeMiner 2.1.4-r1 | `noid` |
| [MCA](MCA) | [MCA.INVminer.innovlab.win.hk.2.3.0.11.json](MCA/MCA.INVminer.innovlab.win.hk.2.3.0.11.json) | MCA | HK · [InnovPool](https://mca.innovpool.com/)（`fast` → 高防） | INVminer 2.3.0.11 | `mca` · `--coin mca` |
| [MCA](MCA) | [MCA.INVminer.innovlab.win.eu.2.3.0.11.json](MCA/MCA.INVminer.innovlab.win.eu.2.3.0.11.json) | MCA | EU · [InnovPool](https://mca.innovpool.com/)（`fast` → 高防） | INVminer 2.3.0.11 | `mca` · `--coin mca` |
| [Z0](Z0) | [Z0.INVminer.innovlab.win.hk.2.3.0.11.json](Z0/Z0.INVminer.innovlab.win.hk.2.3.0.11.json) | Z0 | HK · [InnovPool](https://z0.innovpool.com/)（`fast` → 高防） | INVminer 2.3.0.11 | `z0` · `--coin z0` |
| [Z0](Z0) | [Z0.INVminer.innovlab.win.eu.2.3.0.11.json](Z0/Z0.INVminer.innovlab.win.eu.2.3.0.11.json) | Z0 | EU · [InnovPool](https://z0.innovpool.com/)（`fast` → 高防） | INVminer 2.3.0.11 | `z0` · `--coin z0` |
| [TRAI](TRAI) | [TRAI.INVminer.innovlab.win.hk.2.3.0.11.json](TRAI/TRAI.INVminer.innovlab.win.hk.2.3.0.11.json) | TRAI | HK · [InnovPool](https://trai.innovpool.com/)（`fast` → 高防） | INVminer 2.3.0.11 | `trai` · `--coin trai` |
| [TRAI](TRAI) | [TRAI.INVminer.innovlab.win.eu.2.3.0.11.json](TRAI/TRAI.INVminer.innovlab.win.eu.2.3.0.11.json) | TRAI | EU · [InnovPool](https://trai.innovpool.com/)（`fast` → 高防） | INVminer 2.3.0.11 | `trai` · `--coin trai` |

每张表都写明业务参数：`algo` 是矿工自己的算法名；以前由 RigeOS Win Client 或 R-脚本暗中补上的参数写在 `user_config` 里（例如 INVminer 的 `--coin quan`、`--pool-failover-mode primary`，与 Linux 飞行表一致）。`user_config` 里写了 R-脚本本来会生成的参数（币种或算法、矿池、账户、worker、口令、设备、故障切换）时，R-脚本就不再生成，每个参数只出现一次。RigeOS Win Client 0.1.68 及以上在应用前显示最终参数及每项来源；附加参数按 Windows 命令行规则分词，路径里的反斜杠会保留。

### 使用

1. 进入对应币种的子文件夹，复制对应区域 JSON 文件的全部内容。
2. 在 RigeOS Win Client 的飞行表页面点“导入飞行表”，再点“粘贴剪贴板”。
3. 选择钱包，或点“新建钱包”填写收款地址，然后点“导入”。
4. 选中导入的飞行表，点“应用到本机”。

RigeOS Win Client 只运行带 RigeOS R-脚本的矿工封装包：

- **pfminer**（[pfminer-rigeos-win](https://github.com/getrigeos/pfminer-rigeos-win-release/releases/latest)）：[pearl-miner](https://github.com/pearlfortune/pearl-miner) 官方发布的矿工原样不改，加 RigeOS R-脚本封装。支持 PEARL 与 Quantus（`QUAN`，PF 池 0% 抽水）、多服务器故障切换与附加参数 SOCKS5 代理（`--socks5 socks5://USER:PASS@HOST:PORT`）。使用 `stratum+ssl-login://` 需要 RigeOS Win Client `0.1.59` 或更高版本。
- **INVminer**（[INVminer-rigeos-win](https://github.com/getrigeos/INVminer-rigeos-win-release/releases/latest)）：[INVminer](https://github.com/getrigeos/INVminer-Release/releases/latest) 官方 Windows 发布包原样不改，加 RigeOS R-脚本封装。RigeOS Win Client（`0.1.39` 及以上）应用时会自动从 `install_url` 下载校验并安装。
- **onezerominer**（[onezerominer-rigeos-win](https://github.com/getrigeos/onezerominer-rigeos-win-release/releases/latest)）：[OneZeroMiner](https://github.com/OneZeroMiner/onezerominer/releases) 官方 Windows 发布包原样不改，加 RigeOS R-脚本封装。支持 `PEARL`（`PRL`）、`QUAN`、`NOID` 等算法，完整透传附加参数。
- **SRBMiner-Multi**（[SRBMiner-Multi-rigeos-win](https://github.com/getrigeos/SRBMiner-Multi-rigeos-win-release/releases/latest)）：[SRBMiner-Multi](https://github.com/doktor83/SRBMiner-Multi/releases) 官方 Windows 发布包原样不改，加 RigeOS R-脚本封装。支持 `PEARL`（`PRL`）、`QUAN`、`NOID` 及多种 GPU/CPU 算法，自动处理 SSL 矿池参数并完整透传附加参数。
- **PeakMiner**（[PeakMiner-rigeos-win](https://github.com/getrigeos/PeakMiner-rigeos-win-release/releases/latest)）：[PeakMiner](https://github.com/peakminer/peakminer/releases) 官方 Windows 发布包原样不改，加 RigeOS R-脚本封装。支持 `PEARL`（`PRL`）、`NEB`、`QUAN`、`NOID` 等币种，完整透传附加参数。
- **ForgeMiner**（[ForgeMiner-rigeos-win](https://github.com/getrigeos/ForgeMiner-rigeos-win-release/releases/latest)）：[ForgeMiner](https://github.com/0xHashRaptor/ForgeMiner/releases) 官方 Windows 发布包（`forge.exe` + `neb-datasets.bin`）原样不改，加 RigeOS R-脚本封装。支持 `PROX`、`QUAN`、`PEARL`（`PRL`）、`NEB`、`NOID` 等币种，原生支持多域名逗号分隔 SSL 故障切换，完整透传附加参数。

每张表都在钱包模板里写明 worker（`%WAL%.%WORKER_NAME%`），由 RigeOS 填入矿机名。也可以在 RigeOS 网页的飞行表页面点“从剪贴板导入”粘贴，再关联同币种（`PEARL`、`PROX`、`NEB`、`QUAN`、`NOID`、`MCA`、`Z0` 或 `TRAI`）的钱包。封装其他矿工请参考 [rigeos-win-miner-sdk](https://github.com/getrigeos/rigeos-win-miner-sdk)。
