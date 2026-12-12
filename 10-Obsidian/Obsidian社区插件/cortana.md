---
uid: 1796981848301001
title: "Obsidian 插件：Cortana"
tags: ["自动化与AI", "效率工具", "任务管理", "obsidian插件"]
description: "跟你的仓库聊聊吧。Cortana 是一个由 Claude Code、Codex 或 Antigravity 驱动的语音助手，支持简报和看板打卡。默认使用本地语音。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Cortana

> [!Note] 插件名片
> - 插件名称：Cortana
> - 插件作者：Fabian Ferno
> - 插件说明：跟你的仓库聊聊吧。Cortana 是一个由 Claude Code、Codex 或 Antigravity 驱动的语音助手，支持简报和看板打卡。默认使用本地语音。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '效率工具', '任务管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/fabianferno/obsidian-cortana)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?cortana)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/fabianferno/obsidian-cortana/master/README.md)



## 概述

Cortana 将本地已安装的 Claude Code、Codex 或 Antigravity 编程代理转化为语音助手，让你通过对话直接管理 Obsidian 笔记库。它利用本地 Whisper 进行语音识别，并调用操作系统自带语音进行回复，无需额外申请 AI 账号或 API 密钥。核心功能包括查询笔记、移动看板卡片以及执行晨间、午间和晚间的例行检查，旨在成为你的数字问责伙伴，而不仅仅是一个聊天框。

典型场景包括早晨让助手简报今日待办事项，或在晚间回顾当天的进度。例如，你可以直接询问“我接下来该做什么”，它会结合看板状态给出建议；或者在对话中提到某个新想法，它会自动将其归档到捕获文件夹，并在每日整理时将其转化为正式笔记。这种交互方式让笔记管理从手动操作变为自然语言驱动，显著降低了记录和维护笔记的认知负担。

相比同类插件，Cortana 的特色在于其“自我维护”的第二大脑能力。它会将对话中提到的信息自动归档，并每日整理捕获文件夹中的笔记，同时严格保留用户原始措辞，拒绝丢失任何内容的重写。此外，它支持通过 MCP 协议作为其他 AI 应用（如 Cursor、Gemini CLI）的统一记忆接口，让多个工具共享同一套笔记库和上下文规则，确保信息在不同 AI 工具间的一致性。

使用前需注意，该插件仅限桌面端（macOS、Windows、Linux）使用，且当前为早期版本（0.2.0），可能存在不稳定情况。它不适合仅希望使用云端语音服务或不想在本地运行编程代理的用户。由于插件会驱动 CLI 在电脑上运行程序并在库外保存状态文件，用户需理解其权限机制。此外，它不会读取或写入每日笔记文件夹，若你的工作流高度依赖每日笔记的自动修改，此插件可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


