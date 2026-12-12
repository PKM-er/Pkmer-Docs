---
uid: 1796981890373000
title: "Obsidian 插件：Todoist Project Tracker"
tags: ["第三方工具集成", "任务管理", "效率工具", "obsidian插件"]
description: "把你的 Todoist 项目导入 Obsidian，方便追踪进度。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Todoist Project Tracker

> [!Note] 插件名片
> - 插件名称：Todoist Project Tracker
> - 插件作者：hauraki
> - 插件说明：把你的 Todoist 项目导入 Obsidian，方便追踪进度。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '任务管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hauraki/todoist-project-tracker)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?todoist-project-tracker)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hauraki/todoist-project-tracker/master/README.md)



## 概述

Todoist Project Tracker 将 Todoist 中的项目同步为 Obsidian 库内的 Markdown 文件，实现任务状态与笔记的联动追踪。该插件通过 API 读取项目结构、任务截止日期及标签信息，并在本地文件中生成带有 `tpt_` 前缀的属性。它支持自动或手动导入，能实时反映 Todoist 中项目的归档、删除或重命名状态，让你无需切换应用即可在笔记系统中掌握待办事项的进展。

典型场景包括：在撰写项目文档时，直接引用对应 Todoist 项目的当前任务数和下一个截止日期，确保文档信息与执行状态同步；或者利用 Bases 视图展示所有活跃项目，通过彩色标签和图标快速识别高优先级任务，并将这些项目文件嵌入到日常回顾笔记中，形成可视化的工作仪表盘。

相比仅做单向同步或简单列表展示的同类工具，该插件的特色在于其“只读”安全机制，绝不向 Todoist 写回数据，避免了意外修改风险。此外，它深度整合了 Bases 核心插件，提供了丰富的 CSS 类名和变量，允许用户通过公式自定义带有 Todoist 原色标签和图标的视图，极大提升了数据展示的灵活性与美观度。

使用前需注意，该插件仅连接 Todoist 官方 API，不收集遥测数据，API令牌存储在系统加密密钥链中，不会随库同步，因此多设备使用需在每台设备上单独配置。它不适合需要双向同步（如在 Obsidian 中修改任务后自动更新 Todoist）的用户，也不适用于对网络环境极度敏感或无法接受定期后台连接的场景。若两个项目名称规范化后冲突，后者将被跳过，需手动调整命名以避免追踪遗漏。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


