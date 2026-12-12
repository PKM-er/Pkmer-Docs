---
uid: 1796981848520000
title: "Obsidian 插件：CSV Bases"
tags: ["数据处理", "表格", "效率工具", "obsidian插件"]
description: "你可以把 CSV 文件、CSV 代码块，或者笔记里的 Markdown 表格当作 Base 的数据源，而且每个视图都支持读写。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：CSV Bases

> [!Note] 插件名片
> - 插件名称：CSV Bases
> - 插件作者：MelodyDuplaix
> - 插件说明：你可以把 CSV 文件、CSV 代码块，或者笔记里的 Markdown 表格当作 Base 的数据源，而且每个视图都支持读写。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['数据处理', '表格', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/melodyduplaix/CSV_Bases)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?csv-bases)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/melodyduplaix/CSV_Bases/master/README.md)



## 概述

CSV Bases 允许将 CSV 文件、笔记内的 CSV 代码块或 Markdown 表格直接作为 Bases 数据源。每一行数据对应一条记录，支持在表格、卡片、列表及看板等所有视图中读取与写入。你在视图中进行的编辑、排序或状态变更，会实时同步回原始文件，无需手动复制粘贴，实现了结构化数据与 Obsidian 笔记生态的无缝整合。

典型场景包括管理个人阅读列表或项目任务。例如，你可以在笔记中维护一个 Markdown 表格记录书籍信息，通过该插件将其转化为看板视图，拖拽卡片即可更新阅读状态；或者使用 QuickAdd 插件向表格末尾追加新行，数据会自动出现在 Bases 视图中。这种模式特别适合那些习惯在笔记中记录结构化信息，又希望获得数据库般交互体验的用户。

相比仅支持静态读取的同类工具，CSV Bases 的核心特色在于双向同步与高保真写入。它只重写实际发生变化的单元格，保留原始格式（如前导零、特定布尔值写法），避免数据污染。此外，它支持自动检测分隔符、识别日期与数字类型，并能在源文件重命名或移动时自动更新引用，极大降低了维护成本。

需要注意的是，该插件依赖 Obsidian 内部 Bases API，若 Obsidian 大版本更新可能导致插件失效，目前测试稳定版本为 1.16。它不适合需要复杂多表关联、实时高并发写入或严格数据库事务一致性的专业场景。对于仅需要简单展示且不需要反向编辑数据的用户，原生 Bases 或其他静态表格插件可能更轻量。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


