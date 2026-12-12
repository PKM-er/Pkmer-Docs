---
uid: 1796981858050000
title: "Obsidian 插件：Inline RSS"
tags: ["第三方工具集成", "表格", "效率工具", "obsidian插件"]
description: "在任意笔记中，通过代码块以表格形式展示 RSS 和 Atom 订阅源的最新文章。此插件不会向你的仓库写入任何内容。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Inline RSS

> [!Note] 插件名片
> - 插件名称：Inline RSS
> - 插件作者：chandlergray
> - 插件说明：在任意笔记中，通过代码块以表格形式展示 RSS 和 Atom 订阅源的最新文章。此插件不会向你的仓库写入任何内容。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '表格', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/chandlercgray/obsidian-inline-rss)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?inline-rss)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/chandlercgray/obsidian-inline-rss/master/README.md)



## 概述

Inline RSS 允许你在任意笔记中通过代码块嵌入 RSS 或 Atom 源，将最新内容以表格形式直接展示。它支持 RSS 2.0、1.0 及 Atom 标准，能自动抓取标题、来源和日期，并按时间倒序排列。插件在本地缓存数据，确保启动时表格即时显示，且不会向你的笔记库写入任何文件，保持笔记内容的纯净。

你可以将其用于构建个人主页或每日笔记，例如在每日笔记中嵌入 Hacker News 和 Obsidian 官方博客的链接，一眼掌握行业动态。也可以创建项目仪表盘，聚合多个技术博客或新闻源，通过设置 `per-feed` 参数平衡不同来源的展示比例，避免单一源霸屏，实现高效的信息聚合阅读。

相比其他 RSS 插件，Inline RSS 采用极简设计，专注于“只读展示”而非复杂管理。它允许在同一代码块中混合配置多个源，并通过 `max` 和 `per-feed` 选项精细控制表格行数与单源占比。插件仅请求你明确列出的源地址，无遥测、无额外网络请求，且支持通过命令面板或界面链接手动刷新，兼顾自动化与手动控制。

使用前需注意，该插件不提供订阅管理、全文阅读或离线归档功能，仅展示最新条目。如果你需要深度阅读、标签分类或跨设备同步订阅列表，它可能无法满足需求。此外，由于插件刻意保持最小化，官方对问题响应较慢，适合追求轻量、只需快速浏览标题的用户，不适合依赖复杂工作流的重度 RSS 用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


