---
uid: 1796981892746000
title: "Obsidian 插件：Vault CLI Agent"
tags: ["自动化与AI", "第三方工具集成", "效率工具", "obsidian插件"]
description: "多提供商 AI 智能体侧边栏，由你本地的订阅版 CLI 驱动，支持聚焦笔记上下文、标记文本摘录以及仓库遍历。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault CLI Agent

> [!Note] 插件名片
> - 插件名称：Vault CLI Agent
> - 插件作者：ossianhempel
> - 插件说明：多提供商 AI 智能体侧边栏，由你本地的订阅版 CLI 驱动，支持聚焦笔记上下文、标记文本摘录以及仓库遍历。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ossianhempel/obsidian-vault-agent)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vault-cli-agent)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ossianhempel/obsidian-vault-agent/master/README.md)



## 概述

Vault CLI Agent 将你本地已订阅的 AI 编码与写作命令行工具（如 Claude Code、Codex等）接入 Obsidian 侧边栏。它无需在插件内配置额外的 API 密钥，而是直接调用你电脑上已登录的本地 CLI 进程。核心功能在于为这些 AI 代理提供精准的上下文：它能自动追踪你当前正在编辑的笔记，提取其路径、标签、光标位置及所在标题，并将这些信息连同你的提问一起发送给 AI，从而让回答更贴合你当下的工作场景。

想象你正在撰写一篇技术文档，选中了一段复杂的代码逻辑，通过右键菜单选择“询问选区”，AI 就能结合该段代码及其上下文进行解释。或者当你需要整理笔记结构时，利用“模式匹配”功能，AI 可以自动查找并附带所有符合特定正则表达式的文本片段，帮助你快速梳理全库中的相关概念，无需手动复制粘贴。

相比其他通用 AI 插件，该工具的最大特色是深度整合了 Obsidian 的本地文件系统与 CLI 生态。它自动注入 `AGENTS.md` 等配置指令，并支持通过 `obsidian` CLI 执行搜索、反向链接查询等库内操作。此外，它区分“只读询问”与“代理编辑”两种模式，默认处于安全模式，仅在明确授权后才允许 AI 修改或创建笔记，平衡了效率与数据安全。

需要注意的是，该插件仅支持桌面版 Obsidian，且必须预先安装并登录至少一个受支持的本地 CLI 工具。数据虽存储在本地，但对话内容会经由你的订阅账户传输至第三方 AI 服务商，隐私取决于该服务商的政策。如果你希望完全离线运行、不依赖任何外部订阅服务，或者需要移动端支持，这款插件并不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


