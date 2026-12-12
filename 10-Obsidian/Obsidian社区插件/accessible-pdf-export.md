---
uid: 1796981843421002
title: "Obsidian 插件：Accessible PDF Export"
tags: ["图片与PDF", "文件管理", "效率工具", "obsidian插件"]
description: "将笔记导出为符合 PDF/UA-1 标准的带标签 PDF，让屏幕阅读器能准确识别标题、列表、表格、链接和图片描述。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Accessible PDF Export

> [!Note] 插件名片
> - 插件名称：Accessible PDF Export
> - 插件作者：CyberNative AI LLC
> - 插件说明：将笔记导出为符合 PDF/UA-1 标准的带标签 PDF，让屏幕阅读器能准确识别标题、列表、表格、链接和图片描述。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/cybernative-ai/accessible-pdf-export)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?accessible-pdf-export)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/cybernative-ai/accessible-pdf-export/master/README.md)



## 概述

Accessible PDF Export 旨在解决 Obsidian 内置导出功能生成的 PDF 缺乏结构标签的问题。它保留笔记原有的渲染样式，同时添加符合 PDF/UA-1 标准的文档结构，确保屏幕阅读器能正确识别标题、列表、表格、链接及图片描述。这意味着导出的文件不仅视觉上与笔记一致，在无障碍访问层面也具备完整的语义信息，能让视障用户顺畅地按逻辑顺序阅读内容。

典型场景包括将技术文档或学习笔记分享给需要辅助技术的同事，或为公开博客文章生成符合无障碍标准的存档。例如，当你撰写一篇包含复杂表格和代码块的教程时，使用此插件导出后，屏幕阅读器能准确读出表头与对应数据的关系，而不是像普通 PDF 那样只读出混乱的文本流。此外，对于需要满足机构无障碍合规要求的文档，它能直接通过 veraPDF 等工具的严格检查。

相比同类工具，该插件的核心优势在于其生成的 PDF 能稳定通过 PDF/UA-1 合规性测试，而 Obsidian 原生导出往往无法通过。它特别处理了文档语言、标题层级和装饰性元素的标记，确保屏幕阅读器跳过无关的边框或背景色。此外，它支持在笔记属性中单独设置语言代码，方便多语言笔记的精准朗读，且无需依赖外部服务器，所有处理均在本地完成，保护隐私。

使用前需注意，该插件目前仅支持桌面端，且每次只能导出单篇笔记，不支持批量操作。它不检查内容的语义正确性，例如图片描述是否准确仍需用户自行负责。如果你的笔记包含复杂的数学公式、Mermaid 图表或大量嵌入网页内容，导出效果可能未经验证或存在加载外部资源的风险。此外，深色主题可能导致 PDF 对比度不足，建议导出前确认主题颜色设置。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


