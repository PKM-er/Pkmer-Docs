---
uid: 1796981865700006
title: "Obsidian 插件：Meeting Transcriber"
tags: ["自动化与AI", "文字处理", "多媒体", "obsidian插件"]
description: "记录线上和线下会议，然后仅使用本地模型，将带有说话人标签的转录文本和摘要插入到你的笔记中。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Meeting Transcriber

> [!Note] 插件名片
> - 插件名称：Meeting Transcriber
> - 插件作者：bboidin
> - 插件说明：记录线上和线下会议，然后仅使用本地模型，将带有说话人标签的转录文本和摘要插入到你的笔记中。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['自动化与AI', '文字处理', '多媒体', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/benoitboidin/obsidian-meeting-transcriber)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?meeting-transcriber)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/benoitboidin/obsidian-meeting-transcriber/master/README.md)



## 概述

Meeting Transcriber 是一款专为隐私敏感用户设计的会议记录工具，它利用本地运行的 Whisper 模型和说话人分离算法，将线上或线下会议的音频转化为带有说话人标签的文字稿，并自动生成包含决策和行动项的摘要。所有处理均在你的电脑本地完成，音频文件、转录文本及笔记内容绝不上传至任何远程服务器，彻底解决了云端转录服务的数据泄露顾虑。

想象一下，在参加 Zoom 或 Teams 线上会议时，插件会自动区分你的麦克风和系统音频，识别出远程参会者并剔除扬声器回音；或者在面对面会议中，仅通过麦克风即可分离不同人的声音。更贴心的是，一旦你手动将某个匿名标签（如 SPEAKER_01）重命名为“Alice”，插件便会记住她的声纹，在后续会议中自动识别并标注她的发言，无需每次重新配置。

与依赖云服务的同类插件相比，其核心优势在于完全离线运行与声纹记忆功能。它支持 NVIDIA GPU、Apple Silicon 及 CPU 多种硬件加速，且能智能处理线上会议中常见的音频干扰。此外，生成的笔记会自动链接到你开始录音时的位置，并保留你输入的会议背景备注，方便后续重新生成更精准的摘要，形成了从录音到知识沉淀的完整闭环。

需要注意的是，该插件仅限桌面端使用，且首次运行需安装 Python 环境及下载约 3GB 的模型文件，对磁盘空间和初始配置有一定要求。macOS 用户还需额外安装 BlackHole 以捕获系统音频。如果你追求零配置的即开即用体验，或主要依赖移动端记录会议，这款插件可能并不适合你；它更适合愿意投入少量时间进行本地部署，以换取极致数据隐私和技术掌控权的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


