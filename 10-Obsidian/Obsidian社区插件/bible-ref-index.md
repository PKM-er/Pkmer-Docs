---
uid: 1796981882664000
title: "Obsidian 插件：Scripture Index"
tags: ["文件管理", "模板与链接处理", "效率工具", "obsidian插件"]
description: "为文件夹内的所有圣经引用构建一个经文索引页，使用纯 Markdown 链接以兼容 mdBook。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Scripture Index

> [!Note] 插件名片
> - 插件名称：Scripture Index
> - 插件作者：Joseph Louthan
> - 插件说明：为文件夹内的所有圣经引用构建一个经文索引页，使用纯 Markdown 链接以兼容 mdBook。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/joelouthan/obsidian-bible-ref-index)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bible-ref-index)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/joelouthan/obsidian-bible-ref-index/master/README.md)



## 概述

Scripture Index 专为使用 mdBook 发布书籍的 Obsidian 用户设计，它会自动扫描指定文件夹内的所有笔记，提取其中的圣经经文引用，并生成一个按正典顺序排列的索引页面。该页面使用纯 Markdown 链接而非 Obsidian 内部的双链，确保生成的静态站点能直接兼容 mdBook 或其他静态网站生成器，无需额外转换即可发布。

典型场景是撰写神学书籍或圣经注释时，作者希望在书中提供一个便捷的“经文索引”，方便读者快速查找某段经文出现在哪些章节。例如，当你在多个笔记中引用了“罗马书 8:28”，插件会自动将其汇总到索引页，并链接回所有引用该经文的笔记页面。此外，它还能识别复杂的引用格式，如跨章节范围（Genesis 1:1–2:3）或列表式引用，确保索引的完整性。

相比其他索引插件，Scripture Index 的核心优势在于其针对 mdBook 生态的深度优化，生成的页面没有 Front Matter，完全符合静态站点构建器的要求。它还内置了“覆盖率报告”功能，能可视化展示书中引用了圣经哪些部分、哪些部分尚未涉及，帮助作者规划后续写作内容。此外，插件仅在内容变化时重写文件，避免在同步或 Git 提交时产生无意义的版本记录。

使用前需注意，该插件仅识别英文书卷名及新教 66 卷正典，不支持其他语言或正典体系。对于缩写引用，必须包含具体节数（如 `Is 3:16`），否则会被忽略。另外，索引为单页结构，若书籍引用经文极多（如超过数千条），生成的 Markdown 文件可能较大。如果你不使用 mdBook 发布，或需要非英文圣经索引，此插件可能不适用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


