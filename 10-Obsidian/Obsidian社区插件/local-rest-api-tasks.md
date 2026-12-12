---
uid: 1796981862692000
title: "Obsidian 插件：Local REST API + Tasks"
tags: ["任务管理", "第三方工具集成", "自动化与AI", "obsidian插件"]
description: "通过 Local REST API 及其 MCP 服务器，对 Tasks 插件中的任务进行列表查看、创建、更新、切换和删除。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Local REST API + Tasks

> [!Note] 插件名片
> - 插件名称：Local REST API + Tasks
> - 插件作者：Marek Filipek
> - 插件说明：通过 Local REST API 及其 MCP 服务器，对 Tasks 插件中的任务进行列表查看、创建、更新、切换和删除。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['任务管理', '第三方工具集成', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/highpriest/obsidian-local-rest-api-tasks)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?local-rest-api-tasks)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/highpriest/obsidian-local-rest-api-tasks/master/README.md)



## 概述

Local REST API + Tasks 将 Obsidian Tasks 插件的任务管理功能通过本地 REST API 和 MCP 服务器暴露出来，允许外部程序直接对笔记中的任务进行列表查询、创建、更新、切换状态及删除操作。它直接读取 Tasks 插件的缓存数据，并严格遵循 Tasks 的 Emoji 格式写入，确保任务在编辑器中的显示与行为保持一致。

典型场景包括通过脚本或自动化流程批量处理任务。例如，你可以编写一个定时脚本，每天早晨自动从 API 获取所有逾期且未完成的待办事项，并推送到手机通知栏；或者利用 MCP 服务器，让 AI 助手直接读取当前活跃笔记中的任务列表，并根据上下文智能地创建或更新任务状态，无需手动在 Obsidian 界面中操作。

相比其他仅支持只读查询的插件，该插件支持完整的任务生命周期管理，包括移动任务及其嵌套子项到其他笔记或标题下，以及执行最多 100 个操作的批量处理。它完美复现了 Tasks 插件的核心逻辑，如重复任务的日期更新和依赖关系处理，使得通过 API 操作的任务在编辑器中表现与手动操作无异，保持了数据的一致性。

使用前需注意，该插件本身不实施任何写入权限策略，任何持有 API 密钥的客户端均可修改任意笔记的任务，若需限制写入范围需在客户端自行实现。此外，任务 ID 基于行号生成，一旦任务位置变动，旧 ID 将失效并返回冲突错误，需重新获取最新 ID。它不适合需要严格细粒度权限控制、或希望完全脱离 Obsidian 桌面端独立运行任务管理的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


