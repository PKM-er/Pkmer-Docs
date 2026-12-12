---
uid: 1796981864865000
title: "Obsidian 插件：Markup for Agents"
tags: ["自动化与AI", "编辑工具", "第三方工具集成", "obsidian插件"]
description: "在笔记中划选段落，连同你的选中文本一起，发送到 Obsidian 终端里运行的 Claude Code 和 Codex。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Markup for Agents

> [!Note] 插件名片
> - 插件名称：Markup for Agents
> - 插件作者：April
> - 插件说明：在笔记中划选段落，连同你的选中文本一起，发送到 Obsidian 终端里运行的 Claude Code 和 Codex。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '编辑工具', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/apri1qing/obsidian-markup-for-agents)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?markup-for-agents)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/apri1qing/obsidian-markup-for-agents/master/README.md)



## 概述

Markup for Agents 旨在解决在 Obsidian 中向 AI 代理传递上下文时的低效问题。它允许你直接选中笔记中的文本片段，添加批注并高亮标记，随后将这些内容连同当前选区一并发送给运行在 Obsidian 终端内的 Claude Code 或 Codex。整个过程无需手动复制粘贴，AI 能直接获取你标记的段落、批注以及当前打开的标签页信息，实现了从笔记到代码助手的无缝衔接。

典型场景如调试代码或重构文档时，你可以选中一段报错日志或需要修改的代码块，右键选择“Add to Claude”，并在批注中说明“这里逻辑有误，请修复”。发送后，AI 不仅看到选中的代码，还能看到你的具体指示。另一个例子是处理图片，你可以在批注中直接粘贴截图，插件会自动将其保存并传递给 AI，方便其分析视觉内容或 UI 布局。

相比单纯复制粘贴，该插件的核心特色在于“批注随消息发送”机制。所有待发送的批注会累积在终端下方的面板中，你可以随时点击跳转回原文查看或编辑，直到按下回车发送后才清空。此外，它利用 IDE 集成协议让 AI 感知当前笔记环境，且支持在终端焦点状态下使用快捷键添加批注，操作流畅且不打断工作流。

使用前需注意，该插件依赖 Terminal 插件且仅限桌面版 Obsidian 使用。由于 Claude Code 和 Codex 的 IDE 协议未正式公开文档，插件基于观察到的行为开发，未来若官方接口变更可能导致功能失效。此外，它不适合需要离线运行或不想让 AI 访问本地文件路径的用户，因为数据会随消息发送给代理。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


