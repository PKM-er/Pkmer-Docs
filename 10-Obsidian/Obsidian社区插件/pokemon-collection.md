---
uid: 1796981878754002
title: "Obsidian 插件：Pokemon Collection Manager"
tags: ["第三方工具集成", "搜索与排序", "图表与可视化", "数据处理", "obsidian插件"]
description: "在仓库里用 TCGdex API 管理你的宝可梦卡牌收藏。可以搜卡、追踪版本和价格，还能看数据面板。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Pokemon Collection Manager

> [!Note] 插件名片
> - 插件名称：Pokemon Collection Manager
> - 插件作者：erni
> - 插件说明：在仓库里用 TCGdex API 管理你的宝可梦卡牌收藏。可以搜卡、追踪版本和价格，还能看数据面板。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '搜索与排序', '图表与可视化', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/erni0k/PokeObsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pokemon-collection)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/erni0k/PokeObsidian/master/README.md)



## 概述

Pokemon Collection Manager 允许你在 Obsidian 中直接管理宝可梦集换式卡牌收藏，核心功能包括卡牌搜索、变体追踪、实时市场价格查询以及仪表盘展示。它基于 TCGdex API，无需注册账号或配置密钥，即可获取卡牌数据、图片及价格信息。所有收藏数据均以纯 Markdown 表格形式存储在笔记中，插件仅操作特定标记区域内的内容，确保数据完全属于用户，可随时手动编辑、同步或版本控制，实现了数据与工具的解耦。

典型使用场景包括快速录入卡牌和监控收藏价值。例如，你可以通过输入卡牌名称、系列代码加编号（如 `DRI 062`），甚至直接粘贴 Cardmarket 链接来添加卡牌，支持批量导入和混合语言输入。对于拥有多张卡牌的玩家，仪表盘能直观展示收藏总价值随时间的变化、最具价值的卡牌、价格波动最大的卡牌，以及按系列、稀有度和品相划分的详细统计，帮助你快速掌握收藏现状。

相比同类工具，该插件的特色在于对“真实变体”的精准支持，仅显示卡牌实际存在的印刷版本（如普通、反向全息、初版等），并允许自定义变体。价格功能支持 Cardmarket（欧元）和 TCGplayer（美元），能根据品相自动调整价格，且经过评级（PSA、CGC 等）的卡牌保留用户自定义价格。此外，它提供套装完成度追踪、愿望清单、交易列表以及 CSV 导入导出功能，兼容 Collectr、TCGplayer 等主流应用的数据格式，并支持 16 种语言及离线缓存。

使用前需注意，该插件需要网络连接才能查询卡牌和价格，且仅支持桌面端和移动端，不支持网页版。它不适合那些需要完全离线使用、或希望将收藏数据存储在非 Markdown 格式（如专有数据库）中的用户。此外，由于数据以纯文本表格存储，虽然灵活但缺乏复杂的数据库查询能力，若你需要高度结构化的多表关联分析，可能需要配合其他数据库插件使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


