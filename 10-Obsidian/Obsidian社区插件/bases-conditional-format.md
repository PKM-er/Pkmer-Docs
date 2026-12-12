---
uid: 1796981845402000
title: "Obsidian 插件：Bases Conditional Format"
tags: ["表格", "样式与美化", "图表与可视化", "obsidian插件"]
description: "为 Bases 表格和卡片添加条件格式、彩色徽章、行高亮以及内联进度条。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Bases Conditional Format

> [!Note] 插件名片
> - 插件名称：Bases Conditional Format
> - 插件作者：chilipeppers
> - 插件说明：为 Bases 表格和卡片添加条件格式、彩色徽章、行高亮以及内联进度条。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['表格', '样式与美化', '图表与可视化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/chi-li-peppers/obsidian-bases-conditional-format)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bases-conditional-format)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/chi-li-peppers/obsidian-bases-conditional-format/master/README.md)



## 概述

Bases Conditional Format 专为 Obsidian Bases 表格设计，引入电子表格风格的视觉增强功能。它允许用户根据单元格内容自动应用五种视觉样式，包括彩色胶囊徽章、单元格填充、文字变色、整行或卡片高亮，以及内嵌进度条。通过直观的可视化规则构建器，你可以轻松设置条件，如数值比较、文本包含、正则匹配或日期状态，让数据呈现更直观，无需手动修改笔记内容。

假设你正在管理一个项目任务看板，可以将状态为“进行中”的任务行高亮为蓝色，将“已完成”的任务标记为绿色徽章，以便快速区分进度。或者在追踪个人财务时，利用智能数值解析功能，当支出超过特定阈值时自动显示红色警告，或者用进度条直观展示预算消耗比例。这些视觉线索能极大提升扫描效率，帮助你在复杂数据中迅速捕捉关键信息。

与同类插件相比，该工具的核心优势在于其非破坏性设计。它仅通过纯 CSS 类和变量实现效果，绝不修改笔记原始文本，确保你在 Bases 中正常编辑数据时不会受到干扰。此外，它内置了多种一键预设，如广告成本阈值、任务状态徽章和逾期日期提醒，并支持 JSON 格式的规则导入导出，方便在多个库或团队间共享配置。其颜色方案完全适配 Obsidian 的语义变量，在浅色和深色主题下均能保持美观一致。

需要注意的是，该插件主要服务于 Bases 视图，虽然也支持部分 Markdown 和 Dataview 表格，但并非通用表格美化方案。如果你需要复杂的图表生成或数据聚合计算，它可能无法满足需求，因为它专注于视觉格式化而非数据处理。另外，所有规则均本地存储，不进行任何网络请求，适合注重隐私的用户，但如果你依赖云端同步规则集，需手动处理 JSON 文件的同步。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


