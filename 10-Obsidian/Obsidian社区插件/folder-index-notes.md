---
uid: 1796981852684005
title: "Obsidian 插件：Folder Index Notes"
tags: ["文件管理", "模板与链接处理", "效率工具", "obsidian插件"]
description: "自动维护每个文件夹内的索引笔记，实时同步其中笔记和子文件夹的链接。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Folder Index Notes

> [!Note] 插件名片
> - 插件名称：Folder Index Notes
> - 插件作者：siulved54
> - 插件说明：自动维护每个文件夹内的索引笔记，实时同步其中笔记和子文件夹的链接。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/perezamadorluisenrique-gif/folder-index-notes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?folder-index-notes)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/perezamadorluisenrique-gif/folder-index-notes/master/README.md)



## 概述

Folder Index Notes 旨在解决 Obsidian 中文件夹内容缺乏自动索引的问题。它会在每个文件夹内生成并维护一个索引笔记，自动列出该文件夹下的子文件夹和笔记链接。核心功能在于“只触碰你的笔记”，插件仅更新由标记包裹的生成列表，你在列表上方或下方添加的个人引言、总结或备注都会原样保留，不会被覆盖或清除。

典型场景适用于需要频繁整理大量笔记的知识库。例如，在“工作”文件夹中，你可以保留一段关于项目背景的简介，插件会在其下方自动更新最新的项目笔记链接；或者在“归档”文件夹中，当新增或移动文件时，索引会即时反映变化，无需手动刷新。这种机制让文件夹入口始终清晰，方便快速定位内容，同时保留了你作为作者的个人视角和上下文。

相比同类插件，它的特色在于自动化程度高且安全。添加、重命名、移动或删除笔记后，相关文件夹的索引会稍后自动更新，无需手动触发。链接由 Obsidian 原生生成，因此遵循你的链接格式设置，且笔记重命名后链接依然有效。此外，它采用自然排序，确保“Note 2”排在“Note 10”之前，符合人类阅读习惯，而非简单的字母顺序。

使用前请注意，首次运行“在所有文件夹中创建或更新索引”命令时，插件会先询问并显示将影响的文件夹数量，确认后才执行。自动创建缺失索引的功能默认关闭，需在设置中手动开启。该插件不适合那些希望完全手动控制索引内容、或不需要文件夹层级导航的用户。如果偏好通过 Dataview 等查询插件动态生成列表，而非静态索引笔记，此插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


