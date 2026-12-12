---
uid: 1796981879031006
title: "Obsidian 插件：Private QR Sync"
tags: ["文件管理", "安全与隐私", "移动端优化", "效率工具", "obsidian插件"]
description: "在可信局域网内，选择性地跨 Windows、macOS、iPhone 和 iPad 传输或同步 Obsidian 笔记。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Private QR Sync

> [!Note] 插件名片
> - 插件名称：Private QR Sync
> - 插件作者：XR
> - 插件说明：在可信局域网内，选择性地跨 Windows、macOS、iPhone 和 iPad 传输或同步 Obsidian 笔记。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '安全与隐私', '移动端优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/xr-7777/private-qr-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?private-qr-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/xr-7777/private-qr-sync/master/README.md)



## 概述

Private QR Sync 旨在解决 Obsidian 笔记在 Windows、macOS、iPhone 及 iPad 之间跨设备同步的隐私与可控性问题。它摒弃了传统的云端服务器模式，允许你在受信任的局域网内直接建立连接。通过扫描短时效二维码完成配对，你可以精确指定哪些笔记或文件夹参与传输，实现从单篇笔记到整个库的灵活同步，且全程无需注册账号或支付订阅费用。

典型使用场景包括在办公室电脑与家中手机间同步工作笔记，或在新旧设备间迁移数据。例如，你可以仅将“项目文档”文件夹从主机同步到手机，保持其他私人笔记隔离；或者在更换手机时，通过一次性传输模式将旧设备上的特定笔记完整复制过来，而不建立长期的同步关系，确保旧数据不再影响新环境。

相比同类插件，其核心特色在于“选择性同步”与“独立策略控制”。每个配对设备拥有独立的密钥和同步方向设置，支持双向、主机到设备或设备到主机等多种模式。此外，它内置了冲突恢复机制，在覆盖目标文件前会自动备份旧内容，防止数据意外丢失。所有传输数据均采用 AES-256-GCM 加密，确保内容在传输过程中不被窃取，且插件默认排除 `.obsidian` 配置目录，保护本地设置不被覆盖。

使用前需注意，所有设备必须处于同一可达的私有网络中，且主机电脑需保持开机并运行 Obsidian。iOS 系统会在后台挂起插件，因此同步期间需保持 App 在前台。该插件不适合需要跨公网远程同步、依赖云端中继或希望完全自动化后台运行的用户。若需跨网络使用，需自行搭建 Tailscale 等虚拟局域网，且插件不保证主机在线状态，不适合对可用性要求极高的生产环境。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


