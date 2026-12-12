---
uid: 1796981887729003
title: "Obsidian 插件：Taskscape"
tags: ["任务管理", "图表与可视化", "日历与时间", "obsidian插件"]
description: "用 taskscape 代码块，把你的 Markdown 任务可视化成甘特图时间线或分组摘要。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Taskscape

> [!Note] 插件名片
> - 插件名称：Taskscape
> - 插件作者：Belal Adel
> - 插件说明：用 taskscape 代码块，把你的 Markdown 任务可视化成甘特图时间线或分组摘要。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['任务管理', '图表与可视化', '日历与时间', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/belaladeldev/taskscape)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?taskscape)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/belaladeldev/taskscape/master/README.md)



## 概述

Taskscape 将 Markdown 任务列表转化为可视化的甘特图或分组摘要，帮助你在 Obsidian 中直观审视任务的时间跨度与执行状态。它通过读取笔记中的 `taskscape` 代码块，自动解析任务文件的截止日期与完成日期，计算每项任务从待办到完成所耗费的时间，从而揭示任务积压、拖延或按时完成的规律，让抽象的待办清单变成可分析的时间轴。

典型场景适用于习惯养成与自我提升类任务管理。例如，你可以将每日健身、阅读等重复性任务记录在单独文件中，插入甘特图视图后，能清晰看到哪些任务长期处于“待办”状态，哪些频繁延期；切换到摘要视图时，系统会将同名任务合并，显示出现次数、最早与最晚完成日期，让你一眼掌握某项习惯在特定时间段内的执行密度与稳定性。

相比仅展示任务状态的插件，Taskscape 的核心特色在于时间维度的可视化与重复任务的聚合分析。它不仅能展示单个任务的起止时间，还能通过“Group similar”功能合并名称略有差异的变体任务，并自动根据日期标记判定任务是准时、延期还是取消。此外，它与 Clockwork Tasks 插件配合良好，适合用于自动化生成的日常例行任务回顾，且所有数据仅在本地处理，无网络请求，隐私安全性高。

使用前需注意，该插件仅读取顶层任务行，缩进的子任务会被忽略，因此不适合需要层级结构管理的复杂项目。同时，它依赖标准的 emoji 任务格式（如 📅、✅、❌），若你的任务文件未包含这些日期标记，将无法正确计算时间跨度。对于一次性、无重复且无需分析时间耗时的简单待办清单，使用此插件可能显得冗余，建议仅在需要回顾长期习惯或分析任务节奏时启用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


