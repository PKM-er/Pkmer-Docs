---
uid: 1796981868172000
title: "Obsidian 插件：Motion Database"
tags: ["数据处理", "数据分析", "效率工具", "obsidian插件"]
description: "用 SQL 在本地创建和查询关系型数据库，支持表格、外键、视图以及笔记嵌入。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Motion Database

> [!Note] 插件名片
> - 插件名称：Motion Database
> - 插件作者：Lourde
> - 插件说明：用 SQL 在本地创建和查询关系型数据库，支持表格、外键、视图以及笔记嵌入。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['数据处理', '数据分析', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ionic-lourence/motion-database)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?motion-database)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ionic-lourence/motion-database/master/README.md)



## 概述

Motion Database 允许你在 Obsidian 库中直接创建和查询本地关系型数据库。它支持使用 SQL 语句管理表格、外键和视图，让你能够以结构化的方式存储数据，而不仅仅是依赖纯文本笔记。你可以像在专业数据库软件中一样，通过 SQL 终端插入、更新和检索记录，并将结果直接嵌入到笔记中，实现了数据管理与知识记录的无缝结合。

典型场景包括构建个人阅读日志或项目管理看板。例如，你可以创建一个“书籍”表，记录书名和阅读状态，然后在笔记中嵌入该表，实时查看正在阅读或待读的列表。另一个例子是利用 DataviewJS 动态渲染数据：根据笔记属性自动筛选数据库中的特定记录，并以表格形式展示，无需手动复制粘贴数据，确保笔记内容与底层数据库始终保持同步。

相比仅能处理简单键值对的插件，Motion Database 提供了更强大的数据关系处理能力，支持外键约束和复杂的 SQL 查询。它通过全局 API 暴露接口，不仅支持 DataviewJS 集成，还允许其他 Obsidian 插件调用其数据，甚至支持在 Bases 视图中直接展示查询结果。这种模块化设计使得它不仅能作为独立的数据存储工具，还能作为其他插件的数据源，扩展了 Obsidian 的自动化潜力。

需要注意的是，该插件基于本地 JSON 文件存储，并非完整的 PostgreSQL 服务器，不支持网络连接或多进程并发访问。它适合个人本地使用，不适合需要团队协作或高并发写入的场景。此外，虽然支持 SQL，但其语法是 PostgreSQL 的子集，部分高级功能可能缺失。如果你只需要简单的标签管理或轻量级数据展示，使用 Dataview 可能更轻量；只有当你需要真正的关系型数据结构和复杂查询逻辑时，Motion Database 才是必要的选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


