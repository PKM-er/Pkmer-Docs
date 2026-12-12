---
uid: 1796981882533000
title: "Obsidian 插件：Save Removed Canvas Elements"
tags: ["文件管理", "备份与恢复", "效率工具", "obsidian插件"]
description: "Archives 插件移除了同级 Markdown 笔记中的 Canvas 文本卡片和笔记链接。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Save Removed Canvas Elements

> [!Note] 插件名片
> - 插件名称：Save Removed Canvas Elements
> - 插件作者：Flavio Furlan
> - 插件说明：Archives 插件移除了同级 Markdown 笔记中的 Canvas 文本卡片和笔记链接。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '备份与恢复', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/furlan/obsidian-save-removed-canvas)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?save-removed-canvas)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/furlan/obsidian-save-removed-canvas/master/README.md)



## 概述

Save Removed Canvas Elements 旨在解决画布中误删内容导致数据丢失的痛点。当你在画布中移除文本卡片或笔记链接时，插件会自动将完整文本或笔记链接追加到同名的 Markdown 文件中。每条记录不仅包含被删内容，还附带来自最近一次保存快照中直接相连卡片的文本或链接，无论连接方向如何。重复连接的卡片仅列出一次，而分组、网页链接和附件则会被忽略。新建的归档笔记包含描述用途和源画布链接的 YAML 前置元数据，每条新记录以水平线和当地日期时间开头，确保归档内容清晰可追溯。

想象你在规划项目时，误删了画布上关于“核心需求”的文本卡片。插件会立即将其内容及其关联的“用户反馈”卡片文本保存至对应的 Markdown 文件中，让你无需翻找历史记录即可快速找回。另一个场景是，当你删除指向某篇笔记的链接时，插件会保留该笔记的链接及直接相连的其他笔记引用，帮助你重建上下文。这种机制特别适合那些依赖画布进行复杂知识梳理的用户，能有效防止因操作失误造成的信息断层。

与同类插件相比，该插件的独特之处在于其基于快照的关联恢复能力。它不仅能保存被删内容，还能通过对比保存的画布快照，自动补全直接相连的上下文信息，这在其他插件中较少见。此外，它支持撤销操作：如果你撤销了删除动作且节点 ID 返回，插件会在验证文本范围一致后移除对应的归档条目，避免冗余数据。这种智能清理机制确保了归档文件的整洁性，同时保留了链接中的标题或块引用细节。

使用前需注意，插件仅在启用期间对比保存的快照，未保存的更改或插件禁用时的操作不会被记录。同步或外部编辑也可能触发归档，因此需留意文件变动。如果归档笔记被手动编辑导致条目模糊，插件会保留原条目并显示通知，不会自动插入隐藏注释。该插件不适合需要实时同步未保存更改的场景，也不处理画布本身的重命名或移动，旧归档笔记将保持原状，新删除操作将使用当前画布名称和文件夹路径。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


