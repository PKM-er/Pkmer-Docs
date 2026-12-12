---
uid: 1796981853915000
title: "Obsidian 插件：Graph Color Legend"
tags: ["图谱", "图表与可视化", "界面优化", "搜索与排序", "obsidian插件"]
description: "以图例形式展示图谱的颜色分组、标签和属性。支持高亮、搜索、重新排序、更改颜色以及保存分组集合。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Graph Color Legend

> [!Note] 插件名片
> - 插件名称：Graph Color Legend
> - 插件作者：4 Humans
> - 插件说明：以图例形式展示图谱的颜色分组、标签和属性。支持高亮、搜索、重新排序、更改颜色以及保存分组集合。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图谱', '图表与可视化', '界面优化', '搜索与排序', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/4-humans/graph-color-legend)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?graph-color-legend)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/4-humans/graph-color-legend/master/README.md)



## 概述

Graph Color Legend 为 Obsidian 图谱提供可视化的图例与控制面板，解决颜色分组难以管理和识别的问题。它不仅能列出当前所有颜色组及其包含的笔记数量，还能在图谱尚未设置颜色时，根据文件夹、标签或属性智能建议并一键创建分组。此外，它支持对颜色组进行重命名、重新排序、高亮显示，甚至将标签或属性直接转化为颜色组，让图谱从静态展示变为可交互的管理工具。

想象你正在整理大量会议记录，通过该插件可以将“#work”和“#meeting”标签合并为一个高亮组，点击图例即可在图谱中单独显示这些笔记，快速定位关键内容。另一个场景是，当你发现某篇笔记同时属于多个分组时，图谱节点周围会出现彩色圆环，直观展示其多重归属，避免信息遗漏。

相比其他图谱插件，Graph Color Legend 的特色在于对 AI 代理的友好支持。它允许通过笔记属性定义颜色组名称，确保 AI 修改图谱配置时，名称能同步更新且不易出错。插件还会监控 `graph.json` 文件，实时反映外部修改，并提供撤销功能，防止误操作。此外，它支持将图谱外观保存为命名视图，方便在不同深度和过滤条件下快速切换。

使用前需注意，该插件需要 Obsidian 1.13 或更高版本，且主要服务于颜色分组的管理，而非图谱布局或力导向参数的深度调整。如果你不需要对颜色组进行频繁编辑或协作，或者仅关注图谱的基本连接关系，此插件可能显得功能过剩。另外，它依赖本地文件监控，若你极少手动或通过 AI 修改图谱配置，其实时监控特性可能并非必需。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


