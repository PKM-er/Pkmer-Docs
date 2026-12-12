---
uid: 1796981844860000
title: "Obsidian 插件：AudioScribe AI"
tags: ["多媒体", "自动化与AI", "文字处理", "第三方工具集成", "obsidian插件"]
description: "用 Gemini、Groq、OpenAI、Deepgram 或本地端点来录音并转写。界面极简，支持英语和阿拉伯语，数据存在仓库里，还能找回转写记录。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：AudioScribe AI

> [!Note] 插件名片
> - 插件名称：AudioScribe AI
> - 插件作者：B7
> - 插件说明：用 Gemini、Groq、OpenAI、Deepgram 或本地端点来录音并转写。界面极简，支持英语和阿拉伯语，数据存在仓库里，还能找回转写记录。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['多媒体', '自动化与AI', '文字处理', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bmq-1/obsidian-audioscribe)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?audioscribe-ai)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bmq-1/obsidian-audioscribe/master/README.md)



## 概述

AudioScribe AI 允许直接在 Obsidian 中录制或导入音频，并调用 Gemini、Groq、OpenAI 等云端服务或本地接口进行语音转文字。它支持暂停、恢复及保存原始音频至库中，确保在转录前数据已安全存储。转写完成后，你可以选择将结果保存为新笔记、插入当前光标处或追加到每日笔记中，极大简化了从语音到文本的工作流。

典型场景包括快速记录会议要点或灵感。例如，在会议中点击麦克风图标开始录音，结束后直接选择“保存并转录”，插件会自动生成包含决策和行动项的会议纪要。另一种情况是处理已有的录音文件，右键点击库中的音频文件选择“使用 AudioScribe 转录”，即可快速将长音频转化为可编辑的文本，无需切换至外部软件。

该插件的特色在于支持多种输出格式，如纯转录、智能摘要或自定义模板，并允许通过变量灵活定制笔记结构。它具备独特的“转录恢复”功能，即使意外关闭或未保存，也能找回最后一次完成的转录结果。此外，插件界面支持英语和阿拉伯语，且阿拉伯语界面自动适配从右到左的布局，适合多语言用户。

使用前需注意，API 密钥和未保存的转录文本存储在库的 `data.json` 文件中，未加密，配置同步或备份时需留意隐私。插件不处理音频转码或分割，且不同服务商对文件大小和格式有限制（如 Gemini 限制 14 MiB），长录音建议分段处理。若你仅需简单的本地离线转写且无法接受云端数据上传，或需要复杂的说话人分离功能（仅 Deepgram 支持），此插件可能不完全满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


