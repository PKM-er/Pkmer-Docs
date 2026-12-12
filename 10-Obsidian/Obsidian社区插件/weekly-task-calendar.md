---
uid: 1796981895605000
title: "Obsidian 插件：Weekly Task Calendar"
tags: ["任务管理", "日历与时间", "效率工具", "obsidian插件"]
description: "从日历中填充每周的任务和工时：点击某一天，所有内容都会自动写入你的 Markdown 任务文件。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Weekly Task Calendar

> [!Note] 插件名片
> - 插件名称：Weekly Task Calendar
> - 插件作者：AFOMALE David
> - 插件说明：从日历中填充每周的任务和工时：点击某一天，所有内容都会自动写入你的 Markdown 任务文件。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['任务管理', '日历与时间', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/davso20k/obsidian-weekly-task-calendar)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?weekly-task-calendar)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/davso20k/obsidian-weekly-task-calendar/master/README.md)



## 概述

Weekly Task Calendar 旨在解决每周任务记录繁琐、格式混乱的痛点，核心功能是通过可视化日历直接管理待办事项。你只需点击日历上的某一天，即可在侧边面板添加任务、勾选完成并记录耗时，所有操作会实时同步写入单一的 Markdown 文件。这种“所见即所得”的方式，让你无需再手动复制上周模板或反复调整标题格式，实现了从日历视图到文本笔记的无缝衔接。

典型使用场景包括个人时间管理与项目工时统计。例如，周一你可以快速录入“修复平台服务”并标记 6 小时，周二记录“撰写项目报告”耗时 3 小时；当周结束，日历会自动汇总每日及每周的总工时。另一个场景是任务调整，若某项工作未能在当天完成，你可以通过菜单将其“移动”至明天，或“复制”到多个日期，极大地提升了计划调整的灵活性。

相比同类插件，其最大特色在于双向同步机制与数据安全性。你可以直接编辑 Markdown 文件，日历视图会随之更新；反之亦然。此外，插件具备智能解析能力，能识别多种时间格式（如 6h、2h30），并通过诊断命令检查文件不一致性。它仅读写特定的任务行，保留文件中的其他笔记和链接，且每次写入都基于最新文件版本，避免覆盖手动修改，首次运行还会自动备份文件。

使用前需注意，该插件目前仅支持 DD/MM/YYYY 日期格式，且周起始日固定为周一，界面语言跟随 Obsidian 设置（支持英法双语）。它不适合需要复杂日期格式、非周一起始周，或依赖插件进行多文件关联管理的用户。若你的任务管理高度依赖自定义标签系统或跨文件链接，此插件可能无法满足需求，建议仅将其作为单文件任务清单的增强工具使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


