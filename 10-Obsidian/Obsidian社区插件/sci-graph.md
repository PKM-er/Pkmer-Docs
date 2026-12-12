---
uid: 1796981882605004
title: "Obsidian 插件：Sci-Graph"
tags: ["学术与科研", "图谱", "数据处理", "图表与可视化", "obsidian插件"]
description: "将 Markdown 格式的科学文献语料库转化为类型化知识图谱。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Sci-Graph

> [!Note] 插件名片
> - 插件名称：Sci-Graph
> - 插件作者：Émile Lavoie
> - 插件说明：将 Markdown 格式的科学文献语料库转化为类型化知识图谱。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['学术与科研', '图谱', '数据处理', '图表与可视化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/lavemile02-afk/Sci-Graph-for-Obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?sci-graph)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/lavemile02-afk/Sci-Graph-for-Obsidian/master/README.md)



## 概述

Sci-Graph 将你的科学文献笔记转化为可交互的知识图谱，核心在于解析每篇笔记的参考文献列表，建立论文之间的引用关联。它不依赖云端账号，完全在本地运行，通过语义分析将相关主题的论文聚集在一起，并自动识别和命名不同的研究区域，让你直观地看到文献的整体分布、密集区域以及存在的知识空白。

典型场景包括探索特定论文在学术网络中的位置，以及规划下一步阅读方向。例如，当你悬停在某篇论文上时，图谱会清晰展示它引用了哪些文献，以及被哪些文献引用；或者利用内置的“阅读列表”功能，系统会根据你现有笔记的引用关系，自动推荐那些你尚未整理但高度相关的文献，并支持直接打开 PDF 或导出为笔记，极大提升了文献管理的效率。

相比同类工具，Sci-Graph 的特色在于其深度整合与本地隐私保护。它不仅支持按年份、领域或自定义分组着色，还能通过 OpenAlex、Crossref 等源自动补全元数据，并支持 APA 7 等多种引用格式。此外，它提供了时间轴视图以追踪思想演变，并允许用户手动修正自动生成的错误。所有向量计算均在本地完成，笔记文本绝不外传，且支持将语料库导出为独立库与同事共享。

需要注意的是，该插件仅支持桌面端 Obsidian，且首次使用需下载约 30MB 的嵌入模型。它要求文献笔记必须包含参考文献列表（通常由 PDF 转换工具生成），若你的笔记缺乏结构化引用，效果会大打折扣。此外，虽然它支持 RIS、BibTeX 等格式导入，但主要面向已转化为 Markdown 的科学文献库，不适合用于非学术类的通用笔记管理或纯文本阅读场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


