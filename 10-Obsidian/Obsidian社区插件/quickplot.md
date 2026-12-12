---
uid: 1796981880135000
title: "Obsidian 插件：Quickplot"
tags: ["图表与可视化", "学术与科研", "数据处理", "obsidian插件"]
description: "极速出版级 SVG 绘图插件，支持数学函数、点集与集合。- 本插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Quickplot

> [!Note] 插件名片
> - 插件名称：Quickplot
> - 插件作者：pensaci
> - 插件说明：极速出版级 SVG 绘图插件，支持数学函数、点集与集合。- 本插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '学术与科研', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/pensaci/obsidian-quickplot)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?quickplot)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/pensaci/obsidian-quickplot/master/README.md)



## 概述

QuickPlot 是一款专为 Obsidian 设计的轻量级 SVG 数学绘图插件，旨在解决在笔记中快速绘制函数图像、散点及区域填充的痛点。它摒弃了繁琐的菜单点击和冗长的配置代码，用户只需在 `plot` 代码块中逐行输入数学表达式，即可即时生成清晰、矢量化的图表。这种“所见即所得”的设计让数学笔记的可视化过程变得极简且高效。

典型使用场景包括绘制复杂函数的对比图或展示微积分中的积分区域。例如，你可以在同一坐标系中同时绘制多项式、对数函数及三角函数，并通过方括号内的修饰符为每条曲线指定颜色、线型（如虚线）或添加标签；另一场景是计算定积分时，使用 `area()` 函数自动填充两条曲线之间的阴影区域，直观展示面积概念，无需手动计算坐标点。

相比其他绘图插件，QuickPlot 的核心优势在于极致的速度与对数学语法的深度支持。它原生支持隐式乘法、简写三角函数及参数方程，并能自动识别不连续点以绘制空心端点。此外，其渲染引擎采用与 Obsidian 内联 LaTeX 一致的 Computer Modern 字体，确保图表风格与笔记中的数学公式完美融合，且配色方案会自动适配深色与浅色主题。

需要注意的是，该插件主要面向静态数学表达式的可视化，不支持交互式数据探索或动态动画。如果你需要处理大规模数据集、进行实时数据监控，或绘制非数学类的通用统计图表，QuickPlot 可能不是最佳选择。它最适合用于数学推导、教材笔记或学术文档中需要精确、美观且可缩放矢量图的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


