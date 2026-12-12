---
uid: 1796981846486001
title: "Obsidian 插件：Canvas Split Arrows"
tags: ["图表与可视化", "编辑工具", "白板", "obsidian插件"]
description: "将双向 Canvas 箭头，或两个重叠且方向相反的箭头，拆分为两个并排的单向箭头，你可以分别编辑它们。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Canvas Split Arrows

> [!Note] 插件名片
> - 插件名称：Canvas Split Arrows
> - 插件作者：Jianyu
> - 插件说明：将双向 Canvas 箭头，或两个重叠且方向相反的箭头，拆分为两个并排的单向箭头，你可以分别编辑它们。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '编辑工具', '白板', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/afterimagellc/Canvas_Split_Arrows_for_obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?canvas-split-arrows)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/afterimagellc/Canvas_Split_Arrows_for_obsidian/master/README.md)



## 概述

Canvas Split Arrows 专门解决 Obsidian 白板中双向箭头无法独立编辑的痛点。它可以将一条双向连线拆分为两条并排的单向箭头，让你能够分别对每个方向进行点选、修改标签、更改颜色或删除操作，从而实现对连接关系的精细化控制。

想象你在梳理复杂的知识网络或项目依赖关系，两个节点之间既有正向依赖也有反向反馈。以往这两条线重叠在一起，难以单独调整；现在你可以轻松将它们分开，例如将“需求到设计”的箭头标为红色，而将“设计到需求”的反馈箭头标为蓝色，使逻辑流向一目了然。

该插件的一大优势在于其非破坏性设计。拆分后的箭头以标准 JSON 格式保存在 `.canvas` 文件中，仅增加一个额外字段来记录并排位置。这意味着即使你日后禁用或卸载插件，原有的连线数据依然完整保留且可编辑，只是会恢复为重叠显示。此外，它完全支持白板原生的撤销和重做功能，操作体验自然流畅。

需要注意的是，该插件仅限桌面版使用，且依赖白板内部接口。未来 Obsidian 更新可能会导致并排显示失效，但不会损坏你的文件内容。如果你只需要简单的双向连接而不需要区分方向属性，或者主要在手机端使用白板，则无需安装此插件。它不联网、不收集数据，适合注重数据本地化和隐私的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


