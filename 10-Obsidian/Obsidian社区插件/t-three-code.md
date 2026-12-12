---
uid: 1796981886995007
title: "Obsidian 插件：T3 Code"
tags: ["自动化与AI", "第三方工具集成", "编辑工具", "obsidian插件"]
description: "把 T3 Code 搬进 Obsidian。把笔记当提示词发出去，回复直接流式输出到编辑器，玩法多多。—— 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：T3 Code

> [!Note] 插件名片
> - 插件名称：T3 Code
> - 插件作者：749-boop
> - 插件说明：把 T3 Code 搬进 Obsidian。把笔记当提示词发出去，回复直接流式输出到编辑器，玩法多多。—— 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '第三方工具集成', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/7bgsbm749g-boop/t3-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?t-three-code)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/7bgsbm749g-boop/t3-obsidian/master/README.md)



## 概述

T3 Code 将强大的 AI 代理能力直接引入 Obsidian 笔记环境，核心功能是允许用户将笔记或选中的文本作为提示词发送给代理，并实时流式接收回复。它支持通过 T3 Connect、HTTPS 或 SSH 隧道连接现有的 T3 Code 环境，让 Obsidian 充当客户端，无需在本地运行服务器即可与强大的 AI 后端交互，实现笔记与智能代理的无缝协作。

典型场景包括：当你正在撰写技术文档时，选中一段代码或概念，通过“Send to agent”直接询问代理如何优化或解释，回复会直接流式显示在笔记中，无需切换窗口。另一个场景是整理项目资料，你可以将文件夹链接到特定的 T3 项目，之后发送该文件夹下的任何笔记时，代理都会自动关联该项目的上下文，确保回答的准确性和相关性。

相比其他 AI 插件，T3 Code 的特色在于其深度的工作流集成。它不仅支持在编辑器内联生成内容，还引入了“笔记收件箱”功能，在文件侧边栏中专门展示有交互历史的笔记，支持固定、搁置和唤醒操作，方便管理长期对话。此外，右侧边栏提供了独立的对话视图，支持子代理检查和侧边聊天，且能保留完整的响应记录，包括 HTML 格式，适合处理复杂的多步骤任务。

使用前需注意，该插件本身不包含 T3 服务器，你必须先在计算机上安装并运行 T3 Code 环境，并完成账号登录和连接配置。它不适合那些希望开箱即用、无需配置外部后端服务的用户。此外，由于依赖外部连接，网络稳定性会影响体验，且部分高级功能如语音输入受限于设备浏览器支持，并非所有场景都完美适配。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


