---
uid: 1796981890346000
title: "Obsidian 插件：Todoist One-Way Sync"
tags: ["任务管理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "将 Obsidian 中的 #todoist Markdown 任务推送到 Todoist。Obsidian 始终是数据的唯一可信来源。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Todoist One-Way Sync

> [!Note] 插件名片
> - 插件名称：Todoist One-Way Sync
> - 插件作者：Sandro Hörler
> - 插件说明：将 Obsidian 中的 #todoist Markdown 任务推送到 Todoist。Obsidian 始终是数据的唯一可信来源。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['任务管理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/sandrohoerler/obsidian-todoist-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?todoist-one-way)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/sandrohoerler/obsidian-todoist-sync/master/README.md)



## 概述

Todoist One-Way Sync 是一款专为 Obsidian 用户设计的轻量级插件，旨在解决笔记任务与待办应用之间的同步痛点。它的核心功能是将 Obsidian 笔记中以 Markdown 复选框形式记录的任务，单向推送到 Todoist 账户。该插件确立了 Obsidian 作为唯一数据源的绝对地位，通过识别任务行末尾的 `#todoist` 标签，在笔记保存时自动触发同步机制，确保 Todoist 端始终接收最新或更新的任务状态，而不会反向导入任何数据。

典型使用场景适用于那些习惯在笔记中规划工作，同时希望利用 Todoist 移动端进行快速查看或管理的用户。例如，当你在一篇项目文档中写下 `- [ ] 完成 PEMA 文档 #todoist` 并保存笔记时，插件会自动在 Todoist 中创建对应任务，并将生成的唯一 ID 标记回写到笔记中。若你在 Obsidian 中勾选该复选框，Todoist 中的对应任务也会随之关闭；反之，若取消勾选，Todoist 中的任务则会重新开启，实现了基于笔记操作的任务状态联动。

相比市面上常见的双向同步插件，该工具的最大特色在于其严格的单向同步逻辑。它刻意避免了复杂的双向冲突检测机制，确保 Todoist 端直接做出的任何修改（如手动标记完成或修改标题）都会被忽略，并在下一次 Obsidian 同步时被覆盖。这种设计简化了数据流向，防止了因两端同时编辑导致的数据混乱，特别适合将 Obsidian 视为“单一事实来源”的工作流，让笔记管理保持纯粹的只读输出特性。

在使用前需注意，该插件目前处于 MVP 阶段，功能较为精简。它不支持同步截止日期、优先级、标签或子任务，且删除 Obsidian 中的任务行并不会删除 Todoist 中已存在的任务。此外，切勿手动编辑笔记中自动生成的 `todoist-id` 标记，否则可能导致同步异常或重复创建任务。如果你需要精细的任务属性同步，或依赖 Todoist 作为主要编辑入口，这款插件可能无法满足需求。同时，请留意 API Token 存储在本地配置文件中，若使用 Vault 同步服务，建议排除该文件以保护隐私。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


