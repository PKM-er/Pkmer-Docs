---
uid: 1796981866005001
title: "Obsidian 插件：Merged Table"
tags: ["表格", "编辑工具", "数据处理", "obsidian插件"]
description: "创建和编辑包含合并单元格的表格，也支持处理已有的 Markdown 表格。 - 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Merged Table

> [!Note] 插件名片
> - 插件名称：Merged Table
> - 插件作者：frecely
> - 插件说明：创建和编辑包含合并单元格的表格，也支持处理已有的 Markdown 表格。 - 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['表格', '编辑工具', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/frecely/obsidian-merged-table)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?merged-table)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/frecely/obsidian-merged-table/master/README.md)



## 概述

Merged Table 解决了 Obsidian 原生 Markdown 表格无法合并单元格的痛点。它允许你在笔记中创建和编辑带有横向、纵向及矩形合并的表格，支持在实时预览和阅读视图中正确显示。插件提供了可视化编辑器，你可以拖动选择区域进行合并、拆分，或插入删除行列，操作直观且符合直觉。

典型场景包括制作复杂的报表或对比表。例如，你需要一个表头横跨两列的“上半年”和“下半年”统计，或者一个纵向合并的“区域”列。你可以直接新建增强表格，也可以右键点击已有的普通 Markdown 表格，将其转换为可合并格式，无需重新录入数据，极大提升了整理结构化信息的效率。

相比其他方案，该插件的特色在于对旧表格的兼容性和内容保留机制。它不依赖修改原生 DOM，而是通过 `merged-table` 代码块存储，避免了光标和源码映射问题。合并时，单元格内的非空内容会被空格连接保留，不会静默丢弃，且单元格内仍支持粗体、链接等 Markdown 语法。此外，插件纯本地运行，不联网、不上传数据，隐私安全。

使用前需注意，转换后的表格在源码模式下会显示为带有 `<` 和 `^` 标记的代码块，且转换过程是单向的，不会自动还原为普通 Markdown 表格。建议重要笔记先备份。此外，受 HTML 限制，表头与表体之间不能合并，也不支持斜线表头或嵌套表格。如果你只需要简单的纯文本表格，或者频繁需要在源码模式下直接编辑表格结构，此插件可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


