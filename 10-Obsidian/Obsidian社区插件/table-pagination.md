---
uid: 1796981887089008
title: "Obsidian 插件：Table Pagination"
tags: ["表格", "界面优化", "效率工具", "obsidian插件"]
description: "在“阅读视图”和“实时预览”中，大 Markdown 表格会让页面变得臃肿，导致包含这些表格的笔记打开速度变慢。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Table Pagination

> [!Note] 插件名片
> - 插件名称：Table Pagination
> - 插件作者：Michael Naumov
> - 插件说明：在“阅读视图”和“实时预览”中，大 Markdown 表格会让页面变得臃肿，导致包含这些表格的笔记打开速度变慢。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['表格', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mnaoumov/obsidian-table-pagination)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?table-pagination)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mnaoumov/obsidian-table-pagination/master/README.md)



## 概述

Table Pagination 专为解决 Obsidian 中大型 Markdown 表格导致笔记打开缓慢的问题而设计。它会在阅读视图和实时预览中，自动将超过 200 行的表格分页显示，默认每页展示 50 行。通过截断未渲染的行，该插件将原本需要十几秒才能加载的数千行表格，优化至 2 秒内即可打开，显著提升阅读效率。

典型场景适用于处理数据密集型的笔记。例如，当你打开一份包含 5,000 行数据的年度销售报表时，插件会立即显示前 50 行及分页控件，而非让界面长时间卡顿。你可以使用底部的“下一页”、“末页”按钮或页码框快速跳转，也可以点击“显示全部”按钮一次性查看完整数据，无需手动滚动漫长的页面。

与同类插件相比，其核心优势在于无需任何配置即可自动生效，且能同时支持阅读视图和实时预览。不同于仅在阅读视图生效或需要逐个配置表格的插件，它在实时预览中也能替代原生的表格编辑器，提供流畅的分页体验。此外，它允许在笔记的 YAML 属性中单独覆盖设置，如调整特定笔记的分页大小或阈值，提供了灵活的个性化控制。

需要注意的是，该插件主要优化渲染性能，并不提供表格数据的排序、筛选或导出功能。如果你需要复杂的表格数据处理，可能需要结合其他插件。另外，在实时预览模式下，若需编辑表格，需点击“Edit table”按钮切换回原生编辑器，此时分页功能暂时失效，直到重新打开笔记。因此，它更适合以阅读和快速浏览为主，而非频繁编辑大型表格的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


