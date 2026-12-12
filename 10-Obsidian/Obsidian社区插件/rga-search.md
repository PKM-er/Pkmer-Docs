---
uid: 1796981882096000
title: "Obsidian 插件：RGA Search"
tags: ["搜索与排序", "图片与PDF", "第三方工具集成", "obsidian插件"]
description: "支持对仓库中的 PDF、EPUB 和 Office 文件进行全文搜索，底层由 ripgrep-all 驱动。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：RGA Search

> [!Note] 插件名片
> - 插件名称：RGA Search
> - 插件作者：Jesse Griffin
> - 插件说明：支持对仓库中的 PDF、EPUB 和 Office 文件进行全文搜索，底层由 ripgrep-all 驱动。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['搜索与排序', '图片与PDF', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jag3773/obsidian-rga-search)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?rga-search)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jag3773/obsidian-rga-search/master/README.md)



## 概述

RGA Search 利用 ripgrep-all 工具，让你能在 Obsidian 库中的 PDF、EPUB 及 Office 文档内执行全文搜索。输入关键词后，插件会显示匹配行及其所在页码，按回车即可直接在 PDF 查看器中跳转至该页。若库中有笔记通过属性链接到该文档，搜索结果还会显示笔记标题和引用键，按 Shift+Enter 可直接打开对应笔记，实现从文献定位到笔记引用的无缝衔接。

典型场景包括在大量文献中快速定位特定论述，例如搜索“wasted an interview”时，插件能识别跨行或跨页断开的短语，并精准打开起始页。若你使用 Stacks 插件管理参考文献，搜索某篇论文中的具体句子后，可直接跳转至对应的引用笔记，无需手动在文件列表中翻找，极大提升了文献阅读与笔记整理的效率。

相比 Omnisearch 等通用搜索插件，RGA Search 专注于文档内部的精确短语和正则表达式匹配，且能处理 PDF 中常见的连字符断词和引号差异问题。它支持搜索 PowerPoint、Excel 和 macOS 上的 Keynote 文件，并将提取的文本缓存于系统目录而非库内，避免同步冲突。首次搜索大型库时需耗时建立缓存，但后续搜索速度极快，且损坏的文件会被自动跳过而不中断搜索。

使用前需注意，该插件仅支持桌面端，且需自行安装 ripgrep-all 及相关依赖工具。纯扫描版 PDF 因无文本层无法被搜索，需先进行 OCR 处理。此外，它不索引 Markdown 笔记内容，这部分功能由 Obsidian 原生搜索覆盖。如果你主要需求是搜索笔记文本而非文档内部细节，或在使用移动端 Obsidian，则此插件并不适合。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


