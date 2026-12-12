---
uid: 1796981887557005
title: "Obsidian 插件：Task ID"
tags: ["任务管理", "第三方工具集成", "自动化与AI", "obsidian插件"]
description: "自动为 Markdown 任务分配唯一的、兼容 Tasks 插件的 ID，比如用于同步到 Morgen.so。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Task ID

> [!Note] 插件名片
> - 插件名称：Task ID
> - 插件作者：maymeow
> - 插件说明：自动为 Markdown 任务分配唯一的、兼容 Tasks 插件的 ID，比如用于同步到 Morgen.so。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['任务管理', '第三方工具集成', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/maymeow/obsidian-task-id)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?task-id)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/maymeow/obsidian-task-id/master/README.md)



## 概述

Task ID 插件旨在为 Markdown 任务列表自动分配唯一的 Tasks 风格标识符（如 🆔 a7x9k2），核心功能是在你编辑任务并离开该行时，安全地追加一个 ID。它专为配合 Morgen 等外部工具设计，确保每个任务都有可靠且唯一的追踪标识，同时完全独立于 Tasks 插件运行，不会修改或移除任何已存在的 ID。

典型使用场景包括日常任务管理与外部同步。例如，当你编写“更新家庭实验室文档”这一任务时，插件会在你光标移开后自动添加 ID，方便 Morgen 识别并同步该任务。另一个场景是整理旧笔记，你可以使用批量命令为整个库中符合特定标签（如 #morgen）的任务一次性补充缺失的 ID，并通过预览功能确认变更范围。

相比同类插件，Task ID 的最大特色在于其“非侵入性”与安全性。它绝不覆盖或规范化现有 ID，无论格式如何均保持原样。此外，它提供了精细的过滤器，允许按标签或文件夹限定 ID 生成范围，并内置重复 ID 检查功能，能只读地列出冲突位置而不做任何修改。这种设计确保了数据完整性，避免了因自动化工具导致的意外数据丢失。

使用前需注意，该插件主要服务于需要外部工具追踪 ID 的用户，若仅做本地笔记管理且无需同步，可能显得多余。它不处理代码块内的任务，且依赖 Obsidian 的编辑事件触发，通过其他插件或同步工具修改的文件不会自动触发 ID 生成。对于已完成的任务，默认不生成 ID，需手动开启设置。建议先在少量任务上测试与 Morgen 的兼容性，再应用于整个库。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


