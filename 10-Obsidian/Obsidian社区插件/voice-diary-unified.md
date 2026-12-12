---
uid: 1796981895265000
title: "Obsidian 插件：Voice Diary Processor"
tags: ["多媒体", "文字处理", "自动化与AI", "obsidian插件"]
description: "利用本地 SenseVoice 语音转写，将录音一键变成笔记，还可选接文本 API 进行润色。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Voice Diary Processor

> [!Note] 插件名片
> - 插件名称：Voice Diary Processor
> - 插件作者：Siren
> - 插件说明：利用本地 SenseVoice 语音转写，将录音一键变成笔记，还可选接文本 API 进行润色。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['多媒体', '文字处理', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jem-code-sss/obsidian-voice-diary)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?voice-diary-unified)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jem-code-sss/obsidian-voice-diary/master/README.md)



## 概述

Voice Diary Processor 是一款专为 Windows 桌面端设计的语音处理插件，核心功能是将本地录音文件自动转换为 Obsidian 笔记。它利用本地部署的 SenseVoice 模型进行语音识别，确保转录过程无需上传至云端，保护隐私。此外，插件支持可选的文本 API 接口，用于进一步清理和润色转录后的文字，但默认情况下，整个工作流可以完全离线运行，满足对数据隐私有较高要求的用户需求。

典型的使用场景是日常口述日记或会议记录。例如，你可以使用配套的移动端插件在手机上录制一段想法，通过同步工具将音频文件传输到电脑，然后在 Obsidian 中自动将其转化为结构清晰的 Markdown 笔记。另一个场景是将口述的待办事项通过“录制待办”功能直接提取为 Markdown 复选框列表，方便后续管理。这种“手机记录、电脑处理”的模式，让碎片化的语音信息能够高效地沉淀为可检索的数字资产。

相比其他依赖云端服务的语音转文字插件，本插件的最大特色在于其完全本地化的识别能力，不仅保护了敏感数据的安全，还在网络不稳定时提供了可靠的备用方案。同时，它提供了灵活的后处理选项，允许用户根据需求选择是否调用外部 API 来优化文本质量。这种“本地为主、云端为辅”的架构，既保证了基础功能的私密性，又保留了提升文本质量的扩展空间，适合对数据主权有明确意识的用户群体。

需要注意的是，该插件目前仅支持 Windows x64 系统，且需要用户手动准备 Python 环境和模型文件，初始配置门槛相对较高，不适合追求“开箱即用”体验的用户。此外，macOS、Linux 及移动端均不支持本地转录功能。如果你主要在手机端使用 Obsidian，或者希望完全免除环境配置的麻烦，这款插件可能不是最佳选择。它更适合那些愿意投入时间搭建本地环境，以换取更高隐私保护和离线处理能力的桌面用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


