---
uid: 1796981876692005
title: "Obsidian 插件：PaperLens"
tags: ["图片与PDF", "自动化与AI", "学术与科研", "文字处理", "obsidian插件"]
description: "用 AI 翻译和聊天功能，阅读本地 PDF 论文和 Markdown 笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：PaperLens

> [!Note] 插件名片
> - 插件名称：PaperLens
> - 插件作者：盒子熊
> - 插件说明：用 AI 翻译和聊天功能，阅读本地 PDF 论文和 Markdown 笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '自动化与AI', '学术与科研', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ozephyr-ctrl/Paper-reader)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?paper-lens)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ozephyr-ctrl/Paper-reader/master/README.md)



## 概述

PaperLens 是一款专为 Obsidian 打造的本地文档阅读插件，核心功能是让 PDF 论文和 Markdown 笔记具备 AI 辅助阅读能力。它支持连续滚动阅读，提供划词即时翻译和文档级 AI 对话，帮助用户快速理解复杂内容。所有文档解析均在本地完成，仅将选中的文字和提问发送到你配置的 OpenAI 兼容接口，无需注册账号，也没有遥测数据，保护了隐私安全。

典型场景包括阅读英文学术论文时，选中难懂的段落即可一键翻译为中文，并直接针对该段落向 AI 提问以获取背景解释；或者在整理 Markdown 笔记时，通过右侧对话栏就整篇笔记内容进行深度探讨。插件支持简中、繁中、英、日四种语言互译，且对话可收窄至 PDF 当前页，让交流更聚焦于当前阅读内容，提升学习效率。

相比同类插件，PaperLens 的特色在于极致的本地化与隐私保护，不依赖向量数据库，仅通过 API 交互。它支持 DeepSeek 前缀缓存优化，能显著降低 API 调用成本，并在回答下方展示 Token 速率与缓存命中率。此外，它具备独立的大纲侧栏和阅读进度记忆功能，PDF 高亮为本地覆盖层，而 Markdown 高亮则直接写入源码，兼顾了灵活性与实用性，适合对数据隐私敏感的用户。

使用前需注意，该插件仅支持带文本层的 PDF，扫描版图片无法识别；Markdown 以只读模式呈现，编辑需回到 Obsidian 编辑器。它需要用户自备第三方 API Key，虽然支持本地 Ollama 免费使用，但大多数云端服务按量计费。如果你需要 OCR 识别扫描件，或希望在阅读时直接编辑 PDF 内容，这款插件并不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


