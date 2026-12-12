---
uid: 1796981885933003
title: "Obsidian 插件：Slide Autosummarize"
tags: ["学习与教育", "自动化与AI", "图片与PDF", "文字处理", "学术与科研", "obsidian插件"]
description: "自动将 PDF 幻灯片总结成可直接用于复习的 Markdown 课堂笔记，支持 LaTeX 公式，并由 LLM 智能截取关键图表。支持提供商：Gemini、OpenAI、Anthropic、Ollama。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Slide Autosummarize

> [!Note] 插件名片
> - 插件名称：Slide Autosummarize
> - 插件作者：Bartolomeo Zisa
> - 插件说明：自动将 PDF 幻灯片总结成可直接用于复习的 Markdown 课堂笔记，支持 LaTeX 公式，并由 LLM 智能截取关键图表。支持提供商：Gemini、OpenAI、Anthropic、Ollama。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['学习与教育', '自动化与AI', '图片与PDF', '文字处理', '学术与科研', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bartolomeozisa/obsidian-slide-autosummarize)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?slide-autosummarize)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bartolomeozisa/obsidian-slide-autosummarize/master/README.md)



## 概述

Slide Autosummarize 旨在解决手动整理 PDF 课件笔记耗时且易遗漏重点的痛点。它利用大语言模型自动将幻灯片转化为结构化的 Markdown 学习笔记，核心能力在于精准提取内容：不仅生成简洁的文字摘要，还能识别并保留 LaTeX 格式的数学公式，同时智能裁剪并嵌入幻灯片中真正相关的图表，而非简单截图整页。

想象一下，当你面对一份包含复杂推导和示意图的 50 页机器学习讲义时，只需打开 PDF 并触发插件，稍后就能获得一份可直接复习的笔记。例如，在处理线性代数课程时，它能将矩阵变换步骤转化为清晰的文字解释，并自动附上对应的几何图示；或者在生物课上，将复杂的代谢路径图单独裁剪出来，配以简短的文字说明，让你无需在海量 PDF 中反复查找。

相比同类工具，该插件的独特之处在于“视觉与文本的深度结合”。它不依赖简单的 OCR 或整页截图，而是通过 LLM 定位坐标来精准裁剪图表，确保嵌入的图片只包含核心信息且文字不被切断。此外，它支持 Gemini、OpenAI、Anthropic 及本地 Ollama 等多种后端，允许用户在云端 API 与完全本地化之间灵活切换，兼顾了处理速度与隐私需求。

使用前请注意，该插件需要配置对应的 LLM API 密钥或本地模型环境，且生成效果高度依赖所选模型的视觉理解能力。它不适合处理纯文本文档、扫描质量极差的图片，或需要逐字逐句完整转录原始幻灯片内容的场景，因为其设计初衷是提炼“学习要点”而非“全文备份”。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


