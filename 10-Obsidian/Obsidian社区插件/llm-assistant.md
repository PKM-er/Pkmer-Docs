---
uid: 1796981862261000
title: "Obsidian 插件：LLM Assistant"
tags: ["自动化与AI", "移动端优化", "第三方工具集成", "安全与隐私", "obsidian插件"]
description: "在仓库里同时和多个大模型（Claude、GPT、Gemini）聊天。专为移动端设计，API 密钥管理安全可靠。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：LLM Assistant

> [!Note] 插件名片
> - 插件名称：LLM Assistant
> - 插件作者：m0370
> - 插件说明：在仓库里同时和多个大模型（Claude、GPT、Gemini）聊天。专为移动端设计，API 密钥管理安全可靠。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '移动端优化', '第三方工具集成', '安全与隐私', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/m0370/obsidian-llm-assistant)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?llm-assistant)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/m0370/obsidian-llm-assistant/master/README.md)



## 概述

LLM Assistant 允许你在 Obsidian 库内直接对话 Claude、GPT 和 Gemini 等主流大模型，核心功能是将 AI 聊天面板嵌入笔记工作流。它支持实时流式响应与 Markdown 渲染，并通过 RAG 技术自动索引库内笔记，让 AI 能基于你的个人知识库进行上下文感知的回答，而非仅依赖通用知识。

典型场景如：在撰写技术文档时，选中一段代码或文字，通过右键菜单快速调用“解释”或“校对”功能，无需切换窗口即可优化内容；或者在移动端浏览笔记时，直接询问库中某篇长文的摘要，AI 会结合全文内容给出精准总结，极大提升了移动端的知识检索效率。

相比同类插件，其最大特色是“移动端优先”的响应式设计，确保在 iPhone、Android 等小屏幕设备上拥有流畅的交互体验。此外，它提供了安全的 API 密钥管理（支持 SecretStorage 和 WebCrypto 加密），并允许 LLM 通过工具调用读取甚至提议修改库内文件，实现了从“被动问答”到“主动辅助编辑”的跨越。

使用前需注意，除本地 Ollama 外，其他模型均需配置对应的 API 密钥，且部分高级语义搜索功能可能产生额外费用。该插件不适合对数据隐私有极端要求、完全无法接受云端 API 调用的用户，也不适合仅需要简单文本转换、无需结合个人知识库上下文的轻量级需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


