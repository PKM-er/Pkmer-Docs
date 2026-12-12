---
uid: 1796981888058006
title: "Obsidian 插件：Text to Music"
tags: ["多媒体", "第三方工具集成", "效率工具", "obsidian插件"]
description: "在 @music、@spotify、@youtube 等标签后直接输入歌曲名，即可即时流媒体播放。无需 API 密钥。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Text to Music

> [!Note] 插件名片
> - 插件名称：Text to Music
> - 插件作者：Matthew
> - 插件说明：在 @music、@spotify、@youtube 等标签后直接输入歌曲名，即可即时流媒体播放。无需 API 密钥。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['多媒体', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/matthew-pot/text-to-music)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?text-to-music)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/matthew-pot/text-to-music/master/README.md)



## 概述

Text to Music 允许直接在笔记中嵌入音乐播放器，只需在行首输入 `@music` 等触发词加上歌曲名，即可调用 Apple Music、Spotify、YouTube Music 等九大平台的内容。该插件无需配置 API 密钥或登录账户，输入后会自动搜索并展示官方播放器，将静态文本转化为可交互的媒体体验，极大简化了笔记中的多媒体引用流程。

典型场景包括在观影笔记中嵌入预告片，或在歌词本中直接播放原曲。例如，输入 `@music Bohemian Rhapsody` 会显示 Apple Music 播放器，而 `@bilibili BV1GJ411x7h7` 则直接嵌入 B 站视频。对于支持搜索的平台，插件会锁定首次搜索结果，确保笔记中显示的内容长期稳定，不会因后续搜索排名变化而改变。

相比同类插件，其核心优势在于“零配置”与“结果固定”。它自动处理不同平台的 ID 格式与 URL 解析，且对于 Apple Music 等平台，一旦搜索成功，该结果会被永久“固定”，避免每次打开笔记都重新搜索带来的不确定性。此外，它支持在句子中间使用括号形式插入链接，并允许自定义触发词，适应不同语言习惯。

使用前需注意，并非所有平台都支持直接搜索。Spotify、YouTube Music 等因版权限制，仅能链接到搜索页而非直接播放，除非提供具体 ID 或 URL。此外，Apple Music 播放受地区限制，未登录时可能仅播放 30 秒预览。若你需要在笔记中嵌入大量非音乐类视频，或依赖特定平台的离线播放功能，此插件可能无法满足需求，它更侧重于轻量级的在线媒体引用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


