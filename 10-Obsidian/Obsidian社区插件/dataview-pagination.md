---
uid: 1796981849061000
title: "Obsidian 插件：Dataview Pagination"
tags: ["表格", "数据处理", "界面优化", "obsidian插件"]
description: "为 Dataview 的表格和列表添加分页功能。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Dataview Pagination

> [!Note] 插件名片
> - 插件名称：Dataview Pagination
> - 插件作者：Michael Naumov
> - 插件说明：为 Dataview 的表格和列表添加分页功能。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['表格', '数据处理', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mnaoumov/obsidian-dataview-pagination)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?dataview-pagination)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mnaoumov/obsidian-dataview-pagination/master/README.md)



## 概述

Dataview Pagination 专为解决 Dataview 查询结果过多导致的渲染卡顿与阅读困难问题而设计。它为核心功能添加了分页机制，让原本一次性渲染数千行的表格或列表变为逐页显示。无论是 DQL 语法生成的 TABLE 和 LIST，还是通过代码块创建的 dv.table 和 dv.list，该插件都能自动接管，提供包含首页、上一页、页码、下一页、末页、每页数量选择器、跳转输入框及总计数在内的完整导航控件，确保大型数据集在保持快速响应的同时依然清晰易读。

在实际使用中，如果你维护着一个包含数百条电影记录或项目任务的数据库，直接打开查询页面往往会因为加载大量 DOM 元素而变得迟缓。启用该插件后，你可以设定每页显示 10 条或 25 条记录，通过点击页码快速定位到特定区间。例如，在浏览一个 120 行的表格时，你可以轻松从第 1 页跳转到第 12 页，或者通过“上一页”按钮逐步回溯，这种体验对于需要频繁查阅长列表的用户来说至关重要。

相比其他同类工具，Dataview Pagination 的最大特色在于它无需重写现有查询即可生效，直接作用于现有的 Dataview 环境，而不同于需要迁移到 Bases 或 Datacore 等替代方案的插件。此外，它具备智能的状态保持能力，当笔记内容更新导致视图刷新时，插件会记住你当前所在的页码，避免用户因数据变动而被迫跳回第一页。设置选项也较为灵活，允许用户自定义每页显示的行数列表，并选择将分页控件放置在视图上方、下方或同时显示，以适应不同的排版习惯。

需要注意的是，该插件仅对 TABLE 和 LIST 视图生效，TASK 和 CALENDAR 查询将保持原有行为，不会被分页。如果你的查询结果本身很短，或者你主要依赖日历视图和任务清单进行日常记录管理，此插件可能不会带来明显改变。此外，它依赖 Dataview 插件作为基础，若未安装或禁用 Dataview，分页功能将无法正常工作。对于追求极致性能且愿意重构数据架构的用户，可能需要评估是否转向内置分页功能的其他系统，但对于希望在不改变现有工作流前提下优化阅读体验的用户，这是一个轻量且高效的解决方案。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


