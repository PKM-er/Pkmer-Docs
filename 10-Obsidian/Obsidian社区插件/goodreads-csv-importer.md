---
uid: 1796981853736000
title: "Obsidian 插件：Goodreads CSV Importer"
tags: ["数据处理", "第三方工具集成", "文件管理", "效率工具", "obsidian插件"]
description: "将 Goodreads 的 CSV 书库导出文件导入为可自定义的 Markdown 笔记，支持添加 frontmatter、书籍简介和封面图片。灵感源自 Booksidian 插件。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Goodreads CSV Importer

> [!Note] 插件名片
> - 插件名称：Goodreads CSV Importer
> - 插件作者：Geraldo H. Couto Neto
> - 插件说明：将 Goodreads 的 CSV 书库导出文件导入为可自定义的 Markdown 笔记，支持添加 frontmatter、书籍简介和封面图片。灵感源自 Booksidian 插件。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['数据处理', '第三方工具集成', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/geraldohomero/goodreads-csv-importer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?goodreads-csv-importer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/geraldohomero/goodreads-csv-importer/master/README.md)



## 概述

Goodreads CSV Importer 旨在解决 Goodreads RSS 源停止后，用户难以将阅读数据同步至 Obsidian 的痛点。它允许直接导入 Goodreads 导出的 CSV 文件，将其转化为包含 YAML 前置属性、书籍简介及本地封面图片的 Markdown 笔记。插件支持从库中选择、本地选取或拖拽文件导入，并可选抓取 Goodreads 网页以获取干净的简介文本和封面图，实现从数据导出到结构化笔记的一站式转换。

典型使用场景包括构建个人数字图书馆或整理阅读记录。例如，你可以将已读完的书籍导入笔记，利用前置属性记录评分、出版年份和 ISBN，并在正文中保留你的私人书评；或者仅导入“正在阅读”列表，通过封面图片快速浏览当前书单。插件支持按书架筛选导入，你可以选择只导入特定分类，或合并所有书架标签，灵活控制笔记库的内容范围。

相比同类插件，其核心特色在于高度可定制的前置属性构建器。你可以自由配置 YAML 键名、调整字段顺序、选择格式化样式，甚至使用变量模板编辑值，并在设置中实时预览生成效果。此外，它具备“安全更新”机制，在重复导入时可选择仅更新前置属性而保留你手动添加的阅读笔记，避免了数据覆盖风险，同时支持排除特定书架，让数据管理更加精细。

使用前需注意，该插件依赖 Goodreads 的 CSV 导出功能，若需封面和简介，插件会访问 Goodreads 网页，因此需要网络连接。它不适合需要实时自动同步阅读进度的场景，因为它是基于手动导出文件的批量导入工具。如果你不需要将 Goodreads 数据结构化存入 Obsidian，或希望插件能直接监听 Goodreads 账户变动，那么此插件可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


