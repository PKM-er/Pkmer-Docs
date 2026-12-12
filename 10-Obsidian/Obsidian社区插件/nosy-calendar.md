---
uid: 1796981870937006
title: "Obsidian 插件：NosyCalendar"
tags: ["日历与时间", "样式与美化", "界面优化", "obsidian插件"]
description: "为 Obsidian Bases 提供带样式的日历视图、ISO 周显示以及日程重排功能。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：NosyCalendar

> [!Note] 插件名片
> - 插件名称：NosyCalendar
> - 插件作者：Jan Bergholz
> - 插件说明：为 Obsidian Bases 提供带样式的日历视图、ISO 周显示以及日程重排功能。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['日历与时间', '样式与美化', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/janb987/NosyCalendar)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?nosy-calendar)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/janb987/NosyCalendar/master/README.md)



## 概述

NosyCalendar 专为 Obsidian Bases 设计，旨在将笔记数据转化为直观的交互式日历视图。它允许用户通过配置“日历角色”，将笔记中的日期属性映射为可视化的事件块，支持日、周、月及年视图切换。核心功能包括通过拖拽事件主体或调整端点来直接修改笔记日期，以及利用条件规则为事件填充不同颜色，帮助用户快速识别任务状态和时间分布。

在典型场景中，你可以将“截止日期”和“开始时间”映射到同一张日历上，通过拖拽直观地调整项目排期，无需手动编辑 YAML 字段。例如，当你需要延后一个会议时，直接拖动该事件块到新日期即可自动更新笔记属性；或者利用条件填充规则，将状态为“等待中”的任务标为黄色，已完成的任务标为绿色，从而在月视图中一眼掌握整体进度。

相比其他插件，NosyCalendar 的特色在于其强大的“逾期滚动”机制，能将过期的跟进事项自动显示在当天，避免被遗忘，且不会篡改原始日期数据。此外，它支持基于属性值的精确颜色匹配规则，并能高亮显示当前正在编辑的笔记对应的事件，极大地提升了多任务并行时的上下文感知能力。

需要注意的是，该插件目前不支持事件的重复设置或从日历槽位直接创建新事件，且部分日期映射仅用于展示。如果你依赖复杂的周期性任务管理，或者需要在移动端进行原生弹窗操作，可能需要谨慎评估，因为作者尚未完全确认原生移动端和弹窗模式下的所有行为表现。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


