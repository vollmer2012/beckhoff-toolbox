# Beckhoff Finder

作者维护的局域网倍福（Beckhoff）控制器快速发现工具。本项目用于持续发布 Windows EXE 运行版，并维护各版本的下载入口、校验值与说明。它与同仓库的 [TwinCAT2 CE CerDisp](../TwinCAT2-CE-CerDisp/README.md) 为不同项目。

## 下载

![Beckhoff Finder v1.02 实测界面：跨网段同时发现 Linux TC3、WES7 TC2 与 WinCE 7 控制器](docs/v1.02-preview.png)

当前公开版本：**v1.02**。各版本（含旧版 V1.01 回溯）见下方版本记录。

- **v1.02（推荐）**：[Beckhoff Finder v1.02 Release](https://github.com/vollmer2012/beckhoff-toolbox/releases/tag/beckhoff-finder-v1.02) · 直接下载 [`beckhoff.finder.v1.02.exe`](https://github.com/vollmer2012/beckhoff-toolbox/releases/download/beckhoff-finder-v1.02/beckhoff.finder.v1.02.exe)
- **V1.01（旧版存档）**：[Beckhoff Finder V1.01 Release](https://github.com/vollmer2012/beckhoff-toolbox/releases/tag/beckhoff-finder-v1.01) · 直接下载 [`beckhoff.finder.V1.01.exe`](https://github.com/vollmer2012/beckhoff-toolbox/releases/download/beckhoff-finder-v1.01/beckhoff.finder.V1.01.exe)

GitHub 将原始文件名中的空格转换为点号，内容与原件一致。GitHub 自动生成的 Source code 压缩包不包含运行版 EXE。

## v1.02 文件记录

| 项目 | 内容 |
| --- | --- |
| 原始文件名 | beckhoff finder v1.02.exe |
| 产品名称 | beckhoff finder |
| 产品版本 | v1.02 |
| 适用系统 | Windows 10 / Windows 11（64位），零第三方驱动 |
| 作者 | vollmer（微信公众号：vollmer的工控园地） |
| 文件大小 | 3,454,976 字节（约 3.29 MiB） |
| SHA-256 | `7845a4e62e3da9ce9df726ccb95ee2b4c4ed16bfd7c9e6d806638ba4a4838e27` |

### v1.02 主要特性与说明

- **单文件免驱动**：无需安装 `.NET`、`VC++`、`WinPcap` 或 `Npcap` 驱动；全程**不修改本机网卡 IP、不添加临时副 IP**。
- **双引擎跨网段发现**：右键**以管理员身份运行**时自动启用 Windows 原生 `Microsoft-Windows-NDIS-PacketCapture` ETW 二层抓包，普通用户权限自动降级为 L3 标准模式。
- **多协议主动唤醒**：支持 ADS 48899（兼容本机 TwinCAT 占用 48899 端口）、SSDP/UPnP (`239.255.255.250:1900`)、IGMPv3/IGMPv2 (`224.0.0.1`)、NBNS/mDNS/LLMNR、所选网卡定向 IPv6 (`ICMPv6 ff02::1` / `mDNSv6` / `LLMNRv6`)、全异步 `SendARP` 快扫、直连软重连与插线自动扫描。
- **识别与界面**：拒绝陈旧系统 ARP 缓存干扰、同 MAC 换 IP 原地合并；支持 `00:01:05` OUI 与 `BTN-` Linux / `CX-` / `CP-` / `C6` 等特征识别；单页按发现时间顺序三档色阶展示（确信 / 疑似 / 其他）、表头拖拽调列宽、常驻实时日志与右侧信息栏、中英双语自动适配。
- **实测范围**：已在 Windows 10/11 64位（虚拟机桥接 + 物理交换机）环境实测同网段 `CX9020-0111`（WinCE 7 / TC2）、跨网段 `169.254.x.x` APIPA 控制器及 Linux `BTN-` 设备；物理直连软重连与物理网线热插拔建议在目标现场继续实测验证。

## V1.01 文件记录

| 项目 | 内容 |
| --- | --- |
| 原始文件名 | beckhoff finder V1.01.exe |
| 产品名称 | beckhoff finder |
| 产品版本 | v1.01 |
| 文件版本 | 1.0.1.0 |
| 作者/公司字段 | vollmer |
| 文件大小 | 64,487,014 字节（约 61.5 MiB） |
| SHA-256 | `13a32339ab687d7f0bd87b26e59be28a58c4d4a33dce1009645c941e1a8d111c` |

上述 V1.01 信息按原始字节存档保留，便于回溯。

## 使用与授权说明

此项目仅发布运行版，未公开源码，也未新增开源许可。关于授权范围请联系作者。Beckhoff、TwinCAT 及相关名称属于相应权利人，本项目为个人发布，非官方项目。

## 反馈

在 [Issues](https://github.com/vollmer2012/beckhoff-toolbox/issues/new/choose) 中注明 `Beckhoff Finder` 和实际使用的版本号，并提供 Windows 版本、目标设备、操作步骤和实际结果。截图或日志请移除客户资料和凭据。

涉及现场网络或设备时，先在获准的测试环境使用。原始 EXE 为未签名可执行文件；这里的 SHA-256 用于核对文件一致性，不代表功能或安全性认证。

## 版本管理

项目目录固定为 `projects/Beckhoff-Finder/`，项目名称为 **Beckhoff Finder**。后续版本在同一项目目录中更新说明，通过独立 Release 和标签发布运行版；旧版本的附件、校验值及下载入口保留，便于回溯。

Release 标签使用项目名前缀，例如 `beckhoff-finder-v1.01`、`beckhoff-finder-v1.02`，与同仓库的其他工具区分。每次发布同步更新当前版本、对应文件记录、校验文件和版本记录。

## 版本记录

| 版本 | GitHub 发布日期 | 下载 |
| --- | --- | --- |
| v1.02 | 2026-12-28 | [Release 与附件](https://github.com/vollmer2012/beckhoff-toolbox/releases/tag/beckhoff-finder-v1.02) |
| V1.01 | 2026-10-23（原运行版再次发布） | [Release 与附件](https://github.com/vollmer2012/beckhoff-toolbox/releases/tag/beckhoff-finder-v1.01) |

2026-12-28：v1.02 运行版已公开发布（仅 EXE，不公开源码）。已核对 GitHub 附件大小为 3,454,976 字节，GitHub 返回的 SHA-256 与本地原件一致。

2026-10-23：V1.01 运行版已公开发布。已通过 GitHub 连接器核对附件大小为 64,487,014 字节，GitHub 返回的 SHA-256 与本地原件一致。
