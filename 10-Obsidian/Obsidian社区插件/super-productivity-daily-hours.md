---
uid: 1796981886689000
title: "Obsidian 插件：Super Productivity Daily Hours"
tags: ["效率工具", "日历与时间", "第三方工具集成", "obsidian插件"]
description: "将 Super Productivity 中记录的总工时写入每日笔记的 frontmatter，方便进行每周或每月的回顾。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Super Productivity Daily Hours

> [!Note] 插件名片
> - 插件名称：Super Productivity Daily Hours
> - 插件作者：1jamesthompson1
> - 插件说明：将 Super Productivity 中记录的总工时写入每日笔记的 frontmatter，方便进行每周或每月的回顾。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['效率工具', '日历与时间', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/1jamesthompson1/super-productivity-daily-hours)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?super-productivity-daily-hours)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/1jamesthompson1/super-productivity-daily-hours/master/README.md)



## 概述

Super Productivity Daily Hours 旨在解决时间追踪数据与笔记系统割裂的问题，核心功能是从 Super Productivity 的最新本地备份中读取工作总时长，并将其自动写入每日笔记的 frontmatter 字段 `metric_hours-worked`。这一机制无需手动记录，即可让 Obsidian 中的每日笔记直接关联到具体的工作时长数据，为后续的时间复盘提供基础数据支持。

典型使用场景包括每周或每月的工时汇总。例如，你可以在周记或月记中通过 Dataview 查询聚合前几天的 `metric_hours-worked` 数据，快速生成当周或当月的总工时报表。由于插件会自动更新每日笔记中的数值，你只需在回顾时查看已有的 Dataview 块，即可直观地看到时间投入分布，无需在两个应用间反复切换核对。

相比其他手动同步或通用脚本，该插件具备智能去重与项目过滤能力。它识别父任务与子任务的时间包含关系，确保每个顶层任务只计算一次，避免时间重复统计。此外，设置界面提供“包含”与“排除”两种项目过滤列表，能自动从备份中加载项目（含归档项目），让你可以灵活选择只统计特定项目的工作量，或排除某些非核心项目，从而更精准地反映有效工时。

需要注意的是，该插件仅支持桌面端 Obsidian，因为它依赖读取 Super Productivity 的本地自动备份文件。如果你主要使用移动端，或希望追踪非 Super Productivity 来源的时间数据，此插件并不适用。另外，若新建了项目，需在设置中点击刷新以更新过滤列表，且插件仅写入时长数据，不会修改笔记的其他内容。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


