---
uid: 1796981887729000
title: "Obsidian 插件：Tasks Table"
tags: ["任务管理", "表格", "搜索与排序", "obsidian插件"]
description: "在一个表格里查看所有笔记的任务，支持保存视图、筛选、排序和属性。- 此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Tasks Table

> [!Note] 插件名片
> - 插件名称：Tasks Table
> - 插件作者：Kamil Rudnicki
> - 插件说明：在一个表格里查看所有笔记的任务，支持保存视图、筛选、排序和属性。- 此插件未经 Obsidian 官方人工审核。
> - 插件分类：['任务管理', '表格', '搜索与排序', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kamil-rudnicki/obsidian-tasks-table)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?tasks-table)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kamil-rudnicki/obsidian-tasks-table/master/README.md)



## 概述

Tasks Table 将分散在库中各个笔记里的待办事项汇总到一张表格中，以类似 Obsidian Bases 的视图呈现。它自动索引所有笔记中的任务，包括引用块和有序列表中的条目，并兼容 Obsidian Tasks 和 Dataview 两种日期及优先级格式。用户可以直接在表格内修改任务状态、优先级、日期或标签，所有更改会实时写回原始 Markdown 文件，确保数据始终保留在笔记本体中。

典型场景包括每日任务管理和项目进度追踪。例如，你可以创建一个“今日待办”视图，筛选出今天到期或已逾期的任务，快速处理紧急事项；或者建立一个“项目总览”视图，按标签或文件夹分组，直观查看不同项目的任务分布。当完成某个不在今日笔记中的任务时，插件会询问是否将其移至今日日记，方便回顾当天的工作成果。

相比其他任务插件，Tasks Table 的特色在于其强大的视图保存与分组能力。你可以像 Bases 一样保存包含特定筛选、排序和列宽设置的视图，并支持多级分组。此外，它深度集成 Dataview 内联字段，允许将自定义属性作为列显示、筛选和排序。插件还支持通过行菜单直接调用 ChatGPT 或 Claude 桌面应用处理任务，并自动在任务中添加带有聊天链接的评论，实现 AI 辅助工作流的闭环。

使用前需注意，该插件依赖 Obsidian 的日记笔记设置来识别“每日笔记”，若未正确配置日记文件夹和日期格式，相关移动功能可能失效。此外，虽然支持撤销大多数编辑操作，但剪切、删除或新增任务无法通过快捷键撤销。如果你主要依赖复杂的 Dataview 查询语句生成动态表格，或者不需要在表格内直接编辑任务内容，仅希望只读查看，那么传统的 Dataview 插件可能更轻量且适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


