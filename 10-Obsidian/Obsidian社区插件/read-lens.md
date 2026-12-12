---
uid: 1796981880592000
title: "Obsidian 插件：ReadLens"
tags: ["学习与教育", "自动化与AI", "文字处理", "obsidian插件"]
description: "在 Obsidian 中阅读英文时，通过选词卡片获取：核心词汇（离线 ECDICT）、基于 LLM 的语境感知句子分析，以及 Canvas 词汇笔记本。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ReadLens

> [!Note] 插件名片
> - 插件名称：ReadLens
> - 插件作者：zhaohongxuan
> - 插件说明：在 Obsidian 中阅读英文时，通过选词卡片获取：核心词汇（离线 ECDICT）、基于 LLM 的语境感知句子分析，以及 Canvas 词汇笔记本。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['学习与教育', '自动化与AI', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zhaohongxuan/read-lens)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?read-lens)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zhaohongxuan/read-lens/master/README.md)



## 概述

ReadLens 是一款专为英语阅读者设计的辅助工具，核心在于提供沉浸式的双栏阅读体验。它采用左文右卡的布局，左侧保留纯净的原文，右侧展示词汇卡片和句子解析，两者通过曲线直观连接。这种设计确保中文解释不侵入原文，让你能专注于阅读流畅度，仅在需要时查阅右侧的辅助信息，从而在保持阅读沉浸感的同时解决生词和难句理解难题。

典型使用场景包括精读长篇英文文章或整理个人阅读库。当你阅读一篇复杂的新闻或小说时，遇到晦涩句子可点击生成 LLM 上下文解析，快速掌握难点；遇到生词则通过离线词典即时查看释义、音标及考试标签。此外，你可以将阅读过的文章存入“阅读库”，以卡片墙形式管理封面、字数和分析状态，方便日后回顾或筛选未分析的内容，实现阅读资产的有序管理。

相比传统词典或闪卡应用，ReadLens 的特色在于其动态的词汇笔记本功能。它利用 Obsidian 的 Canvas 视图构建词汇本，每个单词对应一张卡片，支持去重和状态标记。你可以一键将生词标记为“已掌握”，这些词便不会再在后续文章中重复提示，有效减少认知负担。同时，插件支持离线 ECDICT 词典，确保查词即时响应，且 LLM 解析结果会按块缓存，避免重复消耗 API 资源，兼顾了效率与成本。

使用前需注意，LLM 句子解析功能需配置兼容 OpenAI 接口的 API Key，若未配置则仅能使用离线查词功能。首次启动会自动下载约 17MB 的离线词典，需确保网络通畅。该插件不适合需要纯离线、无网络依赖的深度离线学习场景，也不适合那些希望直接在原文中插入中文注释、破坏原文完整性的用户。它更适合作为阅读辅助层，而非替代传统的文本编辑或笔记功能。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


