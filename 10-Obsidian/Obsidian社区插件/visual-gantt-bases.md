---
uid: 1796981895202000
title: "Obsidian 插件：Visual Gantt for Bases"
tags: ["图表与可视化", "任务管理", "日历与时间", "图片与PDF", "效率工具", "obsidian插件"]
description: "在 Bases 中可视化项目时间线，支持缩放、依赖关系、里程碑、今日标记，以及 PNG 和 PDF 导出，还可选择编辑日期并支持撤销。由 LanternSquid 开发。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Visual Gantt for Bases

> [!Note] 插件名片
> - 插件名称：Visual Gantt for Bases
> - 插件作者：LanternSquid
> - 插件说明：在 Bases 中可视化项目时间线，支持缩放、依赖关系、里程碑、今日标记，以及 PNG 和 PDF 导出，还可选择编辑日期并支持撤销。由 LanternSquid 开发。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '任务管理', '日历与时间', '图片与PDF', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/exploitedblackduck/visual-gantt-bases)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?visual-gantt-bases)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/exploitedblackduck/visual-gantt-bases/master/README.md)



## 概述

Visual Gantt for Bases 将 Obsidian 的 Bases 视图转化为直观的项目时间线，核心功能是可视化展示任务的时间跨度、依赖关系及里程碑。它支持按天、周、月缩放视图，并自动识别“计划中”、“进行中”、“已完成”和“受阻”四种状态，用不同颜色区分。插件还内置了数据校验机制，能自动检测缺失日期、循环依赖或无效日期等问题，确保时间线逻辑严谨。

典型场景包括管理软件开发迭代或活动策划。例如，在规划产品发布时，你可以直观看到“代码冻结”和“测试”任务的前后依赖，通过里程碑菱形标记关键节点。若需向团队汇报，可直接将当前视图导出为 PNG 或 PDF 文件，PDF 会自动分页并保留表头，方便打印或邮件发送，无需截图拼接。

相比其他甘特图插件，其特色在于与 Bases 深度集成，无需额外配置数据库，直接读取笔记属性即可生成图表。它提供了可选的日期编辑功能，允许直接拖动任务条调整时间，并具备单步撤销能力。此外，插件对数据完整性要求较高，会对重叠或无效依赖发出警告，且导出功能支持保留完整的日期范围，适合需要精确时间呈现的场景。

使用前需注意，该插件目前仅支持桌面端，且要求 Obsidian 1.15.1 及以上版本。它不适合超大规模项目，单个图表最多支持 500 条笔记和约两年的日期范围。此外，它不提供自动重排、关键路径计算或多步撤销功能。若你的工作流依赖移动端同步或需要处理数千条任务的大型数据库，此插件可能无法满足需求，建议先缩小 Base 范围再使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


