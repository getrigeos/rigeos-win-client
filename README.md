# RigeOS Win Client

RigeOS mining client for Windows.

## Download

Download `RigeOS-Win-Client-Setup-<version>.exe` from [Releases](https://github.com/getrigeos/rigeos-win-client/releases/latest) and run the installer.

## Start mining

- Built-in PEARL and QUAN flight sheets (Pearl Fortune, Kryptex, Peryn, F2Pool, InnovPool): pick one and enter your wallet address to start mining.
- The installer already carries the current pfminer and INVminer miner packages, so the first start downloads no miner.
- You can also bind the rig to a RigeOS farm and let the farm send flight sheets from the web console.

## Flight sheets

Flight sheets are organized by coin under [rigeos-win-flysheet](rigeos-win-flysheet); open a coin folder and paste any JSON directly.

Every sheet writes its mining parameters explicitly: `algo` is the miner's own algorithm name, and any parameter the client or the R-scripts used to add silently is written in `user_config`, so what you paste is exactly what runs.

---

## 中文说明

Windows 版 RigeOS 挖矿客户端。

### 下载

在 [Releases](https://github.com/getrigeos/rigeos-win-client/releases/latest) 下载 `RigeOS-Win-Client-Setup-<版本>.exe`，按提示安装。

### 开挖

- 内置 PEARL 与 QUAN 飞行表（Pearl Fortune、Kryptex、Peryn、F2Pool、InnovPool），选择后填写钱包地址即可开挖。
- 安装包已预置当前版本的 pfminer 和 INVminer 矿工包，首次开挖无需下载矿工。
- 也可以绑定 RigeOS 矿场，由网页群控下发飞行表。

### 飞行表

[rigeos-win-flysheet](rigeos-win-flysheet) 按币种分子文件夹存放飞行表，进入对应币种目录即可直接复制 JSON 粘贴使用。

每张表都写明业务参数：`algo` 是矿工自己的算法名，以前由客户端或 R-脚本暗中补上的参数写在 `user_config` 里，粘贴的内容就是实际运行的参数。
