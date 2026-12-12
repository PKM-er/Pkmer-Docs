---
uid: 1796981881413000
title: "Obsidian 插件：Rep Journal"
tags: ["数据处理", "效率工具", "数据分析", "obsidian插件"]
description: "记录训练、跟随训练计划、回顾运动历史，还能导出你的训练数据。——该插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Rep Journal

> [!Note] 插件名片
> - 插件名称：Rep Journal
> - 插件作者：Vincent La
> - 插件说明：记录训练、跟随训练计划、回顾运动历史，还能导出你的训练数据。——该插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['数据处理', '效率工具', '数据分析', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/vincentlaucsb/obsidian-rep-journal)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?rep-journal)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/vincentlaucsb/obsidian-rep-journal/master/README.md)



## 概述

Rep Journal 是一款专为力量训练设计的 Obsidian 插件，核心功能是记录训练数据、执行 Markdown 格式的训练计划以及回顾运动历史。它允许用户在笔记库中直接记录组数、次数和重量，并支持通过日历回溯或修正过往日期的训练记录。除了基础的数据录入，它还能管理自定义动作库，包括别名、分组标签和测量单位，确保训练数据的结构化存储。

典型使用场景包括日常训练打卡和长期计划执行。例如，你可以设定一个“推/拉/腿”循环训练分割，插件会自动在“今日”视图提示下一个动作，并在完成一组后自动跳转至下一动作，实现无缝衔接。若需查看某项动作的历史表现，可直接在进度页面查看力量曲线，系统会基于 Epley 和 Brzycki 公式估算最大力量值，并标记出特定次数下的个人纪录，如“8 次最大重量”，帮助用户直观追踪进步。

相比同类插件，Rep Journal 的独特之处在于其高度集成性与自动化能力。它不仅支持在 Obsidian 内部操作，还允许通过命令行接口（CLI）查询训练进度，甚至将进度图表导出为 SVG 文件以便嵌入其他文档。此外，它提供“准备训练上下文”功能，可生成包含目标、器材和近期笔记的快照，方便用户将其输入给大语言模型获取个性化建议，这种与 AI 工作流的结合在同类插件中较为少见。

需要注意的是，该插件依赖 Markdown 文件结构，若手动大幅修改训练笔记格式可能导致数据解析异常。它主要聚焦于力量训练和结构化记录，对于以有氧运动为主、依赖实时心率带数据同步的用户，其手动录入心率区间的方式可能略显繁琐。此外，虽然支持独立应用模式，但核心功能仍紧密绑定于 Obsidian 库，不适合希望完全脱离笔记软件使用的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


