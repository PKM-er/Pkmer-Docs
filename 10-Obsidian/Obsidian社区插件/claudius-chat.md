---
uid: 1796981847063007
title: "Obsidian 插件：Claudius Chat"
tags: ["自动化与AI", "移动端优化", "第三方工具集成", "obsidian插件"]
description: "在侧边栏或标签页里和 Claude 聊天，桌面端和移动端都支持。Agent 跑在你自己托管的服务器上，所以设备休眠时，会话也不会中断。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Claudius Chat

> [!Note] 插件名片
> - 插件名称：Claudius Chat
> - 插件作者：Benjamin Reitzammer
> - 插件说明：在侧边栏或标签页里和 Claude 聊天，桌面端和移动端都支持。Agent 跑在你自己托管的服务器上，所以设备休眠时，会话也不会中断。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '移动端优化', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/benjmin-r/obsidian-claudius-chat)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?claudius-chat)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/benjmin-r/obsidian-claudius-chat/master/README.md)



## 概述

Claudius Chat 将 Claude Code 代理集成至 Obsidian 侧边栏或标签页，让你通过聊天界面直接指挥 AI 读写、搜索和编辑笔记库。它摒弃了传统的终端操作，将复杂的工具调用和待办事项可视化，并在执行删除、移动等破坏性操作前强制要求你确认，从而在保持高效互动的同时，为笔记安全提供了一道人工审核的防线。

想象你在手机上记录灵感时，突然需要整理大量杂乱的历史笔记。你可以直接在插件中 @ 提及相关笔记，让 AI 在后台自动梳理并生成摘要，而你只需在屏幕上查看结果。或者在电脑端处理复杂任务时，即使电脑进入睡眠或你切换设备，会话依然保存在服务器上，你可以随时无缝接管，继续之前的对话和任务进度，无需重新建立上下文。

相比其他依赖本地进程或云端服务的插件，Claudius Chat 的核心特色在于“会话驻留服务器”。这意味着你的对话状态不依赖于当前设备的活跃状态，实现了真正的跨设备连续性。此外，它支持 iOS 和 Android 移动端，并允许你将对话导出为 Markdown 笔记或插入链接，方便将 AI 的产出直接融入你的知识管理体系，而非仅仅停留在聊天记录中。

使用前必须明确，这不是一个即插即用的插件，它要求你自行搭建一台常驻的 Linux 服务器，并同步一份笔记库副本到该服务器。如果你希望零配置、开箱即用，或者不想维护额外的服务器环境，此插件并不适合你。同时，由于 AI 拥有执行 Shell 命令的权限，尽管有确认机制，仍建议保留笔记库的版本历史或备份，以防意外修改。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


