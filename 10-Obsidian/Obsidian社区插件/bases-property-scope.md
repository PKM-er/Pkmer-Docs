---
uid: 1796981845451002
title: "Obsidian 插件：Bases Property Scope"
tags: ["数据处理", "界面优化", "效率工具", "obsidian插件"]
description: "将 Bases 的筛选器和属性菜单限制为仅显示当前活动 Base 文件中实际存在的属性。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Bases Property Scope

> [!Note] 插件名片
> - 插件名称：Bases Property Scope
> - 插件作者：ZdrfWM6Ga6fa6FnG
> - 插件说明：将 Bases 的筛选器和属性菜单限制为仅显示当前活动 Base 文件中实际存在的属性。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['数据处理', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/magma3085/obsidian-bases-property-scope)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bases-property-scope)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/magma3085/obsidian-bases-property-scope/master/README.md)



## 概述

Bases Property Scope 旨在解决 Obsidian 原生 Bases 功能中筛选属性列表过于冗长的问题。原生功能会显示整个库中所有笔记的属性，导致在查找特定属性时效率低下。该插件的核心功能是将 Bases 的筛选和属性菜单限制在当前 Base 结果集相关的属性范围内，从而大幅减少干扰项。它通过动态收集当前视图的数据来精准呈现属性，同时完整保留了原生 Bases 的搜索、图标显示、类型推断及快捷键编辑体验，确保操作流畅性不受影响。

典型使用场景包括管理大型知识库或复杂项目。例如，当你有一个包含数百篇笔记的 Base，且每篇笔记都有数十个不同属性时，原生下拉菜单会显得杂乱无章。启用该插件后，你只能看到当前 Base 中实际存在的属性，快速定位到需要的字段进行筛选或排序。另一个例子是当 Base 基于特定文件夹创建时，插件会自动识别该目录下的属性，避免因为当前视图筛选条件过窄而遗漏同目录下的其他可用属性，让操作更加直观。

相比同类插件，Bases Property Scope 的特色在于其非侵入性和灵活性。它不修改笔记内容或 .base 文件，仅在运行时包装属性元数据，停用后立即恢复原生行为，安全性高。此外，它提供了 Shift 键临时绕过机制，允许用户在需要添加尚未出现在 Base 中的新属性时，快速访问全库属性列表。插件还具备智能兜底机制，能自动处理 file.inFolder 过滤，确保在视图筛选较窄时仍能获取完整的目录属性范围。

使用前需注意，该插件依赖 Obsidian 内部对象结构，目前仅测试至 Obsidian 1.15.1，未来版本更新可能需要适配。它不支持嵌入在 Markdown 笔记中的 Base，仅适用于独立的 .base 标签页。如果 Base 没有文件夹过滤且当前视图筛选后行数为零，仅显示视图配置中明确引用的属性。对于需要频繁在 Base 中动态添加全新属性、且不希望受限于当前数据范围的用户，此插件可能会带来不便，建议谨慎评估需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


