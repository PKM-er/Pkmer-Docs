---
uid: 1796981847995000
title: "Obsidian 插件：Connect with AI"
tags: ["自动化与AI", "第三方工具集成", "效率工具", "obsidian插件"]
description: "在 Obsidian 侧边栏里和 Codex 或 Claude Code 聊天。你可以附上笔记、批准工具操作，还能恢复已保存的会话。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Connect with AI

> [!Note] 插件名片
> - 插件名称：Connect with AI
> - 插件作者：heungson
> - 插件说明：在 Obsidian 侧边栏里和 Codex 或 Claude Code 聊天。你可以附上笔记、批准工具操作，还能恢复已保存的会话。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/heungson/obsidian-connect-with-ai)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?connect-with-ai)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/heungson/obsidian-connect-with-ai/master/README.md)



## 概述

Connect with AI 将 Codex 或 Claude Code 的命令行能力直接嵌入 Obsidian 侧边栏，让你无需切换窗口即可在笔记环境中与 AI 交互。它复用你已登录的本地 CLI 配置，支持将当前笔记、选中段落、文本文件或图片作为上下文附件发送给模型。核心功能包括流式输出 Markdown 回答、处理工具执行权限审批，以及恢复保存的会话历史，使 AI 辅助写作与代码处理能无缝融入你的知识管理工作流。

典型场景包括在撰写技术文档时，选中一段复杂的代码或概念，通过右键菜单将其附加到聊天中，让 AI 基于该具体片段进行解释或重构，而非泛泛而谈。另一个场景是处理长文档时，直接附加整篇笔记作为背景，询问关于其中特定章节的问题，AI 能结合全文上下文给出更精准的回答，且附件在发送后会自动清除，保持界面整洁。

相比其他集成方案，该插件强调“原生”与“轻量”，它不嵌入提供商庞大的 IDE 扩展，而是调用你系统中已存在的 CLI 可执行文件，避免了重复登录或 API 密钥管理。它支持精细的权限控制，默认以只读模式运行，允许你审查并批准具体的工具操作（如文件修改），并在界面上清晰展示变更差异。此外，它区分了不同提供商的会话管理逻辑，允许你在 Codex 和 Claude 之间切换，且各自保留独立的模型偏好和历史记录。

使用前需确保已安装并登录对应的 CLI 工具（Codex 或 Claude Code），插件本身不捆绑这些可执行文件。它主要面向桌面端用户，且对 CLI 版本有一定兼容性要求，若 CLI 更新频繁，可能需要等待插件适配。如果你需要完全脱离本地 CLI 依赖、仅通过 API 密钥直接调用云端模型，或者需要在移动端使用，此插件并不适合。此外，它不提供完整的终端命令接口，仅支持有限的本地客户端命令，复杂的系统级操作仍需回到传统终端完成。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


