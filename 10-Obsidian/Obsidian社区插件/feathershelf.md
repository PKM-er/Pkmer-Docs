---
uid: 1796981852027004
title: "Obsidian 插件：Feathershelf"
tags: ["图片与PDF", "文件管理", "文字处理", "obsidian插件"]
description: "将 EPUB/PDF 转换为轻量级 Markdown 笔记，支持边读边转。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Feathershelf

> [!Note] 插件名片
> - 插件名称：Feathershelf
> - 插件作者：MFaveri
> - 插件说明：将 EPUB/PDF 转换为轻量级 Markdown 笔记，支持边读边转。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '文件管理', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mfaveri/obsidian-feather-shelf)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?feathershelf)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mfaveri/obsidian-feather-shelf/master/README.md)



## 概述

Feathershelf 将厚重的 EPUB 或 PDF 电子书转化为单一、轻量且纯文本的 Markdown 笔记。它摒弃了原文件中的 HTML、CSS、字体及二进制图片，仅保留章节、段落和目录等核心文字内容。转换后的文件完全兼容 Git 版本控制，可被任意文本编辑器打开，并支持全局搜索与差异对比，彻底解决了传统电子书格式难以检索、同步和修改的痛点。

想象你正在阅读一本 400 页的长篇小说，Feathershelf 允许你通过模糊搜索快速跳转至特定章节，并在阅读中断时精确恢复到上一段落，而非仅停留在章首。此外，它提供类似电子阅读器的分页模式，支持按书调整字体大小，让你能在 Obsidian 中获得沉浸式的阅读体验。你甚至可以利用原生注释语法在书中直接添加个人批注，所有数据均存储在笔记的 Frontmatter 中，无需依赖外部数据库。

与同类插件相比，Feathershelf 的核心特色在于“零二进制嵌入”与“原生能力复用”。它不生成包含图片的文件夹，而是将整本书压缩为单个 .md 文件，确保极致便携。阅读进度、字体缩放及阅读目标追踪均直接写入笔记元数据，这意味着即使将文件复制到其他设备或笔记库，所有状态信息依然完好无损。此外，其目录链接采用唯一块引用技术，即使书中存在重复的章节标题，导航链接也不会发生冲突。

需要注意的是，该插件目前处于早期发布阶段，主要测试集中在标准 EPUB 和文本型 PDF 上，对于结构异常的文件或非标准格式（如 MOBI）可能存在兼容性风险，建议转换前备份重要数据。此外，它不支持扫描版 PDF 的 OCR 识别，若需处理此类文件需预先进行文字识别。如果你追求极致的文件轻量化和纯文本工作流，这是一款值得尝试的工具；但若你依赖复杂的排版展示或频繁处理非标准电子书格式，它可能尚不成熟。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


