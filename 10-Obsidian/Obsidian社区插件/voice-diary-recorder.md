---
uid: 1796981895266000
title: "Obsidian 插件：Voice Diary Recorder"
tags: ["多媒体", "文件管理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "将音频录制到可配置的仓库文件夹中。可搭配桌面端处理器，实现可选的本地转录。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Voice Diary Recorder

> [!Note] 插件名片
> - 插件名称：Voice Diary Recorder
> - 插件作者：Siren
> - 插件说明：将音频录制到可配置的仓库文件夹中。可搭配桌面端处理器，实现可选的本地转录。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['多媒体', '文件管理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jem-code-sss/obsidian-voice-diary-recorder)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?voice-diary-recorder)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jem-code-sss/obsidian-voice-diary-recorder/master/README.md)



## 概述

Voice Diary Recorder 是一款专为移动端设计的录音插件，核心功能是将语音直接保存至 Obsidian 库中指定的文件夹。它不依赖任何云端服务、API 密钥或本地语音模型，确保录音文件以原始音频形式本地存储。插件支持通过悬浮按钮、侧边栏图标或命令面板快速启动录音，并自动根据开始时间生成包含 UUID 的文件名，方便后续检索与管理。

典型使用场景包括日常语音日记和待办事项记录。例如，你可以随时口述当天的想法，录音后自动存入日记文件夹；或者使用专门的“录制待办”功能，口述“明天买牛奶，下周整理照片”等计划。插件会将这些语音保存为音频文件，并生成一个包含时间、时区及音频指纹的 JSON 元数据文件，为后续在电脑上提取具体任务提供精确的时间基准，确保“明天”或“下周”等相对日期能被正确解析。

相比其他录音插件，其最大特色在于完全离线与隐私保护，无任何网络请求或数据上传。它通过独立的 JSON 伴随文件记录录音的精确起始时间和音频指纹，解决了跨设备同步时时间戳不一致的问题，使得相对日期的解析更加准确。此外，插件具备完善的文件完整性检查机制，若保存失败或文件截断，会自动保留原文件并生成新文件，避免数据丢失或覆盖。

使用前需注意，手机端录音时需保持 Obsidian 在前台，切换应用或锁屏会中断录音并尝试保存，不支持后台持续录音。若仅用于录音，无需安装额外的同步工具或电脑端组件；若需将录音转文字或提取任务，则需配合电脑端的 Voice Diary Processor 使用。该插件本身不进行转录，也不创建系统日历提醒，不适合需要实时语音转文字或自动同步至云端服务的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


