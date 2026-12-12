---
uid: 1796981895034000
title: "Obsidian 插件：viaim Importer"
tags: ["第三方工具集成", "思维导图", "文字处理", "obsidian插件"]
description: "将 viaim 的录音、转录文本、摘要和思维导图导入笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：viaim Importer

> [!Note] 插件名片
> - 插件名称：viaim Importer
> - 插件作者：Charles Kelsoe
> - 插件说明：将 viaim 的录音、转录文本、摘要和思维导图导入笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '思维导图', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ckelsoe/obsidian-viaim-importer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?viaim-importer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ckelsoe/obsidian-viaim-importer/master/README.md)



## 概述

viaim Importer 旨在解决录音内容分散在云端、难以在本地知识库中高效检索的问题。它通过调用 viaim 官方提供的命令行工具，将你的录音记录一键转化为结构化的 Obsidian 笔记。每条录音会生成包含摘要、思维导图、待办事项、章节列表及完整转录文本的独立笔记，支持保留说话人信息和时间戳，甚至可以将音频文件直接嵌入笔记中，实现音视频与文字笔记的深度整合。

典型使用场景包括会议记录和课程学习。例如，在参加一场技术分享会后，你可以直接导入该录音，笔记中会自动生成思维导图帮助回顾核心逻辑，并将讲师提到的行动项转化为 Obsidian 待办任务，方便后续跟进。又如，在学习外语时，导入的笔记包含带时间戳的逐字稿，你可以点击章节快速定位到特定段落，配合音频回放进行精听练习，无需在多个应用间切换。

相比其他仅能导出文本的插件，viaim Importer 的特色在于对 viaim 特有数据结构的完整支持，如将思维导图渲染为嵌套列表，并保留 viaim 生成的多种摘要版本（如高亮摘要）。插件具备智能同步机制，能自动检测云端更新并标记“可用更新”，同时严格遵循“只读”原则，绝不会修改、分享或删除你 viaim 账户中的原始数据，且不会覆盖你手动编辑过的笔记内容，保护了你的个性化笔记结构。

使用前需注意，该插件仅支持桌面端 Obsidian，且必须预先安装并登录 viaim 官方 CLI 工具，因为 viaim 没有公开 API。它不适合那些没有 viaim 账户、或希望完全离线处理本地音频文件的用户。此外，虽然插件本身不收集任何遥测数据，但 CLI 工具会与 viaim 服务器通信以读取数据，因此需要确保网络环境允许访问 viaim 服务。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


