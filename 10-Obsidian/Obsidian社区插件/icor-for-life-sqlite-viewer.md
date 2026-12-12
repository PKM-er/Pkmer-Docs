---
uid: 1796981856789000
title: "Obsidian 插件：ICOR SQLite Viewer"
tags: ["数据处理", "图表与可视化", "数据分析", "效率工具", "obsidian插件"]
description: "以只读方式打开你仓库里的 SQLite 数据库：浏览数据表、运行自定义查询，还能查看基于你的数据生成的仪表盘。这是 ICOR for Life 套件的一部分。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ICOR SQLite Viewer

> [!Note] 插件名片
> - 插件名称：ICOR SQLite Viewer
> - 插件作者：Paperless Movement S.L.
> - 插件说明：以只读方式打开你仓库里的 SQLite 数据库：浏览数据表、运行自定义查询，还能查看基于你的数据生成的仪表盘。这是 ICOR for Life 套件的一部分。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['数据处理', '图表与可视化', '数据分析', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/myicor/icor-for-life-sqlite-viewer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?icor-for-life-sqlite-viewer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/myicor/icor-for-life-sqlite-viewer/master/README.md)



## 概述

ICOR SQLite Viewer 专为解决 Obsidian 中大量结构化数据无法直接阅读的问题而设计。它允许你以只读模式打开仓库内的 SQLite 数据库文件，无需导入或转换，即可直接浏览表格、执行自定义 SQL 查询，并将查询结果可视化为图表。其核心功能在于将数据查询能力直接嵌入笔记环境，让你无需将数据导出到外部工具，就能在 Obsidian 中直接获取数据洞察。

典型场景包括管理个人健康数据或业务分析记录。例如，当你将 Apple Health 导出的数据库文件放入仓库时，可以直接点击打开，快速浏览每日运动量或睡眠数据，并生成趋势图表。又如，对于包含数万行记录的参与日志，你可以编写 SQL 语句筛选特定时间段的数据，并保存为仪表盘，方便日后随时回顾关键指标，实现数据与笔记的无缝结合。

该插件的一大特色是跨设备的一致性与安全性。在桌面端，它利用系统 sqlite3 工具实现毫秒级响应，即使是多吉字节的数据库也能快速查询；在手机端，则通过同步缓存机制展示相同的仪表盘，确保即使数据库文件过大无法同步，你依然能查看核心数据。此外，它严格遵循只读设计，绝不修改原始数据，且完全不建立网络连接，确保数据隐私安全。

使用前需注意，该插件目前处于 Beta 阶段，功能可能会随更新调整，且最佳体验依赖于 ICOR for Life 文件夹结构。如果你没有使用 ICOR 套件，部分功能可能无法正常工作。另外，它仅支持查看和查询，不提供数据编辑或写入功能，因此不适合需要直接修改数据库内容的用户。对于仅需简单表格查看且无复杂查询需求的用户，其 SQL 和仪表盘功能可能略显冗余。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


