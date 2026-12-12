---
uid: 1796981863604000
title: "Obsidian 插件：Magical Hamster"
tags: ["自动化与AI", "效率工具", "文字处理", "obsidian插件"]
description: "会议助手：实时转录、增强笔记、摘要以及基于你仓库内容的问答。会议笔记自动搞定，全程无需离开你的仓库。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Magical Hamster

> [!Note] 插件名片
> - 插件名称：Magical Hamster
> - 插件作者：baconbro
> - 插件说明：会议助手：实时转录、增强笔记、摘要以及基于你仓库内容的问答。会议笔记自动搞定，全程无需离开你的仓库。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['自动化与AI', '效率工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/baconbro/magical-hamster)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?magical-hamster)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/baconbro/magical-hamster/master/README.md)



## 概述

Magical Hamster 是一款专为 Obsidian 打造的本地会议助手，核心功能是将语音实时转化为文字，并基于转录内容自动优化你的速记笔记。它能在会议进行中，将你输入的简短关键词扩展为清晰、准确的要点，并在会议结束后生成执行摘要或行动项。此外，你还可以随时向它提问，获取基于会议记录及你个人知识库的答案，所有数据均保留在本地，无需离开 Obsidian 即可实现“自我书写”的会议纪要。

想象一下，在跨语言的国际会议中，你只需在笔记中快速敲击几个关键词，插件便会同步捕捉麦克风声音，将中英混说的内容整理成条理分明的列表；或者在复盘时，直接询问“刚才提到的截止日期是哪天？”，它会立即从转录文本和你的 Vault 笔记中检索出带有来源引用的答案，甚至将会议中听到的问题转化为可一键点击的快捷标签，极大提升了记录与回顾的效率。

相比依赖云端 API 的同类插件，Magical Hamster 的最大特色是完全本地化运行。它利用 Mac 芯片配合 Ollama 和 Nemotron 模型，确保语音识别和文本处理不经过任何外部服务器，默认配置下无任何遥测或数据上传，极大保障了隐私安全。同时，它支持多语言混合识别，并能将每次会议的所有内容整合进一个独立的伴随笔记中，方便长期归档与管理。

需要注意的是，该插件仅支持搭载 Apple Silicon 芯片的 Mac 电脑，且需预先安装 Ollama 和 Node.js 环境，首次配置需下载约 8GB 的模型文件，对内存（建议 16GB 以上）和硬盘空间有一定要求。此外，它不会自动保存录音音频，仅保留文本，因此不适合需要长期存储原始语音文件或对实时性要求极高、无法接受本地模型加载延迟的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


