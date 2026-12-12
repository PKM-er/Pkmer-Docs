---
uid: 1796981879011001
title: "Obsidian 插件：Print-Ready PDF Export"
tags: ["图片与PDF", "样式与美化", "文件管理", "obsidian插件"]
description: "支持将笔记导出为 PDF，提供“打印优化”和“保留格式”两种模式，并支持控制分页及全面自定义版面布局。 - 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Print-Ready PDF Export

> [!Note] 插件名片
> - 插件名称：Print-Ready PDF Export
> - 插件作者：James Husted
> - 插件说明：支持将笔记导出为 PDF，提供“打印优化”和“保留格式”两种模式，并支持控制分页及全面自定义版面布局。 - 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图片与PDF', '样式与美化', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hustedev/obsidian-print-ready-pdf)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?print-ready-pdf)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hustedev/obsidian-print-ready-pdf/master/README.md)



## 概述

Print-Ready PDF Export 旨在解决 Obsidian 笔记导出 PDF 时排版混乱或格式丢失的痛点。它提供“打印优化”和“格式保留”两种核心模式：前者输出黑白简洁、适合打印的文档，后者则完整保留标题层级、高亮及代码块等 Obsidian 原生样式。插件支持精细控制页面大小、边距、页码样式，并允许通过特定标记强制分页，确保长文档的版式符合预期。

典型场景包括将学习笔记整理为正式讲义，或导出带有复杂图表的技术文档。例如，你可以使用“打印优化”模式生成一份黑白清晰、无干扰元素的会议记录；或者利用“格式保留”模式，将包含彩色 Callout 和代码高亮的教程笔记导出为 PDF，以便在离线环境下阅读时仍能保持原有的视觉结构。

相比同类插件，其特色在于对细节的极致掌控。它支持将 Mermaid 图表、SVG图片及公式以矢量图形嵌入，保证缩放不失真。代码块具备智能缩放功能，能自动调整字号以适配页面宽度，避免不必要的换行。此外，插件内置 MathJax，能高质量渲染数学公式，且导出过程完全本地化，不上传任何笔记内容，隐私安全性高。

使用前需注意，该插件目前仅支持 Windows、macOS 和 Linux 桌面端，移动端暂不可用。内置字体仅覆盖西文，若笔记包含中文、日文等非拉丁字符，必须手动在设置中添加对应的字体文件，否则字符会显示为问号。此外，对于极长的笔记，生成 PDF 时主线程会短暂阻塞，导致 Obsidian 界面卡顿几秒。若你的需求是快速分享或仅用于屏幕阅读，而非正式打印或归档，此插件可能略显沉重。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


