---
uid: 1796981877285006
title: "Obsidian 插件：pfpdf Export"
tags: ["图片与PDF", "文件管理", "效率工具", "obsidian插件"]
description: "用 pfpdf 将笔记导出为印刷级 PDF，支持嵌入和远程图片。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：pfpdf Export

> [!Note] 插件名片
> - 插件名称：pfpdf Export
> - 插件作者：umiyosh
> - 插件说明：用 pfpdf 将笔记导出为印刷级 PDF，支持嵌入和远程图片。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/umiyosh/obsidian-pfpdf-export)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pfpdf-export)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/umiyosh/obsidian-pfpdf-export/master/README.md)



## 概述

pfpdf Export 将 Obsidian 笔记转换为排版精美的 PDF 文档。它基于 pfpdf 引擎，能够自动生成封面和目录，并支持嵌入本地及网络图片。无论是设定了尺寸的本地图片、HTML 标签引用的图像，还是直接引用的互联网资源，都能被正确渲染并包含在最终文件中，确保导出内容的完整性与视觉一致性。

典型场景包括制作正式报告或电子书。例如，你可以撰写一份季度总结，在笔记头部通过 Front Matter 指定标题、作者及模板，插件会自动生成带封面的专业文档；或者整理技术手册，利用其目录生成功能快速构建导航结构。对于包含大量截图或远程图表的笔记，该插件能确保这些视觉元素在 PDF 中清晰可见，无需手动截图或调整格式。

相比依赖浏览器打印或简单 Markdown 转换的工具，该插件的核心优势在于对复杂排版的支持。它能处理 Obsidian 特有的嵌入语法，如将 Excalidraw 绘图自动转换为图像，并将 Callout 转换为彩色框。此外，它支持通过 Front Matter 精细控制模板、页面大小及语言等参数，实现了从笔记到出版级文档的平滑过渡，适合对文档外观有较高要求的用户。

使用前需注意，该插件仅支持 Windows、macOS 和 Linux 桌面版，移动端不可用。你需要自行安装 Node.js 22.12+ 及 pfpdf 0.3.0，首次导出时会自动下载数百 MB 的 Chromium 内核，耗时较长。此外，Dataview 等插件生成的动态内容无法被渲染，仅会显示原始代码；HEIC 或 TIFF 格式图片需先转换为 PNG 或 JPEG。若你的需求是快速分享纯文本，或依赖移动端操作，此插件可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


