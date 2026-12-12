---
uid: 1796981878646000
title: "Obsidian 插件：Po1ish"
tags: ["文字处理", "自动化与AI", "编辑工具", "obsidian插件"]
description: "选中一段文字，点“Melhorar desc”修正拼写，或点“Melhorar desc com IA”让它更清晰。无需任何配置即可使用。- 该插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Po1ish

> [!Note] 插件名片
> - 插件名称：Po1ish
> - 插件作者：Haissam Makki
> - 插件说明：选中一段文字，点“Melhorar desc”修正拼写，或点“Melhorar desc com IA”让它更清晰。无需任何配置即可使用。- 该插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文字处理', '自动化与AI', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ha1ssam/obsidian-po1ish)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?polish)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ha1ssam/obsidian-po1ish/master/README.md)



## 概述

Po1ish 旨在解决 Obsidian 笔记中文字表达不精准或存在拼写错误的问题。它提供两种核心功能：一是利用 LanguageTool 即时修正拼写错误，无需任何配置；二是通过 AI 优化文本，在保持原意、语气和语言不变的前提下，提升语法准确性与清晰度。用户只需选中文字，右键即可选择“修正拼写”或“AI 润色”，操作极为简便。

典型场景包括快速修正日常笔记中的错别字，或优化工作文档的专业度。例如，当你写下一段关于软件 Bug 的模糊描述时，插件可将其转化为结构清晰的“问题-预期结果-操作”格式；或者将一段口语化的会议记录润色为正式、礼貌的邮件内容，同时保留原有的语气特点。此外，你还可以指定文本类型（如标题、摘要）或输入特定指令（如“更正式一点”），让 AI 按需求调整。

相比同类插件，Po1ish 的特色在于其对 Markdown 语法的绝对保护。列表、链接、代码块等标记不会被 AI 误改，因为它们在处理前会被替换为占位符，处理后再还原。此外，它提供灵活的引擎选择：默认使用插件服务器（免配置但有共享限额），也可接入个人 Gemini API Key 以获得更高额度，甚至支持本地 Ollama 运行，确保敏感数据不出本地。所有 AI 操作均提供前后对比预览，支持编辑后再应用，避免误操作。

使用前需注意，默认引擎的免费额度由所有用户共享，高频使用建议配置个人 API Key 或本地模型。若你主要需求是翻译、长篇内容生成或完全重写风格，而非在保留原意基础上微调语法和清晰度，此插件可能并非最佳选择。此外，虽然它不读取剪贴板，但 AI 处理会将选中文本发送至所选引擎，使用公共服务器时需留意隐私设置。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


