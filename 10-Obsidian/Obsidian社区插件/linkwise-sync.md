---
uid: 1796981862016000
title: "Obsidian 插件：LinkWise Sync"
tags: ["第三方工具集成", "文件管理", "备份与恢复", "obsidian插件"]
description: "从 LinkWise 到仓库的单向增量同步。托管区块会自动更新，而你的笔记始终由你掌控。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：LinkWise Sync

> [!Note] 插件名片
> - 插件名称：LinkWise Sync
> - 插件作者：lihealth
> - 插件说明：从 LinkWise 到仓库的单向增量同步。托管区块会自动更新，而你的笔记始终由你掌控。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/lihealth/linkwise-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?linkwise-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/lihealth/linkwise-obsidian/master/README.md)



## 概述

LinkWise Sync 旨在解决从 LinkWise 知识库向 Obsidian 同步内容的痛点，核心功能是执行单向增量同步。它将 LinkWise 中的文章和视频笔记自动拉取到你的 Vault 中，让你无需反复手动导出 ZIP 文件，即可在本地继续撰写和整理内容，实现云端知识库与本地笔记库的无缝衔接。

典型使用场景包括日常知识管理。例如，你在 LinkWise 中收藏了一篇技术文章并生成了 AI 摘要，同步后这些内容会直接出现在 Obsidian 中；或者你观看了一个视频，其转录文本和翻译会被同步过来。你可以在这些内容旁边添加自己的笔记，下次同步时，LinkWise 端的新更新只会覆盖受管理的部分，而不会干扰你本地的修改。

该插件的特色在于其精细的同步机制，严格区分“受管理部分”与“用户笔记”。标签、原文、转录、翻译及 AI 摘要位于特定标记之间，会被自动更新；而你的个人笔记及标记外的文本则永远不会被覆盖。此外，LinkWise 端的删除或归档操作不会删除本地文件，仅在 Frontmatter 中更新状态，确保了本地数据的安全性。

使用前需注意，该功能仅对 LinkWise Pro 用户开放，免费用户仍需手动导出。插件仅与 LinkWise 服务器通信，不上传你的 Vault 内容，但需要配置访问令牌。它不适合需要双向同步（即从 Obsidian 推送到 LinkWise）的用户，也不适合希望完全离线使用 LinkWise 数据而不依赖 Pro 订阅的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


