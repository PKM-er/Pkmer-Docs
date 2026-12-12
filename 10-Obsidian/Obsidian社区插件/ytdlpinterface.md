---
uid: 1796981896772000
title: "Obsidian 插件：yt-dlp Interface"
tags: ["第三方工具集成", "多媒体", "效率工具", "obsidian插件"]
description: "使用 yt-dlp 从 YouTube 等众多网站下载视频和音频。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：yt-dlp Interface

> [!Note] 插件名片
> - 插件名称：yt-dlp Interface
> - 插件作者：KfirG
> - 插件说明：使用 yt-dlp 从 YouTube 等众多网站下载视频和音频。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '多媒体', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kfirgumay2005-hash/yt-dlp-Interface)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ytdlpinterface)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kfirgumay2005-hash/yt-dlp-Interface/master/README.md)



## 概述

yt-dlp Interface 是一款将 yt-dlp 强大下载能力深度整合进 Obsidian 的插件，旨在解决在笔记中直接获取外部音视频资源的痛点。它允许你通过粘贴链接或右键菜单，从 YouTube 及数百个其他网站下载视频、音频、字幕、GIF 或特定时间段的片段。下载完成后，文件会自动存入你的仓库（Vault），并可选择直接嵌入当前笔记，实现从“链接”到“本地媒体”的无缝转换，无需跳出笔记软件去操作浏览器或命令行。

典型使用场景包括：当你正在撰写一篇关于某科技发布会的笔记时，可以直接将演讲视频的链接转换为本地 MP4 文件并嵌入，确保离线也能回顾核心内容；或者在整理播客笔记时，下载对应的 MP3 音频并提取字幕，通过插件的“离线副本”功能，将视频和音频分离保存，既节省空间又保证播放同步。此外，如果你需要制作视频集锦，还可以直接指定时间范围下载特定片段，或将其转换为 GIF 用于演示。

相比其他仅支持简单下载的插件，yt-dlp Interface 的特色在于其精细的控制能力和深度的笔记集成。它提供了丰富的预设模板，支持 H.264 兼容性、最高画质或特定分辨率选择，并能处理复杂的字幕清洗，将 YouTube 的滚动字幕整理为可读的两行文本。独特的“系列模式”能自动将播放列表中的视频命名为 S01E00001 格式并归档，极大简化了剧集管理。此外，它还能自动填充笔记中裸链接的视频标题，甚至提供可选的笔记内原生播放器，支持倍速、画中画等功能，让阅读体验更接近本地视频软件。

需要注意的是，该插件仅支持桌面端（Windows、macOS、Linux），且依赖 yt-dlp、ffmpeg 和 deno 等外部工具，首次使用时需通过插件界面一键安装这些依赖。由于涉及系统级操作（如 Windows 下的 hosts 文件管理）和大量本地文件读写，它不适合对隐私极度敏感或希望完全离线无依赖的环境。如果你的需求仅是偶尔下载单个视频且不需要与笔记深度联动，直接使用独立的 yt-dlp 命令行工具或浏览器扩展可能更为轻便。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


