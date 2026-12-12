---
uid: 1796981851498008
title: "Obsidian 插件：Enchartix 3D Charts"
tags: ["图表与可视化", "数据处理", "第三方工具集成", "obsidian插件"]
description: "Dataview 的 3D 数据可视化与心电图。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Enchartix 3D Charts

> [!Note] 插件名片
> - 插件名称：Enchartix 3D Charts
> - 插件作者：Ed
> - 插件说明：Dataview 的 3D 数据可视化与心电图。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '数据处理', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/true-ed/enchartix)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?enchartix)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/true-ed/enchartix/master/README.md)



## 概述

Enchartix 3D Charts 是一款专为 Obsidian 打造的交互式 3D 时间序列可视化引擎。它利用 WebGL2 技术，将多系列数值日志渲染为直观的三维或二维正交视图。该插件的核心在于“双投影架构”，允许你在宏观累积趋势的3D 侧视图中，无缝切换至 2D 顶视模式以分析单日内的微观序列，从而在单一视窗内同时掌握长期走势与每日细节。

典型使用场景包括追踪个人财务或生产力指标。例如，你可以记录每日的“净现金流”和“深度工作时长”，插件会自动将这些数据绘制成随时间演进的 3D 曲线。当鼠标悬停在压缩的时间段上时，系统会动态放大该日数据，将原本平滑的波浪线转化为清晰的线性切面，让你能精确查看当天的具体数值波动，甚至直接点击数据点跳转至对应的源笔记进行回顾。

相比同类插件，Enchartix 的特色在于其自适应网格着色器与色彩同步能力。它能根据数据范围自动计算最佳刻度（如 1, 2, 5, 10 等），确保网格线始终清晰且零基线精准。此外，它采用 OKLCH 色彩空间，仅凭一个十六进制颜色代码即可生成和谐的背景、网格及多系列配色，并自动同步 Obsidian 的深色与浅色主题。悬停时还会显示面向相机的 3D 数值徽章，提供极佳的视觉反馈。

使用前需注意，该插件强依赖 Dataview 插件，且必须开启“Enable JavaScript Queries”功能才能运行。它主要服务于具有明确时间序列结构的多系列数值数据，若你的数据缺乏日期维度或并非数值型，则无法有效展示。此外，虽然支持长达数百天的数据压缩显示，但极高频的微观数据可能在渲染性能上受到限制，建议根据实际数据量调整展示范围。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


