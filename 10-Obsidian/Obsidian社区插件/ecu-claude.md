---
uid: 1796981851201000
title: "Obsidian 插件：ecu-ai"
tags: ["自动化与AI", "编程与脚本", "第三方工具集成", "obsidian插件"]
description: "在 Obsidian 侧边栏里跑 Claude Code、Codex 这类 AI 编程助手。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ecu-ai

> [!Note] 插件名片
> - 插件名称：ecu-ai
> - 插件作者：Eren Can
> - 插件说明：在 Obsidian 侧边栏里跑 Claude Code、Codex 这类 AI 编程助手。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '编程与脚本', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/erencanucarr/ecu-ai)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ecu-claude)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/erencanucarr/ecu-ai/master/README.md)



## 概述

ecu-ai 允许你在 Obsidian 侧边栏直接运行 Claude Code、Codex 等 AI 编程代理。点击图标即可在笔记旁启动真实终端，无需切换窗口。若未安装本地 CLI，它还能通过 API 密钥提供聊天面板，支持移动端使用。

典型场景包括：右键点击文件夹选择“在此处打开代理”，让 AI 直接处理该目录下的代码或文档；或者在编辑笔记时，右键选中某段文字发送给代理，AI 会读取最新内容并给出建议，实现笔记与代码的无缝协作。

相比其他插件，它支持多标签页并行运行不同代理，并内置 YOLO 模式以跳过繁琐的权限确认。其“安全输入”机制能在代理询问时自动保护你的笔记内容，防止误操作。此外，它还能一键生成 AGENTS.md 等配置文件，帮助 AI 理解你的库结构。

使用前需确保已安装至少一个支持的 CLI 工具，并注意 API 模式会将数据发送至 Anthropic 服务器。该插件主要服务于代码与笔记的混合工作流，若仅需纯文本问答或完全离线环境，则可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


