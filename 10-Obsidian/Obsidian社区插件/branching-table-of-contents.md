---
uid: 1796981846028007
title: "Obsidian 插件：Branching Table of Contents"
tags: ["导航与状态栏", "图表与可视化", "模板与链接处理", "obsidian插件"]
description: "用父子属性把笔记关联起来，当前笔记会以一棵结构清晰、根节点明确的家族树呈现，而不是杂乱无章的图谱视图。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Branching Table of Contents

> [!Note] 插件名片
> - 插件名称：Branching Table of Contents
> - 插件作者：Tony Peonio
> - 插件说明：用父子属性把笔记关联起来，当前笔记会以一棵结构清晰、根节点明确的家族树呈现，而不是杂乱无章的图谱视图。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['导航与状态栏', '图表与可视化', '模板与链接处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tonypeonio/obsidian-branching-table-of-contents)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?branching-table-of-contents)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tonypeonio/obsidian-branching-table-of-contents/master/README.md)



## 概述

Branching Table of Contents 将笔记中的 `parent` 和 `child` 属性转化为可视化的层级结构，替代 Obsidian 默认的混乱关系图。它把当前笔记作为中心，向上展示祖先、向下展示后代，形成清晰的“家族树”。这种视图不仅直观地呈现了笔记间的从属关系，还通过侧边栏实时跟随你正在阅读的笔记，让你随时掌握当前内容在整个知识体系中的位置，无需在复杂的图谱中迷失方向。

想象你在整理一门物理课程笔记，主笔记“力学”下挂着“运动学”和“动力学”，而“运动学”又细分为“直线运动”和“圆周运动”。打开“直线运动”时，插件会自动画出包含所有上下级关系的树状图，你可以直观看到它隶属于哪个章节，以及它的子节点有哪些。或者在查阅文献综述时，通过树状结构快速定位某篇论文在整体研究脉络中的层级，甚至点击虚线显示的“缺失节点”直接创建新笔记，保持结构完整。

相比其他图谱插件，它的核心特色在于基于属性的双向链接合并，支持多父级和多子级结构，并自动标记循环引用而不崩溃。它提供了独特的“面包屑”导航和可折叠的大纲视图，还能在笔记内嵌入代码块生成局部子树。此外，插件针对大型库进行了优化，两万条链接的布局仅需极短时间，且支持通过文件夹或标签过滤视图，让复杂库中的局部结构一目了然。

使用前需注意，笔记必须在 YAML 前言中明确定义 `parent` 或 `child` 链接，未标记的笔记不会出现在树中。它不适合依赖自动标签关联或希望完全无手动维护结构的用户，因为层级完全取决于你手动填写的属性。如果你需要的是基于内容语义的自动聚类，或者不想在每篇笔记中手动维护上下级链接，这个插件可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


