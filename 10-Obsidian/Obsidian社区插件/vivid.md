---
uid: 1796981895218000
title: "Obsidian 插件：Vivid"
tags: ["图表与可视化", "数据处理", "自动化与AI", "效率工具", "obsidian插件"]
description: "把 AI 回复和 Markdown 笔记一键变成交互式图表、可排序表格、KPI 卡片和示意图，还能一键导出为 Obsidian 原生的 Bases 和 Canvas 看板。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vivid

> [!Note] 插件名片
> - 插件名称：Vivid
> - 插件作者：a-znk
> - 插件说明：把 AI 回复和 Markdown 笔记一键变成交互式图表、可排序表格、KPI 卡片和示意图，还能一键导出为 Obsidian 原生的 Bases 和 Canvas 看板。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '数据处理', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/yuki-zik/obsidian-vivid)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vivid)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/yuki-zik/obsidian-vivid/master/README.md)



## 概述

Vivid 旨在解决 AI 回复和 Markdown 笔记中数据呈现静态、缺乏交互性的问题。它的核心功能是将平铺的文本内容转化为交互式图表、可排序的超级表格、KPI 指标卡以及学习测验。通过解析笔记中的特定代码块，Vivid 能实时渲染出支持缩放、搜索和动态更新的可视化组件，让原本枯燥的数据对比和流程展示变得生动且易于操作，同时保持纯文本的安全性与离线可用性。

典型的使用场景包括处理 AI 生成的复杂对比数据或构建个人知识库分析。例如，当你从 ChatGPT 获得一份包含多个维度的产品对比表格时，Vivid 可以将其自动升级为支持关键词搜索、数值排序和汇总计算的超级表格，方便快速筛选信息。另一个例子是利用其内置的仓库分析功能，直接读取 Obsidian 的元数据，生成展示文件夹与标签关联关系的桑基图，帮助你在不编写复杂脚本的情况下直观地审视笔记库的结构分布。

相比其他仅生成孤立图片的可视化插件，Vivid 的最大特色在于其与 Obsidian 原生生态的深度集成。它支持一键将表格导出为原生的 `.base` 数据库，或将 SVG 流程图转换为可编辑的 `.canvas` 白板，实现了从静态展示到结构化数据的无缝流转。此外，其图表和卡片支持通过 YAML 属性进行动态绑定，当笔记元数据更新时，可视化内容会自动刷新，避免了手动维护图表数据的繁琐工作。

使用前需注意，Vivid 依赖 Obsidian 的本地元数据缓存进行仓库级分析，因此不适合需要实时同步外部数据库或处理超大规模非结构化数据的场景。同时，虽然它支持离线运行，但部分高级交互功能（如沙盒化的 HTML 组件）对笔记内容的编写格式有特定要求。如果你主要需求是简单的静态图片插入，或者不需要将可视化内容反向导出为 Obsidian 原生数据库和白板，那么这款插件可能显得功能过剩。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


