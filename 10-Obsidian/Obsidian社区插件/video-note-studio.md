---
uid: 1796981895051000
title: "Obsidian 插件：Video Note Studio"
tags: ["多媒体", "自动化与AI", "效率工具", "学习与教育", "第三方工具集成", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Video Note Studio

> [!Note] 插件名片
> - 插件名称：Video Note Studio
> - 插件作者：13793
> - 插件说明：
> - 插件分类：['多媒体', '自动化与AI', '效率工具', '学习与教育', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/flowersea111222/obsidian-video-note-studio)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?video-note-studio)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/flowersea111222/obsidian-video-note-studio/master/README.md)



## 概述

Video Note Studio 旨在解决视频与网页内容难以转化为结构化笔记的痛点。它提供一个独立的原生播放器窗口，支持播放 B 站、抖音、公众号、网盘及本地视频。核心功能是将这些链接直接转换为 Obsidian 笔记，并配备时间戳记录、AI 摘要、翻译、OCR 识别、Canvas 拆解及拆书等工具，让视频内容变得可检索、可复用。

典型场景包括：在观看 B 站教程时，通过播放器打时间戳并生成带时间点的 AI 深度笔记，方便日后快速定位重点；或者将抖音收藏夹中的视频批量同步到库中，按分类整理成笔记目录。此外，对于没有字幕的视频，插件支持调用本地 Whisper 进行语音转录，生成逐字稿，确保内容完整留存。

相比同类插件，其特色在于“多源统一播放”与“深度本地化”。B 站、抖音、网盘视频共用同一个原生播放器组件，体验一致；抖音与 B 站支持按收藏夹选片批量生成，效率更高。安全方面，媒体服务仅监听本地回环地址并带随机令牌，PDF 引擎按需解压并校验，API密钥加密存储，隐私保护到位。同时，它兼容 Web Clipper 格式，便于迁移旧数据。

使用前需注意，该插件仅限桌面端使用，依赖 Electron 环境。若需使用本地转录或 AI 功能，需额外配置 Python 依赖或模型 API 密钥。它不适合移动端用户，也不适合仅需简单播放而不做笔记转化的需求。若对隐私极度敏感且无法接受本地运行转录脚本，需谨慎评估。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


