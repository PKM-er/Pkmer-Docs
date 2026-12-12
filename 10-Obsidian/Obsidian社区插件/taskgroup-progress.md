---
uid: 1796981887650000
title: "Obsidian 插件：Taskgroup progress"
tags: ["任务管理", "图表与可视化", "效率工具", "obsidian插件"]
description: "把任务分组，随时掌握进度。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Taskgroup progress

> [!Note] 插件名片
> - 插件名称：Taskgroup progress
> - 插件作者：Dobya
> - 插件说明：把任务分组，随时掌握进度。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['任务管理', '图表与可视化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/dobya11/taskgroup-progress)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?taskgroup-progress)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/dobya11/taskgroup-progress/master/README.md)



## 概述

Taskgroup Progress 允许你在笔记中直接创建任务组并实时追踪完成进度。通过定义 `taskgroup` 代码块，你可以将多个待办事项归类在一起，系统会自动统计该组内的任务状态。除了基础的任务列表，你还可以为每个任务组指定唯一的 ID 和自定义标题，使得不同类别的任务在视觉上更清晰、易于管理。这种设计让你无需依赖外部应用，就能在 Obsidian 内部完成从任务定义到进度监控的完整闭环。

典型的使用场景包括项目管理和个人习惯追踪。例如，你可以创建一个 ID 为 "project-alpha" 的任务组，列出该项目的所有开发步骤，随着工作推进勾选完成项，直观看到整体进度。另一个例子是每日习惯打卡，你可以建立一个包含“阅读”、“运动”等子任务的任务组，通过引用该组快速查看当天的完成情况，而无需手动计算百分比。

相比其他任务插件，Taskgroup Progress 的核心特色在于其“引用”机制。你不仅可以在定义处查看进度，还能通过 `taskgroup-ref` 代码块在其他笔记中嵌入特定任务组或所有任务组的实时视图。这意味着你可以在首页或周报笔记中集中展示分散在不同文档中的关键任务进度，实现跨笔记的数据聚合，而无需复制粘贴任务内容，确保数据源始终唯一且同步。

使用前请注意，该插件依赖代码块语法，若你的笔记中已有大量非任务用途的代码块，需确保语言标识符不冲突。此外，它主要服务于静态的任务列表展示，不适合需要复杂依赖关系、截止日期提醒或团队协作同步的高级项目管理需求。如果你只是需要简单的进度可视化，它是一个轻量且高效的选择；但若你的工作流涉及复杂的甘特图或多人协作，可能需要考虑功能更强大的专业插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


