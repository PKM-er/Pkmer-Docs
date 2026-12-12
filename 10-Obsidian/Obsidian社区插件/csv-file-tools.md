---
uid: 1796981848539000
title: "Obsidian 插件：CSV File Tools"
tags: ["表格", "编辑工具", "数据处理", "文件管理", "obsidian插件"]
description: "在可搜索的表格中编辑本地 CSV 和 TSV 文件，并手动将更改保存到仓库。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：CSV File Tools

> [!Note] 插件名片
> - 插件名称：CSV File Tools
> - 插件作者：Shipit Software
> - 插件说明：在可搜索的表格中编辑本地 CSV 和 TSV 文件，并手动将更改保存到仓库。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['表格', '编辑工具', '数据处理', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/shipit-software/csv-file-tools-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?csv-file-tools)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/shipit-software/csv-file-tools-obsidian/master/README.md)



## 概述

CSV File Tools 允许用户在 Obsidian 库中直接打开并编辑本地 CSV 或 TSV 文件。它将这些纯文本数据转换为可搜索的表格视图，让用户能够直观地查看和修改内容。所有处理均在本地进行，无需连接网络或注册账号，确保数据隐私安全。编辑完成后，通过明确选择“保存更改”，即可将修改写回原文件，实现从文本到结构化数据的无缝管理。

典型使用场景包括整理从其他软件导出的数据记录，或维护包含大量文本信息的表格。例如，当你有一张包含数百行客户联系信息的 CSV 文件时，可以将其打开，利用搜索功能快速定位特定客户，直接修改电话号码或备注，然后保存。另一个例子是处理带有制表符分隔的日志数据，插件能自动识别格式，让你在不离开笔记软件的情况下完成数据清洗和校对。

相比其他仅支持 Markdown 表格的插件，CSV File Tools 专注于标准 CSV/TSV 格式，支持 UTF-8 编码，并保留了文件原有的 BOM 和换行符习惯。它在保存时会自动重新生成必要的引号，确保数据格式合规。此外，如果文件在编辑期间被外部程序修改，插件会阻止覆盖并展示恢复文本，防止数据丢失。这种对文件完整性的细致保护，使其成为处理严肃数据文件的可靠工具。

使用前需注意，该插件仅支持桌面端，且文件限制在 5 MiB、5 万单元格及 200 列以内。未保存的草稿仅存在于内存中，关闭插件或 Obsidian 前务必保存，否则修改将丢失。它不适合处理超大型数据集或需要复杂公式计算的场景，也不适用于移动端用户。如果你的需求是实时同步云端数据或进行高级统计分析，此插件可能无法满足要求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


