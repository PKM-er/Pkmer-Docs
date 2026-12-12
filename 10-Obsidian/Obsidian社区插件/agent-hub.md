---
uid: 1796981851040000
title: "Obsidian 插件：DuoAI-Agent-hub"
tags: ["自动化与AI", "第三方工具集成", "安全与隐私", "效率工具", "obsidian插件"]
description: "在仓库中运行 QwenWork、Qoder CN、WorkBuddy、Claude Code、Codex 和 Doubao 智能体，内置协议、一键浏览器登录、仅限仓库的工具以及三级权限确认。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：DuoAI-Agent-hub

> [!Note] 插件名片
> - 插件名称：DuoAI-Agent-hub
> - 插件作者：sxpwx
> - 插件说明：在仓库中运行 QwenWork、Qoder CN、WorkBuddy、Claude Code、Codex 和 Doubao 智能体，内置协议、一键浏览器登录、仅限仓库的工具以及三级权限确认。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '第三方工具集成', '安全与隐私', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/sxpwx/DuoAI-Agent-hub)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?agent-hub)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/sxpwx/DuoAI-Agent-hub/master/README.md)



## 概述

DuoAI-Agent-hub 允许你在 Obsidian 中直接调用千问办公、Claude Code、Codex 等多种 AI Agent 来操作笔记库。它内置了主流模型的协议实现，无需额外安装命令行工具，即可通过侧边栏聊天界面发起任务。插件严格限制 Agent 仅能操作当前 Vault，并默认对重要操作进行确认，确保在利用 AI 整理或生成内容时，你的本地数据始终处于可控范围内。

典型场景包括让 AI 自动搜索并整理分散的笔记，或从网页抓取正文插入到指定文档中。例如，你可以让 Agent 执行联网搜索，将结果汇总后写入新笔记，并自动下载相关图片存入本地。此外，它支持会话管理，你可以随时查看、删除或继续最近 50 个历史对话，AI 会自动携带上下文，方便你分阶段完成复杂的知识整理工作。

相比其他插件，其特色在于“三级权限网关”与“停止即停”机制。读取操作无需确认，写入需弹窗确认，删除则需红色强确认并移入回收站，防止误操作。同时，它提供了完整的进程树终止功能，一旦你点击停止，所有待确认弹窗和后台进程会立即关闭，界面瞬间恢复，避免了 AI 失控带来的焦虑。界面支持中英双语，且模型列表与官方客户端保持一致，支持动态拉取。

使用前需注意，该插件仅支持桌面端及本地文件系统 Vault。千问办公和 Qoder CN 的登录态有效期约为 10 天，过期需重新授权；WorkBuddy 依赖官方 CLI，虽可自动安装但需额外配置。如果你需要跨设备同步 AI 聊天记录，或希望 AI 能访问 Vault 之外的系统文件，此插件并不适合，因为它的设计初衷是严格隔离，仅服务于本地笔记库的安全自动化。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


