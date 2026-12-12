---
uid: 1796981896152005
title: "Obsidian 插件：Whole-Tree Search"
tags: ["搜索与排序", "文字处理", "效率工具", "obsidian插件"]
description: "搜索 Markdown 文件时保留层级上下文：显示匹配行、其直接父级，以及基于缩进的所有嵌套子级。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Whole-Tree Search

> [!Note] 插件名片
> - 插件名称：Whole-Tree Search
> - 插件作者：blursedperf
> - 插件说明：搜索 Markdown 文件时保留层级上下文：显示匹配行、其直接父级，以及基于缩进的所有嵌套子级。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['搜索与排序', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/blursedperf/obsidian-whole-tree-search)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?whole-tree-search)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/blursedperf/obsidian-whole-tree-search/master/README.md)



## 概述

Whole-Tree Search 旨在解决 Obsidian 原生搜索在大纲、任务列表或会议笔记中仅显示孤立匹配行的痛点。该插件的核心功能是重构层级上下文，当搜索命中某一行时，它会根据缩进结构自动提取并展示该行所属的父级项目以及其下所有嵌套的子项。这种设计让你无需手动上下滚动，即可在搜索结果中直接看到任务所属的项目背景及其包含的具体行动点，确保信息检索时的逻辑完整性。

典型使用场景包括在大型项目文档中快速定位特定里程碑，或整理复杂的会议行动项。例如，当你搜索“数据库架构”时，插件不仅高亮该行，还会同时显示其父级“项目 Alpha”以及子级“用户表”和“会话表”。另一个例子是在复习法律笔记时，搜索某个法条关键词，能立即看到其所属章节及相关的判例引用，帮助你在不丢失上下文的情况下快速回顾重点。

相比同类搜索插件，Whole-Tree Search 的最大特色在于其严格的离线隐私设计与层级可视化能力。它完全在本地运行，零网络请求、零遥测，且通过自动化审计确保代码中不存在任何网络 API 调用，特别适合对隐私敏感或需离线使用的场景。此外，它支持通过设置调整祖先层级深度和子项显示范围，并利用 Obsidian 原生渲染器保留标签、代码块等格式，兼顾了搜索效率与阅读体验。

使用前需注意，该插件主要基于缩进识别层级结构，若笔记中大量使用无序列表且层级关系不依赖缩进，效果可能受限。它不适合需要全文语义搜索或跨文件复杂关联分析的需求，仅专注于基于大纲结构的上下文展示。对于习惯纯文本扁平化搜索、不需要查看父子层级关系的用户，此插件可能显得多余。建议先配置好“祖先层级”和“子项深度”以匹配个人笔记习惯，再将其作为日常检索的补充工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


