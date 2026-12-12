---
uid: 1796981850027006
title: "Obsidian 插件：Dendrite - Branching AI Chat"
tags: ["自动化与AI", "文字处理", "效率工具", "obsidian插件"]
description: "分支聊天、维护 Markdown 知识库，并检查发送给模型的内容。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Dendrite - Branching AI Chat

> [!Note] 插件名片
> - 插件名称：Dendrite - Branching AI Chat
> - 插件作者：Dmitry Schagin
> - 插件说明：分支聊天、维护 Markdown 知识库，并检查发送给模型的内容。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/4ashk1n/Dendrite)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?dendrite-chat)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/4ashk1n/Dendrite/master/README.md)



## 概述

Dendrite - Branching AI Chat 旨在解决传统线性对话难以回溯和扩展的问题，其核心功能是将 AI 对话转化为可视化的分支结构。它允许用户从任意回复处创建新分支，并在画布上直观地连接不同对话路径。同时，插件支持将 Markdown 笔记、文档作为上下文关联到特定分支，并能在画布旁直接打开聊天窗口，实现对话与知识图谱的无缝交互，帮助用户构建结构化的项目记忆。

典型使用场景包括复杂问题的多路径探索与长文档处理。例如，在研究一个技术难题时，你可以从初始提问分叉出多个假设分支，分别深入探讨，并在画布上对比不同路径的结果。另一个场景是处理长篇 PDF 或 DOCX 文件，你可以将其拖入画布并链接到当前分支，插件可生成 Markdown 摘要替代全文进入上下文，从而在保持信息完整性的同时节省 Token 预算，让 AI 基于关键摘要进行精准回答。

相比同类插件，Dendrite 的最大特色在于其透明的上下文管理机制。画布会实时高亮显示当前请求中包含的消息和来源，当历史对话超出预算被截断时，也会明确标记省略边界，让用户清楚知道模型看到了什么。此外，它支持将带有标签的 Markdown 记忆条目链接回源回复，形成可复用的知识库。插件还具备多项目隔离能力，允许用户通过菜单切换不同项目的聊天、画布和记忆，同时保持全局偏好设置的一致性。

使用前需注意，该插件仅支持桌面版 Obsidian 1.11.4 及以上版本。虽然内置的 Mock 模式可离线体验，但实际使用 Codex、ChatGPT 或兼容 API 时，需确保相应账户权限或 API 密钥有效，且数据会发送至对应服务商。插件会将聊天记录、项目笔记和来源文件存储在 Vault 内的 `Dendrite/` 文件夹中。如果你只需要简单的单轮问答，或希望完全避免本地文件被读取（尽管 Codex 有权限控制），这款侧重深度上下文管理和本地知识整合的插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


