---
uid: 1796981865700003
title: "Obsidian 插件：Meeting Routes"
tags: ["任务管理", "图表与可视化", "效率工具", "obsidian插件"]
description: "会议任务实时仪表盘：哪些在等你，哪些正在推进，每个代理的进度线，以及哪些已到期。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Meeting Routes

> [!Note] 插件名片
> - 插件名称：Meeting Routes
> - 插件作者：Dominik Bach
> - 插件说明：会议任务实时仪表盘：哪些在等你，哪些正在推进，每个代理的进度线，以及哪些已到期。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['任务管理', '图表与可视化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mit-bach/meeting-routes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?meeting-routes)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mit-bach/meeting-routes/master/README.md)



## 概述

Meeting Routes 将会议中产生的任务转化为实时仪表盘，核心功能是通过读取 Markdown 文件属性来可视化任务状态。它不直接创建任务，而是依赖 Transcript Sync 插件写入的元数据，展示哪些任务等待你处理、哪些正在执行、每个代理（Agent）当前的工作队列以及截止日期。这种设计确保了数据源的唯一性，避免了状态不同步的问题，让你能清晰看到从会议记录到具体执行任务的完整链路。

典型场景包括快速识别阻塞点和跟进紧急事项。例如，当你打开仪表盘时，“Needs You”区域会优先列出逾期任务、两天内到期项以及依赖关系缺失的任务，帮助你立即知道该优先处理什么。另一个场景是查看特定代理的工作负载，通过“Lines”视图，你可以像查看地铁线路图一样，看到每个代理最近完成的两项任务、当前正在执行的任务（会有脉冲动画提示）以及后续排队等待的任务，从而判断是否需要重新分配工作。

相比其他任务管理插件，Meeting Routes 的特色在于其严格的“只读”视图与单一写入源机制。它强制规定一个代理同一时间只能处理一个任务，并在界面上通过状态标签（如“Ready to hand”、“In flight”）直观呈现这种约束。此外，它支持在笔记中嵌入 `routes` 代码块，实现任务列表的局部实时渲染，且界面风格完全跟随 Obsidian 主题，支持深色模式及减少动态效果，视觉体验更加原生。

需要注意的是，该插件本身不具备任务创建或状态修改功能，必须配合 Transcript Sync 使用，否则仪表盘将为空。它不适合需要手动频繁编辑任务状态或依赖复杂双向链接管理的用户。如果你的工作流不依赖自动化的会议转录解析，或者需要在一个代理身上并行处理多个任务，此插件的严格单任务约束可能会成为限制。此外，它仅识别特定结构（名为 routes 的文件夹及特定类型文件）的数据，非标准格式的任务无法被显示。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


