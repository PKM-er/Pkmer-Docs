---
uid: 1796981853059001
title: "Obsidian 插件：Ganttable"
tags: ["图表与可视化", "任务管理", "效率工具", "obsidian插件"]
description: "从 Markdown 表格生成甘特图：支持 WBS 汇总、依赖关系、关键路径、拖拽编辑、打印预览，以及导出为 SVG 或 PNG。适用于项目计划和学习计划。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Ganttable

> [!Note] 插件名片
> - 插件名称：Ganttable
> - 插件作者：jrayaz
> - 插件说明：从 Markdown 表格生成甘特图：支持 WBS 汇总、依赖关系、关键路径、拖拽编辑、打印预览，以及导出为 SVG 或 PNG。适用于项目计划和学习计划。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '任务管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jrayaz/ganttable)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ganttable)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jrayaz/ganttable/master/README.md)



## 概述

Ganttable 将笔记中的 Markdown 表格转化为可视化的甘特图，实现计划与视图的同步。它支持 WBS 层级汇总、任务依赖关系绘制、关键路径分析以及基线对比，能直观展示项目进度、延误天数及责任人。通过简单的表格编辑即可驱动图表更新，无需在复杂的项目管理工具间切换，让数据源保持单一且清晰。

适合需要长期跟踪进度的场景。例如，电气工程师可规划六个月的技能学习路径，涵盖 AutoCAD、Revit 等工具，通过“理论+练习+实战”结构安排复习节点；或用于团队项目，通过拖拽调整任务日期，自动重算后续依赖任务的时间，快速评估工期变更对整体交付日期的影响。

相比其他插件，Ganttable 强调“表格即数据源”，编辑表格后图表实时刷新。其特色在于支持拖拽编辑并自动回写表格，具备撤销功能以防误操作；同时提供打印预览和 SVG/PNG 导出，方便生成汇报文档。图表主题可独立于 Obsidian 主题切换，且具备完善的错误提示机制，在数据格式错误时保留最后一次有效视图，避免工作流中断。

需注意该插件目前处于 0.5.0 测试版，移动端体验虽已测试但可能不如桌面端稳定。它主要服务于计划与进度管理，不适合用于需要复杂资源分配、成本核算或实时多人协作的场景。此外，拖拽编辑依赖特定的交互逻辑，若笔记被其他插件同时修改，系统会拒绝写入以保护数据，此时需手动刷新。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


