# RKdev-boards

> 本仓库是 [dqsq2e2/RKdev-boards](https://github.com/dqsq2e2/RKdev-boards) 的 fork，目前主要用于 **BDY G98** 的板包与镜像（SPI NOR / eMMC，见 [`bdy-g98`](boards/bdy-g98/v1)）。其余板型板包来自上游仓库。

## 本 fork 的改进

- **SPI NOR MTD 名称对齐**：Linux 设备树将 SPI NOR 的 `label` 改为 `spi5.0`，与 `board.json` 的 `mtd_name` 一致；`rk3588-bdy-g98-only-spi.dts` 添加 `spi5 = &sfc` alias。
- **U-Boot 的 USB 供电与 SATA 使能**：`vbus5v0_usb`、`vcc5v0_otg` 设为 `regulator-boot-on` / `regulator-always-on`；新增 `sata_pm_reset` 调节器（GPIO0_D5 的 SATA 使能/复位脚），并在 U-Boot `rk_board_late_init()` 中于 SCSI 扫描前将其拉高。

## 刷入方法
Rkdevtool

| #    |      | 存储 | 地址       | 名字     | 路径                                     |
| ---- | ---- | ---- | ---------- | -------- | ---------------------------------------- |
| 1    | √    |      | 0xFFFFFFFF | Loader   | rk3588_spl_loader_v1.21.114_only-spi.bin |
| 2    | √    |      | 0x00000000 | ubootimg | bdy-g98-v1-spi-12.24-r2.img              |

按上面的内容设置瑞芯微开发工具，其余文件不勾选。
点击执行即可

## 上游Repo介绍
RKdev 的 Rockchip 板包和固件发布仓库。每个板包定义对应主板的设备树、启动介质、外设配置和镜像布局。主线 U-Boot、恢复网页和镜像构建工具来自 [RKdev](https://github.com/dqsq2e2/RKdev)。

| 主板 | 板包 | 启动介质 |
| --- | --- | --- |
| BDY-G98 | [`bdy-g98`](boards/bdy-g98/v1) | SPI NOR / eMMC |
| PHX-R3588 | [`phx-r3588`](boards/phx-r3588/v1) | eMMC |
| 九鼎 I3588 | [`9tripod-i3588`](boards/9tripod-i3588/v1) | eMMC |
| 科大讯飞 RK3588 AIUI | [`aiui-3588`](boards/aiui-3588/v1) | eMMC |
| 视美泰 AIOT-3588A V2.0 | [`aiot-3588a2`](boards/aiot-3588a2/v1) | eMMC |
| 贝启 BQ3588C | [`bearkey-bq3588c`](boards/bearkey-bq3588c/v1) | eMMC |
| Firefly ITX-3588J | [`firefly-itx-3588j`](boards/firefly-itx-3588j/v1) | eMMC |
| 信步 CB-A01-A | [`seavo-cb-a01-a`](boards/seavo-cb-a01-a/v1) | eMMC |
| 创泰丰 CTF3588 | [`ctf3588`](boards/ctf3588/v1) | eMMC |

## 下载固件

在 [Releases](https://github.com/carl-/RKdev-boards/releases) 按板型和启动介质下载固件 ZIP。解压后得到完整镜像 `.img` 和配套升级清单 `.json`。镜像包含主线 U-Boot 和 RKdev 恢复系统。发布页也提供独立的 U-Boot 和 `SHA256SUMS`。

BDY-G98 的 SPI NOR 和 eMMC 共用引脚，请选择与硬件装配相符的版本。

## 构建与适配

在 [Actions → 按板型构建并发布](https://github.com/dqsq2e2/RKdev-boards/actions/workflows/ci.yml) 点击 **Run workflow**，选择板型和介质。从 `main` 构建成功后，镜像会发布到 Releases。

本地构建及外部固件输入见[构建指南](docs/build.md)。适配新板可在 `boards/<板型>/<修订>/` 或独立仓库中实现 [RKdev 板包接口](https://github.com/dqsq2e2/RKdev/blob/main/docs/board-package.md)。
