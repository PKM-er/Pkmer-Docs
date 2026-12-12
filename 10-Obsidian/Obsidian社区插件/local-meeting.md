---
uid: 1796981862672000
title: "Obsidian 插件：Local Meeting"
tags: ["多媒体", "文字处理", "效率工具", "obsidian插件"]
description: "本地韩语会议转录，支持持久化音频队列和可编辑的说话人姓名。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Local Meeting

> [!Note] 插件名片
> - 插件名称：Local Meeting
> - 插件作者：pyochang
> - 插件说明：本地韩语会议转录，支持持久化音频队列和可编辑的说话人姓名。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['多媒体', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/organic4597/obsidian-local-meeting)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?local-meeting)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/organic4597/obsidian-local-meeting/master/README.md)



## 概述

Local Meeting 专为 Apple Silicon Mac 用户打造，提供完全本地化的韩语会议录音、转录及说话人区分功能。它利用 Cohere Transcribe 2 模型在设备端实时处理语音转文字，支持麦克风与系统音频同步捕获，并允许在会后通过本地模型精细调整说话人标签，确保会议内容的高效记录与整理。

典型场景包括远程团队会议或在线课程学习。例如，在参加 Zoom 会议时，插件可同时录制麦克风声音和系统音频，实时生成带时间戳的转录稿，并自动区分不同参会者；对于单人讲座或笔记场景，可关闭说话人区分功能，快速获得纯净文本并生成 AI 摘要，无需等待复杂的后处理。

相比依赖云端服务的同类工具，其核心优势在于隐私安全与离线可用性，音频数据绝不上传外部服务器。此外，它具备独特的“实时幽灵转录”能力，允许用户在转录过程中直接在笔记中手动编辑，且不会覆盖用户修正的内容；同时支持点击转录文本中的时间区间直接回放对应录音片段，极大地提升了回顾效率。

使用前需确认设备为 macOS 15+ 的 Apple Silicon Mac，且内存至少 16GB，并需额外下载约 4.5GB 的本地支持文件。该插件仅支持桌面端，不支持 Windows、Linux 或移动端；若仅需简单语音转文字且对隐私要求不高，或需跨平台同步，此插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


