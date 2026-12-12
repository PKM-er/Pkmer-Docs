---
uid: 1796981878677001
title: "Obsidian 插件：Pocket Recordings"
tags: ["第三方工具集成", "思维导图", "任务管理", "自动化与AI", "效率工具", "obsidian插件"]
description: "将 Pocket 中的录音同步到对话和洞察笔记中，包含文字记录、摘要、待办事项和思维导图。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Pocket Recordings

> [!Note] 插件名片
> - 插件名称：Pocket Recordings
> - 插件作者：bsakdol
> - 插件说明：将 Pocket 中的录音同步到对话和洞察笔记中，包含文字记录、摘要、待办事项和思维导图。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '思维导图', '任务管理', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bsakdol/obsidian-pocket-recordings)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pocket-recordings)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bsakdol/obsidian-pocket-recordings/master/README.md)



## 概述

Pocket Recordings 将 Pocket 应用中的录音内容同步为 Obsidian 库中的 Markdown 笔记。它自动提取并保存转录文本、摘要、行动项及思维导图，让你拥有完全可编辑的数据副本。你可以自由决定同步范围、文件命名规则及存储位置，无论是桌面端还是移动端，都遵循同一套固定的更新规则，确保数据一致性。

典型场景如整理客户会议记录：Pocket 中 `Work/Clients` 文件夹下的录音会自动生成包含时间戳的转录和待办事项，并按日期归档至 `Pocket/Conversations` 目录。另一场景是捕捉灵感：带有特定标签的录音会被识别为“洞察”，单独存入 `Insights` 文件夹，方便你日后回顾那些稍纵即逝的想法，无需手动整理格式。

相比其他同步工具，该插件采用“笔记即记录”的设计，每条笔记通过属性字段自我标识归属，不依赖隐藏映射表，删除配置文件也不会丢失数据。它严格界定写入区域，只更新标记内的内容，绝不干扰你手动添加的笔记正文或自定义属性。此外，它支持精细化的文件夹与标签过滤，并能根据平台安全规范自动清洗文件名中的非法字符，避免同步冲突。

使用前需确保拥有 Pocket账户及 API 密钥，且录音需在 Pocket 端完成处理。该插件不适合需要实时语音转写或离线处理音频的场景，因为它依赖 Pocket 云端的服务结果。如果你希望完全脱离 Pocket 生态，或在本地直接处理原始音频文件，此插件无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


