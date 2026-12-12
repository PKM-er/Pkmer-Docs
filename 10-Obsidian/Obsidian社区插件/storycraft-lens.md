---
uid: 1796981886512007
title: "Obsidian 插件：Storycraft Lens"
tags: ["图表与可视化", "文字处理", "导航与状态栏", "obsidian插件"]
description: "在侧边栏绘制当前笔记的张力曲线，每个段落对应一个点，并附带简短摘要；点击任意点即可跳转到对应段落。支持中文和英文笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Storycraft Lens

> [!Note] 插件名片
> - 插件名称：Storycraft Lens
> - 插件作者：Wei-Ting Liu
> - 插件说明：在侧边栏绘制当前笔记的张力曲线，每个段落对应一个点，并附带简短摘要；点击任意点即可跳转到对应段落。支持中文和英文笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '文字处理', '导航与状态栏', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/waynting/storycraft-lens)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?storycraft-lens)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/waynting/storycraft-lens/master/README.md)



## 概述

Storycraft Lens 专为叙事写作设计，能在 Obsidian 侧栏绘制当前笔记的张力曲线。它将每个段落转化为一个数据点，依据情节张力程度赋予 1 至 5 分的评分，并在曲线旁生成简短摘要，直接指出整篇中最需要修改的段落。用户只需点击曲线上的任意点，即可瞬间跳转至对应段落，实现从宏观结构审视到微观细节修改的无缝衔接。该插件同时支持简体中文、繁体中文及英文笔记，帮助作者直观掌握故事节奏的起伏变化。

在典型写作场景中，当你完成初稿后，可以一键分析整篇笔记，快速发现节奏平淡或高潮不足的章节。例如，若曲线显示中段长期处于低分平台，说明此处缺乏冲突或进展，你可以直接点击该区域跳转修改；或者在修改特定章节时，使用“只画光标所在这一节”功能，聚焦局部张力分布，避免被全文干扰，从而更高效地打磨关键情节。

与依赖单一算法的通用工具不同，Storycraft Lens 提供四种分析引擎供选择。默认的“即时”模式无需联网，毫秒级生成基于文本线索的粗略曲线，适合快速预览；若需更精准的语义分析，可接入 Claude Code、Ollama 或 Anthropic API。其中，API 模式支持多次运行取平均值以标记分歧区域，提升曲线稳定性，且 API 密钥通过系统钥匙圈加密存储，确保数据安全，不会随 Vault 同步泄露。

使用前请注意，该插件仅支持桌面版 Obsidian。若使用 AI 引擎，需确保本地已安装相应软件或拥有有效的 API 密钥，且分析过程会产生少量费用或消耗本地算力。此外，每次分析都会在 Vault 中生成日志文件，若介意隐私或存储占用，需定期清理 `.storycraft` 文件夹。它不适合非叙事类笔记（如纯笔记、会议记录），也不适合对实时性要求极高且无法容忍毫秒级延迟的用户，因为 AI 引擎的分析耗时在数秒至数十秒之间。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


