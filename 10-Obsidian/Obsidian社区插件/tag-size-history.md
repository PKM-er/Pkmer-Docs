---
uid: 1796981887308001
title: "Obsidian 插件：Tag Size History"
tags: ["图表与可视化", "数据分析", "效率工具", "obsidian插件"]
description: "展示每个标签下笔记数量随时间变化的图表。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Tag Size History

> [!Note] 插件名片
> - 插件名称：Tag Size History
> - 插件作者：zachfara
> - 插件说明：展示每个标签下笔记数量随时间变化的图表。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '数据分析', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zachfara/tag-size-history)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?tag-size-history)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zachfara/tag-size-history/master/README.md)



## 概述

Tag Size History 是一款可视化插件，旨在解决用户难以直观感知标签体系演变的问题。它通过绘制折线图，展示每个标签下笔记数量随时间的变化趋势，让用户清晰看到哪些标签在持续增长，哪些已趋于稳定。除了标签模式，它还支持链接模式，以每条笔记为维度，统计指向该笔记的链接数量随时间的变化，帮助用户识别知识库中的核心枢纽节点及其形成过程。

在典型使用场景中，你可以用它来审视长期项目的发展脉络。例如，观察 `#project/alpha` 标签下的笔记数量是否随开发进度稳步增加，从而判断项目活跃度。另一个场景是发现知识结构的演变，通过链接模式查看某篇核心笔记的入链数量变化，确认它是否逐渐成为了连接多个主题的中心节点，进而优化笔记间的关联结构。

相比同类插件，Tag Size History 提供了更灵活的日期来源配置，允许用户选择基于笔记创建时间、最后修改时间或 Frontmatter 属性中的自定义日期来统计历史。此外，它具备嵌套标签分组功能，用户可以选择将 `#project/alpha` 仅计入 `#project`，或为其单独绘制线条，以适应不同的分类管理习惯。插件完全离线运行，不上传任何数据，且图表样式会自动适配明暗主题。

需要注意的是，该插件不记录实时变化，而是每次打开时重新计算历史数据。因此，它无法区分标签是近期添加还是早期存在，所有标签均从笔记的指定日期起算。同时，已删除的笔记不会被计入统计。如果你的笔记库文件创建时间不准确（如同步后时间戳错误），建议将日期写入 Frontmatter 并调整设置，以确保统计结果的准确性。不适合需要追踪具体标签添加时刻或已删除笔记历史的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


