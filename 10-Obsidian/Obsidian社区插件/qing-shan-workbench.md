---
uid: 1796981879808002
title: "Obsidian 插件：Qing Shan Workbench"
tags: ["图表与可视化", "数据处理", "搜索与排序", "效率工具", "obsidian插件"]
description: "交互式 Mermaid 图表灯箱（支持 GPU 加速缩放、小地图、节点搜索，以及带样式的 SVG/PNG 导出）和虚拟化宽表工作台（支持冻结列、筛选、排序、行详情抽屉，以及 TSV/CSV/Markdown 格式复制）。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Qing Shan Workbench

> [!Note] 插件名片
> - 插件名称：Qing Shan Workbench
> - 插件作者：许青山
> - 插件说明：交互式 Mermaid 图表灯箱（支持 GPU 加速缩放、小地图、节点搜索，以及带样式的 SVG/PNG 导出）和虚拟化宽表工作台（支持冻结列、筛选、排序、行详情抽屉，以及 TSV/CSV/Markdown 格式复制）。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '数据处理', '搜索与排序', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/laityaway/obsidian-qing-shan-workbench)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?qing-shan-workbench)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/laityaway/obsidian-qing-shan-workbench/master/README.md)



## 概述

Qing Shan Workbench 专为解决 Obsidian 中 Mermaid 图表交互受限及宽表格阅读体验差的问题而设计。它提供两大核心功能：一是 Mermaid 沉浸式灯箱，支持 GPU 加速的高帧率缩放、小地图导航及节点搜索；二是虚拟化宽表工作台，能够流畅处理包含数千行数据的大型表格，提供冻结、筛选、排序及详情查看能力。该插件完全在本地运行，不修改任何 Markdown 源文件，确保笔记内容的绝对安全与整洁。

典型场景包括处理复杂的技术文档或数据记录。例如，当笔记中包含巨大的 `erDiagram` 或 `flowchart` 时，你可以打开灯箱，通过右下角的小地图快速定位，或利用节点搜索功能高亮特定元素，最后导出为高清 PNG 或 SVG 插入报告。另一场景是阅读包含上百列的数据库导出表，插件会自动激活工作台，让你通过列筛选隐藏无关字段，点击任意行在侧边抽屉中垂直查看完整详情，并一键复制为 TSV 格式直接粘贴到 Excel 或飞书中。

相比同类插件，其特色在于极致的交互细节与隐私安全。图表导出支持深色模式到纯白背景的自动对比度适配，确保打印或分享时清晰可读；表格工作台采用虚拟滚动技术，即使面对上万行数据也能保持流畅，且支持对版本号、货币、中文等多类型数据的智能排序。此外，它具备零网络请求、零遥测的隐私特性，并允许用户通过设置排除敏感文件夹，或在特定笔记中通过 frontmatter 禁用功能，实现精细化的隔离控制。

使用前需注意，该插件主要增强阅读视图，若你的需求是编辑 Mermaid 源码或进行复杂的表格数据计算，它可能不是最佳选择。它不替代专业的数据管理工具，而是作为笔记内的快速查看与导出辅助。对于小表格，插件默认不会介入，以免干扰原生编辑体验。建议先熟悉其快捷键，如 `Esc` 退出灯箱、`Enter` 跳转搜索结果，以提升操作效率。总体而言，它是提升大型技术笔记可读性与数据流转效率的强力辅助工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


