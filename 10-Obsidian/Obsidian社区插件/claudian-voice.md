---
uid: 1796981847063006
title: "Obsidian 插件：Claudian Voice"
tags: ["自动化与AI", "多媒体", "效率工具", "obsidian插件"]
description: "Claudian 插件的语音对话功能：直接与仓库里的智能体对话，并聆听它的回答。支持语音听写、语音内联编辑以及朗读功能。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Claudian Voice

> [!Note] 插件名片
> - 插件名称：Claudian Voice
> - 插件作者：Eli Horne
> - 插件说明：Claudian 插件的语音对话功能：直接与仓库里的智能体对话，并聆听它的回答。支持语音听写、语音内联编辑以及朗读功能。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['自动化与AI', '多媒体', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/elihorne/claudian-voice)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?claudian-voice)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/elihorne/claudian-voice/master/README.md)



## 概述

Claudian Voice 为 Obsidian 中的 Claudian 智能体提供完整的语音交互能力，让你可以直接通过麦克风与库中的 AI 对话并聆听其回答。它接管了录音、语音转文字及文字转语音的全过程，通过插件 API 驱动 Claudian，实现了从听写、语音内联编辑到朗读笔记的一站式体验，无需在 Claudian 本体中嵌入任何音频代码。

典型场景包括在撰写笔记时，按住快捷键口述内容，转录文本会自动复制到剪贴板，方便你稍作修改后发送给智能体；或者选中一段文字后，通过语音指令触发内联编辑，直接让 AI 修改并展示差异。此外，你还可以让插件朗读当前笔记，它会高亮显示并滚动编辑器，支持按标题跳转，非常适合复习或校对长文。

相比同类插件，其特色在于深度集成 Claudian 的上下文机制：当前查看的笔记会自动附加到语音提示中，选中的文本也会被引用。它还支持“语音速记”，说出“记一下”即可将带时间戳的内容追加到每日笔记中，无需经过 AI 处理。此外，内置术语表功能可确保专有名词转录准确，且支持本地 Whisper 引擎，满足隐私敏感用户的需求。

使用前需注意，该插件依赖 Claudian 2.3.30 及以上版本，且其 API 处于实验阶段，Claudian 更新时可能需要同步更新本插件。它主要服务于已使用 Claudian 的用户，若你仅需要基础的语音转文字功能，或希望完全离线运行且不愿配置 OpenAI 等云端 API 密钥，则此插件可能过于复杂或不符合需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


