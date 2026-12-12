---
uid: 1796981860398000
title: "Obsidian 插件：Language Typography"
tags: ["文字处理", "编辑工具", "样式与美化", "obsidian插件"]
description: "自动为笔记应用符合其语言习惯的弯引号、撇号、破折号和省略号：法语用 « » 并保留空格，德语用 „ “，英语用 “ ”，还支持另外 20 种语言。代码、链接和 frontmatter 绝不会被改动。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Language Typography

> [!Note] 插件名片
> - 插件名称：Language Typography
> - 插件作者：ArvtekEarn
> - 插件说明：自动为笔记应用符合其语言习惯的弯引号、撇号、破折号和省略号：法语用 « » 并保留空格，德语用 „ “，英语用 “ ”，还支持另外 20 种语言。代码、链接和 frontmatter 绝不会被改动。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文字处理', '编辑工具', '样式与美化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/arvtekearn/obsidian-language-typography)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?language-typography)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/arvtekearn/obsidian-language-typography/master/README.md)



## 概述

Language Typography 旨在解决多语言笔记中引号、破折号等标点符号格式混乱的问题。它能在你输入时，根据当前笔记的语言自动将直引号转换为符合该语言习惯的弯引号，例如英语用 “ ”，法语用 « »，德语用 „ „。插件支持超过 20 种语言，通过笔记属性、文件夹规则或默认设置来识别语言，确保每种文字都拥有正确的排版风格，让文档在视觉上更加专业和规范。

典型场景如撰写双语日记或学术文献。当你切换至法语笔记时，输入 `Quoi ?` 会自动生成带有窄不换行空格的 `Quoi ?`，防止标点孤行；输入 `--` 则变为短破折号。若选中一段文字后输入引号，插件会智能包裹选区，生成符合当前语言规范的完整引号结构。对于已有大量旧笔记，你可以使用命令一次性修正全文排版，且该操作支持撤销，极大提升了整理历史文档的效率。

相比其他排版插件，其核心优势在于对法语排版的精细处理，如自动在标点前添加不换行空格，避免标点单独换行。同时，它具备极强的语法感知能力，绝不会修改代码块、内联代码、数学公式、Frontmatter、Obsidian 链接或嵌入内容。这种“只改正文，不碰语法”的特性，使得它在处理包含大量技术内容的笔记时更加安全，无需担心破坏 Markdown 结构或代码逻辑。

使用前需注意，插件依赖笔记的语言属性或文件夹规则来生效，若未正确设置语言，可能按默认语言处理。它不适合需要统一使用单一标点风格（如全库强制使用直引号）的用户，也不适用于纯代码仓库或无需多语言排版的环境。此外，虽然插件无网络访问且保护隐私，但作为社区插件，建议定期更新以获取最新的语言规则修正。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


