---
uid: 1796981843967005
title: "Obsidian 插件：AI Connected"
tags: ["第三方工具集成", "自动化与AI", "效率工具", "obsidian插件"]
description: "通过 MCP 将 AI 智能体（如 Claude Code、Cursor、Cline 等）连接到你的仓库，并内置了一个懂仓库的智能体聊天面板。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：AI Connected

> [!Note] 插件名片
> - 插件名称：AI Connected
> - 插件作者：Mark
> - 插件说明：通过 MCP 将 AI 智能体（如 Claude Code、Cursor、Cline 等）连接到你的仓库，并内置了一个懂仓库的智能体聊天面板。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/arcticat14/obsidian-ai-connected)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ai-connected)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/arcticat14/obsidian-ai-connected/master/README.md)



## 概述

AI Connected 旨在将 Obsidian 笔记库转化为 AI Agent 可直接操作的工作区。它通过运行本地 MCP 服务器，让 Claude Code、Cursor 等外部客户端能够搜索、阅读和修改笔记；同时提供内置的 Agent 对话面板，支持在 Obsidian 侧边栏内直接调用模型，通过 15 个标准工具对笔记进行创建、追加、局部修改及移动等操作，实现本地化的智能笔记管理。

典型场景包括：在编写代码或文档时，通过 Cursor 等编辑器直接查询 Obsidian 中的项目背景资料，无需手动复制粘贴；或在 Obsidian 内部，让 AI 自动将散乱的日记整理成待办事项，或找出与当前笔记相关但未建立链接的其他文档，从而提升知识管理的效率与连贯性。

相比仅支持读取的插件，AI Connected 提供了完整的读写能力，且内置 Agent 支持多轮工具调用与流式输出。其对话历史会自动持久化，支持搜索、分组及一键导出为笔记，解决了对话记录易丢失的问题。此外，插件对 API Key 采用 AES-256-GCM 强制加密存储，并在执行覆盖或删除等破坏性操作前提供二次确认，显著提升了数据安全性。

需注意，MCP 服务器仅支持桌面端，移动端虽可使用对话面板但无法接入外部 MCP 客户端。由于 AI 客户端能读取库内全部 Markdown 内容，请仅连接信任的服务商。该插件不适合需要完全离线且无本地模型支持的用户，也不建议在不了解 AI 操作风险的情况下开启写入权限，以免误改重要笔记。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


