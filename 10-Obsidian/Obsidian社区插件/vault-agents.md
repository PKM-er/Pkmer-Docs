---
uid: 1796981892694000
title: "Obsidian 插件：Vault Agents"
tags: ["自动化与AI", "第三方工具集成", "效率工具", "obsidian插件"]
description: "多智能体 AI 编排器：将本地 CLI 智能体（Antigravity、OpenCode、Hermes、Pi）直接连接到你的仓库。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault Agents

> [!Note] 插件名片
> - 插件名称：Vault Agents
> - 插件作者：Giulio Mapelli
> - 插件说明：多智能体 AI 编排器：将本地 CLI 智能体（Antigravity、OpenCode、Hermes、Pi）直接连接到你的仓库。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/godjeam/vault-agents)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vault-agents)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/godjeam/vault-agents/master/README.md)



## 概述

Vault Agents 将本地命令行 AI 代理（如 Antigravity、OpenCode、Hermes 和 Pi）直接接入你的 Obsidian 库，让你无需离开笔记软件即可与多个 AI 进行对话。它支持在聊天界面中切换不同的代理和模型，通过 `@` 符号直接引用库内笔记作为上下文，并允许你实时审批工具权限、检查工具调用详情。这种设计旨在将强大的本地 AI 能力无缝融入日常笔记工作流，实现从提问到获取基于个人知识库回答的一体化体验。

典型场景包括基于个人笔记库的深度问答和文档处理。例如，你可以用 `@` 附加几篇项目笔记，询问 AI 总结其中的关键决策逻辑，AI 会结合这些上下文给出精准回答。另一个场景是处理非文本文件，插件支持将 PDF、Word 或 Excel 文档转换为 Markdown 并发送给 AI 分析，方便你直接让 AI 解读复杂的表格或扫描件内容，而无需手动复制粘贴文本。

相比其他 Obsidian AI 插件，Vault Agents 的核心特色在于其“多代理编排”能力和对本地 CLI 的深度集成。它不依赖单一的云端 API，而是利用你已安装的本地命令行工具，支持在 Antigravity、OpenCode 等不同代理间灵活切换。此外，它提供了细粒度的控制，如独立的“Effort”选择器、实时的上下文用量条，以及针对 Antigravity 的交互式权限审批卡片，让你能更精细地管理 AI 的行为和成本，同时保持对数据流向的掌控。

使用前需确保系统中已安装至少一个支持的 CLI 工具（如 `agy` 或 `opencode`）及 `sqlite3`，且仅支持桌面版 Obsidian。如果你希望使用云端 API 而非本地 CLI，或者需要移动端支持，该插件并不适合。此外，虽然默认禁用了自动审批和远程媒体加载以保障安全，但需注意聊天历史默认以明文存储在库中，若使用同步插件，这些记录也会被同步，敏感用户应留意隐私设置。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


