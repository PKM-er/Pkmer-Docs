---
uid: 1796981875884005
title: "Obsidian 插件：One-Click Vault Export"
tags: ["文件管理", "发布工具", "效率工具", "obsidian插件"]
description: "把一个文件夹或整个仓库导出成单个 DOCX 或可直接打印的 HTML 文件。反向链接会变成可用的内部链接，图片也会嵌入其中，无需 Pandoc 或 LaTeX。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：One-Click Vault Export

> [!Note] 插件名片
> - 插件名称：One-Click Vault Export
> - 插件作者：raiderj77
> - 插件说明：把一个文件夹或整个仓库导出成单个 DOCX 或可直接打印的 HTML 文件。反向链接会变成可用的内部链接，图片也会嵌入其中，无需 Pandoc 或 LaTeX。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '发布工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/raiderj77/one-click-vault-export)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?one-click-vault-export)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/raiderj77/one-click-vault-export/master/README.md)



## 概述

One-Click Vault Export 旨在解决 Obsidian 笔记库难以直接转换为通用文档格式的痛点。它允许用户将选定文件夹或整个库一键导出为单一的 DOCX 或 HTML 文件，全程无需安装 Pandoc、LaTeX 或任何外部命令行工具。核心功能在于保持笔记间的关联性，将双向链接转化为文档内有效的内部跳转链接，并自动嵌入图片，确保导出后的文档结构完整、阅读体验连贯。

典型场景包括整理个人知识库或项目文档。例如，当你完成一个为期数月的写作项目，需要将分散在数十个笔记中的章节合并为一份 Word 文档发送给编辑时，该插件能按文件夹顺序自动汇编，保留标题层级和代码块。另一个场景是制作离线参考手册，通过导出为 HTML 并打印成 PDF，你可以获得一份无需联网、图片内嵌的自包含文件，方便在任意设备上离线查阅。

相比同类工具，其最大特色在于“无依赖”与“预检机制”。它不依赖外部引擎，避免了复杂的配置过程。更独特的是，导出前会扫描并列出将被跳过的非 Markdown 文件、缺失的图片及无效链接，让用户在生成文件前知晓潜在问题，而非静默失败。这种透明性确保了导出结果的可靠性，同时支持 DOCX 中的书签跳转和 HTML 中的页面内锚点定位。

使用前需注意，该插件不直接生成 PDF，需通过 HTML 打印实现；且对 Callout、Dataview 查询等高级语法支持有限，仅保留原始文本。此外，WebP 和 AVIF 图片在 DOCX 中仅显示为占位符。因此，如果你的笔记库重度依赖动态查询插件或需要像素级完美的排版，此插件可能无法满足需求；它更适合结构清晰、以标准 Markdown 为主的静态文档归档与分享。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


