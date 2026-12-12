---
uid: 1796981852313012
title: "Obsidian 插件：Finances Pipeline"
tags: ["图表与可视化", "数据处理", "效率工具", "obsidian插件"]
description: "可视化四阶段月度支出流水线（收入 → 固定支出 → 半固定支出 → 剩余金额），底层由 finances/YYYY/MM 目录下的 Markdown 文件支撑。 - 本插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Finances Pipeline

> [!Note] 插件名片
> - 插件名称：Finances Pipeline
> - 插件作者：Lennart Friebel
> - 插件说明：可视化四阶段月度支出流水线（收入 → 固定支出 → 半固定支出 → 剩余金额），底层由 finances/YYYY/MM 目录下的 Markdown 文件支撑。 - 本插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/yaloalo/obsidian_finances)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?finances-pipeline)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/yaloalo/obsidian_finances/master/README.md)



## 概述

Finances Pipeline 将月度现金流管理转化为直观的视觉化流程，核心在于将财务数据拆解为收入、固定支出、半固定支出及剩余资金四个阶段。它摒弃了复杂的电子表格，直接以 Markdown 文件作为数据库后端，在 `finances/YYYY/MM` 目录下生成人类可读的月度概览与支出明细。这种设计让记账不再只是冰冷的数字录入，而是通过可视化的进度环和阶段划分，帮助用户清晰掌握每一笔资金的流向与结余状态。

典型场景适用于需要按月复盘收支的个人或合租者。例如，在合租情况下，插件内置的计算器可自动处理房租的五五分成，准确计算个人固定支出；对于订阅服务、餐饮等半固定开销，用户可通过色彩轮直观看到预算消耗比例，若某类支出超标，外圈红色边框会立即警示。此外，支持直接录入未分类的零星支出，无需预先设定复杂科目，适合追求灵活性的记账习惯。

相比传统记账插件，其最大特色在于“管道式”的视觉呈现与移动端优化的交互模式。在手机端，默认启用“快速与剩余”视图，通过单列堆叠和一键点击分类标签，实现极速录入与余额查看；而在桌面端，则提供四列并排的完整管道视图，便于宏观审视整体财务状况。这种根据设备自动切换视图的设计，兼顾了移动端的便捷性与桌面端的分析深度，且月度切换时能自动继承上月的收入与预算设定，减少重复配置。

使用前需注意，该插件依赖特定的目录结构 `finances/YYYY/MM` 来存储数据，若手动移动或重命名这些 Markdown 文件，可能导致数据关联失效。它更适合偏好 Markdown 工作流、希望数据本地化且结构简单的用户。如果你需要多账户合并、复杂的税务计算、云端同步或高度自定义的报表导出功能，这款插件可能无法满足需求，因为它专注于单月现金流的可视化追踪，而非企业级财务分析。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


