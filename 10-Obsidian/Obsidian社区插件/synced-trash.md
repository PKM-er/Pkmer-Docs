---
uid: 1796981886919002
title: "Obsidian 插件：Synced Trash"
tags: ["文件管理", "备份与恢复", "效率工具", "obsidian插件"]
description: "在一台设备上删除笔记，在另一台设备上恢复它。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Synced Trash

> [!Note] 插件名片
> - 插件名称：Synced Trash
> - 插件作者：Artem
> - 插件说明：在一台设备上删除笔记，在另一台设备上恢复它。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '备份与恢复', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/netgraniz/SyncedTrash)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?synced-trash)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/netgraniz/SyncedTrash/master/README.md)



## 概述

Synced Trash 为 Obsidian 提供了一个可同步的回收站，旨在解决多设备环境下误删笔记难以找回的问题。它将删除的文件、附件或文件夹统一移至库内的 `Trash/` 目录，而非 Obsidian 默认的隐藏 `.trash` 文件夹。由于该目录是普通文件夹，它能随你现有的文件同步服务（如 Remotely Save）在设备间自动传输，无需额外注册账号或配置复杂的同步令牌，即可实现跨设备的删除与恢复。

想象一下，你在电脑上整理笔记时误删了一篇重要文档，此时只需在手机上打开 Synced Trash，找到该条目并点击恢复，文件便会回到原始位置。或者，当你想彻底清理某类附件时，可以先将其移入同步回收站，在另一台设备上确认无误后再执行永久删除。这种机制让“删除”操作变得可逆且跨平台，极大地降低了数据丢失的风险。

与仅存储在本地隐藏目录的传统回收站不同，Synced Trash 的核心优势在于其“可同步性”。它不依赖特定的云服务商，而是利用你已有的同步机制，确保删除状态在所有设备间保持一致。此外，它支持自动清理空文件夹，并允许用户设置 30、60 或 90 天的自动清除策略，既保留了灵活性，又避免了回收站无限膨胀。对于习惯使用文件级同步工具的用户来说，这是一种无缝且低门槛的数据保护方案。

需要注意的是，Synced Trash 本身不提供数据备份功能，`Trash/` 文件夹内的内容仍可能出现在搜索或索引中，建议不要在其中存放无关文件。该插件仅捕获通过 Obsidian 界面执行的删除操作，若文件被外部程序或其他插件直接删除，则无法被拦截。此外，由于同步存在延迟，在多台设备上同时操作回收站前请确保同步已完成，且“清空回收站”操作不可逆，执行前务必检查内容并保留独立备份。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


