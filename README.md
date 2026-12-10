# GG远程 (GG Remote) · 官方客户端下载与使用说明

[![官网](https://img.shields.io/badge/官方网站-www.ggremote.com-0d9488?style=flat-square)](https://www.ggremote.com)
[![下载中心](https://img.shields.io/badge/最新版本-v0.4.16-10b981?style=flat-square)](https://www.ggremote.com/download)
[![开发者文档](https://img.shields.io/badge/使用文档-Docs-0f766e?style=flat-square)](https://www.ggremote.com/docs)
[![限时活动](https://img.shields.io/badge/限时推广-免费领360天性能版-059669?style=flat-square)](https://www.ggremote.com/invite)

**语言**：简体中文 | [English](README.en.md) | [日本語](README.ja.md)

**GG远程（[www.ggremote.com](https://www.ggremote.com)）** 是一款面向开发者、IT 运维与多屏办公用户的跨平台低延迟远程控制与远程桌面软件，支持 **Windows / macOS / Android / iOS / Linux**，提供最高 **4K · 144Hz** 超清流畅远程桌面、**私有网络（10.88.0.0/24）一键组网**、**实时工作台与多屏拓扑视图**、**GG Term v2** 独立加密远程终端、**分级临时连接安全密钥** 与 **AI Coding Agent Key / MCP** 接入，全程零广告。

![GG远程 v0.4.16 桌面会话主界面](assets/app-shot-session.webp)

---

## 一键下载最新客户端（v0.4.16）

> 中国大陆用户如需更快下载速度，推荐使用官网多线路高速通道：👉 **[https://www.ggremote.com/download](https://www.ggremote.com/download)**

| 平台 | 安装包 / 版本 | 大小 | GitHub 直链下载 | 官网高速通道 | SHA-256 校验值 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Windows (64 位)** | `GGRemote_0.4.16_x64-setup.exe` | 299.9 MB | [下载 EXE](https://github.com/miounet11/ggremote/releases/download/v0.4.16/GGRemote_0.4.16_x64-setup.exe) | [官网下载](https://www.ggremote.com/download) | `5ace39ae60d067f6403207fb33c70e0fd0d00600af625b988229a18a7652a896` |
| **macOS (Apple Silicon)** | `GGRemote_0.4.16_aarch64.dmg` | 21.5 MB | [下载 DMG](https://github.com/miounet11/ggremote/releases/download/v0.4.16/GGRemote_0.4.16_aarch64.dmg) | [官网下载](https://www.ggremote.com/download) | `7d0f4f59b3adabf685ab6815705bdf1031b1c5c344f348e301497f4f5a54b801` |
| **Android (arm64)** | `GGRemote-android.apk` | 10.0 MB | [下载 APK](https://github.com/miounet11/ggremote/releases/download/v0.4.16/GGRemote-android.apk) | [官网下载](https://www.ggremote.com/download) | `0eabb4f2c24d14613415e1abef5c868b068410dff701f7efcb301a0c1c152c37` |
| **iPhone / iPad (iOS)** | v0.4.16 TestFlight 公测 | — | [加入 TestFlight](https://testflight.apple.com/join/jJmnGWFp) | [官网下载页](https://www.ggremote.com/download) | Apple 官方分发 |
| **Linux (无头主机)** | 命令行接入与端口指南 | — | [查看指南](docs/install-linux.md) | [开发者文档](https://www.ggremote.com/docs) | — |

完整校验摘要见 [CHECKSUMS.txt](CHECKSUMS.txt)，版本更新记录见 [CHANGELOG.md](CHANGELOG.md)。

---

## v0.4.16 核心能力与更新亮点

- **实时工作台声音反馈与项目分组**：支持按项目目录分组折叠持久化、3 套提示音风格与提醒范围调节，即时感知多端 IDE / AI CLI 任务动态与完成状态。
- **私有网络一键组网（10.88.0.0/24）**：左侧导航直达「私有网络」，设备列表直接展示与复制虚拟内网 IP，一键组网当前在线设备。
- **分级临时连接安全密钥**：支持「仅查看 / 工作区协助 / 完整终端」三级权限，默认 2 小时有效（最长 7 天），支持设备白名单与活跃会话一键吊销。
- **4K · 144Hz 超清低延迟与键盘防粘滞**：高刷新率与多显示器深度优化，内置实体键盘修饰键状态实时对账，切换输入法或本机热键不粘滞、不误触。
- **GG Term v2 独立加密终端 & MCP**：与文件传输互不干扰，日志刷屏时 `Ctrl+C` 与输入不阻塞；MCP 支持私有网络查询与授权命令执行。
- **端到端加密与隐私防窥黑屏**：全链路端到端加密，一键切换隐私黑屏与返还按钮，支持 TOTP 2FA，全程零广告。

---

## 限时推广：免费领满 360 天性能版（2027-01-01 前）

1. 在 [GG远程官网会员中心](https://www.ggremote.com/account/?mode=reg) 注册账号，即送 **30 天**性能版体验；
2. 注册时填写好友邀请码（或注册后 24 小时内补填），双方各 **+30 天**（首日最高 **60 天**）；
3. 登录后在会员中心免费续领 1 次 **+30 天**；
4. 邀请好友最高可累计 **360 天（一整年）** 性能版体验：[查看活动详情与奖励计算器](https://www.ggremote.com/invite)。

---

## 使用说明与文档导航

- 🍎 [macOS Apple Silicon 安装与权限配置（屏幕录制 / 辅助功能）](docs/install-macos.md)
- 🪟 [Windows 64 位安装、UAC 说明与全局快捷键](docs/install-windows.md)
- 📱 [Android / iOS 安装与随屏工作台使用指南](docs/install-android-ios.md)
- 🐧 [Linux 无头主机接入与防火墙端口放行表](docs/install-linux.md)
- ❓ [常见问题 FAQ（黑屏 / 无法直连 / 私有网络 / 键盘防粘滞 / 校验安装包）](docs/faq.md)
- 🔐 [安全与隐私说明](SECURITY.md)

---

## 运营主体与联系

- **官方网站**：[https://www.ggremote.com](https://www.ggremote.com)
- **运营主体**：昆山星网数科网络科技有限公司
- **支持与安全反馈**：support@yachihu.cn
