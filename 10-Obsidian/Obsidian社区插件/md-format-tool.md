---
uid: 1796981864214005
title: "Obsidian 插件：Markdown Format Tool"
tags: ["文字处理", "编辑工具", "效率工具", "obsidian插件"]
description: "粘贴内容时自动修复 LaTeX 格式，并可在 Markdown 笔记中查看修复详情。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Markdown Format Tool

> [!Note] 插件名片
> - 插件名称：Markdown Format Tool
> - 插件作者：Ricey
> - 插件说明：粘贴内容时自动修复 LaTeX 格式，并可在 Markdown 笔记中查看修复详情。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文字处理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zgrx/md-format-tool)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?md-format-tool)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zgrx/md-format-tool/master/README.md)



## 概述

Markdown Format Tool 旨在解决从外部来源粘贴内容到 Obsidian 时，LaTeX 数学公式格式错乱的问题。其核心功能是在你执行粘贴操作时，自动识别并修复可识别的数学格式，将其转换为 Obsidian 能正确渲染的标准 Markdown 语法。此外，它还提供命令面板选项，允许你在插入前审查修复结果，或针对当前选区及笔记内容进行批量格式检查与修正，确保数学表达式的准确性。

典型使用场景包括从网页或文档中复制包含复杂公式的内容。例如，当你粘贴一行含有 `\(x=\pm1\)` 的文本时，插件会自动将其转换为 `$x=\pm1$`，从而在笔记中正确显示为方程。另一个场景是处理从 Word 或 PDF 复制的富文本，插件能从 HTML 中恢复 LaTeX 源码，避免公式变成乱码或纯文本，让你无需手动逐个调整分隔符。

相比同类插件，该工具的特色在于“粘贴即修复”的即时性与可控性。它不仅能自动处理明确的格式错误，还会通过命令面板标记出存在歧义的公式，让用户在插入前进行最终确认，防止误改。所有转换均在本地运行，无需上传数据，兼顾了隐私安全与处理效率。此外，它支持中英文命令标签，符合 Obsidian 的语言设置，对中文用户友好。

使用前需注意，从 HTML 恢复公式依赖剪贴板中包含特定的 LaTeX 标注属性，复杂嵌入内容支持有限。该插件主要服务于笔记内部的格式修复，若你需要将笔记导出为 Word 或微信格式，需配合其独立的 Web 应用使用，插件本身不具备直接导出功能。如果你不需要处理数学公式，或主要需求是纯文本排版，此插件可能并非必需。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


