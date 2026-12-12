---
uid: 1796981848546000
title: "Obsidian 插件：CSV Importer"
tags: ["数据处理", "文件管理", "效率工具", "obsidian插件"]
description: "把 CSV 文件变成“一行一笔记”，并带上类型化属性，这样 Bases 就能直接求和和筛选了。CSV 更新后也能安全地重新导入：你之前的修改都会保留。自带表格视图、预览和撤销功能。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：CSV Importer

> [!Note] 插件名片
> - 插件名称：CSV Importer
> - 插件作者：Luis Mendez
> - 插件说明：把 CSV 文件变成“一行一笔记”，并带上类型化属性，这样 Bases 就能直接求和和筛选了。CSV 更新后也能安全地重新导入：你之前的修改都会保留。自带表格视图、预览和撤销功能。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['数据处理', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/luis85/obsidian-csv-importer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?csv-importer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/luis85/obsidian-csv-importer/master/README.md)



## 概述

CSV Importer 将 CSV 文件中的每一行数据转化为独立的 Obsidian 笔记，并自动赋予属性正确的数据类型。它解决了原始文本数据无法被 Bases 或 Dataview 直接进行求和、过滤或排序的痛点，确保数值、日期和布尔值以标准格式写入 YAML，让数据在笔记库中真正“可计算”。

典型场景如处理工时表或财务记录。例如，将包含日期、角色和时长的 CSV 导入后，Bases 能直接对“时长”列求和；若后续在 Obsidian 中手动添加了“已结算”复选框属性，当源 CSV 更新并重新导入时，这些手动编辑的属性会被保留，仅更新来自 CSV 的数据字段，实现了数据同步与人工标注的共存。

相比同类插件，其核心特色在于对欧洲格式数据的原生支持，能自动识别分号分隔符、小数逗号、Windows-1252 编码及 DD.MM.YYYY 日期格式。此外，它提供可视化的类型检测与预览功能，允许用户在导入前修正列类型，并支持通过组合键（如日期+角色）精确匹配笔记，避免重复创建。

使用前需注意，该插件主要面向结构化数据管理，不适合处理非结构化长文本。若 CSV 数据缺乏唯一标识列，重新导入时可能依赖文件名匹配，建议确保数据有唯一键或手动设置匹配规则。另外，插件未通过官方人工审核，且列表类型需手动指定，不会自动推断。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


