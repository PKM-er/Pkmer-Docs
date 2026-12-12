---
uid: 1796981867839000
title: "Obsidian 插件：Mixed alphabetical sort"
tags: ["搜索与排序", "文件管理", "界面优化", "obsidian插件"]
description: "在文件浏览器中，按字母顺序将文件和文件夹混排，而不是把文件夹排在前面。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Mixed alphabetical sort

> [!Note] 插件名片
> - 插件名称：Mixed alphabetical sort
> - 插件作者：Matt
> - 插件说明：在文件浏览器中，按字母顺序将文件和文件夹混排，而不是把文件夹排在前面。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['搜索与排序', '文件管理', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mschmidt/obsidian-mixed-alphabetical-sort)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?mixed-alphabetical-sort)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mschmidt/obsidian-mixed-alphabetical-sort/master/README.md)



## 概述

Mixed alphabetical sort 旨在解决 Obsidian 文件列表中文件夹强制置顶的显示限制。启用该插件后，你可以选择按文件名排序，此时文件与文件夹将不再区分类型，而是共同按照字母顺序混合排列。无论是正序还是倒序，所有条目都遵循统一的自然排序规则，确保列表呈现更加直观和符合直觉的阅读习惯。

想象一下，当你整理一个包含大量笔记和子目录的项目时，原本文件夹总是挤在顶部，导致你需要上下滚动才能看到中间的笔记。使用此插件后，如果有一个名为 "Apple.md" 的笔记和一个 "Banana" 文件夹，它们会按照 A到 B 的顺序自然相邻显示。这种混合排序让文件结构在视觉上更加连贯，特别是在处理按字母命名的系列文档时，能显著提升浏览效率。

与仅改变显示顺序的其他插件不同，该插件的核心优势在于其排序逻辑的严谨性。它采用不区分大小写且支持自然数字排序的方式，例如 "Note 2" 会正确地排在 "Note 10" 之前，避免了传统字符串排序中数字错乱的问题。此外，它仅改变侧边栏的视觉呈现，完全不修改任何文件名、文件夹结构或库设置，确保数据安全性。

需要注意的是，该插件依赖于 Obsidian 内部接口，未来版本更新可能需要调整兼容性，建议关注插件维护状态。它仅适用于希望获得统一字母序视图的用户，如果你习惯文件夹始终置顶，或者依赖基于日期的排序模式，此插件可能并不适合你。禁用插件后，列表会立即恢复为默认的文件夹优先显示模式。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


