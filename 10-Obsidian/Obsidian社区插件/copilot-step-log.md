---
uid: 1796981848199002
title: "Obsidian 插件：Copilot Step Log"
tags: ["自动化与AI", "编辑工具", "文件管理", "obsidian插件"]
description: "每次 Copilot 智能体运行都会记录在“步骤历史”笔记中，每次编辑都附带变更日志；你可以轻松回退或前进，查看 Copilot 每次编辑前后的笔记版本。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Copilot Step Log

> [!Note] 插件名片
> - 插件名称：Copilot Step Log
> - 插件作者：w4lan
> - 插件说明：每次 Copilot 智能体运行都会记录在“步骤历史”笔记中，每次编辑都附带变更日志；你可以轻松回退或前进，查看 Copilot 每次编辑前后的笔记版本。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['自动化与AI', '编辑工具', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/wylangao/ai-obsidian-audit-trail)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?copilot-step-log)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/wylangao/ai-obsidian-audit-trail/master/README.md)



## 概述

Copilot Step Log 专为 Obsidian Copilot 代理模式设计，旨在解决 AI 编辑笔记后缺乏透明度的问题。它通过记录每次 AI 运行的完整日志，生成包含修改前后对比的详细收据，让你能清晰看到 AI 具体修改了哪些内容、使用了什么提示词，以及修改前后的文本状态。所有数据均以纯 Markdown 格式保存在本地，确保你始终掌握笔记变更的完整证据链。

想象一下，当你让 Copilot 逐段修正一篇长文的语法时，插件会在笔记中显示类似 GitHub 的 diff 视图，新增文字标绿，删除文字标红并加删除线。你可以点击顶部的版本栏，在每次 AI 编辑前后的版本间自由切换。此外，每次修改都会生成一份独立收据，其中包含修改前后的 SHA-256 指纹。如果后续有人篡改了快照文件，指纹校验会立即失效，从而在审计追踪中标记出异常，确保历史记录的不可篡改性。

相比仅记录操作日志的同类插件，Copilot Step Log 的核心特色在于其“证据链”机制。它不仅记录步骤，还通过冻结快照和哈希指纹将每次修改串联起来，形成可验证的审计轨迹。独特的 AI 证据图谱视图能直观展示哪些笔记被 AI 修改过，并通过时间轴回放功能，让你按时间顺序重现整个库中 AI 活动的演变过程，这种可视化的追溯能力在同类工具中较为罕见。

需要注意的是，该插件仅适用于 Copilot 代理模式，且不会向你的笔记正文中添加任何内容，仅读取对话记录。如果你不需要对 AI 修改进行严格的合规审计或指纹校验，或者你主要使用 Copilot 的聊天模式而非代理模式，此插件可能显得过于复杂。此外，它依赖本地文件结构，不适合需要云端同步审计日志或跨设备实时验证指纹的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


