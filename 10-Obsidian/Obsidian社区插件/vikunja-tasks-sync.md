---
uid: 1796981895085000
title: "Obsidian 插件：Vikunja Tasks Sync"
tags: ["任务管理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "与自托管的 Vikunja 实现任务双向同步。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vikunja Tasks Sync

> [!Note] 插件名片
> - 插件名称：Vikunja Tasks Sync
> - 插件作者：Valentin Britvich
> - 插件说明：与自托管的 Vikunja 实现任务双向同步。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['任务管理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/peoneer/obsidian-vikunja)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vikunja-tasks-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/peoneer/obsidian-vikunja/master/README.md)



## 概述

Vikunja Tasks Sync 实现了 Obsidian 笔记与自托管 Vikunja 任务系统之间的双向同步。它允许用户通过标签或全库模式，将 Markdown 中的待办事项与远程服务器实时联动。核心功能在于解析兼容 Obsidian Tasks 插件的语法，支持状态、截止日期、时间、优先级及项目路由等字段，并在笔记中通过隐藏 ID 追踪任务状态，确保本地编辑与远程数据的一致性。

典型使用场景包括日常任务管理与跨设备协作。例如，你可以在 Obsidian 中用 `#vikunja` 标签标记一组任务，修改后同步至 Vikunja，随后在手机 Vikunja App、Siri 或小组件中查看并更新状态，这些变更会自动拉回至指定的 Markdown 笔记中。另一种场景是利用快速添加命令，在命令面板中直接创建带有特定日期和优先级的任务，并选择是否插入当前笔记，从而快速构建结构化的任务清单。

相比同类插件，该工具的特色在于其“三方冲突安全”的协调机制，通过追踪最后同步快照，避免离线编辑导致的数据覆盖。此外，它支持在 Vikunja 任务描述中生成 Obsidian 反向链接，方便从任务端直接跳转回笔记。这种设计不仅保留了 Markdown 的灵活性，还增强了任务与知识管理之间的关联性，适合希望统一任务与笔记工作流的用户。

使用前需注意，该插件要求用户自行搭建并维护 Vikunja 服务器（版本 0.24+），并生成 API Token 进行配置，不适合仅依赖云端服务或无自托管能力的用户。若你不需要与外部任务系统同步，或偏好纯本地任务管理，此插件可能增加不必要的复杂性。此外，同步范围可通过标签或全库切换，建议初期使用标签模式以控制同步范围，避免意外修改大量笔记。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


