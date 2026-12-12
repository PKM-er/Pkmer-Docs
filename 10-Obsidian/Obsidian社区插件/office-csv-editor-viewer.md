---
uid: 1796981861424000
title: "Obsidian 插件：LibreOffice-CSV-Editor-Viewer"
tags: ["表格", "编辑工具", "文字处理", "第三方工具集成", "obsidian插件"]
description: "查看和编辑 CSV 文件、LibreOffice 电子表格（.ods）以及 Writer 文档（.odt）。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：LibreOffice-CSV-Editor-Viewer

> [!Note] 插件名片
> - 插件名称：LibreOffice-CSV-Editor-Viewer
> - 插件作者：valerian-arch
> - 插件说明：查看和编辑 CSV 文件、LibreOffice 电子表格（.ods）以及 Writer 文档（.odt）。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['表格', '编辑工具', '文字处理', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/valerian-arch/LibreOffice-CSV-Editor-Viewer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?office-csv-editor-viewer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/valerian-arch/LibreOffice-CSV-Editor-Viewer/master/README.md)



## 概述

LibreOffice-CSV-Editor-Viewer 允许你在 Obsidian 库内直接查看和编辑 CSV、TSV 文件，以及 LibreOffice 的电子表格（.ods）和文字处理文档（.odt）。它无需切换窗口，即可处理包含复杂格式、公式和跨工作表引用的数据，并支持将内容以 Markdown 表格形式嵌入笔记，实现数据与文档的无缝整合。

典型场景包括管理个人预算或项目清单。你可以直接在 .ods 文件中修改数值，插件会自动保留原有的公式和格式，仅重写变更的单元格。若需分享数据，可复制选中区域为 Markdown 表格插入笔记，或在阅读视图中通过代码块实时预览特定范围的表格内容，保持笔记与数据的同步更新。

相比其他插件，该工具在保持文件完整性方面表现突出，例如仅重写修改过的单元格以保留公式，且提供专用的“文件内搜索”功能，能深入解析 .ods 和 .odt 内部文本。此外，它具备严格的安全机制，所有操作均在本地完成，不发起任何网络请求，并防止恶意文档通过样式注入外部内容，确保数据隐私。

需注意该插件目前仅支持桌面端，且处于早期发布阶段。它不支持 Microsoft Office 格式，且无法计算输入的公式（仅作为文本保存）。若文档包含复杂公式，增删行列可能导致引用错误。此外，未保存的更改在重启 Obsidian 时会丢失，因此建议养成手动保存习惯。它不适合需要在线协作或自动计算公式的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


