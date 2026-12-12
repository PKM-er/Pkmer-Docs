---
uid: 1796981846921003
title: "Obsidian 插件：CineVault"
tags: ["第三方工具集成", "多媒体", "搜索与排序", "数据处理", "obsidian插件"]
description: "在本地仓库中追踪电影和剧集，支持 TMDB 驱动的搜索和元数据。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：CineVault

> [!Note] 插件名片
> - 插件名称：CineVault
> - 插件作者：joebyjo
> - 插件说明：在本地仓库中追踪电影和剧集，支持 TMDB 驱动的搜索和元数据。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['第三方工具集成', '多媒体', '搜索与排序', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/joebyjo/cinevault)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?cinevault)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/joebyjo/cinevault/master/README.md)



## 概述

CineVault 将电影和剧集记录转化为 Vault 中的纯 Markdown 笔记，利用 TMDB 接口自动填充海报、演员阵容及类型等元数据。它提供直观的库视图，支持网格或列表布局，让你清晰管理“已看”与“想看”清单。每一部作品对应独立笔记，你的评分、短评和观看日期存储在 frontmatter 中，确保数据完全属于你，并能与 Dataview 等插件无缝协作，实现本地化的高效媒体追踪。

典型场景包括日常观影后的快速记录与回顾。例如，看完一部电影后，你可以直接添加条目并打分，CineVault 会立即拉取详细信息供你确认。此外，仪表盘中的“发现”标签页能根据你的观看历史推荐新片，或展示当前热门趋势，你只需一键即可将感兴趣的作品加入待看列表，极大简化了寻找下一部观影内容的过程。

相比同类插件，CineVault 的核心优势在于数据主权与统计深度。所有数据以本地笔记形式存在，不依赖云端数据库，隐私性极高。其统计面板功能强大，不仅展示观看时长、平均评分，还提供观影日历、连续记录天数（Streaks）以及最喜爱导演等个性化分析。此外，它支持重新观看记录（Rewatches），能详细追踪每一次重看的日志，满足深度影迷的需求。

使用前需注意，该插件依赖 TMDB API，需自行注册免费账户并配置 API Key，且网络请求仅发送至 TMDB 和 Notion（仅限导入时）。它不适合希望完全离线使用、或不想处理 API 配置的用户。若你主要使用 Notion 管理媒体库且不愿迁移至本地 Markdown 体系，或仅需要简单的待办清单而非深度统计与元数据管理，此插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


