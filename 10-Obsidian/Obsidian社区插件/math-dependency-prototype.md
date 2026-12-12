---
uid: 1796981864950000
title: "Obsidian 插件：Math Dependency Prototype"
tags: ["学术与科研", "图谱", "搜索与排序", "obsidian插件"]
description: "在本地 Markdown 笔记中浏览定理级别的证明依赖关系。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Math Dependency Prototype

> [!Note] 插件名片
> - 插件名称：Math Dependency Prototype
> - 插件作者：LK
> - 插件说明：在本地 Markdown 笔记中浏览定理级别的证明依赖关系。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['学术与科研', '图谱', '搜索与排序', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/i0amlk/Math-graph-plugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?math-dependency-prototype)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/i0amlk/Math-graph-plugin/master/README.md)



## 概述

Math Dependency Prototype 将笔记中的具体章节转化为独立的图节点，专门用于梳理内容间的逻辑依赖。它超越了 Obsidian 内置图谱仅展示笔记间链接的局限，能够区分“前置条件”与“普通关联”。通过解析笔记内的特定标记，插件构建出清晰的证明或任务依赖网络，让你能直观地追踪某个结论依赖于哪些前提，以及哪些后续内容又依赖于它，从而理清复杂知识体系中的因果链条。

想象你正在整理一份晚餐准备清单，其中包含买菜、备料、烹饪和摆盘等步骤。内置图谱只能显示这些笔记互相关联，而该插件能画出“买菜→备料→烹饪→上菜”的实线依赖链，同时用虚线标记出“播放音乐”这类非阻塞性的可选关联。另一个场景是数学笔记，你可以清晰看到定理 A 依赖于引理 B，而定理 C 又基于定理 A 推导，无需在多个文件间反复跳转确认逻辑顺序。

相比同类插件，其核心特色在于“粒度”与“语义”的精确控制。它允许同一 Markdown 文件内的不同标题成为独立节点，并严格区分实线箭头（前置依赖）和虚线箭头（普通引用）。此外，它提供了从单节点聚焦到全库 1800 节点的大规模视图切换，支持按证明层级布局，且点击节点即可在图谱界面内直接阅读对应章节，无需离开当前视图，极大提升了知识探索的连贯性。

使用前需注意，这并非自动分析工具，你需要手动在笔记中通过特定代码块标记节点 ID 和依赖关系，否则图谱无法生成。它不适合那些希望完全自动化提取依赖关系，或仅关注笔记文件级链接的用户。如果你的笔记结构松散，缺乏明确的逻辑前置关系，或者你更倾向于使用双向链接而非层级依赖，这款插件可能带来的维护成本会超过其收益。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


