---
uid: 1796981844860001
title: "Obsidian 插件：AudioVault"
tags: ["多媒体", "文件管理", "效率工具", "obsidian插件"]
description: "一键收听你的 Obsidian 笔记，还能存成 MP3 离线听。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：AudioVault

> [!Note] 插件名片
> - 插件名称：AudioVault
> - 插件作者：Piotr Loch
> - 插件说明：一键收听你的 Obsidian 笔记，还能存成 MP3 离线听。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['多媒体', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/piotrlo/obsidian-audio-vault)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?audio-vault)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/piotrlo/obsidian-audio-vault/master/README.md)



## 概述

AudioVault 将你的 Obsidian 笔记转化为可听音频，解决纯文本阅读疲劳或不便阅读的问题。核心功能是一键朗读当前笔记，支持即时播放已生成的 MP3 文件，或在线合成新音频。它通过 Cartesia API 将笔记中的可读文本转换为语音，让你无需盯着屏幕即可获取信息，实现从“看笔记”到“听笔记”的转变。

典型场景包括通勤路上或做家务时，打开 Obsidian 点击耳机图标，即可收听长篇学习笔记或文章摘要；另一场景是将重要笔记保存为 MP3 存入库中，在飞行模式或无网环境下离线反复聆听，无需消耗额外积分。插件支持快速启动，首段音频就绪即开始播放，后续部分在后台准备，提升收听流畅度。

相比其他插件，AudioVault 支持断点续传，若生成中断，重新运行命令可复用已下载部分，避免重复扣费。它自动剥离图片、代码块和 Frontmatter，仅发送纯文本，保护隐私且减少传输量。此外，它提供多语言语音选择，支持按语言或口音筛选，并允许手动覆盖语言设置，满足多语种用户需求。

使用前需注意，生成新音频需自备 Cartesia 账号及 API Key，且会消耗积分，敏感笔记需评估隐私风险。该插件不适合完全离线且无预存音频的场景，因为首次生成必须联网。若你不需要语音合成，或笔记内容极度敏感且无法接受云端处理，则不建议安装。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


