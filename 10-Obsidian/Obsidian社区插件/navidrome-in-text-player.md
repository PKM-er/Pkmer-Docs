---
uid: 1796981869355008
title: "Obsidian 插件：Navidrome in-text player"
tags: ["多媒体", "第三方工具集成", "效率工具", "obsidian插件"]
description: "这个插件让你能直接在笔记文本里播放 Navidrome 的曲目。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Navidrome in-text player

> [!Note] 插件名片
> - 插件名称：Navidrome in-text player
> - 插件作者：Miv
> - 插件说明：这个插件让你能直接在笔记文本里播放 Navidrome 的曲目。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['多媒体', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/maevefc280/Obsidian-in-text-player)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?navidrome-in-text-player)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/maevefc280/Obsidian-in-text-player/master/README.md)



## 概述

Navidrome in-text player 允许直接在 Obsidian 笔记中播放 Navidrome 服务器上的音乐。它通过 Markdown 代码块实现内嵌播放，支持单曲播放、整张歌单自动连播、暂停恢复以及循环播放功能。无需切换窗口，即可在撰写笔记时同步享受音乐，实现视听与记录的一体化体验。

典型场景包括在个人日记中记录某首歌带来的灵感，或在整理歌单时直接试听曲目。例如，在笔记中插入 `song: 歌曲名` 即可立即播放该曲目；若需连续欣赏，使用 `playlist: 歌单名` 可自动按顺序播放整张列表。这种即时反馈机制非常适合边听边写，帮助捕捉音乐与文字之间的关联。

相比其他需要独立播放器或复杂配置的插件，该方案的核心优势在于极简的文本交互。它完全基于 Markdown 语法，无需学习额外命令，且支持 `:loop` 参数实现单曲或歌单循环。此外，插件不含任何遥测功能，所有网络请求仅用于从用户自建的 Navidrome 服务器获取音频数据，隐私控制力更强。

使用前需确保已部署 Navidrome 服务器并配置好账号密码。该插件依赖网络流媒体传输，不适合离线环境或无自建音乐服务器的用户。由于凭据存储于本地设置中，建议始终使用 HTTPS 连接以保障安全。若需求仅为本地文件播放或无需服务器支持，此插件并非必要选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


