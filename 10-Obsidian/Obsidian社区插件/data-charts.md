---
uid: 1796981849000000
title: "Obsidian 插件：Data Charts"
tags: ["图表与可视化", "数据处理", "数据分析", "obsidian插件"]
description: "从 CSV、JSON 和 JSON Lines 文件创建交互式图表，并查看指定地点和日期的天气预报。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Data Charts

> [!Note] 插件名片
> - 插件名称：Data Charts
> - 插件作者：albertomercurio
> - 插件说明：从 CSV、JSON 和 JSON Lines 文件创建交互式图表，并查看指定地点和日期的天气预报。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '数据处理', '数据分析', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/albertomercurio/Data-Charts-Obsidian-Plugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?data-charts)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/albertomercurio/Data-Charts-Obsidian-Plugin/master/README.md)



## 概述

Data Charts 允许你在笔记中通过简单的 YAML 代码块，将库内的 CSV、JSON 或 JSON Lines 数据文件转化为交互式图表。它支持折线、面积、柱状图及散点图等多种类型，并具备缩放、平移功能。你可以自定义时间范围按钮、添加移动平均线、设置参考区间或目标线，甚至通过表达式对数据进行实时计算，让静态数据变得直观且易于探索。

假设你记录每日步数或跑步心率，只需指向对应的数据文件，即可生成带有7 天移动平均线和目标线的柱状图，并快速切换查看最近一周或一年的趋势。若需对比不同运动项目，使用 `facet` 功能可自动为每个项目生成独立子图并同步缩放；或者在旅行计划笔记中嵌入天气块，自动获取目的地未来几天的预报，无需手动查询。

相比仅支持静态图片的插件，Data Charts 强调数据与笔记的实时联动：当源数据文件更新时，图表会自动重绘，无需手动刷新。它还特别注重可读性，提供色盲友好配色、智能时间轴标签（自动按月/周聚合显示）以及表格视图，方便在移动端查看细节。此外，所有数据均保留在本地库中，仅天气功能涉及网络请求，隐私安全性较高。

需要注意的是，该插件主要面向结构化数据文件，不支持直接解析非标准格式的文本或复杂数据库查询。如果你的需求是绘制复杂的统计分布图（如箱线图、热力图）或进行高级数据建模，此插件可能无法满足。另外，虽然支持深色模式和移动端，但极小屏幕上的密集数据展示体验可能不如桌面端流畅，建议根据数据量合理设置图表高度。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


