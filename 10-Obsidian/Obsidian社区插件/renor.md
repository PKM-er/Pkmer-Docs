---
uid: 1796981881397000
title: "Obsidian 插件：Renor"
tags: ["自动化与AI", "文件管理", "第三方工具集成", "obsidian插件"]
description: "把你选定的文件夹共享给 AI 助手的记忆，看看它们存了什么，还能问问它们知道些什么。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Renor

> [!Note] 插件名片
> - 插件名称：Renor
> - 插件作者：Renor
> - 插件说明：把你选定的文件夹共享给 AI 助手的记忆，看看它们存了什么，还能问问它们知道些什么。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['自动化与AI', '文件管理', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/renorai/renor-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?renor)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/renorai/renor-obsidian/master/README.md)



## 概述

Renor 将你的 Obsidian 笔记库转化为 AI 智能体的长期记忆。你只需在设置中勾选希望共享的文件夹，Claude、ChatGPT 或 Cursor 等 AI 工具即可通过 Renor 服务读取这些内容。同时，AI 智能体生成的新记忆会自动以笔记形式同步回你的库中，形成“你写它读、它写你存”的双向记忆闭环，让 AI 真正记住你的工作上下文。

想象你在编写项目文档时，需要回顾之前与 AI 讨论过的架构决策。通过命令面板执行“Ask Renor”，你可以直接询问 AI 记忆中保存的相关内容，并将答案插入当前笔记。或者，当你让 AI 整理会议记录后，这些整理好的笔记会自动出现在指定的 `Renor/` 文件夹中，方便你后续查阅和归档，无需手动复制粘贴。

相比其他仅做单向同步的插件，Renor 的核心特色在于其精细的隐私控制与实时同步机制。它默认不共享任何内容，且永久排除隐私文件夹、`Renor/` 目录及 Obsidian 设置文件。此外，它采用“编辑即替换”的策略，确保 AI 永远只看到笔记的最新版本，避免记忆冲突。API 密钥存储在 Obsidian 的安全存储中，而非插件配置文件，极大降低了泄露风险。

使用前需注意，该插件依赖 Renor 云端服务，必须注册账号并配置 API 密钥。它不适合需要完全离线运行或自托管 MCP 服务器（因缺乏 OAuth 流程）的用户。另外，单篇笔记超过 64 KiB 或包含敏感密钥时会被自动拦截，不会同步至云端。若你希望 AI 直接读取本地文件而非通过云端中转，建议改用自托管引擎模式，而非此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


