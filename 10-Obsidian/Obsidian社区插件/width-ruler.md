---
uid: 1796981896167002
title: "Obsidian 插件：Width Ruler"
tags: ["编辑工具", "界面优化", "样式与美化", "obsidian插件"]
description: "在笔记上方添加类似 Google Docs 的标尺。拖动页边距标记即可设置行宽，可以针对单篇笔记设置，也可以应用到所有笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Width Ruler

> [!Note] 插件名片
> - 插件名称：Width Ruler
> - 插件作者：Javier Mey
> - 插件说明：在笔记上方添加类似 Google Docs 的标尺。拖动页边距标记即可设置行宽，可以针对单篇笔记设置，也可以应用到所有笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '界面优化', '样式与美化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/javimey/obsidian-width-ruler)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?width-ruler)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/javimey/obsidian-width-ruler/master/README.md)



## 概述

Width Ruler 在笔记顶部提供了一条类似 Google Docs 的标尺，让你通过拖拽边缘标记来直观调整文本行宽。它解决了 Obsidian 原生“可读行宽”功能只能二选一（窄栏或全宽）的局限，允许你在任意宽度间自由切换，且完全兼容现有主题，无需额外配置 CSS 片段。

典型场景包括：当你觉得默认行宽过窄导致换行频繁，或过宽导致阅读疲劳时，可直接拖动标尺找到最舒适的视觉宽度；或者在撰写长文时，为特定笔记单独设定更宽的排版，而保持其他笔记的默认设置。你甚至可以通过输入精确数值（如 24cm 或 90ch）来匹配打印纸张或特定字体下的字符数，实现像素级的排版控制。

该插件的核心特色在于其非侵入性实现机制，它直接修改 Obsidian 内部的 CSS 变量，因此不会破坏其他插件或主题的功能。此外，它支持按笔记独立保存宽度设置，并提供了厘米、英寸、像素和字符等多种单位选择，以及可自定义的预设宽度列表，比仅靠快捷键调整行宽的同类工具更加直观和灵活。

需要注意的是，该插件目前尚未进入 Obsidian 社区插件目录，需通过 BRAT 或手动下载方式安装。它仅适用于调整行宽，无法改变字体大小或边距的其他属性。如果你主要依赖键盘快捷键进行快速排版，或者对行宽没有精确数值要求，可能不需要此插件；但对于追求视觉排版细节的用户，它能显著提升编辑体验。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


