---
uid: 1796981865084000
title: "Obsidian 插件：MD2PDF"
tags: ["图片与PDF", "文字处理", "样式与美化", "效率工具", "obsidian插件"]
description: "带实时预览的 Markdown 转 PDF：支持被全宽图片打断的栏式布局、带页码的目录、编号标题、封面页，以及保持不分离的图片块。这是 ShrekBytes 的 Advanced PDF Export 插件的分支版本，采用 GPL-3.0 协议。- 此插件未经 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：MD2PDF

> [!Note] 插件名片
> - 插件名称：MD2PDF
> - 插件作者：eggystudio
> - 插件说明：带实时预览的 Markdown 转 PDF：支持被全宽图片打断的栏式布局、带页码的目录、编号标题、封面页，以及保持不分离的图片块。这是 ShrekBytes 的 Advanced PDF Export 插件的分支版本，采用 GPL-3.0 协议。- 此插件未经 Obsidian 官方团队人工审核。
> - 插件分类：['图片与PDF', '文字处理', '样式与美化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/eggystudio/MD2PDF)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?md-pdf)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/eggystudio/MD2PDF/master/README.md)



## 概述

MD2PDF 将 Markdown 笔记转化为排版精美的分页 PDF，核心在于自主控制页面布局而非依赖浏览器打印样式。它精确掌握每个内容块的位置，自动为标题编号、生成带页码的目录，并支持多栏排版。当遇到全宽图片时，插件能智能调整文本流，确保图片横跨两栏且文本在图片下方无缝衔接，同时保持图片、标题和说明文字在同一页，避免内容被强行切断。

典型场景包括撰写学术论文或正式报告。例如，你可以用双栏布局呈现正文，插入一张全宽图表展示数据，插件会自动平衡两栏文本高度，让图表完整显示在中间，下方继续排版。另一个场景是制作带有封面页的文档，通过 Frontmatter 指定封面模板，插件会生成独立的封面，后续内容从新的一页开始，且目录中的页码准确对应实际位置。

相比同类插件，MD2PDF 的最大特色是“所见即所得”的实时预览面板。左侧显示原始 Markdown，中间实时渲染 PDF 页面，右侧调整设置，无需反复导出查看效果。此外，它支持通过简单的 Markdown 语法（如 `///` 分页、`|100%` 图片宽度）控制排版细节，且笔记本身保持纯 Markdown 格式，兼容性好。

使用前需注意，该插件界面及 PDF 内的固定文本（如目录标题、封面模板）仅支持英语和德语，设置页面始终为英语。如果你需要完全自定义的复杂 CSS 样式，或者希望界面完全本地化为中文，此插件可能无法满足需求。它更适合追求标准化、专业排版效果，且能接受英德双语界面元素的文档输出场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


