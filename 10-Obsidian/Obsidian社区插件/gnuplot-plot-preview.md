---
uid: 1796981853624000
title: "Obsidian 插件：Gnuplot Plot Preview"
tags: ["图表与可视化", "数据处理", "学术与科研", "obsidian插件"]
description: "将 gnuplot 代码块渲染为图表，支持绘制仓库内数据文件的图表，并可通过按钮在图表和源代码之间切换。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Gnuplot Plot Preview

> [!Note] 插件名片
> - 插件名称：Gnuplot Plot Preview
> - 插件作者：reox86
> - 插件说明：将 gnuplot 代码块渲染为图表，支持绘制仓库内数据文件的图表，并可通过按钮在图表和源代码之间切换。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图表与可视化', '数据处理', '学术与科研', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/reonarudo/gnuplot-plot-preview)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?gnuplot-plot-preview)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/reonarudo/gnuplot-plot-preview/master/README.md)



## 概述

Gnuplot Plot Preview 允许你在 Obsidian 笔记中直接编写 gnuplot 代码，并将数据或函数渲染为可视化图表。该插件内置了 gnuplot 引擎，无需额外安装任何依赖软件，即可在实时预览和阅读视图中显示绘图结果。它支持绘制函数曲线、内联数据、3D 立体图以及多子图，且所有渲染过程均在本地离线完成，不依赖网络连接。

典型场景包括在数学或物理笔记中快速展示三角函数图像，或分析实验数据。例如，你可以直接引用 Vault 中的 CSV 文件绘制折线图，当源数据文件被修改、创建或删除时，图表会自动重绘以反映最新状态。此外，插件支持为图表添加标题和替代文本，方便在导出 PDF 或分享笔记时提供清晰的说明。

相比其他绘图插件，其显著特色在于对数据文件的动态响应能力，以及完善的主题适配机制。图表会自动跟随深色或浅色主题调整背景与线条颜色，确保在不同界面下均清晰可读。若需保持原始色彩，也可在设置中关闭主题跟随功能。此外，阅读视图提供了便捷的切换按钮，允许用户在不离开当前页面的情况下，随时在图表视图与源代码视图之间切换，便于检查代码细节。

需要注意的是，该插件仅支持桌面端使用，且数据文件路径必须位于当前 Vault 内部，无法读取外部文件或隐藏文件夹中的内容。单个代码块长度限制在 64,000 字符以内，数据文件总大小不超过 4 MB。如果你需要绘制极其复杂的大型数据集，或者依赖网络 API 进行实时数据获取，该插件可能无法满足需求，建议考虑其他专业绘图工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


