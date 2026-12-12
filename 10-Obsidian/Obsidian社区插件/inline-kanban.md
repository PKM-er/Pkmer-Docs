---
uid: 1796981858025004
title: "Obsidian 插件：Inline Kanban"
tags: ["任务管理", "图表与可视化", "效率工具", "obsidian插件"]
description: "在普通的 Markdown 笔记中，通过代码块渲染出看板视图，同时保持文件为纯 Markdown 格式。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Inline Kanban

> [!Note] 插件名片
> - 插件名称：Inline Kanban
> - 插件作者：Zhan Ye
> - 插件说明：在普通的 Markdown 笔记中，通过代码块渲染出看板视图，同时保持文件为纯 Markdown 格式。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['任务管理', '图表与可视化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/rowenazhanye/obsidian-inline-kanban)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?inline-kanban)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/rowenazhanye/obsidian-inline-kanban/master/README.md)



## 概述

Inline Kanban 允许你在普通的 Markdown 笔记中嵌入看板，通过代码块渲染出可拖拽的任务板，同时保持文件为纯文本格式。它解决了传统看板插件“整个文件即看板”的限制，让看板成为笔记的一部分，而非取代笔记。你可以继续在同一文件中编写正文、添加 YAML 前置元数据、嵌入其他内容，且这些部分不受看板操作影响，依然兼容所有其他插件。

典型场景如撰写项目周报或管理个人待办：你可以在笔记开头写一段背景说明，中间插入一个看板代码块来追踪任务进度，下方再补充会议记录。例如，在规划论文写作时，用看板列出“草稿”、“修改”、“提交”等泳道，卡片支持子任务嵌套和截止日期标记（如 `@{2026-12-08}`），完成状态会直接回写为 `[x]`，方便后续回顾或同步。

相比其他看板插件，它的核心优势在于“非侵入性”：文件仍是标准的 `.md`，内容可读、可 diff、可解决同步冲突。卡片语法与官方 Kanban 插件兼容，现有看板内容可直接粘贴使用。此外，支持单文件内多个独立看板，且所有操作仅修改代码块内的行，绝不触碰外部内容，极大降低了数据丢失风险。

需注意，该插件不支持跨看板拖拽卡片，也没有归档或从卡片创建新笔记的功能，因为这些功能依赖“看板独占文件”的架构。拖拽操作仅限桌面端，触屏设备只能勾选卡片而无法移动。如果你需要高度定制的单文件看板或依赖看板专属的高级功能，此插件可能不适用；它更适合将看板作为笔记辅助工具的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


