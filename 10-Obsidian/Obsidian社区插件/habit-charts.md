---
uid: 1796981854113000
title: "Obsidian 插件：Habit Charts"
tags: ["图表与可视化", "日历与时间", "效率工具", "obsidian插件"]
description: "根据每日笔记 frontmatter 中的每日目标，以百分比形式绘制每日习惯进度图表。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Habit Charts

> [!Note] 插件名片
> - 插件名称：Habit Charts
> - 插件作者：kavodsky
> - 插件说明：根据每日笔记 frontmatter 中的每日目标，以百分比形式绘制每日习惯进度图表。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '日历与时间', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kavodsky/habit-charts)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?habit-charts)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kavodsky/habit-charts/master/README.md)



## 概述

Habit Charts 是一款用于可视化每日习惯进度的 Obsidian 插件。它从每日笔记的 Frontmatter 中读取数据，以百分比形式绘制折线图，直观展示你完成每日目标（如分钟数）的情况。该插件设计极简，无外部依赖，不发起任何网络请求，也不执行笔记中的代码，仅读取少量 YAML 配置，确保数据完全本地化且隐私安全。

典型使用场景包括追踪语言学习或阅读进度。例如，你可以设定每天 30 分钟西班牙语和 15 分钟意大利语为目标，插件会生成对应曲线；或者记录阅读计划，当从《书 A》切换到《书 B》时，通过设置日期范围，图表会清晰标记出两本书的起止时间，并在切换点显示虚线标记，避免历史数据混淆。

相比同类插件，其特色在于支持“习惯生命周期”管理。你可以为不同阶段的习惯设定 `from` 和 `to` 日期，非活跃期间的数据不计入平均值，也不在图中显示，从而保持图表整洁。此外，它提供月度视图（带前后切换按钮）和年度视图（显示过去 12 个月平均），并支持悬停查看具体分钟数、目标值和百分比。图表采用纯 SVG 绘制，完美适配你的 Obsidian 主题。

使用前需注意，数据必须存储在符合 `YYYY-MM-DD.md` 命名的每日笔记 Frontmatter 中，且字段需为数值类型。缺失笔记、字段或非数值均计为 0%。建议为字段添加统一前缀（如 `hc_`）以避免与其他插件冲突。该插件不适合需要复杂统计、自动写入笔记或云端同步的场景，仅适用于希望轻量级、本地化查看习惯趋势的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


