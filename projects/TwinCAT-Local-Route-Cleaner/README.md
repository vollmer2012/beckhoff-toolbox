# TwinCAT本地路由清理工具（TwinCAT Local Route Cleaner）

作者维护的 TwinCAT 2 / TwinCAT 3 **本机（编程端）**路由一键清理小工具。本项目仅通过 GitHub Releases 分发 Windows EXE 运行版（不公开源码），并在此维护下载入口、校验值与使用说明。

> **说明**：本工具仅清空当前运行电脑（编程端）的历史路由记录，不影响远端控制器；清理操作不可逆，清空后如需重连控制器，重新搜索添加路由即可。

## 下载

当前公开版本：**v1.01**。

- **v1.01（推荐）**：[TwinCAT本地路由清理工具 v1.01 Release](https://github.com/vollmer2012/beckhoff-toolbox/releases/tag/twincat-local-route-cleaner-v1.01) · 直接下载 [`TwinCATLocalRouteCleaner_v1.01.exe`](https://github.com/vollmer2012/beckhoff-toolbox/releases/download/twincat-local-route-cleaner-v1.01/TwinCATLocalRouteCleaner_v1.01.exe)

GitHub 自动生成的 Source code 压缩包不包含运行版 EXE。

## v1.01 文件记录

| 项目 | 内容 |
| --- | --- |
| 原始文件名 | TwinCAT本地路由清理工具 v1.01.exe |
| Release 文件名 | TwinCATLocalRouteCleaner_v1.01.exe |
| 产品名称 | TwinCAT Local Route Cleaner |
| 产品版本 | v1.01 |
| 适用系统 | Windows 7 / WES7 / Windows 10 / Windows 11（32 位 & 64 位），零运行库依赖 |
| 作者 | vollmer（微信公众号：vollmer的工控园地） |
| 文件大小 | 105,984 字节（约 103.5 KB） |
| SHA-256 | `c0ce82698ab6c63c5a775abfcedab562c5d04e1fc4222de19db6ef09bf464f62` |

## 主要特性与工作机制

- **同时覆盖 TC2 与 TC3 本机路由**：
  - **TwinCAT 2**：清空注册表 `HKLM\SOFTWARE\Beckhoff\TwinCAT\Remote`（64 位系统同时处理 `WOW6432Node`）下全部路由子项，**严格保留 `Remote` 父键**。
  - **TwinCAT 3（4024 / 4026）**：删除 `C:\TwinCAT\3.1\Target\StaticRoutes.xml`（及 ProgramData 路径下同名文件），服务重启后由系统自动重建空路由表。
- **自动恢复 TwinCAT 托盘模式**：停止并重启 `TcSysSrv` 后，通过动态加载本机 `TcAdsDll.dll` 向本地 ADS 端口 `10000` 自动恢复清理前的 **Config Mode（蓝灯）** 或 **Run Mode（绿灯）**，避免 Win7 32 位等未开 Auto Boot 的机器重启服务后停在红灯（Stopped）。
- **真正零运行库依赖**：32 位原生 Win32 单文件，仅依赖 6 个 Windows 核心 DLL（`KERNEL32 / USER32 / GDI32 / ADVAPI32 / COMCTL32 / msvcrt`），无需 .NET 或 VC++ 运行库。
- **中英文自适应**：启动时按系统语言自动选择中文或英文界面，顶栏右上角提供 `中 / EN` 实时切换。
- **自动 UAC 提权**：内置管理员清单，双击自动申请管理员权限。

## 使用注意事项

1. 执行前建议先关闭 TwinCAT System Manager 或 XAE 的路由配置窗口，避免旧界面缓存干扰。
2. 清空操作不可逆，请在可控环境下确认后执行。

## 免责声明

1. 本工具为作者个人开发的非官方免费工具，与 Beckhoff Automation 无关联。
2. Beckhoff、TwinCAT 为其各自权利人商标，本工具软件仅用于技术说明与识别。
3. 本工具仅供测试与研究使用，请在可控环境操作并自行评估风险；因使用本工具导致的直接或间接损失、现场异常或其他后果，作者不承担责任。
