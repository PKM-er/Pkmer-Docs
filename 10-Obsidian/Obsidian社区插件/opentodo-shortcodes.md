---
uid: 1796981876145000
title: "Obsidian 插件：OpenTodo Shortcodes"
tags: ["任务管理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "在代码块中使用过滤查询，以内联方式显示和管理 OpenTodo 任务。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：OpenTodo Shortcodes

> [!Note] 插件名片
> - 插件名称：OpenTodo Shortcodes
> - 插件作者：Andrei Bocan
> - 插件说明：在代码块中使用过滤查询，以内联方式显示和管理 OpenTodo 任务。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['任务管理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/gestaltfabrik/obsidian-opentodo-shortcodes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?opentodo-shortcodes)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/gestaltfabrik/obsidian-opentodo-shortcodes/master/README.md)



## 概述

OpenTodo Shortcodes 解决了任务管理与笔记系统割裂的问题，允许你在 Obsidian 笔记中直接嵌入代码块来显示和管理 OpenTodo 任务。核心功能是通过过滤查询实时同步任务列表，支持在笔记内直接点击完成任务、创建新任务或修改任务详情，无需切换应用即可保持任务与笔记的即时联动。

典型使用场景包括在每日笔记中嵌入 `due = today` 代码块，快速查看并处理当日待办事项；或在项目页面中使用 `#MyProject` 过滤，按章节分组显示项目任务。你还可以构建个人仪表盘，通过组合多个不同过滤条件的代码块，集中展示紧急任务、逾期任务或本周计划，实现任务视图的灵活定制。

相比仅能查看任务的插件，该插件支持深度的交互编辑与复杂的过滤逻辑。它提供了可视化的块构建器，方便组合 AND/OR 逻辑、优先级、标签及日期条件；同时支持右键快捷操作，如重新安排日期、调整优先级或添加子任务。此外，输入框支持实时解析 `@标签`、`#项目` 等快速语法，并具备自动补全功能，极大提升了任务录入效率。

使用前需确保已部署 OpenTodo 服务，并在插件设置中配置服务器地址及 API Token。该插件依赖 OpenTodo 的同步机制，若你使用其他任务管理工具（如 Todoist、TickTick）则无法使用。此外，它不适合需要离线完全独立运行或希望任务数据完全存储在本地 Vault 中的用户，因为所有任务数据均存储在 OpenTodo 服务端。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


