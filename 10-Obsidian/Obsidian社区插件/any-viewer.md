---
uid: 1796981844435000
title: "Obsidian 插件：Any Viewer"
tags: ["文件管理", "图片与PDF", "效率工具", "界面优化", "obsidian插件"]
description: "在笔记中插入并预览任意文件类型（Word、Excel、PowerPoint、HTML），若无法预览则自动回退为文件卡片。 - 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Any Viewer

> [!Note] 插件名片
> - 插件名称：Any Viewer
> - 插件作者：tingke
> - 插件说明：在笔记中插入并预览任意文件类型（Word、Excel、PowerPoint、HTML），若无法预览则自动回退为文件卡片。 - 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['文件管理', '图片与PDF', '效率工具', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tingke/obsidian-any-viewer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?any-viewer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tingke/obsidian-any-viewer/master/README.md)



## 概述

Any Viewer 允许在 Obsidian 笔记中直接插入并预览 Word、Excel、PowerPoint及 HTML 等常见办公文件。它无需打开外部软件，即可在笔记内查看文档内容、表格数据或幻灯片页面。对于插件不支持的文件格式，它会自动生成文件卡片，点击即可调用系统默认应用打开，实现了“所见即所得”的文件管理体验。

典型场景包括在会议记录中嵌入 Excel 预算表，或引用 PPT 中的特定幻灯片进行批注。例如，你可以使用 `![[deck.pptx#page=3]]` 仅展示第三页幻灯片，或用 `![[book.xlsx#A1:D10]]` 截取特定单元格范围。这种片段引用方式让笔记内容更聚焦，避免了展示整个大文件带来的视觉干扰。

相比其他预览插件，Any Viewer 的特色在于对文档内部结构的精细控制。它支持在 Word 文档中显示大纲树并点击跳转，在 Excel 中记忆上次阅读的工作表和位置。此外，HTML 文件支持在渲染视图和源码视图间切换，还能通过 ID 提取页面中的单个元素进行展示，这种灵活性在处理复杂文档时非常实用。

需要注意的是，该插件主要服务于非原生格式的文件预览，图片、PDF 和 Markdown 等 Obsidian 原生支持的文件仍由主程序处理。如果你需要编辑文件内容，或依赖移动端对 Excel 复杂样式的完整渲染（移动端会降级为无样式表格），此插件可能无法满足需求。此外，插件未通过官方人工审核，建议先备份数据再启用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


