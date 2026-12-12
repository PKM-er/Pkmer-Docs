---
uid: 1796981848568000
title: "Obsidian 插件：CSV Workbench"
tags: ["表格", "编辑工具", "数据处理", "效率工具", "obsidian插件"]
description: "在标签页中编辑 CSV 和 TSV 文件，支持实时预览、行列调整、自动保存以及冲突恢复。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：CSV Workbench

> [!Note] 插件名片
> - 插件名称：CSV Workbench
> - 插件作者：leifwebber
> - 插件说明：在标签页中编辑 CSV 和 TSV 文件，支持实时预览、行列调整、自动保存以及冲突恢复。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['表格', '编辑工具', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/leifwebber/digital-tutor-csv-editor)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?digital-tutor-csv-editor)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/leifwebber/digital-tutor-csv-editor/master/README.md)



## 概述

CSV Workbench 允许在 Obsidian 标签页中直接编辑 CSV 和 TSV 文件，提供表格视图与源码实时预览两种模式。它支持单元格就地编辑、自动保存以及冲突恢复机制，界面采用简体中文，让数据管理无需切换外部软件。

典型场景包括快速整理从其他系统导出的数据表，或在笔记中嵌入动态更新的数据记录。例如，你可以直接粘贴制表符分隔的文本块以批量填充多个单元格，或者通过搜索功能过滤特定行，而不会删除原始数据。这种设计适合需要频繁查看和微调结构化数据的用户。

相比同类插件，其特色在于精细的尺寸控制与隐私保护。你可以拖动边缘或输入像素值来精确调整行高列宽，且这些显示偏好不会修改原始 CSV 文件。此外，插件完全离线运行，无网络请求或遥测，并在检测到外部程序修改文件时暂停保存，提供保留本地编辑的选项，确保数据安全。

使用前需注意，超过 500 列的文件必须使用源码编辑模式，且移动端行为尚未验证。该插件不适合需要复杂公式计算或大型数据库管理的场景，因为它将电子表格公式视为纯文本，且主要服务于轻量级的本地文件编辑需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


