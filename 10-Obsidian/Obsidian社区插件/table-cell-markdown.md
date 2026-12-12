---
uid: 1796981887058006
title: "Obsidian 插件：Table Cell Markdown"
tags: ["表格", "编辑工具", "界面优化", "obsidian插件"]
description: "在表格单元格内渲染块级 Markdown 元素（如标题、列表、引用、分隔线、代码块），无论是在实时预览还是阅读视图中，都能让单元格支持与周围笔记相同的语法。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Table Cell Markdown

> [!Note] 插件名片
> - 插件名称：Table Cell Markdown
> - 插件作者：Marshall
> - 插件说明：在表格单元格内渲染块级 Markdown 元素（如标题、列表、引用、分隔线、代码块），无论是在实时预览还是阅读视图中，都能让单元格支持与周围笔记相同的语法。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['表格', '编辑工具', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zyx954/obsidian-table-cell-markdown)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?table-cell-markdown)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zyx954/obsidian-table-cell-markdown/master/README.md)



## 概述

Table Cell Markdown 解决了 Obsidian 表格单元格仅支持行内格式的限制，让你能在单元格内直接编写标题、列表、引用、分割线及代码块等块级 Markdown 语法。插件会在 Live Preview 和阅读视图中将这些内容完整渲染，使单元格内的排版能力与笔记正文保持一致，且不会修改笔记的原始源码。

典型场景如制作项目计划表或对比清单时，你可以在“备注”列中直接输入多级列表来罗列步骤，或用引用块突出关键结论，无需跳出表格单独建块。例如，在记录实验数据时，单元格内可包含带嵌套项的任务清单，或嵌入数学公式块，让表格内容更丰富且结构清晰。

相比同类插件，它具备智能识别能力，仅对包含块级语法的单元格进行重渲染，纯文本或简单行内格式（如加粗、链接）仍由 Obsidian 原生引擎处理，确保性能与兼容性。此外，它支持桌面端与移动端，并采用安全回退机制，若未来版本内部结构变更，会自动降级为原生渲染而非导致表格崩溃。

使用前需注意，单元格内换行需使用 `<br>` 标签，字面竖线需转义为 `\|` 以保留链接别名功能。该插件完全本地运行，不存储数据也不发起网络请求。它不适合需要复杂表格交互或单元格内嵌交互式组件的需求，仅专注于静态 Markdown 内容的视觉呈现。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


