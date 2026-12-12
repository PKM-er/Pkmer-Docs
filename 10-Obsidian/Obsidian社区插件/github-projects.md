---
uid: 1796981853465000
title: "Obsidian 插件：GitHub Projects"
tags: ["第三方工具集成", "任务管理", "表格", "效率工具", "obsidian插件"]
description: "查看并编辑 GitHub Projects 的看板和表格，将条目同步到笔记中，并查看它们的链接和依赖关系。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：GitHub Projects

> [!Note] 插件名片
> - 插件名称：GitHub Projects
> - 插件作者：Murat Ambarkutuk
> - 插件说明：查看并编辑 GitHub Projects 的看板和表格，将条目同步到笔记中，并查看它们的链接和依赖关系。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '任务管理', '表格', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/eroniki/obsidian-github-projects)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?github-projects)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/eroniki/obsidian-github-projects/master/README.md)



## 概述

GitHub Projects 插件允许你在 Obsidian 中直接查看和编辑 GitHub Projects v2 的看板与表格，无需切换浏览器。它支持拖拽卡片、修改字段、创建或关联 Issue和 PR，并能将项目中的每个条目同步为独立的笔记文件。这些笔记包含完整的元数据，可直接用于 Dataview 查询，实现项目管理与知识管理的无缝融合。

典型场景包括团队日常迭代管理和个人复杂项目追踪。例如，你可以将 GitHub 上的 Sprint 看板同步到本地，在 Obsidian 中通过 Dataview 查询未完成的任务，并将相关技术文档通过反向链接关联到具体 Issue 上。当你在笔记中修改任务状态时，变更会实时同步回 GitHub，确保团队看到的信息始终最新。

相比其他仅做只读展示或简单同步的插件，其特色在于深度的双向编辑能力和独特的依赖关系图谱。它不仅支持标准的看板和表格视图，还能生成项目依赖图，清晰展示 Epic、子任务及阻塞关系。此外，插件会自动为同步笔记添加基于 GitHub 字段的标签，使 Obsidian 关系图谱能直观反映项目状态，如按状态或负责人聚类显示节点。

使用前需注意，该插件目前处于 Beta 阶段，尚不支持 Roadmap 布局视图，且仅兼容 github.com，不支持 GitHub Enterprise Server。你需要配置具有相应权限的 Personal Access Token，且该 Token 以明文形式存储在本地配置文件中，切勿将其同步至公共仓库。如果你主要使用 GitHub Enterprise 服务器，或希望完全离线使用、不依赖网络 API 进行实时同步，则此插件可能不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


