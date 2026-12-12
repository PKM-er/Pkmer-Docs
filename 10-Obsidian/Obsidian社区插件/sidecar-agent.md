---
uid: 1796981885527006
title: "Obsidian 插件：Sidecar Agent"
tags: ["自动化与AI", "第三方工具集成", "搜索与排序", "界面优化", "效率工具", "obsidian插件"]
description: "在侧边栏的真实终端里运行 Claude Code 和 Antigravity，支持会话列表、搜索、带可点击链接的阅读视图，以及按会话切换模型和设置用量限制。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Sidecar Agent

> [!Note] 插件名片
> - 插件名称：Sidecar Agent
> - 插件作者：Manuel Niehues
> - 插件说明：在侧边栏的真实终端里运行 Claude Code 和 Antigravity，支持会话列表、搜索、带可点击链接的阅读视图，以及按会话切换模型和设置用量限制。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '第三方工具集成', '搜索与排序', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/manuelniehues/obsidian-sidecar-agent)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?sidecar-agent)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/manuelniehues/obsidian-sidecar-agent/master/README.md)



## 概述

Sidecar Agent 将 Claude Code 和 Antigravity 的官方命令行工具嵌入 Obsidian 右侧边栏，提供真实的伪终端环境。它不重写代理逻辑，而是直接启动官方 CLI，确保斜杠命令、文件引用和权限提示等原生功能完整可用。插件在此基础上补充了侧边栏缺失的管理能力，如可搜索的会话列表、阅读视图以及针对笔记工作的便捷功能，让你无需切换窗口即可在笔记旁直接运行 AI 代理。

典型场景包括：当你正在阅读一篇长文档时，开启“当前笔记”过滤器，快速找到之前读取或编辑过该笔记的会话，直接恢复上下文继续提问；或者在写作时，利用阅读视图将 Claude 的回答渲染为带有可点击双链的 Markdown 笔记，方便直接引用或跳转。此外，你可以从编辑器或文件浏览器直接拖拽笔记到终端，让 AI 基于当前选中的文本进行总结或改写，实现无缝的笔记辅助工作流。

相比其他集成方案，Sidecar Agent 的核心优势在于“真实终端”体验与深度笔记集成的平衡。它支持会话在 Obsidian 重启后继续运行，避免中断长任务；提供每会话独立的模型切换，不影响全局设置；并实时监控用量限额与上下文窗口填充情况，防止意外超额或溢出。此外，它支持将聊天历史同步为库内笔记，方便跨设备通过 Obsidian Sync 访问和继续对话，这是多数同类插件不具备的持久化能力。

使用前请注意，该插件仅支持 macOS 系统，且需本地安装 Python 3 及对应的 CLI 工具。它不适合需要完全离线运行或希望 AI 直接修改文件而不经过终端确认的用户。如果你主要依赖 Windows 环境，或希望 AI 代理在后台静默运行而不需要实时终端交互，此插件可能不是最佳选择。建议先确认已登录 Claude 或 Google 账户，并熟悉基本 CLI 操作后再启用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


