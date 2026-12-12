---
uid: 1796981846561008
title: "Obsidian 插件：Carve"
tags: ["编辑工具", "文字处理", "效率工具", "obsidian插件"]
description: "使用 Carve 标记语言编辑和阅读 .crv 文档。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Carve

> [!Note] 插件名片
> - 插件名称：Carve
> - 插件作者：Carve Markup
> - 插件说明：使用 Carve 标记语言编辑和阅读 .crv 文档。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/markup-carve/obsidian-carve)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?carve)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/markup-carve/obsidian-carve/master/README.md)



## 概述

Carve 插件让 Obsidian 原生支持 Carve 标记语言，允许用户直接创建、编辑和阅读 `.crv` 文档。它提供了源码、阅读、实时分屏和实验性可视化四种视图模式，其中实时分屏能同步光标位置，可视化模式则支持直接编辑渲染后的文本。插件深度整合了 Obsidian 的库管理功能，包括双向链接、反向链接、大纲视图以及属性检查器，使 Carve 笔记能像普通 Markdown 笔记一样融入现有工作流。

典型场景包括将现有的 Markdown 笔记批量转换为 Carve 格式，以便利用其更丰富的排版特性；或者在撰写技术文档时，使用实时分屏模式一边编写代码块一边查看渲染效果。例如，你可以粘贴富文本 HTML，插件会自动将其转换为 Carve 语法，或者拖拽图片文件直接插入笔记，无需手动编写复杂的图片标签。

相比其他仅支持 Markdown 的插件，Carve 的特色在于其独特的标记语法和强大的转换能力。它不仅支持将旧版 `[[wikilink]]` 批量迁移为新的 `:wiki` 格式，还在文件重命名时自动更新所有相关链接。此外，它具备智能粘贴功能，能自动识别并转换剪贴板中的富文本，且所有数据处理均在本地完成，不依赖外部网络服务，确保了隐私安全。

需要注意的是，Carve 使用独立的 `.crv` 文件扩展名，这意味着它不能直接编辑现有的 Markdown 文件，除非先进行转换。如果你主要依赖 Obsidian 的核心 Markdown 功能，且对 Carve 特有的标记语法没有需求，安装此插件可能会增加文件管理的复杂度。此外，可视化编辑模式目前仍标记为实验性，建议在生产环境中主要使用源码或实时分屏模式以确保稳定性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


