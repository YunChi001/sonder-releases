# sonder-releases

Sonder 安卓应用的更新备用镜像仓，仅存放发布安装包与版本清单。

- 主源：阿里云中继（应用内更新主通道）。
- 本仓 Releases 为备用源：中继拉不到或哈希不符时，应用自动切到此处下载。
- 每个版本一个 Release（tag `v<versionName>`），资产两件，与中继同份同哈希：
  - `sonder-<versionName>.apk`
  - `version.json`
