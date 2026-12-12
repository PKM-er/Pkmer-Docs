---
uid: 1796981850510000
title: "Obsidian 插件：Discord Channel Sync"
tags: ["第三方工具集成", "社交与社区", "效率工具", "obsidian插件"]
description: "将 Discord 频道消息同步到仓库中，生成 Markdown 笔记。每个频道对应一个笔记，每条消息对应一个标题。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Discord Channel Sync

> [!Note] 插件名片
> - 插件名称：Discord Channel Sync
> - 插件作者：bicybert
> - 插件说明：将 Discord 频道消息同步到仓库中，生成 Markdown 笔记。每个频道对应一个笔记，每条消息对应一个标题。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '社交与社区', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bicybert/discord-to-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?discord-channel-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bicybert/discord-to-obsidian/master/README.md)



## 概述

Discord Channel Sync 将 Discord 频道消息同步为 Obsidian 笔记，实现聊天记录的本地归档。它采用“一频道一笔记”的结构，每条消息对应一个标题，包含发送者和时间戳。核心优势在于自动下载附件至本地，避免 Discord CDN 链接过期失效，确保图片、PDF 等资源永久保存在你的知识库中。

典型场景包括团队项目复盘或个人兴趣社区存档。例如，你可以将技术交流群的讨论同步到笔记中，方便日后检索特定代码片段或配置建议；或者将游戏社群的攻略讨论归档，配合本地保存的截图，形成完整的图文教程。这种结构化的 Markdown 格式，让你能直接在 Obsidian 中通过双链或搜索快速定位历史对话。

相比仅复制粘贴文本的方案，该插件具备增量同步能力，仅拉取新消息，大幅减少 API 请求负担。附件存储路径高度可定制，支持按频道或文件类型（图片/文档）自动分类，且文件名包含 Discord 原始 ID，防止重复同步时覆盖文件。此外，插件自动处理 Discord 速率限制，遇到 429 错误时会依据服务器指令自动重试，保证同步过程的稳定性。

使用前需创建 Discord Bot 并获取 Token，注意 Token 仅存储在本地，切勿提交至代码仓库。该插件仅支持普通文本频道，论坛或线程频道暂不支持。严禁使用用户 Token（Self-botting），这违反 Discord 服务条款并可能导致账号被封禁。若你不需要将附件本地化，或仅偶尔查看少量消息，手动截图或复制可能更简单，此插件更适合需要长期、完整归档大量频道内容的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


