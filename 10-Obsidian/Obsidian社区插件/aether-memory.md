---
uid: 1796981843811006
title: "Obsidian 插件：Aether Memory"
tags: ["自动化与AI", "第三方工具集成", "数据处理", "obsidian插件"]
description: "通过 MCP 让你的 AI 智能体拥有来自仓库的记忆。它将笔记同步到本地的 aether-mcp 服务器，并让私密笔记保留在磁盘上。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Aether Memory

> [!Note] 插件名片
> - 插件名称：Aether Memory
> - 插件作者：chogerlate
> - 插件说明：通过 MCP 让你的 AI 智能体拥有来自仓库的记忆。它将笔记同步到本地的 aether-mcp 服务器，并让私密笔记保留在磁盘上。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['自动化与AI', '第三方工具集成', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/muninn-hq/aether-memory)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?aether-memory)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/muninn-hq/aether-memory/master/README.md)



## 概述

Aether Memory 旨在解决 AI 助手缺乏用户个人知识库上下文的问题，它通过 MCP 协议将 Obsidian 笔记库同步至本地 aether-mcp 服务器，使 Claude、Cursor 等 AI 代理能够读取你的笔记内容。该插件的核心价值在于构建了一个隐私优先的记忆层，确保你的知识资产能被 AI 安全地调用，同时保持数据在本地磁盘上的控制权，无需将敏感信息上传至不可控的云端。

典型使用场景包括日常知识管理与 AI 辅助创作。例如，当你使用 Cursor 编写代码或文档时，AI 可以自动检索你笔记库中关于特定技术栈的历史记录，提供更具针对性的建议；或者在整理个人想法时，AI 代理会基于你过往的笔记提出新的记忆建议，你只需在侧边栏的收件箱中快速批准或拒绝，即可将碎片化信息转化为结构化的长期记忆。

相比同类插件，Aether Memory 的最大特色在于其严格的客户端隐私边界。标记为 `aether_tier: private` 或匹配 `.aetherignore` 规则的笔记会在本地被过滤，绝不离开磁盘，只有公开笔记才会通过 SHA-256 增量推送至服务器。此外，它引入了“人在回路”的记忆审查机制，AI 生成的记忆必须经过用户手动确认才能进入最终的记忆库，避免了 AI 幻觉直接污染个人知识库的风险，并支持通过 Git 进行团队间的记忆同步。

使用前需注意，该插件必须配合独立运行的 aether-mcp 服务器使用，需确保本地端口畅通或配置好远程网关连接。它不适合那些希望完全自动化、无需人工干预记忆写入的用户，因为核心流程依赖于用户对 AI 提议的主动审查。同时，若你的笔记库极度庞大且对同步延迟极其敏感，其默认的防抖机制可能需要根据网络环境调整，以确保实时同步的流畅性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


