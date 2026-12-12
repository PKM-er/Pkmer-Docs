---
uid: 1796981845496005
title: "Obsidian 插件：Batch Office Export"
tags: ["效率工具", "数据处理", "图表与可视化", "文件管理", "文字处理", "obsidian插件"]
description: "批量将笔记转换为 Word (.docx) 和 Excel (.xlsx) 格式，Mermaid 图表会以图片形式嵌入。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Batch Office Export

> [!Note] 插件名片
> - 插件名称：Batch Office Export
> - 插件作者：rakko1133
> - 插件说明：批量将笔记转换为 Word (.docx) 和 Excel (.xlsx) 格式，Mermaid 图表会以图片形式嵌入。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['效率工具', '数据处理', '图表与可视化', '文件管理', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/rakko1133/obsidian-md-to-office)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?batch-office-export)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/rakko1133/obsidian-md-to-office/master/README.md)



## 概述

Batch Office Export 旨在解决 Obsidian 笔记向办公格式迁移的痛点，支持将 Markdown 笔记批量转换为 Word、Excel 和 PDF 文件。它不仅能处理单篇笔记，还能一次性转换整个文件夹或库，并保留标题、列表、表格、代码块、数学公式及 Dataview 查询结果等复杂元素。此外，插件可将 Mermaid 图表自动渲染为 SVG 或 PNG 图片，确保在 Office 软件中正常显示，无需额外处理。

典型场景包括将系列教程笔记合并为带封面和目录的 Word 文档，或整理项目任务清单。例如，你可以将多个相关笔记按文件名顺序合并，生成一份结构清晰的 Word 报告；或者利用 Excel 功能，将库中所有笔记的任务状态、Frontmatter 元数据及 Dataview 表格汇总到一个工作簿中，便于后续统计与管理，实现从个人知识管理到办公协作的无缝衔接。

相比同类插件，其特色在于深度的格式保真与灵活的合并能力。Word 和 PDF 输出支持自定义封面、目录及页眉页脚，PDF 效果贴近 Obsidian 阅读视图，且支持跨文件链接。Excel 导出不仅限于表格，还能生成笔记大纲或全库任务摘要。插件完全离线运行，不上传数据，且支持通过 Glob 模式精确控制转换范围，适合对数据隐私和输出质量有较高要求的用户。

使用前需注意，该插件仅支持 Windows、macOS 和 Linux 桌面端，移动端不可用。若笔记包含外部链接图片，需手动开启下载选项才能嵌入 Word，否则仅保留链接。Dataview 块转换依赖已安装的 Dataview 插件，且会执行其中的 JavaScript 代码。PDF 目录暂无页码，跨 PDF 链接仅指向首页。不适合需要移动端实时同步或依赖复杂交互式图表的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


