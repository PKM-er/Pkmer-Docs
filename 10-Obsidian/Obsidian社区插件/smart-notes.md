---
uid: 1796981886058003
title: "Obsidian 插件：Smart Notes"
tags: ["自动化与AI", "模板与链接处理", "编辑工具", "效率工具", "obsidian插件"]
description: "用 AI 分析你的仓库，自动生成双向链接、丰富 frontmatter 属性、优化笔记内容，并提供编辑器内的自动补全功能。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Smart Notes

> [!Note] 插件名片
> - 插件名称：Smart Notes
> - 插件作者：hellokunzai
> - 插件说明：用 AI 分析你的仓库，自动生成双向链接、丰富 frontmatter 属性、优化笔记内容，并提供编辑器内的自动补全功能。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['自动化与AI', '模板与链接处理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hellokunzai/obsidian-smart-notes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?smart-notes)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hellokunzai/obsidian-smart-notes/master/README.md)



## 概述

Smart Notes 旨在解决 Obsidian 笔记库中内容孤立、结构松散的问题，利用 AI 将分散的笔记转化为互相连接且结构化的知识网络。其核心功能包括自动生成双向链接、补全 Frontmatter 属性、优化笔记内容，以及提供编辑器内的实时补全建议。所有 AI 能力共享同一套模型配置，支持 OpenAI 兼容接口或本地 Ollama 模型，让你无需频繁切换后端即可享受智能辅助。

在实际使用中，你可以利用“优化当前笔记”功能重写杂乱文档，AI 会自动补强结构并生成内部链接，写入前还会弹出对比窗口供确认。此外，针对新笔记，你可以一键生成标准化的 YAML Frontmatter，自动填充标签和日期等元数据。如果你希望更主动地管理知识，还可以打开右侧 AI 对话面板，通过多轮对话检索库内文件，甚至让 AI 根据上下文推荐下一步操作，极大提升整理效率。

相比同类插件，Smart Notes 的特色在于深度的知识库上下文集成与长期记忆能力。它不仅能在对话中调用工具检索文件路径和属性，还能从聊天历史中提取用户画像并持久化存储，使 AI 更懂你的写作风格。同时，它支持“技能”注入和角色设定，允许你定义特定的 AI 行为模式。联网搜索功能默认关闭，仅在显式开启时调用外部 API，兼顾了信息获取与隐私安全。

使用前需注意，该插件依赖外部 AI 服务或本地模型，需自行配置 API Key 或安装 Ollama。虽然密钥仅保存在系统钥匙串中且支持本地运行以保护隐私，但若使用云端模型，笔记内容仍会发送至服务器。此外，实时补全和联网搜索默认关闭，需手动开启。如果你只需要简单的文本润色，或者对 AI 介入笔记结构感到不安，这款功能丰富的插件可能显得过于复杂，不适合追求极简体验的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


