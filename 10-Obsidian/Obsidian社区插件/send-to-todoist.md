---
uid: 1796981885106000
title: "Obsidian 插件：Send to Todoist"
tags: ["任务管理", "第三方工具集成", "效率工具", "自动化与AI", "obsidian插件"]
description: "把任务行移到 Todoist，一种方式是：该行会变成 [>]，并附带指向 Todoist 任务的链接。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Send to Todoist

> [!Note] 插件名片
> - 插件名称：Send to Todoist
> - 插件作者：davison
> - 插件说明：把任务行移到 Todoist，一种方式是：该行会变成 [>]，并附带指向 Todoist 任务的链接。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['任务管理', '第三方工具集成', '效率工具', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/chrisdavison/send-to-todoist)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?send-to-todoist)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/chrisdavison/send-to-todoist/master/README.md)



## 概述

Send to Todoist 旨在解决 Obsidian 与 Todoist 之间的任务同步难题，其核心逻辑是单向迁移。当你发送任务时，Obsidian 中的任务行会立即转换为带有 Todoist 链接的指针标记，原行保留在笔记中作为存档，而任务的实际管理权则完全转移至 Todoist。这种设计避免了双向同步带来的数据冲突，确保 Todoist 成为任务执行的唯一真实来源，同时让 Obsidian 专注于知识记录。

典型场景适用于需要明确截止日期的行动项。例如，在撰写项目日志时，你可以将“审查摄影计划”这一行直接发送至 Todoist，插件会自动解析行内的日期标签和优先级图标，将其转换为 Todoist 的截止日期和优先级。发送后，Obsidian 中该行变为指向 Todoist 任务的链接，点击即可跳转。此外，你可以通过命令一次性发送当前笔记中所有带有特定标记的未完成任务，快速清理待办列表。

相比其他同步插件，该工具的特色在于对 Obsidian 语法的高度适配。它能自动将双链转换为可点击的 Obsidian 内部链接，将标签转换为 Todoist 的标签，并支持将子任务自动映射为 Todoist 的子任务。其内置的“诊断”功能可检查笔记属性与 Todoist 项目的匹配情况，帮助用户快速定位配置错误，确保任务准确落入指定的项目或分区，而非默认收件箱。

使用前需注意，该插件仅支持单向发送，Todoist 中的状态变更不会回传至 Obsidian，因此不适合需要实时双向同步的场景。此外，它仅处理带有特定标记或手动选中的任务行，不会自动扫描整个库。若你依赖 Obsidian 作为任务管理的唯一中心，或希望任务完成后自动在笔记中打勾，此插件可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


