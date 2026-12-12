---
uid: 1796981869061000
title: "Obsidian 插件：Music Practice Player"
tags: ["多媒体", "学习与教育", "效率工具", "obsidian插件"]
description: "音乐练习音频播放器：支持片段循环、变慢不变调、音高调整。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Music Practice Player

> [!Note] 插件名片
> - 插件名称：Music Practice Player
> - 插件作者：Damian Evans
> - 插件说明：音乐练习音频播放器：支持片段循环、变慢不变调、音高调整。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['多媒体', '学习与教育', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/damianeire/obsidian-mp3-player)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?audio-loop-player)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/damianeire/obsidian-mp3-player/master/README.md)



## 概述

Music Practice Player 专为在 Obsidian 中练习音乐而设计，核心功能是提供具备专业练习功能的音频播放器。它允许用户标记 A-B 区间进行无限循环，支持在不改变音高的情况下调整播放速度，以及独立调整音高以改变调性或校准录音音准。该插件兼容 MP3、M4A 和 WAV 格式，可直接处理笔记中嵌入的音频或独立打开的音频文件，将 Obsidian 变成高效的音乐练习工具。

典型场景如练习一首长曲中的特定段落：你可以标记该段落为 A-B 区间并开启循环，将速度降至 0.75 倍以便看清指法，同时保持音高不变。若录音音准略低，可使用 ±5 美分微调功能对齐标准音高。此外，插件支持通过笔记中的 `loops` 代码块或嵌入别名定义起始点，实现打开笔记即自动定位到指定小节，无需手动拖动进度条。

相比普通播放器，其特色在于多区间管理。用户可创建多个命名区间，并通过 Shift+点击组合多个区间进行顺序循环，且区间顺序可拖拽调整。所有区间设置、音高偏移和折叠状态均按音频文件独立保存，下次打开时自动恢复。插件还允许在循环间隙设置 0.1 至 5 秒的停顿，方便在重复段落间整理思路，且该功能在迷你模式下依然有效。

使用前需注意，插件仅在首次改变音高时将文件读入内存，大文件可能占用较多资源。它不适合需要实时录音、复杂音频编辑或跨文件混音的需求，主要聚焦于单一音频文件的练习与回放。若笔记中的区间定义与播放器内保存的数据冲突，插件不会静默覆盖，而是提示用户选择是否使用笔记中的版本，确保数据一致性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


