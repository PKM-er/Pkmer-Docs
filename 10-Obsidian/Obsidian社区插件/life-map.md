---
uid: 1796981861450002
title: "Obsidian 插件：Life Map"
tags: ["地图与位置", "图表与可视化", "数据处理", "obsidian插件"]
description: "在一张地图上同时展示剧情笔记、GeoJSON、CSV 以及任意 JSON API数据，支持图层管理、筛选、聚类、照片墙和时间轴。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Life Map

> [!Note] 插件名片
> - 插件名称：Life Map
> - 插件作者：沫语
> - 插件说明：在一张地图上同时展示剧情笔记、GeoJSON、CSV 以及任意 JSON API数据，支持图层管理、筛选、聚类、照片墙和时间轴。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['地图与位置', '图表与可视化', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/moyanmoyu/obsidian-life-map)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?life-map)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/moyanmoyu/obsidian-life-map/master/README.md)



## 概述

Life Map 是一款专为 Obsidian 打造的通用地图视图插件，旨在将笔记、GeoJSON、CSV 文件及任意 JSON API 数据统一可视化。它支持多层数据叠加、实时过滤、自动聚类以及照片墙和时间线展示，让用户能直观地回顾生活轨迹或管理地理数据。插件特别针对中国大陆网络环境优化，默认使用天地图底图，确保在国内网络下也能流畅加载地图，无需复杂的代理配置。

典型场景包括记录旅行足迹或管理本地资源。例如，你可以为常去的餐厅创建笔记，在属性中填入坐标和照片，插件会自动在地图上生成标记，多次访问同一地点时会合并为单个标记，每次访问作为子记录保留，方便查看历史。另一个例子是展示城市地标，将 CSV 格式的城市数据拖入仓库，地图即刻渲染出所有点位，配合侧边栏的时间线，可以按日期筛选查看特定时间段内的活动分布。

相比其他地图插件，Life Map 的核心优势在于其灵活的数据源支持和“无代码”API 映射能力。用户无需编写脚本，仅通过声明式 JSONPath 配置即可对接任意 HTTP接口，且请求通过 Obsidian 内部机制处理，天然规避了 CORS 跨域问题。此外，它支持在笔记中通过代码块嵌入小型交互地图，并允许点击地图标记直接跳转回对应的笔记文件，实现了地图视图与文档内容的无缝联动，这种双向导航体验在同类插件中较为少见。

使用前需注意，若使用天地图底图，需自行申请并配置 Token；若数据涉及海外，建议切换至 OpenFreeMap 等全球底图以获得最佳体验。该插件主要服务于地理空间数据的可视化与检索，不适合需要复杂空间分析（如路径规划、缓冲区计算）或高频实时数据流监控的专业 GIS 场景。同时，API 密钥以明文存储在本地配置文件中，涉及敏感信息时需谨慎处理。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


