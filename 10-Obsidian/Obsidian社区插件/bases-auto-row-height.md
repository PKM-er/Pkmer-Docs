---
uid: 1796981845355004
title: "Obsidian 插件：Bases Auto Row Height"
tags: ["表格", "界面优化", "样式与美化", "obsidian插件"]
description: "为 Bases 表格视图添加了自动行高功能，让每一行都能像 Markdown 表格那样，根据内容自动撑开高度。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Bases Auto Row Height

> [!Note] 插件名片
> - 插件名称：Bases Auto Row Height
> - 插件作者：Michael Naumov
> - 插件说明：为 Bases 表格视图添加了自动行高功能，让每一行都能像 Markdown 表格那样，根据内容自动撑开高度。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['表格', '界面优化', '样式与美化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mnaoumov/obsidian-bases-auto-row-height)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bases-auto-row-height)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mnaoumov/obsidian-bases-auto-row-height/master/README.md)



## 概述

Bases Auto Row Height 旨在解决 Obsidian Bases 表格视图中行高固定的痛点。原生表格仅支持短、中、长等固定高度，导致长文本被截断或短内容浪费空间。该插件引入“自动”行高模式，让每一行根据单元格内的实际内容动态调整高度，长文本自动换行显示，使表格布局更加紧凑且信息完整。

典型场景包括管理包含长摘要或详细描述的数据库。例如，在电影笔记库中，若“剧情简介”列包含数百字，原生表格会将其截断，而启用该插件后，该行会自动扩展以容纳全文。此外，在项目管理表中，不同任务的状态说明长短不一，自动行高能确保所有信息一目了然，无需频繁点击单元格查看详情。

与同类插件相比，该插件的核心优势在于保留了原生表格的完整交互体验。它不像其他插件那样替换整个视图或仅改变字体，而是在核心表格视图中直接实现行高自适应。同时，它提供精细的列级控制，允许用户为特定列设置最大显示行数（如 1、2、3 或 5 行），被截断的内容可通过点击展开按钮临时查看，且这种展开状态不会永久保存，保持了数据的整洁性。

使用前需注意，当表格行数超过设置的上限（默认 500 行）时，插件会回退到原生布局以维持性能，因此不适合超大规模数据集的实时浏览。此外，该插件仅针对表格视图，若你主要使用卡片视图或需要完全自定义的表格替换方案，则可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


