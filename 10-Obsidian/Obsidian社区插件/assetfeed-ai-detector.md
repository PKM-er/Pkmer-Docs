---
uid: 1796981843983000
title: "Obsidian 插件：AI Detector by AssetFeed"
tags: ["自动化与AI", "文字处理", "第三方工具集成", "obsidian插件"]
description: "检查英文笔记或选中文本中由 AI 生成的内容，查看 AI 生成占比、判定结果以及被标记的段落。需要 AssetFeed API 密钥。https://assetfeed.com/ai-content-detector - 此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：AI Detector by AssetFeed

> [!Note] 插件名片
> - 插件名称：AI Detector by AssetFeed
> - 插件作者：Nikolai
> - 插件说明：检查英文笔记或选中文本中由 AI 生成的内容，查看 AI 生成占比、判定结果以及被标记的段落。需要 AssetFeed API 密钥。https://assetfeed.com/ai-content-detector - 此插件未经 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '文字处理', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/assetfeed/obsidian-ai-detector)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?assetfeed-ai-detector)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/assetfeed/obsidian-ai-detector/master/README.md)



## 概述

AI Detector by AssetFeed 是一款用于检测英文笔记中 AI 生成内容的工具。它通过调用 AssetFeed 的 API，对当前笔记或选中的文本进行分析，直观展示 AI 写作占比、整体判定结果以及被标记为疑似 AI 生成的具体段落。该插件旨在帮助用户快速识别文本中可能由人工智能生成的部分，从而辅助内容审核或自我检查。

典型使用场景包括对长篇英文文档进行整体审查，或针对特定段落进行局部验证。例如，当你怀疑某篇博客文章中包含大段 AI 生成的内容时，可以运行“检查笔记中的 AI 写作”命令获取全局概览；若只需核实某一段落的真实性，则先选中该段文字，再执行“检查选区中的 AI 写作”，即可在弹窗中查看详细的判定依据和标记段落。

与同类插件相比，该工具提供了更细致的段落级反馈，不仅给出整体结论，还明确指出哪些段落被判定为 AI 写作或存在不确定性。此外，它在隐私保护方面有所考量：Frontmatter 不会被发送，且 AssetFeed 承诺不保存通过 API 密钥进行的检测记录或文本内容，也不将其用于模型训练。每次检测都会消耗 AssetFeed 账户的积分，但无法评分的文本（如过短或非英文）不会扣费。

使用前需注意，该插件仅支持英文文本，且检测内容至少需包含 50 个单词。检测结果属于概率性估计，并非绝对证明，因此不适合用于需要法律级证据的场景。另外，API 密钥以明文形式存储在本地数据文件中，且每次检测都会将文本发送至 AssetFeed 服务器，因此不适合处理高度敏感或禁止外发的机密文档。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


