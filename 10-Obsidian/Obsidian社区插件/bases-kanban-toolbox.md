---
uid: 1796981845418007
title: "Obsidian 插件：Bases Kanban Toolbox"
tags: ["任务管理", "界面优化", "效率工具", "obsidian插件"]
description: "增强原生 Bases 看板功能：支持手动调整卡片顺序、紧凑卡片样式、可折叠列、卡片弹窗等。 - 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Bases Kanban Toolbox

> [!Note] 插件名片
> - 插件名称：Bases Kanban Toolbox
> - 插件作者：Marco Gomiero
> - 插件说明：增强原生 Bases 看板功能：支持手动调整卡片顺序、紧凑卡片样式、可折叠列、卡片弹窗等。 - 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['任务管理', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/prof18/bases-kanban-toolbox)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bases-kanban-toolbox)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/prof18/bases-kanban-toolbox/master/README.md)



## 概述

Bases Kanban Toolbox 旨在增强 Obsidian 原生 Bases 看板体验，提供手动排序、紧凑卡片、可折叠列及卡片弹窗等核心功能。它直接扩展内置看板布局，无需额外视图，让看板管理更灵活高效。

典型场景如：当卡片属性为空时，启用“隐藏空值”可自动缩短卡片高度，减少视觉干扰；点击卡片即可在弹窗中直接编辑笔记，无需切换标签页，保存后自动返回看板，适合快速处理任务详情。

相比同类插件，其特色在于“紧凑卡片”能根据实际内容动态调整高度，且支持在折叠列中直接拖入卡片。手动排序功能通过写入笔记属性实现，确保数据持久化，并支持撤销操作，比纯前端排序更可靠。

需注意，手动排序会修改笔记的排序属性及看板的 `.base` 文件，若不想自动改变看板排序，需在设置中关闭“自动排序”。此外，该插件不适用于包含搜索过滤或结果限制的单列超过 500 张卡片的看板，此时排序功能将失效，仅保留原生行为。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


