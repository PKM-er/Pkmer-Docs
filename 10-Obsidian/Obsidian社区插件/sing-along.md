---
uid: 1796981885779009
title: "Obsidian 插件：Sing Along"
tags: ["多媒体", "学习与教育", "第三方工具集成", "obsidian插件"]
description: "将三行式日语歌词（罗马音、日文、译文）与 YouTube 视频同步：自动对齐，点击某一行即可跳转，支持跟唱和循环播放。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Sing Along

> [!Note] 插件名片
> - 插件名称：Sing Along
> - 插件作者：Devon Lin
> - 插件说明：将三行式日语歌词（罗马音、日文、译文）与 YouTube 视频同步：自动对齐，点击某一行即可跳转，支持跟唱和循环播放。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['多媒体', '学习与教育', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/neonthewei/obsidian-sing-along)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?sing-along)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/neonthewei/obsidian-sing-along/master/README.md)



## 概述

Sing Along 专为在 Obsidian 中练习日文歌曲的用户设计，核心功能是将笔记中的三行式歌词（罗马拼音、日文、翻译）与 YouTube 视频自动同步。插件在本地运行语音识别模型，无需手动标记，即可为每一句歌词生成精确的时间戳，实现点击跳转、高亮跟随以及单句或整段循环播放，让练唱过程更加直观高效。

典型场景是当你想攻克某首日文歌的发音难点时，只需在笔记中粘贴好歌词并关联视频链接，打开笔记后插件会自动完成首次对齐。之后你可以点击特定难句直接跳转，或开启单句循环反复跟唱，直到掌握为止。另一场景是复习整首歌曲，利用段落循环功能集中练习副歌部分，配合底部播放控制条调整速度，无需频繁切换窗口。

相比其他需要手动打点或依赖云端 API 的插件，Sing Along 的最大特色是全程本地化处理，保护隐私且无额外费用。它利用 MLX Whisper 在 Mac 上离线分析音频，避免了网络延迟和数据上传风险。此外，插件支持多标签页管理，每首歌独立保留播放进度和循环状态，且视频窗口可缩小为迷你播放器，方便在长笔记中边看边唱。

需要注意的是，该插件目前仅支持 macOS Apple Silicon 桌面版，且需预先安装 `uv` 和 `ffmpeg`。首次使用会下载约 450MB 的语音模型，占用一定磁盘空间。由于时间戳基于模型估算，对于长间奏、复杂和声或特殊唱腔可能存在偏差，且仅支持日语对齐。如果你需要练习非日语歌曲，或希望时间戳达到采样级精度，此插件可能不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


