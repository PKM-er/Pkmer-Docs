---
uid: 1796981844649000
title: "Obsidian 插件：Atelier Books"
tags: ["文件管理", "图片与PDF", "图谱", "效率工具", "obsidian插件"]
description: "按目录管理书架、摘录管理器、竖排与横排 OCR、书籍图谱，以及 Canvas 集成。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Atelier Books

> [!Note] 插件名片
> - 插件名称：Atelier Books
> - 插件作者：KATSU Daichi
> - 插件说明：按目录管理书架、摘录管理器、竖排与横排 OCR、书籍图谱，以及 Canvas 集成。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '图片与PDF', '图谱', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/katsudaichi/atelier-books)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?atelier-books)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/katsudaichi/atelier-books/master/README.md)



## 概述

Atelier Books 采用“一书一文件夹”的结构，将 Obsidian 转化为数字书房。它提供保留原比例的书影本棚视图，支持拖拽排序与即时搜索。核心功能包括书籍元数据内联编辑、目录自动补全，以及带狗耳书签的摘录卡片管理，让你能直观地整理藏书并记录阅读心得，无需在多个笔记间来回切换。

典型场景如扫描 ISBN 自动获取封面与元数据，或拍摄书页进行 OCR 识别。例如，阅读日文竖排书籍时，可使用内置的 Gemini API 扫描页面，通过触摸拖动选择段落，自动提取页码并插入摘录。此外，若与 Relay 插件配合，共享的书文件夹会自动显示共享徽章，新摘录会附带成员彩色标签，方便在 Canvas 中共同讨论和排版大家的笔记。

相比同类插件，其特色在于对竖排文本的 OCR 支持及深度的 Canvas 集成。你可以直接将多条摘录插入 Canvas，保留狗耳样式，并通过力导向图谱可视化书籍、标签与摘录之间的关联。插件还内置了离线视频教程，详细讲解界面操作，降低了上手门槛。同时，它支持通过 ISBN 扫描快速入库，并允许用户自定义共享阅读时的显示名称与颜色。

使用前需注意，OCR 功能需自行配置 Gemini API Key，且仅在手动触发时发生网络请求，图片直接发送至 Google 服务器，无第三方中转。该插件主要面向有实体书数字化或深度笔记需求的用户，若仅用于简单记录书名或不需要 OCR 功能，其复杂性可能显得冗余。此外，共享阅读功能依赖 Relay 插件，单独使用无法实现多人协作特性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


