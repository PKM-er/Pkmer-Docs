---
uid: 1796981887292001
title: "Obsidian 插件：Tag Relation"
tags: ["导航与状态栏", "效率工具", "图谱", "obsidian插件"]
description: "在右侧边栏面板中，列出与当前笔记共享标签的其他笔记，并按共享的标签组合进行分组。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Tag Relation

> [!Note] 插件名片
> - 插件名称：Tag Relation
> - 插件作者：bugstack27
> - 插件说明：在右侧边栏面板中，列出与当前笔记共享标签的其他笔记，并按共享的标签组合进行分组。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['导航与状态栏', '效率工具', '图谱', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bugstack27/obsidian-tag-relation)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?tag-relation)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bugstack27/obsidian-tag-relation/master/README.md)



## 概述

Tag Relation 旨在解决笔记库中基于标签的关联发现难题。它通过右侧边栏面板，直观展示与当前笔记共享标签的其他笔记，并依据共享标签的集合进行精准分组。这种设计让标签不再只是孤立的分类标记，而是成为连接不同知识点的桥梁，帮助用户快速定位具有相同主题属性的内容。

典型场景如整理读书笔记时，打开一篇关于“认知心理学”的笔记，面板会立即列出所有同样标记了该标签的笔记，并按共享标签数量排序。若你正在撰写项目文档，标记了“紧急”和“待办”，面板会清晰展示其他同时具备这两个标签的任务，让你一眼掌握相关工作的全貌，无需手动搜索或记忆。

相比同类插件，Tag Relation 的核心特色在于“精确分组”与“灵活忽略”。它仅将共享标签完全一致的笔记归为一组，避免无关内容的干扰；同时支持配置“忽略标签”，被忽略的标签（包括层级前缀）完全不参与统计，这为处理私有或通用标签提供了极大便利。此外，面板支持彩虹标签配色、路径显示及首段摘要预览，信息密度高且视觉友好。

使用前需注意，该插件需枚举库内所有 Markdown 文件以计算关联，因此不适合包含大量非笔记文件或极度敏感、不希望被全库扫描的库。它仅处理 Markdown 笔记，对附件、Canvas 等非文本文件无反应。若你主要依赖文件夹结构而非标签体系，或需要跨库关联，此插件可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


