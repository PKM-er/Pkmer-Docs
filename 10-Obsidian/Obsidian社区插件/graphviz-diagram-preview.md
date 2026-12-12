---
uid: 1796981854011000
title: "Obsidian 插件：Graphviz Diagram Preview"
tags: ["图表与可视化", "编程与脚本", "第三方工具集成", "obsidian插件"]
description: "将 Graphviz 代码块渲染为图表，并提供一个按钮，方便在图表视图和源代码视图之间切换。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Graphviz Diagram Preview

> [!Note] 插件名片
> - 插件名称：Graphviz Diagram Preview
> - 插件作者：reox86
> - 插件说明：将 Graphviz 代码块渲染为图表，并提供一个按钮，方便在图表视图和源代码视图之间切换。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '编程与脚本', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/reonarudo/graphviz-diagram-preview)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?graphviz-diagram-preview)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/reonarudo/graphviz-diagram-preview/master/README.md)



## 概述

Graphviz Diagram Preview 允许直接在 Obsidian 笔记中通过 DOT 语言代码块渲染图形，无需在本地安装 Graphviz 软件。插件将代码实时转换为可视化的图表，支持在阅读视图、实时预览、嵌入笔记、Canvas 卡片以及导出的 PDF 中显示。每个图形都配有切换按钮，用户可随时在渲染后的图表和原始代码之间切换，方便查看和修改，且该状态在重启后会被保留。

典型场景包括绘制项目流程图或状态机。例如，你可以用 `digraph` 描述从“构思”到“发布”的编辑流程，并标注“修改”这一回退路径；或者绘制系统架构图，展示各模块间的依赖关系。这些图形不仅清晰直观，还能通过节点上的 URL 链接直接跳转到相关文档或网页，使笔记内容更具交互性。

相比其他图表插件，该插件完全离线运行，Graphviz 引擎内置于插件中，不依赖网络连接，也不收集任何数据，隐私安全性高。它深度适配 Obsidian 的主题系统，在深色模式下会自动调整线条和标签颜色以保证可读性，同时保留图形原有的色彩色调。此外，插件支持为图形添加标题、对齐方式和无障碍替代文本，并允许通过 CSS 类名自定义样式，满足了从简单示意图到复杂专业图表的多样化需求。

使用前需注意，标签中的长文本若使用非推荐字体（如 Times、Helvetica 等），可能会因测量误差导致溢出，建议指定单一字体名称。插件不支持在标签中嵌入图片，且单个代码块上限为 64,000 字符。如果你的需求是绘制需要频繁交互编辑的复杂网络图，或者依赖外部服务器渲染超大规模数据，此插件可能不是最佳选择，它更侧重于在笔记中静态展示逻辑结构和流程关系。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


