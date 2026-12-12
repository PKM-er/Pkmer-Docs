---
uid: 1796981844114000
title: "Obsidian 插件：AI Workspace"
tags: ["自动化与AI", "第三方工具集成", "效率工具", "obsidian插件"]
description: "通过 Agent Client Protocol (ACP) 将本地 AI 智能体接入你的仓库，支持实时聊天、工具操作审批以及笔记回滚。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：AI Workspace

> [!Note] 插件名片
> - 插件名称：AI Workspace
> - 插件作者：Augusto Mendes
> - 插件说明：通过 Agent Client Protocol (ACP) 将本地 AI 智能体接入你的仓库，支持实时聊天、工具操作审批以及笔记回滚。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/munraitoo13/obsidian-ai-workspace)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ai-workspace)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/munraitoo13/obsidian-ai-workspace/master/README.md)



## 概述

AI Workspace 是一款连接本地 AI 代理与 Obsidian 库的开源插件，核心功能是通过 Agent Client Protocol (ACP) 实现实时聊天、工具审批及笔记回滚。它不直接调用模型 API，而是复用你已安装的本地 CLI 认证，支持 Antigravity、Claude Code、Codex 和 OpenCode 等主流本地代理。插件在左侧边栏提供会话管理，允许创建、搜索、归档或导出对话，并支持通过 `@` 引用笔记、排除特定文件夹以及附加图片或文本文件，让 AI 在理解库上下文的同时保持交互的灵活性。

典型使用场景包括让 AI 辅助整理知识库或执行复杂任务。例如，你可以让 AI 根据多篇笔记生成总结，并通过 `@` 符号精准引用相关文档；或者让 AI 执行代码修改任务，插件会实时展示流式响应和高亮代码块。当 AI 通过工具修改笔记时，你可以直接在聊天界面审批权限请求，确保每一步操作都经过你的确认，从而在自动化与安全性之间取得平衡。

相比同类插件，AI Workspace 的显著特色在于其强大的“回滚”能力。它能追踪由 ACP 文件工具或 Obsidian 事件触发的笔记创建、编辑和删除操作，甚至能捕获 shell 命令如 `rm` 或 `mv` 的影响。通过“Undo to this point”功能，你可以一键恢复聊天历史及库内 Markdown 笔记的变更，极大降低了 AI 误操作的恢复成本。此外，插件将数据本地存储在 SQLite 中，确保隐私安全，且仅支持桌面端，不涉及云端同步。

使用前需注意，该插件仅支持 Obsidian 桌面版（Linux、Windows 已验证，macOS 为实验性支持），移动端不可用。你需预先安装并登录至少一个支持的 ACP 代理 CLI。此外，排除模式仅过滤自动上下文发现，不限制终端命令或操作系统文件访问，实际权限边界取决于 OS 权限。因此，它不适合需要移动端访问、依赖云端同步，或希望完全隔离 AI 对本地文件系统访问权限的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


