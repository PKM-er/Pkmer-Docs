---
uid: 1796981857824003
title: "Obsidian 插件：Indexed Search"
tags: ["搜索与排序", "效率工具", "数据处理", "obsidian插件"]
description: "通过 IndexedDB 中的三元组索引，让大型仓库的核心搜索速度起飞，结果完全一致。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Indexed Search

> [!Note] 插件名片
> - 插件名称：Indexed Search
> - 插件作者：Michael Naumov
> - 插件说明：通过 IndexedDB 中的三元组索引，让大型仓库的核心搜索速度起飞，结果完全一致。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['搜索与排序', '效率工具', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mnaoumov/obsidian-indexed-search)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?indexed-search)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mnaoumov/obsidian-indexed-search/master/README.md)



## 概述

Indexed Search 专为解决大型笔记库中核心搜索缓慢的问题而设计。它通过构建基于三元组的索引，让 Obsidian 的核心搜索功能在数万个笔记的库中也能保持快速响应。插件不改变你的搜索习惯，而是让每次查询都变得高效，确保你在面对海量数据时，依然能瞬间找到所需内容。

想象一下，当你拥有 37,000 个笔记时，搜索一个特定术语通常需要数秒甚至更久。启用该插件后，同样的查询速度可提升 4 到 5 倍。另一个实用场景是搜索中文、日文或韩文短词，例如“会议”。传统索引往往难以处理这些短字符，但 Indexed Search 能精准缩小范围，只读取可能包含该词的笔记，从而大幅减少无关文件的读取量。

与同类插件相比，Indexed Search 的最大特色在于其结果的绝对一致性。它使用核心搜索自带的匹配器，因此你看到的每一个结果都与未安装插件时完全相同，不会出现漏检或误报。此外，索引存储在 IndexedDB 中，重启或崩溃后无需重建，且对内存占用极低。对于开发者，它还提供了类型化 API，方便其他插件调用核心搜索逻辑。

需要注意的是，首次启用时，大型库的索引构建可能需要约一分半钟，期间 Obsidian 保持响应但搜索可能稍慢。该插件主要优化的是“核心搜索”面板，如果你依赖其他第三方搜索插件的高级功能，或者笔记库非常小（如少于几百个笔记），其性能提升可能不明显，因此不一定适合追求极致轻量或仅使用小库的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


