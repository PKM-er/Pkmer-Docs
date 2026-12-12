---
uid: 1796981844062006
title: "Obsidian 插件：AI Spell Checker"
tags: ["文字处理", "自动化与AI", "编辑工具", "obsidian插件"]
description: "使用 LLM（兼容 OpenAI 的 API 及 OpenRouter）修复所选文本中的拼写和语法错误。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：AI Spell Checker

> [!Note] 插件名片
> - 插件名称：AI Spell Checker
> - 插件作者：SaintByte
> - 插件说明：使用 LLM（兼容 OpenAI 的 API 及 OpenRouter）修复所选文本中的拼写和语法错误。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文字处理', '自动化与AI', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/saintbyte/ai_spell_checker)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ai-spell-checker)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/saintbyte/ai_spell_checker/master/README.md)



## 概述

AI Spell Checker 旨在通过大语言模型快速修正笔记中的拼写、标点及语法错误。其核心功能极为简洁：只需选中任意文本，通过右键菜单或命令面板触发“✨ Fix spelling & grammar (AI)”指令，插件便会将文本发送至配置的 LLM 接口，并自动用修正后的内容替换原片段。整个过程无需手动复制粘贴，极大提升了校对效率，让写作更专注于内容本身。

想象你刚写完一段英文邮件草稿，担心存在细微的时态或介词错误；或者你在整理中文笔记时，发现多处错别字和标点误用。此时，选中相关段落并执行该指令，AI 会立即返回修正版本。无论是快速润色短段落，还是批量检查长文中的低级错误，它都能像一位随叫随到的专业校对员，帮你消除语言障碍，确保输出内容的准确性与专业性。

与传统的基于规则或词典的拼写检查器不同，AI Spell Checker 具备上下文理解能力，能更自然地处理复杂句式。它的一大特色是支持广泛的 OpenAI 兼容 API（如本地运行的 Ollama、LM Studio）以及 OpenRouter，这意味着你可以灵活选择云端或本地模型。此外，插件允许指定文本语言，确保修正时保持原语言风格而不发生意外翻译，并支持自定义系统提示词，让用户能微调 AI 的校对风格，适应不同的写作需求。

使用前需注意，该插件会将选中的文本发送至你配置的 API 地址，若使用云端服务，隐私敏感信息需自行评估风险。API 密钥以明文形式存储在本地配置文件中，请勿在共享设备上使用同一密钥。此外，代理功能仅支持桌面版 Obsidian，移动端虽可用但无法通过代理连接。如果你需要的是离线、无需网络连接的纯本地即时纠错，或者希望进行深度内容重写而非简单校对，此插件可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


