---
uid: 1796981864729000
title: "Obsidian 插件：Markdown Syntax Kit"
tags: ["样式与美化", "编辑工具", "文字处理", "obsidian插件"]
description: "为下划线、剧透、上标、下标、彩色高亮、自定义 span 以及围栏 div 添加 Markdown 分隔符。- 该插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Markdown Syntax Kit

> [!Note] 插件名片
> - 插件名称：Markdown Syntax Kit
> - 插件作者：soizoktantas
> - 插件说明：为下划线、剧透、上标、下标、彩色高亮、自定义 span 以及围栏 div 添加 Markdown 分隔符。- 该插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['样式与美化', '编辑工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/soizo/markdown-syntax-kit)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?markdown-syntax-kit)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/soizo/markdown-syntax-kit/master/README.md)



## 概述

Markdown Syntax Kit 旨在解决 Obsidian 原生 Markdown 语法在排版表现力上的不足。它通过扩展标准标记，支持添加下划线、剧透遮罩、上下标、彩色高亮、自定义样式片段以及围栏式 Div 块。这些功能允许你在笔记中直接嵌入更丰富的视觉元素，而无需依赖外部图片或复杂的 HTML 代码，从而让文档的视觉层次更加清晰和多样化。

在实际写作中，你可以用 `++文本++` 快速为关键结论添加下划线以强调重点，或者使用 `||文本||` 创建剧透效果，适合在整理评测或游戏攻略时隐藏关键信息。此外，利用 `=={accent}文本==` 语法，你可以为不同类别的笔记内容指定特定的背景色，例如用红色标记待办事项，用绿色标记已完成内容，使长文档的结构一目了然。

该插件基于 Extended Markdown Syntax 开发，但在交互体验上进行了优化。它支持智能输入逻辑：选中文字后输入定界符即可自动包裹，若再次输入则移除格式；在空光标处输入 `++` 会同时插入首尾定界符。此外，插件允许用户在设置中独立启用或禁用特定格式，自定义高亮颜色，并保存常用的 CSS 类名以便复用，提供了比同类插件更灵活的配置空间。

使用前需注意，该插件未通过 Obsidian 官方人工审核，且部分语法（如表格内的剧透定界符）在源码模式下无法转义。如果你主要依赖纯文本阅读，或者对 Markdown 的标准化有极高要求，避免使用非标准扩展语法，那么这款插件可能不适合你。此外，从旧版 Extended Markdown Syntax 迁移时需手动复制配置文件并重新绑定快捷键，否则自定义设置将丢失。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


