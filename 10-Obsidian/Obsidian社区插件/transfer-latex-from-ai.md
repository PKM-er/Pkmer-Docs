---
uid: 1796981891396000
title: "Obsidian 插件：Transfer LaTeX from AI"
tags: ["自动化与AI", "学术与科研", "编辑工具", "obsidian插件"]
description: "将 AI（如 ChatGPT、DeepSeek、Gemini 等）生成的 LaTeX 公式转换为 Obsidian 的 MathJax 格式。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Transfer LaTeX from AI

> [!Note] 插件名片
> - 插件名称：Transfer LaTeX from AI
> - 插件作者：zhibin
> - 插件说明：将 AI（如 ChatGPT、DeepSeek、Gemini 等）生成的 LaTeX 公式转换为 Obsidian 的 MathJax 格式。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['自动化与AI', '学术与科研', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/crazy5/obsidian-transfer-latex-from-AI)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?transfer-latex-from-ai)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/crazy5/obsidian-transfer-latex-from-AI/master/README.md)



## 概述

Transfer LaTeX from AI 专为解决从 ChatGPT、DeepSeek 等 AI 对话中复制公式到 Obsidian 后无法渲染的问题。它核心功能是一键将 AI 输出的 LaTeX 定界符转换为 Obsidian 原生支持的 MathJax 语法，包括将 `\( ... \)` 和 `\\( ... \\)` 统一转为行内公式 `$ ... $`，以及将 `\[ ... \]` 和 `\\[ ... \\]` 转为块级公式 `$$ ... $$`。

典型场景如：你在与 AI 讨论物理问题时，直接复制了包含 `\( E=mc^2 \)` 的回答，粘贴进笔记后显示为乱码文本；或者从 API 接口获取的数据中，公式被二次转义为 `\\( ... \\)` 形式。安装此插件后，只需选中内容或执行命令，即可让公式立即正常显示，无需手动逐个修改符号。

相比社区市场上常见的同类插件，本插件显著增强了对“双反斜杠转义”格式的支持，这是许多旧版插件无法处理的关键痛点。此外，转换过程具备幂等性，重复执行不会破坏已正确的公式；对于未闭合的定界符，插件会保持原样而非误删后续内容，确保了转换过程的安全与稳健。

使用前请注意，需在设置中关闭“自动转换 HTML”，或在粘贴时选择纯文本格式，以免定界符丢失。该插件仅替换定界符，不修改公式内部内容，且转换作用于整篇文件，代码块中的示例文本也会被一并转换。如果你需要精细控制单个公式的转换，或希望插件能自动识别并跳过代码块，则此插件可能不完全适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


