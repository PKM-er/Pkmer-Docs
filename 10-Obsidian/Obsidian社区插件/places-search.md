---
uid: 1796981853803000
title: "Obsidian 插件：Google Places search"
tags: ["地图与位置", "第三方工具集成", "搜索与排序", "数据处理", "obsidian插件"]
description: "通过 Google Places API 搜索地点，并创建带有丰富元数据的结构化笔记。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Google Places search

> [!Note] 插件名片
> - 插件名称：Google Places search
> - 插件作者：lunerfox
> - 插件说明：通过 Google Places API 搜索地点，并创建带有丰富元数据的结构化笔记。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['地图与位置', '第三方工具集成', '搜索与排序', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/lunerfox/ObsidianRestaurantSearch)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?places-search)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/lunerfox/ObsidianRestaurantSearch/master/README.md)



## 概述

Google Places search 插件旨在解决手动记录地点信息繁琐且格式不统一的问题。它通过调用 Google Places API，让用户直接在 Obsidian 的命令面板中搜索餐厅、景点或任意地点，并自动生成包含丰富元数据的结构化笔记。核心功能在于将地点的名称、地址、菜系、评分、照片、地理坐标及营业状态等信息，自动填充到笔记的 Frontmatter 中，省去了手动复制粘贴和整理数据的步骤。

典型使用场景包括建立个人美食地图或旅行地点数据库。例如，当你发现一家心仪的餐厅时，只需在命令面板输入“Joe's Pizza NYC”，从搜索结果中选择正确条目，插件便会立即创建一篇笔记，其中已预填好地址、Google 评分及地图链接。对于旅行规划者，你可以快速收录多个景点，利用自动生成的经纬度数据配合其他插件进行地图可视化，无需手动查找坐标。

相比其他通用笔记插件，该工具的特色在于对元数据的深度整合与灵活性。它不仅自动抓取官方数据，还支持自定义模板，允许用户保留原有的笔记结构和标签。此外，它提供了灵活的文件命名规则（如按城市分类）和目标文件夹配置，并能与 Map View 插件兼容。这种“搜索即建档”的工作流，特别适合需要长期维护地点数据库的用户，确保数据的一致性和可检索性。

使用前需注意，该插件依赖 Google Cloud 项目，你需要自行申请 Places API (New) 密钥并配置计费账户，虽然每月有免费额度，但仍需关注 API 调用成本。此外，它主要面向需要结构化数据管理的用户，如果你只是偶尔记录简单地点，或者不需要自动获取评分、坐标等元数据，手动创建笔记可能更为轻量。该插件不适合完全离线环境使用，因为每次搜索都需要联网请求 Google 服务。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


