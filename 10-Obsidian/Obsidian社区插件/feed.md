---
uid: 1796981852042000
title: "Obsidian 插件：Feed"
tags: ["第三方工具集成", "效率工具", "数据处理", "obsidian插件"]
description: "支持 Obsidian Sync 的 RSS 订阅源与阅读器 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Feed

> [!Note] 插件名片
> - 插件名称：Feed
> - 插件作者：AndyPandy1189
> - 插件说明：支持 Obsidian Sync 的 RSS 订阅源与阅读器 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '效率工具', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/andypandy1189/feed-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?feed)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/andypandy1189/feed-obsidian/master/README.md)



## 概述

Feed 是一款专为 Obsidian 打造的 Material 3 风格 RSS 阅读器，旨在解决多设备间订阅源与阅读状态不同步的痛点。它采用混合存储架构，将订阅列表、文件夹结构以及文章已读、星标、保存等状态同步至 Obsidian Sync，而将庞大的文章正文缓存于本地 IndexedDB。这种设计既保证了核心元数据的跨设备实时一致，又避免了因数据过大而超出同步限制，让你能在手机和电脑上无缝衔接阅读进度。

想象一下，你在通勤路上用手机浏览并星标了一篇技术文章，回到家打开电脑上的 Obsidian，该文章会自动出现在“星标”视图中，且状态完全一致。此外，你可以将感兴趣的在线文章一键转换为干净的 Markdown 笔记并保存到库中，若后续重命名或删除该笔记，插件会自动更新内部引用，确保数据关联不丢失。

相比其他同类插件，Feed 的核心优势在于其对 Obsidian Sync 的深度适配与轻量化设计。它支持 RSS 2.0、Atom 及 JSON Feed 等多种格式，并能自动从普通网址发现订阅源。界面提供卡片网格与紧凑列表两种视图，适配移动端抽屉式侧边栏，且支持通过 OPML 文件快速迁移现有的订阅库，极大降低了从其他阅读器迁移的成本。

需要注意的是，该插件依赖 Obsidian Sync 服务来实现跨设备同步，若你仅使用单一设备或不希望依赖官方同步服务，其核心价值将大打折扣。此外，虽然支持将文章保存为笔记，但它主要定位为阅读器而非笔记编辑器，不适合用于复杂的本地知识库管理或离线断网环境下的重度内容创作。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


