---
uid: 1796981894990000
title: "Obsidian 插件：Verbex Dataview Bridge"
tags: ["数据处理", "自动化与AI", "搜索与排序", "obsidian插件"]
description: "允许 Verbex AI 智能体执行只读的 Dataview（DQL）查询，并报告每一行数据的源笔记，以便拒绝访问私密笔记。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Verbex Dataview Bridge

> [!Note] 插件名片
> - 插件名称：Verbex Dataview Bridge
> - 插件作者：everydaymind
> - 插件说明：允许 Verbex AI 智能体执行只读的 Dataview（DQL）查询，并报告每一行数据的源笔记，以便拒绝访问私密笔记。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['数据处理', '自动化与AI', '搜索与排序', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/everydaymind/obsidian-verbex-dataview-bridge)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?verbex-dataview-bridge)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/everydaymind/obsidian-verbex-dataview-bridge/master/README.md)



## 概述

Verbex Dataview Bridge 让 Verbex AI 代理能够执行只读的 Dataview (DQL) 查询，并在生成查询前自动检查笔记字段。它通过报告每一行结果的来源笔记，确保涉及标记为“AI 隐私”的笔记时，整个查询结果会被直接拒绝，从而在利用 AI 分析数据的同时保护敏感内容的隐私安全。

典型场景包括用自然语言询问“显示进行中的项目及其负责人”，代理会自动查找字段名、编写并执行 DQL 查询，最后以 Markdown 表格形式返回结果。另一个例子是调试笔记中的空数据表，代理会先通过 `fields` 工具确认真实字段名，测试修复后的查询，再提议对笔记进行编辑，确保写入的 Dataview 代码在目标笔记中有效。

相比同类插件，其核心特色在于严格的隐私边界与只读安全性。它仅支持 DQL，绝不执行 DataviewJS 代码，避免任何潜在的数据篡改或恶意脚本风险。此外，它内置了 Dataview 指南技能，指导代理先查字段再写查询，并处理 `this` 变量在不同笔记间的引用问题，解决了跨笔记查询时常见的上下文丢失难题。

使用前需确保已安装 Verbex 0.2.0 及以上版本以及 Dataview 插件，且索引已构建完成。该插件不适合需要修改笔记内容、执行复杂 JavaScript 逻辑或处理超过 150 个来源笔记的大规模聚合查询，因为超出限制的查询会被直接拒绝。若你的需求涉及通过链接读取其他笔记的字段值，其隐私追踪机制可能无法完全覆盖这些间接来源。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


