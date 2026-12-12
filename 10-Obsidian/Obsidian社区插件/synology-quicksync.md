---
uid: 1796981886970000
title: "Obsidian 插件：Synology QuickSync"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "obsidian插件"]
description: "通过 QuickConnect 和 File Station API，轻松将你的 Obsidian 仓库与 Synology NAS 无缝同步。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Synology QuickSync

> [!Note] 插件名片
> - 插件名称：Synology QuickSync
> - 插件作者：fang
> - 插件说明：通过 QuickConnect 和 File Station API，轻松将你的 Obsidian 仓库与 Synology NAS 无缝同步。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/fangjing2021/obsidian-synology-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?synology-quicksync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/fangjing2021/obsidian-synology-sync/master/README.md)



## 概述

Synology QuickSync 是一款专为 Synology NAS 用户设计的 Obsidian 同步插件，旨在解决传统同步方案配置繁琐的痛点。它直接调用 DSM 系统内置的文件站 API，实现 Obsidian 仓库与 NAS 之间的双向实时同步。该插件无需在 NAS 上额外部署 Docker 容器、WebDAV 服务或安装第三方同步客户端，也无需配置公网 IP 或端口转发，真正做到了零服务器部署，让数据同步变得简单且私密。

在典型使用场景中，当你身处家中局域网时，插件会自动探测本地地址，通过千兆有线或 Wi-Fi 直连 NAS，享受极速传输体验；当你外出使用移动网络时，它会无缝切换至 Synology 官方 QuickConnect 中继服务，通过 HTTPS 隧道安全同步数据。这意味着你可以在办公室的电脑或外出时的手机上，随时安全地访问和更新你的笔记，且无需担心网络环境切换带来的连接中断。

相比 WebDAV 或 Synology Drive，该插件的核心特色在于智能双模路由与数据安全机制。它不仅支持局域网优先的快速传输，还具备真正的三方增量同步能力，能精准保留文件时间戳，避免在桌面端和移动端切换时产生大量的虚假冲突。此外，它提供了一键安全恢复功能，能自动清理历史遗留的冲突文件，并将删除操作安全地移至回收站而非直接抹除，极大降低了数据误删的风险。

使用前需注意，由于后台插件无法处理交互式验证码，建议创建一个仅拥有目标文件夹读写权限的专用 DSM 账户，并避免启用双重认证，以确保同步稳定运行。该插件主要面向拥有 Synology NAS 的用户，如果你使用的是其他品牌 NAS，或者希望依赖云端托管服务而非自建存储，那么它可能不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


