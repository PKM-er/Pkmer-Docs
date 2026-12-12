---
uid: 1796981878105000
title: "Obsidian 插件：Places - Wikipedia"
tags: ["地图与位置", "第三方工具集成", "搜索与排序", "obsidian插件"]
description: "用 VaultQuery 查询附近的维基百科文章，并在 Places 中展示。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Places - Wikipedia

> [!Note] 插件名片
> - 插件名称：Places - Wikipedia
> - 插件作者：bobstanton
> - 插件说明：用 VaultQuery 查询附近的维基百科文章，并在 Places 中展示。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['地图与位置', '第三方工具集成', '搜索与排序', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bobstanton/places-wikipedia)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?places-wikipedia)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bobstanton/places-wikipedia/master/README.md)



## 概述

Places - Wikipedia 并非独立运行的插件，而是作为 Places 插件的扩展模块，专门解决在 Obsidian 笔记中快速检索并可视化周边维基百科条目这一需求。其核心功能是通过 VaultQuery 语法向维基百科发起地理范围搜索，将获取到的文章标题、坐标、距离及简介等数据存入内部表格，从而让静态的笔记能够动态关联外部的地理知识资源。

典型使用场景包括旅行规划或本地探索。例如，当你身处宾夕法尼亚州的 Scranton 时，只需在笔记中配置以当前坐标为中心、半径 10 公里的搜索查询，插件便会自动拉取该范围内的维基百科条目。随后，你可以直接调用 Places 地图视图，将结果渲染在地图上，并通过弹窗查看每个地点的摘要和图片，无需离开 Obsidian 即可了解周边的历史背景或地理信息。

与仅能列出文本链接的传统插件不同，该模块深度整合了地理空间数据。它不仅提供标准的文章链接，还包含精确的经纬度、与搜索中心的距离以及可选的地理元数据（如国家、地区）。这种结构化的数据输出使得结果不仅能阅读，还能直接驱动地图交互，实现了从“文字列表”到“空间地图”的无缝转换，极大地增强了笔记的地理感知能力。

需要注意的是，使用前必须确保已安装主插件 Places，否则该扩展无法工作。此外，由于依赖外部维基百科 API 且支持缓存机制，网络状况可能影响加载速度。该插件不适合需要离线访问大量地理数据，或希望完全脱离维基百科数据源、仅使用本地自定义地图数据的用户，它主要服务于希望快速集成公开地理知识的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


