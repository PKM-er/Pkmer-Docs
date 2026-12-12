---
uid: 1796981880763000
title: "Obsidian 插件：RecordNote"
tags: ["多媒体", "自动化与AI", "文字处理", "任务管理", "obsidian插件"]
description: "用 AI 转录音频录音，并自动整理成摘要、待办事项和 Markdown 笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：RecordNote

> [!Note] 插件名片
> - 插件名称：RecordNote
> - 插件作者：Jialin
> - 插件说明：用 AI 转录音频录音，并自动整理成摘要、待办事项和 Markdown 笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['多媒体', '自动化与AI', '文字处理', '任务管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/0xcjl/RecordNote)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?recordnote)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/0xcjl/RecordNote/master/README.md)



## 概述

RecordNote 是一款将语音录音转化为结构化 Markdown 笔记的 Obsidian 插件。它利用 AI 服务对音频进行转写，并自动提取关键信息，生成包含摘要、决策点、行动项和建议的整理稿。插件会将转写稿与整理稿分开保存，并在原始笔记中建立链接，确保原始音频文件保留在仓库中不被删除，方便用户随时回溯或分享。

典型使用场景包括利用 iPhone 的 Quick Capture 小组件快速记录会议或灵感。录音结束后，直接在 Obsidian 中运行“处理当前语音笔记”命令，即可得到带时间戳的逐字稿和清晰的待办事项列表。此外，你也可以在 Mac 上手动选择仓库内的任意音频文件（如导出的语音备忘录），将其转化为可搜索、可编辑的文本笔记，实现从语音到知识管理的无缝衔接。

相比同类插件，RecordNote 的特色在于其灵活的服务配置与分段处理机制。转写和文字整理可分别配置不同的 AI 提供商（如 MiniMax、OpenAI、Claude 等），用户可根据需求选择最合适的模型。插件支持音频分段处理并保存进度，即使中途失败也可重试，且允许在保留旧稿的基础上重新生成整理结果，提升了长录音处理的稳定性与灵活性。

使用前需注意，该插件处于早期测试阶段，需自行配置 API 密钥，且音频和文本会发送至所选服务商，可能产生额外费用。此外，单文件超过 100MB 会被拒绝，长录音处理受设备性能限制。如果你需要完全本地离线运行、无需联网 AI 服务，或者对数据隐私有极严格限制不允许任何云端传输，此插件可能不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


