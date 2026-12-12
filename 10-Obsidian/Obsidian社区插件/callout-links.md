---
uid: 1796981846248007
title: "Obsidian 插件：Callout Links"
tags: ["模板与链接处理", "搜索与排序", "编辑工具", "obsidian插件"]
description: "将链接文本关联到提示框，在整个仓库中搜索提示框，并插入同步的提示框嵌入，让你随时随地都能编辑。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Callout Links

> [!Note] 插件名片
> - 插件名称：Callout Links
> - 插件作者：koltensaccount
> - 插件说明：将链接文本关联到提示框，在整个仓库中搜索提示框，并插入同步的提示框嵌入，让你随时随地都能编辑。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['模板与链接处理', '搜索与排序', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/koltensaccount/obsidian-callout-links)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?callout-links)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/koltensaccount/obsidian-callout-links/master/README.md)



## 概述

Callout Links 旨在解决笔记中定义、定理或引用是否值得单独建页的纠结。它允许你将这些内容直接保留在常规笔记的 Callout 块中，并使其具备跨库链接、搜索和嵌入的能力。核心功能包括将任意文字关联到特定 Callout，以及通过标准 Markdown 语法实现同步嵌入，让每个 Callout 都成为可复用的知识模块。

典型场景适用于整理课程或阅读笔记。例如，你在讲义中记录了一个关键定义，后续在复习时只需高亮该术语并触发链接命令，即可快速跳转至源笔记；或者在制作期末复习提纲时，通过同步嵌入将分散在不同章节的核心公式和定理汇总到一页，修改源文件后所有引用处自动更新，无需重复输入。

相比同类插件，其特色在于零锁定与精细控制。所有链接和嵌入均使用 Obsidian 原生语法，关闭插件后笔记依然可用。此外，你可以指定仅索引特定类型的 Callout 或排除模板文件夹，保持搜索结果纯净。若使用 Digital Garden 发布笔记，配合专用站点插件还能在线保持相同的交互体验，如悬停预览和点击跳转。

使用前需注意，该插件主要服务于以 Callout 为知识单元的组织习惯。如果你习惯将每个概念独立成页，或不需要跨笔记同步编辑同一内容，此插件可能显得多余。另外，同步编辑功能依赖于源文件的稳定性，若多标签页同时修改源笔记，插件会拦截保存以防止冲突，需留意这一安全机制。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


