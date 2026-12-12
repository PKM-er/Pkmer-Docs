---
uid: 1796981860330000
title: "Obsidian 插件：Lacan Translation Helper"
tags: ["学习与教育", "自动化与AI", "文字处理", "obsidian插件"]
description: "配合分段笔记、双语对照、翻译工具，以及只读的本地 Agent 解读侧边栏，轻松阅读拉康研讨班。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Lacan Translation Helper

> [!Note] 插件名片
> - 插件名称：Lacan Translation Helper
> - 插件作者：yanlin
> - 插件说明：配合分段笔记、双语对照、翻译工具，以及只读的本地 Agent 解读侧边栏，轻松阅读拉康研讨班。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['学习与教育', '自动化与AI', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kotoba-rin/LCTPlugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?lacan-translation-helper)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kotoba-rin/LCTPlugin/master/README.md)



## 概述

Lacan Translation Helper 专为拉康研讨班的法中双语阅读与翻译工作设计，核心功能涵盖逐段对照阅读、章节笔记管理、法语查词及本地 AI 辅助解读。它通过稳定的分段 ID 对齐原文与译文，支持在阅读视图中直接编辑整段中文译文、注释和建言，并能创建收录原文、译文及注释的章节阅读笔记，为深度研读提供结构化的工具支持。

典型使用场景包括翻译过程中的进度管理与学术研读。例如，译者可通过插件统计 `<!-- untranslated -->` 标记来追踪翻译进度，并利用 PDF 阅读器对文字层进行法语取词，快速查询词典或收藏生词。对于研究者，可在侧栏利用只读的 AI 解读功能，对特定分段进行流式回答、多会话追问，辅助理解复杂的法文原文或译文语境。

相比通用翻译插件，该工具深度整合了拉康中文翻译项目的特定格式，支持从 WordPress 文库同步已发布的原文、译文及附件，并自动初始化目录结构。其特色在于结合了 Obsidian Bases API 浏览课次状态，以及集成 Codex CLI、Claude Code 等本地命令行工具进行 AI 分析，同时通过严格的只读沙箱机制确保 AI 不会修改本地笔记，兼顾了效率与数据安全。

使用前需注意，该插件仅支持 Obsidian 桌面端，且研讨班功能要求 Vault 目录结构符合翻译项目规范。AI 功能需用户自行在终端安装并配置好相应的 CLI 工具及 API 密钥，插件本身不会自动安装或管理模型服务。此外，若涉及欧路生词本同步，需单独获取授权码。该插件不适合仅需简单法中互译、不涉及拉康文本结构或不需要本地 AI 深度解析的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


