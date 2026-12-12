---
uid: 1796981886355007
title: "Obsidian 插件：SRP Citations"
tags: ["学术与科研", "文字处理", "效率工具", "obsidian插件"]
description: "让笔记中的引用可点击，并为表格、图片标题、文本框及交叉引用自动编号，适用于任意主题。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：SRP Citations

> [!Note] 插件名片
> - 插件名称：SRP Citations
> - 插件作者：saint0721
> - 插件说明：让笔记中的引用可点击，并为表格、图片标题、文本框及交叉引用自动编号，适用于任意主题。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['学术与科研', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/saint0721/srp-citations)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?srp-citations)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/saint0721/srp-citations/master/README.md)



## 概述

SRP Citations 旨在解决 Obsidian 笔记中学术引用与图表编号混乱的问题。它通过解析纯 Markdown 语法，自动为参考文献、表格、图片、假设框及公式生成连续的编号，并建立可点击的交叉引用。当你输入 `[3]` 或 `@tab:name` 时，插件会将其转换为带有链接颜色的编号，点击即可跳转至对应位置，悬停还能预览内容。这种机制让笔记结构清晰可见，确保每一处引用都能准确指向其来源，无需手动维护复杂的编号逻辑。

典型使用场景包括撰写由 AI 辅助生成的研究报告或学术笔记。例如，当 AI 起草了包含多个数据表格和文献引用的章节时，你可以快速检查每个表格是否都有编号标题，以及文中的 `@fig:name` 引用是否指向正确的图片。另一个场景是导出 PDF 论文，插件能确保在 Live Preview、阅读视图及 PDF 中，所有图表编号和参考文献列表保持一致，甚至支持将笔记一键转换为带有完整 BibTeX 引用的 LaTeX 文档，方便直接编译成学术论文。

相比同类插件，SRP Citations 的最大特色在于其对任意主题的兼容性。虽然它最初是为 Saint Red Paper 主题设计的，但能自动适配 Obsidian 默认或其他任何主题，利用系统颜色变量确保样式协调。此外，它提供了强大的参考文献校验功能，能自动比对笔记中的引用与 Zotero 或本地 .bib 文件，标记出缺失或信息不符的条目，极大提升了 AI 生成内容的可信度。对于韩语用户，它也能识别韩文术语，确保本地化体验。

使用前需注意，该插件要求用户遵循特定的 Markdown 格式约定，如使用 `{#name}` 定义标签，这可能需要一定的学习成本。它不适合那些不需要严格学术编号、仅用于个人日记或简单知识管理的用户。此外，虽然它能估算 PDF 页数，但该功能基于简化计算，实际分页可能因字体和布局差异而略有不同，因此不应将其作为精确排版工具的唯一依据。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


