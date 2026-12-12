---
uid: 1796981862736000
title: "Obsidian 插件：Local Vault Agent"
tags: ["自动化与AI", "搜索与排序", "编辑工具", "第三方工具集成", "obsidian插件"]
description: "用基于 Ollama 的全本地 AI 智能体来搜索、整理和编辑你的笔记。每次修改都会以差异对比（diff）的形式展示，经你确认后才写入。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Local Vault Agent

> [!Note] 插件名片
> - 插件名称：Local Vault Agent
> - 插件作者：Tony Peonio
> - 插件说明：用基于 Ollama 的全本地 AI 智能体来搜索、整理和编辑你的笔记。每次修改都会以差异对比（diff）的形式展示，经你确认后才写入。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['自动化与AI', '搜索与排序', '编辑工具', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tonypeonio/obsidian-local-vault-agent)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?local-vault-agent)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tonypeonio/obsidian-local-vault-agent/master/README.md)



## 概述

Local Vault Agent 是一款基于 Ollama 的本地化 AI 智能体，旨在让 AI 直接在你的 Obsidian 仓库中执行搜索、阅读和编辑任务。它并非简单的聊天机器人，而是通过工具调用自主决定需要查阅哪些笔记，并持续工作直到得出答案。所有数据均在本地处理，无需联网或依赖云端 API，确保你的隐私数据绝不离开个人设备。

你可以用它来整理分散的知识或生成新内容。例如，当你需要回顾某门课程的学习情况时，可以询问“自某日期以来测验我”，它会检索相关笔记并生成带引用的答案；或者当你想深入某个主题时，它可以读取相关笔记并编译成一篇带有具体段落引用链接的新笔记，方便你快速构建知识体系。

与 Copilot 或 Smart Connections 等插件相比，其核心特色在于“代理式”操作与严格的变更控制。它不仅能回答问题，还能直接修改、移动或删除笔记，但每一次写入操作都会以差异对比（diff）的形式展示，必须经你手动批准或拒绝。此外，所有修改都记录在变更历史中，支持撤销，且答案均提供可点击的 Wikilink 精确到具体段落，确保信息来源透明可追溯。

使用前需确保本机已安装 Ollama 并配置支持工具调用的本地模型，且对硬件（如显存）有一定要求。该插件不适合希望使用云端最强模型处理复杂逻辑，或仅需简单查看相关笔记推荐的用户。如果你的需求是模板填充或纯文本生成，其他插件可能更合适。此插件专为追求数据本地化、需要 AI 直接操作仓库且重视编辑安全性的用户设计。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


