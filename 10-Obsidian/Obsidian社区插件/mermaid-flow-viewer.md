---
uid: 1796981866166000
title: "Obsidian 插件：Mermaid Flowchart Navigator"
tags: ["图表与可视化", "导航与状态栏", "界面优化", "obsidian插件"]
description: "支持交互式分支、逐步导航以及自适应笔记布局的 Mermaid 流程图阅读体验。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Mermaid Flowchart Navigator

> [!Note] 插件名片
> - 插件名称：Mermaid Flowchart Navigator
> - 插件作者：SungJu Yun
> - 插件说明：支持交互式分支、逐步导航以及自适应笔记布局的 Mermaid 流程图阅读体验。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['图表与可视化', '导航与状态栏', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/yuyu04/mermaid-flowchart-navigator)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?mermaid-flow-viewer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/yuyu04/mermaid-flowchart-navigator/master/README.md)



## 概述

Mermaid Flowchart Navigator 将笔记中的 Mermaid 流程图转化为可交互的导航工具。它允许用户通过点击决策节点或箭头，高亮显示从起点到特定结果的路径，直观展示“如何到达此处”。对于包含 15 个以上节点的复杂图表，插件会自动启用分步浏览模式，让用户能逐步推进决策，同时清晰查看前一步和下一步的内容，从而降低阅读大型流程图的认知负担。

想象你在整理一套复杂的审批制度或故障排查指南。传统静态图表往往让人迷失在分支中，而使用该插件后，你可以像玩游戏一样，点击“是”或“否”的箭头，系统会即时高亮当前路径，并淡化无关分支。若流程极长，你只需按顺序选择选项，插件会引导你一步步走完整个逻辑链条，确保每一步都清晰可见，非常适合梳理长篇逻辑文档。

相比仅支持静态渲染的默认 Mermaid 功能，该插件的核心优势在于“路径追踪”与“自适应布局”。它支持纵向排列、适配笔记宽度或整体缩放，确保图表在任何屏幕尺寸下都易于阅读。此外，插件完全离线运行，无需联网即可使用，且提供了独立的 HTML 查看器，可将序列图转换为流程图，或嵌入网页中分享，功能比单纯的图表渲染器更丰富。

需要注意的是，该插件的交互控件目前仅支持韩文界面，若你不熟悉韩语，操作“上一步”或“布局调整”时可能需要对照说明。它仅支持 `flowchart` 和 `graph` 类型，序列图需通过独立查看器转换。如果你只需要静态展示简单图表，或对韩文界面感到困扰，Obsidian 内置的 Mermaid 渲染可能已足够，无需额外安装此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


