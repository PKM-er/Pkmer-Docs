---
uid: 1796981881241000
title: "Obsidian 插件：Rehearse"
tags: ["学习与教育", "自动化与AI", "效率工具", "obsidian插件"]
description: "利用你的 AI 连接、来源证据和间隔重复，把笔记变成专注的闪卡和小测验。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Rehearse

> [!Note] 插件名片
> - 插件名称：Rehearse
> - 插件作者：Shubham Raizada
> - 插件说明：利用你的 AI 连接、来源证据和间隔重复，把笔记变成专注的闪卡和小测验。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['学习与教育', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/shbhmrzd/rehearse-releases)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?rehearse)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/shbhmrzd/rehearse-releases/master/README.md)



## 概述

Rehearse 将 Markdown 笔记转化为专注的闪卡与测验，利用 AI 连接、来源证据和间隔重复算法，帮助你将笔记内容内化为核心知识。它不依赖任何配套 AI 插件或订阅服务，允许直接连接云端 API 或本地模型。所有核心功能均免费，生成的卡片以普通 Markdown 文件形式存储，具备稳定身份标识，方便长期管理与回顾。

典型场景包括：当你读完一篇长文或技术文档后，选中关键段落运行“Practice selected text”，AI 会生成回忆、解释及应用类问题。你可以审查引用来源，编辑不满意的题目，仅保存值得复习的卡片。之后，通过 FSRS 间隔重复算法进行复习，系统会在最佳时间点提示你，并通过隐藏答案的方式检验记忆效果。

相比同类插件，Rehearse 的特色在于其“证据驱动”的生成机制。它默认排除构建、依赖等无关章节，并允许用户检查答案是否真实存在于源文中，确保练习内容的准确性。此外，它支持多种提供商连接（如 Ollama、LM Studio 或自定义 API），无需安装额外的 AI 插件即可切换模型。卡片可导出为 Anki 兼容的 TSV 文件，便于与其他记忆工具同步。

使用前需注意：AI 生成的建议需人工审核，引用匹配仅证明文字存在，不保证答案绝对准确。单次会话限制在 24,000 字符以内，最多生成 10 张草稿。该插件不适合需要自动双向同步 Anki、自动修复源文变更或 AI 自动评分的用户。若使用云端 API，需自行承担费用；本地生成则需自行运行模型服务器。移动端行为尚未验证，建议先在桌面端测试。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


