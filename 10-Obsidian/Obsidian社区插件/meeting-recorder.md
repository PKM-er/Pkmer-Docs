---
uid: 1796981865700002
title: "Obsidian 插件：Meeting Recorder"
tags: ["多媒体", "自动化与AI", "效率工具", "obsidian插件"]
description: "在 macOS 上，你可以同时录制系统声音和麦克风音频，并实时生成转录文本。插件支持本地 Whisper 模型进行转录优化，还能将幻灯片内容精准对齐到转录时间轴上。目前，转录功能仅支持普通话。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Meeting Recorder

> [!Note] 插件名片
> - 插件名称：Meeting Recorder
> - 插件作者：FENGQING TECHNOLOGY
> - 插件说明：在 macOS 上，你可以同时录制系统声音和麦克风音频，并实时生成转录文本。插件支持本地 Whisper 模型进行转录优化，还能将幻灯片内容精准对齐到转录时间轴上。目前，转录功能仅支持普通话。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['多媒体', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/fengqing-tw/obsidian-meeting-recorder)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?meeting-recorder)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/fengqing-tw/obsidian-meeting-recorder/master/README.md)



## 概述

Meeting Recorder 专为 macOS 用户设计，旨在解决线上会议和课程中“边听边记”的痛点。它允许你在 Obsidian 内一键同时录制系统声音和麦克风，并在录音过程中实时生成逐字稿。录音结束后，插件会利用本地 Whisper 模型对音频进行二次精修，替换掉实时的草稿，最终将高精度的文字记录、截图和幻灯片整理进同一篇笔记中，让你无需在会议中手忙脚乱地打字。

典型的使用场景包括线上工作会议和教育培训。例如，在使用 Teams 开会时，插件能自动区分“对方”和“我”的发言，会议未结束前笔记里已有一半的完整记录。在听取课程或简报时，你可以选择同时录制特定 App 的画面，插件会在幻灯片翻页时自动截图，并将图片精准地排列在对应的时间轴上，方便日后复习时点击时间戳直接跳转播放。

与依赖云端服务的同类工具相比，Meeting Recorder 的最大特色是隐私保护与离线能力。所有语音和文字识别均通过 macOS 内置功能及本地模型完成，录音程序本身不发送任何网络请求，确保声音数据仅保留在你的 Mac 上。此外，它支持将 AnnotateScreen 等工具的屏幕标注截图自动整合进时间轴，实现了音频、文字与视觉重点的深度关联。

使用前需注意，该插件仅支持 Apple Silicon 芯片的 Mac 且需 macOS 26 以上版本，逐字稿目前仅支持中文。安装过程较为复杂，除安装插件外，还必须在终端执行脚本以编译录音程序并下载 1.6 GB 的模型。此外，它不适合长时间录音（未实测超过 1 小时），且无法区分多人会议中不同发言者的身份。若你主要使用 Windows 或需要多语言实时转写，此插件并不适用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


