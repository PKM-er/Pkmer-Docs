---
uid: 1796981891974000
title: "Obsidian 插件：Typeset.page"
tags: ["图片与PDF", "文字处理", "样式与美化", "表格", "obsidian插件"]
description: "将 Markdown 笔记导出为 Word (.docx) 和 PDF，支持专业排版：封面、目录、表格、公式和图表。无需安装 Pandoc。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Typeset.page

> [!Note] 插件名片
> - 插件名称：Typeset.page
> - 插件作者：Fe Ruiz
> - 插件说明：将 Markdown 笔记导出为 Word (.docx) 和 PDF，支持专业排版：封面、目录、表格、公式和图表。无需安装 Pandoc。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图片与PDF', '文字处理', '样式与美化', '表格', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/feruiz/obsidian-typeset.page)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?typeset-page)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/feruiz/obsidian-typeset.page/master/README.md)



## 概述

Typeset.page 是一款专为 Obsidian 用户设计的文档导出插件，旨在将 Markdown 笔记转化为排版精美的 Word (.docx) 和 PDF 文件。它无需安装 Pandoc 等复杂依赖，直接处理标题、表格、代码块、LaTeX 公式及 Mermaid 图表，并自动修正引号、破折号等常见排版瑕疵。导出过程中，笔记内容保持原样，仅生成独立的文档文件，确保源文件不被意外修改。

该插件特别适合需要生成正式报告或出版物的场景。例如，你可以为笔记添加 `cover: true` 属性，自动生成包含 Logo、标题和日期的专业封面页，并支持设置“机密”标识；或者启用 `toc: true` 生成带页码的目录，在 Word 中可直接更新，在 PDF 中则支持点击跳转。此外，表格会根据内容自动对齐，如数字列右对齐，合计行自动加粗并添加上边框，无需手动调整格式。

相比同类工具，Typeset.page 的核心优势在于其“智能排版”与“云端构建”的结合。它不仅能处理复杂的数学公式和图表，还能从 Logo 颜色自动提取文档强调色，保持视觉统一。其表格智能识别功能（如自动识别 Total 行）和可选的大数字缩写功能（如将 $24,350,000,000 显示为 $24.4B），极大地减少了手动格式化工作。同时，它支持从网络下载图片嵌入文档，并严格限制图片总量以防止文件过大。

使用前需注意，该插件依赖互联网连接，导出时需将笔记文本及嵌入图片发送至 Typeset.page API 进行处理，因此不适合处理包含高度敏感或绝密信息的笔记。服务器仅在内存中处理数据，不存储内容，但会记录少量技术元数据（如转换耗时）90 天。此外，每篇笔记的图片总大小限制约为 2MB，若超出将停止导出并提示。对于完全离线环境或涉及极高隐私级别的数据处理需求，此插件可能不适用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


