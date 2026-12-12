---
uid: 1796981879104000
title: "Obsidian 插件：Project Time Tracker"
tags: ["日历与时间", "效率工具", "数据分析", "obsidian插件"]
description: "按项目记录工时，并在仪表盘中查看总计。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Project Time Tracker

> [!Note] 插件名片
> - 插件名称：Project Time Tracker
> - 插件作者：Kieron
> - 插件说明：按项目记录工时，并在仪表盘中查看总计。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['日历与时间', '效率工具', '数据分析', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kier0nb/project-time-tracker)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?project-time-tracker)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kier0nb/project-time-tracker/master/README.md)



## 概述

Project Time Tracker 是一款专注于本地优先的项目时间记录工具，核心功能是将工作时长关联到具体项目，并在笔记中生成可视化仪表盘。它允许用户添加、重命名或归档项目，归档操作不会删除历史数据。通过侧边栏图标或命令面板，你可以快速录入时间，支持“45m”、“1h 20m”、“1:30”等多种灵活格式，极大降低了记录门槛。

典型使用场景包括日常工时统计与周期性复盘。例如，你可以在任意笔记中插入代码块，设置 `range: week` 来查看本周各项目的总耗时，或者指定 `project` 参数仅查看特定项目的进度。这种嵌入式仪表盘让你无需离开当前文档，就能直观掌握时间分配情况，非常适合用于个人效率分析或自由职业者的账单依据。

相比同类插件，其最大特色在于数据的透明性与同步便利性。所有数据以 JSON 格式存储在普通的 Markdown 笔记中，这意味着任何支持笔记同步的服务（如 Obsidian Sync、iCloud 或 Git）都能自动携带你的时间日志，无需额外配置云端账号。此外，由于数据是纯文本，你甚至可以通过 DataviewJS 读取该笔记进行二次开发，实现更复杂的自定义统计。

使用前需注意，数据文件默认位于 `Project Time Tracker/Time Log.md`，请勿手动编辑该文件，以免损坏结构；若文件损坏，插件会拒绝覆盖以保护数据。该插件由 AI 编写且维护频率较低，作者不保证快速修复或新功能开发。因此，如果你需要复杂的考勤管理、学校成绩追踪或高频更新的功能迭代，这款轻量级插件可能无法满足需求，建议寻找更成熟的替代品。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


