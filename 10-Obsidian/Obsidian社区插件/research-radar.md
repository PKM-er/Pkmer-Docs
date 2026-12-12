---
uid: 1796981881691000
title: "Obsidian 插件：Research Radar"
tags: ["学术与科研", "自动化与AI", "zotero", "搜索与排序", "效率工具", "obsidian插件"]
description: "个性化文献发现，支持手动进行本地和在线 AI 翻译，并可选集成 Zotero。- 该插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Research Radar

> [!Note] 插件名片
> - 插件名称：Research Radar
> - 插件作者：iduoduo
> - 插件说明：个性化文献发现，支持手动进行本地和在线 AI 翻译，并可选集成 Zotero。- 该插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['学术与科研', '自动化与AI', 'zotero', '搜索与排序', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/iduoduo1002/research-radar)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?research-radar)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/iduoduo1002/research-radar/master/README.md)



## 概述

Research Radar 是一款独立的 Obsidian 科研文献工作台，旨在解决研究人员在 Obsidian 中缺乏高效文献发现与处理流程的痛点。其核心功能包括基于多主题、期刊及关键词的即时筛选，支持从 PubMed、Crossref 等来源获取候选论文，并允许用户手动对标题和摘要进行本地或在线 AI 翻译。它不依赖固定的 Markdown 文件结构，通过独立面板提供历史与最新列表管理，帮助用户在笔记软件内直接完成从文献检索到初步阅读的工作流，无需额外安装复杂的中间件。

典型使用场景包括追踪特定领域的最新进展与深度阅读。例如，你可以设定“人工智能伦理”为主题，插件自动聚合相关最新论文，你勾选感兴趣的文章后，利用集成的翻译服务快速阅读中文摘要，判断其相关性。另一个场景是结合 Zotero 进行文献管理，当你在面板中看到某篇论文标记为绿色（已收录无本地 PDF）或红色（有本地 PDF）时，可直观掌握文献状态，并直接复制生成的 Prompt 交给外部 AI 助手，辅助完成查重、创新点分析或证据提取等任务。

相比同类插件，Research Radar 的特色在于其灵活的翻译服务支持与安全的 Agent 交接机制。它支持 13 种翻译后端，从免密钥的网页接口到需要 API 密钥的主流 AI 模型，甚至支持本地 Ollama，且译文按服务隔离缓存，避免混淆。此外，它提供“Agent 论文交接”功能，能一键生成包含标题、DOI 及原文的结构化 Prompt，用户可将其复制给任意 AI 助手执行复杂分析，而插件本身不自动执行这些操作，确保了数据主权。

使用前需注意，该插件目前为桌面测试版，Windows 和 Linux 尚未实机验收，且候选论文最多 100 篇，并非全量过刊覆盖，科研相关性仍需人工判断。它不适合需要自动下载全文、自动归档到 Zotero 或完全自动化处理文献的用户，因为插件明确不执行这些自动操作。此外，旧版 Hearth 配置不自动迁移，若你依赖全自动化的文献管理流程，此插件可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


