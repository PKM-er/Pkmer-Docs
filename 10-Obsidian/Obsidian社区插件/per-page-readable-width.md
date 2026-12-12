---
uid: 1796981877212000
title: "Obsidian 插件：Per-Page Readable Width"
tags: ["样式与美化", "界面优化", "效率工具", "obsidian插件"]
description: "在特定页面上禁用“可读行宽”（启用全宽显示），同时保持全局“可读行宽”开启。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Per-Page Readable Width

> [!Note] 插件名片
> - 插件名称：Per-Page Readable Width
> - 插件作者：Dan
> - 插件说明：在特定页面上禁用“可读行宽”（启用全宽显示），同时保持全局“可读行宽”开启。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['样式与美化', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/doozydan/obsidian-per-page-readable-width)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?per-page-readable-width)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/doozydan/obsidian-per-page-readable-width/master/README.md)



## 概述

Per-Page Readable Width 旨在解决 Obsidian 全局“可读行宽”设置与特定内容展示需求之间的冲突。该插件允许你在保持全局行宽限制的同时，针对特定笔记或文件夹单独启用“全宽”模式。这意味着你无需频繁切换全局设置，即可在需要时获得更广阔的视觉空间，而在阅读长文时依然享受舒适的排版体验，实现了行宽控制的精细化与自动化。

典型场景包括查看包含大型数据表格、Dataview 查询结果或看板视图的笔记。例如，当你维护一个复杂的数据库视图或仪表盘时，受限的行宽会导致内容被截断或难以阅读；启用该插件后，这些页面会自动以全宽显示，确保数据完整呈现。同样，对于包含宽幅图表或嵌入式网页应用的笔记，全宽模式能避免水平滚动条的出现，提升浏览效率。

相比仅依赖手动切换全局设置的方案，该插件提供了多种自动化触发机制。你可以通过笔记头部的快捷按钮一键切换，或在笔记 Frontmatter 中添加 `wide: true` 等字段实现自动识别。此外，它支持基于路径和文件夹的规则配置，并具备智能路径追踪功能，即使重命名笔记，预设的全宽规则也会自动跟随更新，无需手动重新配置。

使用前需注意，该插件主要服务于视觉布局调整，不改变笔记的实际内容或结构。它不适合那些对行宽有严格统一要求、不希望出现任何例外情况的极简主义用户。若你的笔记库中极少出现需要全宽展示的大表格或宽幅图表，或者你更倾向于通过手动切换全局设置来管理行宽，那么此插件可能并非必需。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


