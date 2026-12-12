---
uid: 1796981895389000
title: "Obsidian 插件：Web Bookmark"
tags: ["样式与美化", "第三方工具集成", "效率工具", "obsidian插件"]
description: "把网址变成一张带标题、描述、图标和预览图的可视化书签卡片。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Web Bookmark

> [!Note] 插件名片
> - 插件名称：Web Bookmark
> - 插件作者：paipa03
> - 插件说明：把网址变成一张带标题、描述、图标和预览图的可视化书签卡片。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['样式与美化', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/paipa03/obsidian-web-bookmark)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?web-bookmark)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/paipa03/obsidian-web-bookmark/master/README.md)



## 概述

Web Bookmark 将笔记中枯燥的纯文本网址转化为包含标题、描述、站点图标及预览图的视觉卡片。它解决了长链接难以辨认、缺乏上下文信息的问题，让收集的资源在笔记中呈现出类似 Notion 书签块的美观样式，既保留了链接的可点击性，又通过视觉元素帮助用户快速识别内容主题。

典型场景包括整理阅读清单或收藏食谱。例如，当你粘贴一篇长文 URL 时，右键选择“Web bookmark”即可生成带有文章摘要和封面图的卡片；若你从 Notion 迁移而来，也能通过此功能重现熟悉的书签体验，使零散链接瞬间变成结构清晰、便于回顾的列表。

该插件的一大特色是离线可读性：卡片数据以代码块形式直接存储在笔记中，创建后无需联网即可显示文本内容，即使卸载插件，原始 URL 依然可见。此外，它具备容错机制，当网站屏蔽自动请求时，允许用户手动输入标题和描述，确保卡片始终能成功生成，且支持在 Obsidian 内部或外部浏览器中打开链接。

需要注意的是，部分网站可能限制自动化访问，此时需手动补充信息。若你依赖 Editor Enhancer 插件的拖拽功能，建议关闭本插件的拖拽手柄以避免冲突。此插件主要服务于静态元数据展示，不适合需要实时抓取网页动态内容或进行复杂网页存档的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


