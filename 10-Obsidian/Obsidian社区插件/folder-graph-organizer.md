---
uid: 1796981852681000
title: "Obsidian 插件：Folder Graph Organizer"
tags: ["文件管理", "图表与可视化", "模板与链接处理", "obsidian插件"]
description: "自动创建文件夹索引笔记，并将所有笔记链接到这些索引上，在 Obsidian 的图谱视图中形成整洁的文件夹簇气泡。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Folder Graph Organizer

> [!Note] 插件名片
> - 插件名称：Folder Graph Organizer
> - 插件作者：dogdrone
> - 插件说明：自动创建文件夹索引笔记，并将所有笔记链接到这些索引上，在 Obsidian 的图谱视图中形成整洁的文件夹簇气泡。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '图表与可视化', '模板与链接处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jacobbarcys-dot/folder-graph-organizer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?folder-graph-organizer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jacobbarcys-dot/folder-graph-organizer/master/README.md)



## 概述

Folder Graph Organizer 旨在解决 Obsidian 图谱视图中笔记杂乱无章的问题。它通过为每个文件夹自动创建以文件夹命名的索引笔记，并将该文件夹内的所有笔记和画布反向链接到索引，从而在图谱中构建出清晰的“中心辐射”结构。这种机制让原本分散的节点汇聚成以索引为核心、层级分明的文件夹集群，使整个库的结构在视觉上变得井然有序，无需手动维护复杂的链接关系。

典型使用场景包括大型知识库的宏观导航与快速定位。例如，当你需要回顾某个项目的所有相关文档时，只需在图谱中点击该项目的索引节点，即可直接跳转至包含所有子笔记和画布的汇总页面。另一个场景是配合 Folder Notes 插件使用，点击左侧文件树中的文件夹即可直接打开其索引笔记，体验类似 Notion 或 Craft 的文件夹即页面功能，极大提升了日常查阅效率。

相比同类插件，其特色在于自动化的层级链路与视觉区分能力。插件不仅支持子文件夹索引向上链接形成完整层级，还会为每个文件夹分配唯一的颜色标签，方便在图谱中通过不同颜色区分不同领域的集群。此外，它原生支持画布文件，能将 `.canvas` 文件也纳入索引管理，并提供了直观的仪表盘来概览各文件夹的笔记数量及索引状态，让结构管理更加透明。

使用前需注意，该插件通过修改笔记属性（如添加 `up::` 属性）和创建新文件来工作，若你极度介意笔记元数据被自动变更，或偏好完全手动控制链接结构，则可能不适合。另外，图谱中的颜色分组效果需要在图谱设置中手动配置标签组才能生效。对于主要依赖线性阅读而非图谱探索的用户，其带来的视觉优化价值可能有限。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


