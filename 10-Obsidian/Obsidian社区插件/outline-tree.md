---
uid: 1796981876349004
title: "Obsidian 插件：Outline Tree"
tags: ["文件管理", "导航与状态栏", "效率工具", "obsidian插件"]
description: "以可折叠大纲的形式浏览文件夹和笔记：拖拽即可重新排序，通过父级属性将笔记嵌套为子笔记，放大查看分支，并快速跳转至标题。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Outline Tree

> [!Note] 插件名片
> - 插件名称：Outline Tree
> - 插件作者：am1no
> - 插件说明：以可折叠大纲的形式浏览文件夹和笔记：拖拽即可重新排序，通过父级属性将笔记嵌套为子笔记，放大查看分支，并快速跳转至标题。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '导航与状态栏', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mymobils/obsidian-outline-tree)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?outline-tree)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mymobils/obsidian-outline-tree/master/README.md)



## 概述

Outline Tree 将 Obsidian 的文件夹和笔记转化为类似 Workflowy 的可折叠大纲视图，核心在于通过 Frontmatter 中的 `parent` 和 `children` 属性建立真实的父子链接。它允许你像操作大纲软件一样拖拽调整笔记顺序或嵌套层级，同时保持文件在磁盘上的原始位置不变。这种设计让层级结构既直观又稳固，即使关闭插件，这些链接依然存在于反向链接和关系图谱中，不会丢失。

想象你正在整理一份复杂的读书笔记。你可以将主笔记设为父节点，将各个章节或要点作为子笔记嵌套其中。通过点击圆点快速“聚焦”到特定分支，隐藏其他干扰项，只查看当前关心的内容。或者，当你在阅读某篇长文时，侧边栏会显示该笔记的所有标题，点击即可直接跳转到对应段落，无需在正文中上下滚动寻找。

与仅依赖文件夹结构的传统导航不同，Outline Tree 支持跨文件夹的逻辑嵌套，并提供了强大的键盘操作支持，如 `Tab` 快速缩进、`Alt+方向键` 调整顺序。它还允许为特定分支分配全局快捷键，实现一键直达深层内容。此外，插件能自动同步父笔记的 `children` 列表，确保手动拖拽后的顺序在元数据中准确记录，避免了手动维护列表的繁琐。

需要注意的是，该插件目前处于 Beta 阶段，界面支持英文和俄文，但中文用户需适应英文界面或等待后续更新。它不适合那些完全依赖物理文件夹结构、且不希望笔记元数据中出现额外 `parent`/`children` 字段的用户。如果你偏好纯粹的扁平化笔记管理，或无法接受在 YAML 中增加链接属性，这款插件可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


