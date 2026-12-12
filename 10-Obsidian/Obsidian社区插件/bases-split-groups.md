---
uid: 1796981845463000
title: "Obsidian 插件：Bases Split Groups"
tags: ["数据处理", "界面优化", "效率工具", "obsidian插件"]
description: "在 Obsidian Bases 中拆分列表属性，让每个列表项都成为独立的分组，这样一篇笔记就能同时出现在多个分组里。在“分组”菜单里加了一个按视图切换的开关。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Bases Split Groups

> [!Note] 插件名片
> - 插件名称：Bases Split Groups
> - 插件作者：rcsaquino
> - 插件说明：在 Obsidian Bases 中拆分列表属性，让每个列表项都成为独立的分组，这样一篇笔记就能同时出现在多个分组里。在“分组”菜单里加了一个按视图切换的开关。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['数据处理', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/rcsaquino/obsidian-bases-split-groups)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bases-split-groups)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/rcsaquino/obsidian-bases-split-groups/master/README.md)



## 概述

Bases Split Groups 解决了 Obsidian Bases 中列表属性分组的局限性。默认情况下，如果一条笔记的列表属性包含多个值，Bases 会将这些值合并显示为一个分组，导致该笔记无法同时出现在各个独立的分类中。此插件通过提供“每个列表项一个分组”的开关，将列表中的每个独立值拆分为单独的分组，使笔记能够同时归属于其包含的所有分类，从而实现更灵活的多维归类。

典型场景适用于需要多维度管理的知识库。例如，你有一篇笔记标记了 `category: [Finance, Business]`，在默认视图下它只会在名为 "Finance, Business" 的合并组中显示；启用插件后，它会在 "Finance" 和 "Business" 两个独立分组中同时出现。另一个例子是项目管理，若笔记标签为 `[Urgent, Remote]`，启用后该笔记会分别出现在紧急事项和远程工作两个看板列中，方便从不同视角检索。

相比其他同类方案，该插件的核心特色在于其非侵入性和视图级控制。它不修改笔记内容或 Frontmatter，仅在 `.base` 文件中存储视图设置。开关仅对当前视图生效，允许你在同一个 Base 文件中，一个视图使用默认合并分组，另一个视图使用拆分分组。此外，它支持表格、卡片、列表和看板视图，并在看板视图中独立存储拆分模式的列顺序，关闭开关后可无损恢复原始手动排序，互不干扰。

使用前需注意，该功能仅对属性类型明确设置为“List”的字段生效，标签、别名或文本类型的数组不会显示此开关。由于插件依赖 Bases 的内部 API 实现，Obsidian 版本更新可能会导致功能暂时失效，需等待插件更新适配。此外，该插件未针对移动端进行测试，主要适用于桌面端用户。如果你不需要让单条笔记出现在多个分组中，或者你的列表属性并非真正的 List 类型，则无需安装此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


