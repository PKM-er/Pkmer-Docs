---
uid: 1796981858166000
title: "Obsidian 插件：Interactive Grid"
tags: ["图表与可视化", "界面优化", "编辑工具", "obsidian插件"]
description: "在 Markdown 笔记的交互式网格中，随意排列和调整卡片大小。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Interactive Grid

> [!Note] 插件名片
> - 插件名称：Interactive Grid
> - 插件作者：Pete Bekos
> - 插件说明：在 Markdown 笔记的交互式网格中，随意排列和调整卡片大小。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '界面优化', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/peterbekos/obsidian-plugin-interactive-grid)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?interactive-grid)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/peterbekos/obsidian-plugin-interactive-grid/master/README.md)



## 概述

Interactive Grid 允许在 Markdown 笔记中直接创建可交互的网格布局，用于安排行程、日程、座位表或故事板。它支持自定义行和列标签，在列标题下添加备注，并将彩色卡片放置在单个或跨越多行的单元格中。所有数据直接存储在笔记的代码块中，无需依赖外部数据库，完全离线可用，适合需要结构化视觉排版的场景。

典型场景包括规划周末行程或工作坊布局。例如，你可以创建一个双列网格，分别标记“周六”和“周日”，在行中设置具体时间，并将“早午餐”卡片放置在周日的特定时间段，通过拖拽调整其跨行大小。另一个例子是设计工作坊座位图，使用紫色卡片跨越两行两列来代表小组讨论区，直观展示空间分配。

相比普通表格插件，Interactive Grid 提供了更丰富的交互体验。它支持通过拖拽卡片主体移动位置，或拖动边缘调整大小，并带有视觉反馈指示有效或无效位置。此外，它提供了键盘操作支持，允许使用方向键精确移动卡片，并具备撤销功能以恢复上一步操作。卡片颜色包含九种预设选项，包括主题强调色，便于视觉区分不同内容。

使用前需注意，从 1.0.0 版本升级的用户需运行命令转换旧版网格块以兼容新格式。该插件不适合需要复杂数据关联或动态逻辑的场景，因为它本质上是静态的视觉布局工具。若笔记源代码在保存前被手动修改，可能导致写入冲突，建议重新打开笔记重试。对于仅需简单列表或标准表格的用户，此插件可能过于复杂。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


