---
uid: 1796981844029000
title: "Obsidian 插件：AI Note Agent"
tags: ["自动化与AI", "编辑工具", "搜索与排序", "文件管理", "obsidian插件"]
description: "在侧边栏里和 OpenAI、Claude、DeepSeek 或任何兼容 OpenAI 的模型聊天，让它帮你阅读、搜索、创建和编辑笔记。每次修改都有差异预览和撤销功能，改错了也不怕。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：AI Note Agent

> [!Note] 插件名片
> - 插件名称：AI Note Agent
> - 插件作者：zhang33
> - 插件说明：在侧边栏里和 OpenAI、Claude、DeepSeek 或任何兼容 OpenAI 的模型聊天，让它帮你阅读、搜索、创建和编辑笔记。每次修改都有差异预览和撤销功能，改错了也不怕。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['自动化与AI', '编辑工具', '搜索与排序', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/open-center/ai-note-agent)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ai-note-agent)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/open-center/ai-note-agent/master/README.md)



## 概述

AI Note Agent 将大语言模型引入 Obsidian 侧边栏，使其成为能直接操作笔记库的智能代理。它支持 OpenAI、Claude、DeepSeek 及本地 Ollama 等多种模型，不仅能进行对话，还能读取、搜索、创建和编辑笔记。每一次文件修改都会生成差异预览，并提供一键撤销功能，确保你对笔记内容的变更拥有完全的控制权，避免 AI 误操作导致数据丢失。

典型场景包括让 AI 批量整理杂乱的项目笔记，或基于当前选中的文本快速生成摘要并追加到文档末尾。例如，你可以指示它“搜索所有包含‘待办’的笔记，并汇总到一篇新文档中”，插件会自动执行搜索、读取和写入操作。这种能力让繁琐的重复性整理工作变得自动化，极大地提升了知识管理的效率。

相比仅能聊天的插件，AI Note Agent 具备强大的代理工具集，可执行移动文件、运行 Obsidian 命令甚至启用插件等高级操作。它支持多任务并行处理，允许派出子代理同时处理不同子任务，并具备自动重试和上下文压缩机制以应对网络波动和长对话。此外，插件提供手动、授权和自动三种权限模式，默认采用最安全的手动确认模式，让用户在效率与安全间灵活权衡。

使用前需自备模型 API Key，且插件会将笔记内容发送至你配置的模型服务端，请注意隐私保护。它不适合对数据绝对保密、无法接受任何云端传输的场景，也不适合仅需简单问答而不希望 AI 触碰文件系统的用户。若你追求完全离线且无网络依赖，建议仅配置本地 Ollama 模型使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


