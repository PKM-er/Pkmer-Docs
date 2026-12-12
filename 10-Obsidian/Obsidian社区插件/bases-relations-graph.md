---
uid: 1796981845451004
title: "Obsidian 插件：Bases Relations Graph"
tags: ["图表与可视化", "图谱", "模板与链接处理", "obsidian插件"]
description: "利用级联规则表，将 Bases 可视化为交互式图谱，同时展示直接链接以及通过连接笔记定义的关系。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Bases Relations Graph

> [!Note] 插件名片
> - 插件名称：Bases Relations Graph
> - 插件作者：pigon
> - 插件说明：利用级联规则表，将 Bases 可视化为交互式图谱，同时展示直接链接以及通过连接笔记定义的关系。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '图谱', '模板与链接处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/pigon1/bases-relations-graph)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bases-relations-graph)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/pigon1/bases-relations-graph/master/README.md)



## 概述

Bases Relations Graph 专为 Obsidian Bases 设计，将数据表转化为可交互的可视化图谱。它突破传统链接限制，不仅展示笔记间的直接关联，还能通过“连接器笔记”呈现定义在属性中的复杂关系。用户可通过简单的规则表自定义节点形状、颜色及连线样式，让数据以图形方式直观呈现，而非仅停留在列表层面。

想象你在管理家庭或项目数据库，普通图谱只能显示谁链接了谁，而此插件能画出“父母-子女”或“负责-任务”的有向箭头。例如，若笔记属性中定义了 `subjects: [[Anna]]` 和 `relations: married`，图谱会自动生成从 Anna 指向配偶的带标签箭头。这种能力让抽象的属性关系变得可视，适合梳理人物关系网或项目依赖结构。

相比核心图谱，其最大特色在于基于 Bases 筛选逻辑的深度定制。你可以像写数据库查询一样，通过级联规则表精确控制哪些节点显示、如何分组以及连线样式。支持力导向、冻结布局和树状图三种模式，并能按属性自动分组折叠。这意味着你可以构建出带有图例、分组轮廓和多层标签的专业级关系图，远超简单连线工具的表现力。

使用前需确保已启用 Obsidian 核心 Bases 插件，且版本不低于 1.10。该插件主要服务于已有结构化数据（Bases）的用户，若你仅使用普通笔记且未建立数据库视图，可能无法发挥其全部价值。此外，它依赖 Bases 内部 API 评估条件，若未来 Obsidian 更新导致 API 变动，部分高级筛选功能可能降级，但基础绘图功能仍会保持正常。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


