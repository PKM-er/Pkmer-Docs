---
uid: 1796981880246007
title: "Obsidian 插件：R3 AI Note Assistant"
tags: ["自动化与AI", "文字处理", "效率工具", "obsidian插件"]
description: "用 AI（Google Gemini，免费 API 密钥）生成、总结、扩展、改写、翻译笔记内容并回答问题，支持流式输出、预览、模型回退和浮动操作菜单。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：R3 AI Note Assistant

> [!Note] 插件名片
> - 插件名称：R3 AI Note Assistant
> - 插件作者：Marcos Nunes Silva
> - 插件说明：用 AI（Google Gemini，免费 API 密钥）生成、总结、扩展、改写、翻译笔记内容并回答问题，支持流式输出、预览、模型回退和浮动操作菜单。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/r3vmarcos/r3-ai-note-assistant)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ai-note-assistant)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/r3vmarcos/r3-ai-note-assistant/master/README.md)



## 概述

R3 AI Note Assistant 旨在解决笔记内容处理效率低下的问题，核心功能是利用免费的 Google Gemini API 在 Obsidian 内直接对文本进行生成、摘要、解释、扩展、重写、翻译及问答。它通过一个可移动、可缩放的浮动菜单提供操作入口，支持键盘导航与快捷指令，让用户无需切换窗口即可快速调用 AI 能力，将原本分散的文本处理工作整合到笔记编辑流程中。

典型场景如：选中一段晦涩难懂的技术文档，点击“Explain”将其转化为通俗易懂的解释；或者选中几个零散的观点，使用“Generate”功能，插件会以选中文本为标题创建新笔记，并将原位置转换为指向新笔记的链接，同时参考当前笔记内容生成正文。此外，面对长文时，可使用“Summarize”快速提取核心要点，或利用“Review questions”生成自测问题，辅助知识巩固。

相比同类插件，其特色在于精细化的控制与稳健的模型管理。每个动作都提供从“Short”到“Ultra”四个长度层级，且支持独立配置提示词、快捷键和插入位置。插件内置自动模型回退机制，当某个模型响应失败时会自动切换至备选模型，并定期在后台进行速度测试以优化默认选择。此外，生成的 Mermaid 图表会经过验证，若出错会自动修复或降级为表格，确保笔记内容的整洁与可用性。

使用前需注意，该插件需自行申请免费的 Gemini API 密钥，且密钥以明文形式存储在本地配置文件中，同步笔记库至公共平台时需格外小心。它依赖网络请求，受 Google 免费额度限制，不适合完全离线或高频批量处理的场景。若你不需要复杂的 AI 交互，或仅追求简单的文本润色，其丰富的功能配置可能显得过于繁琐。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


