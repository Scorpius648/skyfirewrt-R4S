<div align="center">

<img src="assets/logo.png" width="90">

# 🔥 SkyfireWrt 25.12.2

**NanoPi R4S / R4SE 固件**

![ImmortalWrt](https://img.shields.io/badge/ImmortalWrt-25.12.2-1f6feb?style=flat-square)
![Device](https://img.shields.io/badge/NanoPi_R4S-Enterprise-f0883e?style=flat-square)
![SquashFS](https://img.shields.io/badge/SquashFS-只读镜像-3fb950?style=flat-square)
![中文](https://img.shields.io/badge/界面-简体中文-f85149?style=flat-square)
![Downloads](https://img.shields.io/github/downloads/Scorpius648/skyfirewrt-R4S/total?style=flat-square&color=8957e5&label=下载量)

基于 ImmortalWrt 官方 v25.12.2 自编译

### ⬇️ [下载固件](https://github.com/Scorpius648/skyfirewrt-R4S/releases/tag/v25.12.2)

</div>

---

## ✨ 特性

- 🎨 猫点饭 MaoFan 主题，简体中文界面
- 📶 EC20 等 4G 模块与手机 USB 网络共享驱动
- 💾 SquashFS 镜像，可恢复出厂设置
- 💽 提供 R4S 标准版 / R4S 企业版 / R4SE 三个机型的 1G 版

## 🖼️ 界面预览

![状态](assets/screenshots/status.png)

| | | |
|---|---|---|
| <img src="assets/screenshots/menu-status.png" width="260"> | <img src="assets/screenshots/menu-system.png" width="260"> | <img src="assets/screenshots/menu-services.png" width="260"> |
| <img src="assets/screenshots/menu-nas.png" width="260"> | <img src="assets/screenshots/menu-network.png" width="260"> | <img src="assets/screenshots/menu-data.png" width="260"> |

## 📟 适用机型

| 版本 | 说明 |
|---|---|
| 🔵 **1 · R4S 标准版** | 精简版：基础功能 + 主题 + OpenClash + 软件包管理器 |
| 🔴 **2 · R4S 企业版** | 全插件版 |
| 🟣 **3 · R4SE** | 全插件版 |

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
| 🚀 代理与远程 | OpenClash、HomeProxy（默认禁用）、Tailscale |
| 🛡️ 网络工具 | AdGuard Home、UPnP、流量监控、统计图表、IP/MAC 绑定、网络唤醒 |
| 📁 文件与媒体 | 文件管理器、Samba、磁盘管理、硬盘休眠、Transmission、DLNA |
| 🐳 系统工具 | 网页终端、软件包管理、定时重启、KMS、证书管理、htop |
| 🎨 主题与驱动 | 猫点饭 MaoFan、EC20 等 4G 模块驱动、手机 USB 网络共享驱动 |
| ⚡ 网络加速 | 软件流量卸载、FullCone NAT、BBR、irqbalance |
