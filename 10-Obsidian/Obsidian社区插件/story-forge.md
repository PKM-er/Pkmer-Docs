---
uid: 1796981886512003
title: "Obsidian 插件：Story Forge"
tags: ["编辑工具", "模板与链接处理", "导航与状态栏", "obsidian插件"]
description: "从 frontmatter 中展示你故事里的实体：在 Anvil 里浏览和编辑它们，还能在 Workbench 里看到当前笔记所链接的实体。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Story Forge

> [!Note] 插件名片
> - 插件名称：Story Forge
> - 插件作者：Marcus Breiden
> - 插件说明：从 frontmatter 中展示你故事里的实体：在 Anvil 里浏览和编辑它们，还能在 Workbench 里看到当前笔记所链接的实体。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '模板与链接处理', '导航与状态栏', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mmomm-org/obsidian-story-forge)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?story-forge)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mmomm-org/obsidian-story-forge/master/README.md)



## 概述

Story Forge 专为在 Obsidian 中构建长篇故事的用户设计，核心功能是将分散的笔记实体转化为可视化的创作界面。它通过读取笔记的 Frontmatter 属性和 Wiki 链接，自动生成包含角色、地点及世界观设定的卡片视图。插件提供两个主要工作区：Anvil 视图展示故事全貌，包括场景时间线、剧情网格、情节线及状态看板；Workbench 侧边栏则实时追踪当前打开笔记的关联信息，如场景涉及的人物与地点，帮助创作者在写作时快速回顾上下文。

典型使用场景包括长篇小说的架构梳理与日常写作辅助。例如，在规划章节时，你可以打开 Anvil 视图，通过拖拽卡片调整剧情线顺序，或在时间线上直观检查场景发生的先后逻辑。在撰写具体章节时，Workbench 会显示该场景关联的所有角色和地点卡片，让你无需切换窗口即可确认人物设定或地点细节，确保叙事连贯性。

与同类插件相比，Story Forge 的最大特色在于其“无网络”与“数据主权”设计。它不发送任何遥测数据，不依赖云端服务，所有故事数据完全保留在本地笔记中，插件仅作为视图层存在，不拥有你的故事数据。此外，它具备独立的撤销历史机制，专门记录对 Frontmatter 字段的修改，即使误操作也能轻松回退，降低了编辑元数据的风险。

使用前需注意，该插件依赖 Dataview 插件运行部分集合功能，且需要手动配置故事文件的模板与 Schema。它不适合仅使用纯文本写作、不习惯维护结构化 Frontmatter 的用户，也不适合需要实时多人协作或云端同步的场景。如果你希望保持笔记的纯文本形态，或不需要复杂的剧情可视化看板，此插件可能并非必需。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


