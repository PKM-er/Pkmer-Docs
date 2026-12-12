---
uid: 1796981885747000
title: "Obsidian 插件：Simple Summary Base View"
tags: ["表格", "数据处理", "数据分析", "obsidian插件"]
description: "从 Bases 渲染分组汇总表。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Simple Summary Base View

> [!Note] 插件名片
> - 插件名称：Simple Summary Base View
> - 插件作者：Jared Cherup
> - 插件说明：从 Bases 渲染分组汇总表。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['表格', '数据处理', '数据分析', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jarbochov/summary-base-view)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?summary-base-view)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jarbochov/summary-base-view/master/README.md)



## 概述

Simple Summary Base View 将 Obsidian Bases 中的长列表数据转化为分组汇总表，直接呈现数量、总和、平均值等关键指标。它复用你现有的 Base 过滤器、属性和公式，无需重建数据结构，即可在原有基础上增加一个“摘要视图”，让你快速回答“有多少”、“总金额是多少”或“最近日期是哪天”这类问题，而非逐行查看笔记。

典型场景包括管理个人预算或项目工时。例如，你可以按“支出类别”分组，查看各类别的笔记数量、总金额及平均金额；或者按“客户”分组项目笔记，统计每位客户的计费工时、条目数及下一个截止日期。这种视图特别适合需要定期回顾数据趋势或进行快速统计的场景，让数据洞察一目了然。

相比原生表格，该插件支持更丰富的聚合方式，包括日期范围（显示起止日期）和时长统计（如总小时数、平均时长）。你还能编写自定义公式来创建独特的摘要列，例如计算特定条件下的比率。此外，它支持像原生表格一样排序、调整列宽，并能将结果复制为 CSV 或 Markdown 表格，方便导出到其他工具中，保持了操作习惯的一致性。

使用前请注意，该插件仅作为 Bases 的一个额外视图存在，不会修改原始数据。它依赖 Bases 的分组机制，因此如果 Base 未正确设置分组属性，摘要可能无法生成。此外，插件默认排除“Templates”文件夹，如需包含其他特定文件夹，需在设置中手动调整。如果你需要的是实时仪表盘、复杂图表可视化，或者对非 Bases 数据源（如外部数据库）进行汇总，此插件并不适用，它专注于简化现有 Bases 数据的阅读体验。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


