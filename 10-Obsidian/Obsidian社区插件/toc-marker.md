---
uid: 1796981890273000
title: "Obsidian 插件：TOC Marker"
tags: ["导航与状态栏", "界面优化", "效率工具", "obsidian插件"]
description: "在阅读视图和实时预览中，将 Typora 风格的目录标记转换为可点击的大纲。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：TOC Marker

> [!Note] 插件名片
> - 插件名称：TOC Marker
> - 插件作者：KK
> - 插件说明：在阅读视图和实时预览中，将 Typora 风格的目录标记转换为可点击的大纲。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['导航与状态栏', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/imkkdev/toc-marker)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?toc-marker)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/imkkdev/toc-marker/master/README.md)



## 概述

TOC Marker 专为解决从 Typora 迁移至 Obsidian 后，笔记中 `[TOC]` 标记失效的问题而设计。它的核心功能是在阅读视图和实时预览模式下，将 Typora 风格的 `[TOC]` 标记渲染为可交互的文章目录。该插件无需复杂配置，安装后即可自动识别标记，并在保持 Markdown 源码不变的前提下，让目录在 Obsidian 中正常显示和运作。

典型的使用场景包括长期在 Typora 和 Obsidian 之间切换的用户，以及希望保留旧版笔记格式的人。例如，当你打开一篇包含 `[TOC]` 的长文档时，无需手动重建目录，插件会自动将其转换为可点击的列表。你可以直接点击目录中的章节标题，快速跳转到文档对应位置，极大地提升了长文档的阅读效率。

相比其他目录插件，TOC Marker 的最大特色在于其对 Typora 生态的无缝兼容。它不修改 Markdown 源码，`[TOC]` 标记原样保留，这意味着你用 Typora 打开同一文件时，目录依然能正常渲染，实现了双端互通。此外，目录具有动态更新能力，当你修改标题名称或层级时，目录会自动刷新，无需手动重新生成，确保了文档结构与导航的一致性。

需要注意的是，该插件主要服务于已有 `[TOC]` 标记的笔记，它不会自动为没有标记的笔记生成目录。如果你希望在不修改源码的情况下，通过命令面板或快捷键动态生成目录，或者需要更复杂的目录样式定制，此插件可能无法满足需求。此外，它仅在阅读视图和实时预览下生效，在纯源码模式下仍显示为文本标记，这是为了兼容 Typora 而做出的必要设计。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


