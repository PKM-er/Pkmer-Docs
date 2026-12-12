---
uid: 1796981848953000
title: "Obsidian 插件：Daily Todos"
tags: ["任务管理", "日历与时间", "效率工具", "模板与链接处理", "obsidian插件"]
description: "内置每日笔记插件的全功能替代品。Daily Todos 就像一本虚拟子弹笔记，会将未完成的待办事项复制到你的新每日笔记中，并添加你设置好的计划事项。Forked from obligator - 此插件未经 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Daily Todos

> [!Note] 插件名片
> - 插件名称：Daily Todos
> - 插件作者：potydon
> - 插件说明：内置每日笔记插件的全功能替代品。Daily Todos 就像一本虚拟子弹笔记，会将未完成的待办事项复制到你的新每日笔记中，并添加你设置好的计划事项。Forked from obligator - 此插件未经 Obsidian 官方团队人工审核。
> - 插件分类：['任务管理', '日历与时间', '效率工具', '模板与链接处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/potydon/obsidian-daily-todos)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?daily-todos)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/potydon/obsidian-daily-todos/master/README.md)



## 概述

Daily Todos 是一款旨在替代 Obsidian 内置日记插件的增强型工具，其核心机制类似于虚拟子弹笔记。它会自动将前一日未完成的待办事项连同原有的标题和格式完整迁移至新创建的每日笔记中，同时根据模板设定自动插入计划好的任务。旧笔记会保留在库中作为可搜索的历史记录，确保你的日常任务流不断裂，且无需手动复制粘贴。

想象一下你每天早上打开 Obsidian 的场景：插件会自动生成当天的笔记，并智能地将昨天没做完的“回复邮件”或“阅读章节”直接搬运过来，让你能无缝继续工作。如果你习惯使用“今天/昨天”双文件模式，它还能自动将旧的 Today.md 归档为 Yesterday.md，并生成新的今日文件，彻底解决了手动重命名文件和整理历史记录的繁琐操作。

相比同类插件，Daily Todos 提供了强大的模板宏系统，支持类似 cron 的定时任务语法（如 `{{ obligate * * * }}`）和周期性任务（如 `{{ every monday }}`），让计划管理更灵活。此外，它内置了习惯追踪功能，只需在待办事项后添加 `!STREAK` 标签，即可在预览中显示火焰图标并统计连续完成天数；同时支持为待办事项添加截止日期令牌，勾选时会自动记录实际完成时间，视觉反馈更加直观。

使用前需注意，该插件会深度介入笔记的创建与滚动逻辑，建议先备份数据并仔细阅读模板设置。它不适合那些希望每日笔记完全独立、不希望自动继承旧任务，或仅将 Obsidian 用作纯静态笔记库而非任务管理系统的用户。若你偏好极简主义，不希望插件自动修改笔记内容或管理文件结构，那么内置插件可能更合适。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


