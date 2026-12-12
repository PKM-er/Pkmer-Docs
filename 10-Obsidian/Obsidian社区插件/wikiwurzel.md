---
uid: 1796981896213000
title: "Obsidian 插件：Wikiwurzel"
tags: ["搜索与排序", "文件管理", "图片与PDF", "效率工具", "obsidian插件"]
description: "给任何文件打标签，PDF和图片也不例外。标签会存在隐藏的 .tag 文件里，方便你按标签查找笔记和文件。—— 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Wikiwurzel

> [!Note] 插件名片
> - 插件名称：Wikiwurzel
> - 插件作者：Denny Kim
> - 插件说明：给任何文件打标签，PDF和图片也不例外。标签会存在隐藏的 .tag 文件里，方便你按标签查找笔记和文件。—— 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['搜索与排序', '文件管理', '图片与PDF', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/dhwan0112/obsidian-wikiwurzel)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?wikiwurzel)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/dhwan0112/obsidian-wikiwurzel/master/README.md)



## 概述

Wikiwurzel 打破了 Obsidian 仅对笔记打标签的限制，允许你为 PDF、图片、幻灯片等所有文件类型添加标签。它通过在每个文件夹中创建隐藏的 `.tag` 文件来存储标签数据，这些标签不仅应用于当前文件，还会自动继承给下级文件夹中的所有文件。这种机制让非笔记文件也能被统一管理和检索，解决了以往只能靠文件名或文件夹结构来组织大量非文本资料时的混乱问题。

想象你正在整理一个包含大量实验报告的课程文件夹，你可以直接给整个文件夹打上“Chemistry”和“CM2112”标签，无需逐个修改每个 PDF。之后，当你想查找所有包含“lab”标签且属于“Chemistry”的文件时，只需在搜索栏输入 `#Chemistry #lab`，插件会同时列出相关的笔记和 PDF 文件。这种跨文件类型的统一搜索体验，极大地提升了在混合内容库中定位特定资料的速度。

与仅依赖笔记内部标签的插件不同，Wikiwurzel 提供了独特的“标签图”和“Wiki 图”可视化面板。标签图以当前文件为中心，展示其标签及共享这些标签的其他文件，直观呈现知识关联；Wiki 图则构建全库视图，通过层级化的文件夹标签避免广标签形成的“巨型星形”节点，使整体结构更清晰。此外，它支持嵌套标签匹配和排除搜索，并能与同系列的 Wikiblatt 插件配合，在侧边栏实时显示当前文件的标签卡片。

需要注意的是，标签存储在隐藏文件中，Obsidian 不会将其索引为笔记，因此不会干扰常规笔记浏览。如果在 Obsidian 外部移动文件，其专属标签会丢失，但文件夹标签会随文件夹保留。该插件不适合那些希望完全依赖笔记内部 Frontmatter 标签、且不需要对 PDF或图片进行细粒度标签管理的用户。对于仅处理纯文本笔记且标签体系简单的用户，其文件夹继承机制可能显得过于复杂。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


