---
uid: 1796981852017000
title: "Obsidian 插件：Fault Tree Mini"
tags: ["图表与可视化", "数据处理", "学术与科研", "obsidian插件"]
description: "通过拖拽编辑、精确的 BDD 计算以及 ARP4761A 目标检查，绘制并分析故障树（FTA）。项目以 .fta.json 文件的形式保存在仓库中。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Fault Tree Mini

> [!Note] 插件名片
> - 插件名称：Fault Tree Mini
> - 插件作者：Peter
> - 插件说明：通过拖拽编辑、精确的 BDD 计算以及 ARP4761A 目标检查，绘制并分析故障树（FTA）。项目以 .fta.json 文件的形式保存在仓库中。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '数据处理', '学术与科研', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/killpeterandtime/fault-tree-mini-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?fault-tree-mini)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/killpeterandtime/fault-tree-mini-obsidian/master/README.md)



## 概述

Fault Tree Mini 允许用户在 Obsidian 笔记库中直接绘制并分析故障树（FTA）。它提供了符合 IEC 61025 标准的拖拽式编辑器，支持顶事件、基本事件及各类逻辑门的快速构建。核心能力在于精确的定量计算，能将失效率与任务时间转换为概率，并在存在共用底事件时自动切换至 ROBDD 精确求解，确保结果准确无误。

典型场景适用于航空或复杂系统的安全分析。例如，在评估某飞行控制系统时，用户可设定顶事件的失效状态等级，插件会自动比对 ARP4761A 标准中每飞行小时的概率目标，并通过 ✓/✗ 徽标直观展示是否达标。此外，完成绘制后可导出高清 PNG 或矢量 SVG 图片，直接嵌入到 Obsidian 笔记中作为技术文档的一部分。

相比其他绘图工具，该插件的最大特色是将图形编辑与严谨的数学计算结合，且数据以 `.fta.json` 格式存储在库内，便于版本控制和同步。它特别针对 ARP4761A 标准进行了优化，提供了自动化的目标合规性检查，这是普通流程图工具所不具备的专业功能，适合需要严格遵循行业规范的分析工作。

需要注意的是，该插件目前主要面向故障树分析这一特定领域，不适合用于绘制通用流程图或思维导图。此外，虽然支持导出图片，但尚未实现直接在笔记中通过代码块渲染只读预览，查看项目需打开编辑器。若仅需简单的逻辑图展示而不涉及概率计算，此插件可能显得功能过剩。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


