---
uid: 1796981845435001
title: "Obsidian 插件：Bases Map Links"
tags: ["图表与可视化", "模板与链接处理", "图谱", "obsidian插件"]
description: "在 Bases 的地图视图中，为关联笔记之间绘制连线，并可选择显示方向箭头。 - 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Bases Map Links

> [!Note] 插件名片
> - 插件名称：Bases Map Links
> - 插件作者：BramManuel
> - 插件说明：在 Bases 的地图视图中，为关联笔记之间绘制连线，并可选择显示方向箭头。 - 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '模板与链接处理', '图谱', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/brammanuel/bases-map-links)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bases-map-links)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/brammanuel/bases-map-links/master/README.md)



## 概述

Bases Map Links 专为 Obsidian Bases 视图扩展了地图链接功能，核心在于将笔记间的维基链接可视化。它根据笔记属性中的经纬度坐标在地图上定位笔记，并自动绘制连接彼此的双向或单向线条。若开启方向箭头，还能直观展示链接的指向，帮助用户快速理清笔记间的引用关系，让原本抽象的链接网络在地理空间上具象化。

典型场景适用于需要结合地理位置的知识管理。例如，旅行记录中，你可以将不同城市的景点笔记通过链接关联，插件会在地图上画出从“巴黎”到“凡尔赛宫”的路线，直观呈现行程逻辑。又如，在整理城市生活指南时，将“咖啡店”笔记链接到所在的“街区”笔记，地图上会显示具体的空间分布与引用路径，便于发现内容盲区或优化结构。

相比其他地图插件，Bases Map Links 的最大特色是深度集成 Bases 的过滤机制。只有当前 Base 查询结果中的笔记才会被绘制，这意味着你可以利用 Bases 强大的筛选条件动态控制地图内容。此外，它支持自定义地图瓦片样式，并兼容标准的坐标格式，互链笔记会以单线双向箭头展示，避免了视觉冗余，保持了地图的整洁度。

使用前需注意，该插件仅处理当前 Base 结果集内的笔记，若笔记缺少有效坐标或不在筛选范围内，链接将被忽略。因此，它不适合用于展示全库范围的复杂网络，也不支持非地理坐标的拓扑图。若你的笔记未包含经纬度属性，或希望查看未链接笔记的孤立状态，此插件可能无法满足需求，建议先完善笔记的坐标数据再启用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


