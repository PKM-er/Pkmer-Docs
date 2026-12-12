---
uid: 1796981871184007
title: "Obsidian 插件：Note Journal Companion"
tags: ["图片与PDF", "思维导图", "自动化与AI", "效率工具", "obsidian插件"]
description: "管理粘贴的图片，编辑 Markdown 思维导图，并使用基于本地 Markdown 记忆的 AI 助手来追踪进度。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Note Journal Companion

> [!Note] 插件名片
> - 插件名称：Note Journal Companion
> - 插件作者：Contributors
> - 插件说明：管理粘贴的图片，编辑 Markdown 思维导图，并使用基于本地 Markdown 记忆的 AI 助手来追踪进度。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图片与PDF', '思维导图', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/milin-jad/2026.11.obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?note-companion)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/milin-jad/2026.11.obsidian/master/README.md)



## 概述

Note Journal Companion 旨在解决 Obsidian 中图片命名混乱、笔记结构难以可视化以及 AI 助手缺乏长期记忆的问题。它提供了一套整合方案：自动管理粘贴图片的命名与存储，将 Markdown 笔记转化为可交互的思维导图，并内置一个基于本地 Markdown 文件记录记忆与日志的 AI 助手，支持中英文界面切换。

典型场景包括：在 Canvas 画布或 Markdown 正文中直接粘贴截图，插件会自动按“目标文件名-序号”规则保存至指定目录，避免产生大量 `Pasted image` 文件；或者在撰写项目笔记时，打开思维导图视图，通过拖拽节点、双击编辑文字来快速梳理逻辑结构，修改后一键保存回源文件，无需手动调整 Markdown 层级。

相比通用 AI 插件，其核心特色在于“本地化记忆”。助手不依赖云端数据库，而是将对话摘要、长期偏好和每日日志直接写入笔记库内的 Markdown 文件，用户可直接编辑这些记忆文件来修正 AI 的认知。此外，思维导图不仅用于查看，还支持在节点中嵌入图片，并具备严格的引用保护机制，确保删除笔记时不会误删仍被其他文件引用的图片。

使用前需注意，AI 功能需自行配置兼容 OpenAI 协议的接口地址与密钥，且配置信息以明文形式存储在笔记库中，同步时需留意隐私风险。该插件不适合需要复杂数据库管理、多用户协作或完全离线且无需外部 API 调用的纯静态笔记场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


