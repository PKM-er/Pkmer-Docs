---
uid: 1796981878996001
title: "Obsidian 插件：Preview Gallery"
tags: ["界面优化", "样式与美化", "效率工具", "obsidian插件"]
description: "为 Bases 提供 Notion 风格的画廊和看板视图，支持笔记文本预览、侧边速览和行内评论。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Preview Gallery

> [!Note] 插件名片
> - 插件名称：Preview Gallery
> - 插件作者：5h
> - 插件说明：为 Bases 提供 Notion 风格的画廊和看板视图，支持笔记文本预览、侧边速览和行内评论。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['界面优化', '样式与美化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hannahedame-byte/obsidian-preview-gallery)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?preview-gallery)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hannahedame-byte/obsidian-preview-gallery/master/README.md)



## 概述

Preview Gallery 为 Obsidian 的 Bases 功能提供了类似 Notion 的画廊与看板视图，让你能直观地浏览笔记内容。它自动提取笔记正文的前几行作为预览，并智能清理 Markdown 语法、代码块及元数据，同时从属性或正文中抓取封面图片。无需额外配置属性，插件直接基于笔记现有内容生成卡片，支持在 Bases 中自由分组、排序和过滤，让笔记管理从枯燥的列表变为可视化的卡片集合。

典型场景包括快速审阅项目文档或灵感收集。例如，在“灵感”文件夹中，你可以看到每张卡片都显示着笔记的开头文字和配图，点击卡片会在侧边栏（Side Peek）中直接打开笔记，无需切换标签页，浏览下一张笔记时侧边栏会自动复用，极大提升了连续阅读的效率。若需整理任务，可使用看板视图按标签分列，直接拖拽卡片到不同列即可修改笔记中的标签，操作直观且即时生效。

相比其他仅展示元数据的视图插件，Preview Gallery 的核心特色在于“所见即所得”的正文预览与深度集成。它不仅展示文字，还保留了笔记的视觉结构（如封面图），且评论功能直接以 Markdown 格式写入笔记内部，而非存储在外部数据库中，保证了数据的纯净与可移植性。此外，它支持将 Base 视图嵌入到普通笔记中，方便在文档内直接展示动态数据，且完全离线运行，不依赖任何云端服务或账号。

使用前需注意，看板视图的拖拽操作会直接修改笔记文件中的标签或正文，建议在重要库中先备份或在测试笔记上尝试。该插件依赖 Obsidian 1.10 及以上版本的核心 Bases 插件，若你仅使用传统文件夹结构且未启用 Bases，则无法使用。此外，移动端虽支持浏览，但不支持看板列间的拖拽操作，重度依赖拖拽排序的用户建议在桌面端使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


