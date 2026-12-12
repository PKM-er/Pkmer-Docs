---
uid: 1796981894862000
title: "Obsidian 插件：Vault Tree Map"
tags: ["思维导图", "图表与可视化", "文件管理", "导航与状态栏", "obsidian插件"]
description: "交互式、可展开的仓库笔记层级（父笔记/子笔记）思维导图，并自动按前置依赖关系进行拓扑排序。 - 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault Tree Map

> [!Note] 插件名片
> - 插件名称：Vault Tree Map
> - 插件作者：Peiheng Lu
> - 插件说明：交互式、可展开的仓库笔记层级（父笔记/子笔记）思维导图，并自动按前置依赖关系进行拓扑排序。 - 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['思维导图', '图表与可视化', '文件管理', '导航与状态栏', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/peihenglu/obsidian-vault-tree-map)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vault-tree-map)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/peihenglu/obsidian-vault-tree-map/master/README.md)



## 概述

Vault Tree Map 将你的笔记库转化为一张可交互的层级思维导图，核心在于直接解析 YAML 前置信息中的 `parent` 和 `prerequisites` 字段。它不再局限于单个文件内的标题结构，而是从整个库或指定文件夹中提取笔记间的父子关系，并依据前置依赖自动对同级节点进行拓扑排序。这种设计让你能直观看到知识体系的骨架，同时保留正文中 `[[wikilinks]]` 的自由交叉链接能力，实现结构化层级与灵活关联的共存。

想象你正在整理一套复杂的课程笔记，只需在笔记头部定义好前置知识，插件便会自动将相关笔记按学习顺序排列。例如，在复习“微积分”时，你可以快速展开其分支，看到“极限”、“导数”等前置节点已按逻辑顺序排布。若发现某篇笔记尚未归类，点击“Categorize”按钮即可在侧边栏拖拽它到地图中的合适位置，瞬间完成归档，无需手动修改文件路径或链接。

相比仅解析单文件标题的普通思维导图插件，Vault Tree Map 的独特之处在于其全局视角与动态调整能力。它支持多父节点笔记，并允许通过拖拽卡片直接修改笔记的 `parent` 属性，系统会自动防止循环依赖并保留原有结构。此外，它还能根据笔记状态（如 `done`、`to-review`）显示不同样式的边框，帮助你在视觉上快速识别进度，这种基于元数据的自动化排序是静态导图工具难以实现的。

使用前需注意，该插件强依赖规范的 YAML 前置信息，若笔记未正确填写 `parent` 或 `prerequisites` 字段，地图将无法正确构建层级或排序。它不适合那些仅依赖正文内链接、缺乏明确层级结构的纯碎片化笔记库，也不适用于需要频繁修改正文内容而非元数据的场景。如果你希望在不破坏现有链接习惯的前提下，获得类似 Notion 的清晰层级视图，这是一个值得尝试的工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


