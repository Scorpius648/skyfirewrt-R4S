<div align="center">

<img src="assets/logo.png" width="90">

# 🔥 SkyfireWrt 25.12.2

**NanoPi R4S / R4SE 固件**

![ImmortalWrt](https://img.shields.io/badge/ImmortalWrt-25.12.2-1f6feb?style=flat-square)
![Device](https://img.shields.io/badge/NanoPi_R4S-Enterprise-f0883e?style=flat-square)
![SquashFS](https://img.shields.io/badge/SquashFS-只读镜像-3fb950?style=flat-square)
![中文](https://img.shields.io/badge/界面-简体中文-f85149?style=flat-square)


基于 ImmortalWrt 官方 v25.12.2 自编译

### ⬇️ [下载固件](https://github.com/Scorpius648/skyfirewrt-R4S/releases/tag/v25.12.2-20261212)

</div>

---

## ✨ 特性

- 🎨 猫点饭 MaoFan 主题，简体中文界面
- 📶 EC20 等 4G 模块与手机 USB 网络共享驱动
- 💾 SquashFS 镜像，可恢复出厂设置
- 💽 三个机型各出四档，共 12 个 1G 版固件

## 🖼️ 界面预览

![状态](assets/screenshots/status.png)

| | | |
|---|---|---|
| <img src="assets/screenshots/menu-status.png" width="260"> | <img src="assets/screenshots/menu-system.png" width="260"> | <img src="assets/screenshots/menu-services.png" width="260"> |
| <img src="assets/screenshots/menu-nas.png" width="260"> | <img src="assets/screenshots/menu-network.png" width="260"> | <img src="assets/screenshots/menu-data.png" width="260"> |

## 📟 固件分类

机型：🔵 R4S 标准版 Standard / 🔴 R4S 企业版 Enterprise / 🟣 R4SE

- **Lite 乞丐版**：基础功能 + 主题 + OpenClash + 软件包管理器
- **Stable 稳定版**：常用插件全套
- **Formal 正式版**：代理插件拉满，啥都有，默认只开 OpenClash
- **Docker 版**：Formal + Docker

包名 `SkyfireWrt-25.12.2-<机型>-<档位>-1G.img.gz`，照自己机型和档位下。

## ⚙️ 默认设置

| 项目 | 默认值 |
|---|---|
| 🌐 后台地址 | `192.168.11.1` |
| 🔑 账号 / 密码 | `root` / `root` |
| 📡 WAN | DHCP 自动获取地址 |
| 🚫 IPv6 | 默认禁用 |
| 🈶 界面语言 | 简体中文 |

## 🧩 内置服务

| 分类 | 服务 |
|---|---|
| 🚀 代理与远程 | OpenClash、HomeProxy（默认禁用）、Tailscale；Formal 另有 PassWall、daed（默认禁用） |
| 🛡️ 网络工具 | AdGuard Home、UPnP、流量监控、统计图表、IP/MAC 绑定、网络唤醒 |
| 📁 文件与媒体 | 文件管理器、Samba、磁盘管理、硬盘休眠、Transmission、DLNA |
| 🐳 系统工具 | 网页终端、软件包管理、定时重启、KMS、证书管理、htop；Docker 版另有 Docker、Dockerman |
| 🎨 主题与驱动 | 猫点饭 MaoFan、EC20 等 4G 模块驱动、手机 USB 网络共享驱动 |
| ⚡ 网络加速 | 软件流量卸载、FullCone NAT、BBR、irqbalance |
