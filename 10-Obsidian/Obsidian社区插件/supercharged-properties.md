---
uid: 1796981886692010
title: "Obsidian 插件：Supercharged Properties"
tags: ["数据处理", "编辑工具", "效率工具", "obsidian插件"]
description: "探索仓库的属性、值和笔记，并支持带预览和撤销功能的批量编辑。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Supercharged Properties

> [!Note] 插件名片
> - 插件名称：Supercharged Properties
> - 插件作者：Ajay Zapadiya
> - 插件说明：探索仓库的属性、值和笔记，并支持带预览和撤销功能的批量编辑。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['数据处理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ajay126z/supercharged-properties)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?supercharged-properties)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ajay126z/supercharged-properties/master/README.md)



## 概述

Supercharged Properties 旨在解决 Obsidian 库中元数据分散、命名不一致且难以批量管理的问题。它提供了一棵可视化的属性树，让你能按“属性 → 值 → 笔记”的层级快速浏览和筛选内容。除了查看，它还支持对大量笔记的属性值进行批量重命名、合并或转换，并在操作前提供清晰的预览，确保你能在确认前看到具体哪些笔记会被修改。

典型场景包括清理项目状态和整理阅读列表。例如，当你发现活跃项目笔记中同时存在 `topic: UX` 和 `topic: user experience` 时，可以先按 `status: active` 筛选，再将这些不一致的值合并为统一标签，而不影响其他笔记。对于阅读笔记，你可以保存一个包含作者、评分和阅读状态的视图，快速浏览并批量更新多本书的进度，无需逐一打开文件。

相比其他插件，它的核心特色在于“值过滤”与“会话撤销”机制。你可以基于某个特定值（如 `status: active`）缩小编辑范围，仅修改该组内的笔记，避免误改无关内容。此外，它支持将正文中的内联字段（如 `author::`）直接浏览并转换为 YAML 属性，无需安装 Dataview 等额外插件。每次批量操作后，都可以通过“撤销上次属性编辑”恢复状态，极大降低了误操作的风险。

使用前需注意，撤销功能仅限当前会话，重新加载插件或应用后撤销历史会清空；且 YAML 注释或特殊引号可能在恢复时无法完全还原。如果你只需要简单的属性查看，或主要依赖 Dataview 进行复杂查询而非批量编辑，此插件可能显得功能冗余。它更适合那些希望规范化元数据、频繁进行批量维护的用户，而非仅偶尔查看属性的轻量级使用者。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


