---
uid: 1796981887386000
title: "Obsidian 插件：Take Note"
tags: ["自动化与AI", "效率工具", "文字处理", "任务管理", "obsidian插件"]
description: "记录会议，用 Whisper 在本地进行转录，区分不同发言人，并借助任意兼容 OpenAI 的大语言模型，将其转化为摘要、待办事项、工单、问题清单以及 AI 任务分配。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Take Note

> [!Note] 插件名片
> - 插件名称：Take Note
> - 插件作者：Steve Loh
> - 插件说明：记录会议，用 Whisper 在本地进行转录，区分不同发言人，并借助任意兼容 OpenAI 的大语言模型，将其转化为摘要、待办事项、工单、问题清单以及 AI 任务分配。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['自动化与AI', '效率工具', '文字处理', '任务管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/stevelohwc/obsidian-take-note)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?take-note)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/stevelohwc/obsidian-take-note/master/README.md)



## 概述

Take Note 旨在解决会议记录繁琐且难以整理的痛点，其核心功能是在本地利用 Whisper 模型对录音进行高精度转录，并自动区分不同发言人。随后，它调用你选择的任意 OpenAI 兼容的大语言模型，将原始对话转化为包含摘要、决策、行动项、待办任务及 AI 分配建议的结构化笔记，让会议记录自动成文。

典型使用场景包括直接点击悬浮麦克风按钮录制线下或线上会议，以及导入已有的 Zoom、Teams 录音文件或 WhatsApp、Telegram 聊天记录。例如，你可以将一段群聊导出文件直接导入，插件会解析出其中的承诺与决策，并生成带有负责人和截止日期的待办清单，甚至能识别出适合由 AI 助手执行的任务。

相比同类插件，Take Note 强调隐私与灵活性，转录过程完全在本地运行，无需上传音频至云端。它支持多种 LLM 提供商，如 OpenAI、Claude 或本地 Ollama，并允许通过“额外指令”定制团队上下文，使生成的笔记更符合特定业务规范。此外，它生成的行动项可直接与 Tasks 插件联动，且重新运行 AI 仅更新生成部分，不会覆盖你手动修改的内容。

使用前需注意，录音与转录功能仅限桌面端使用，移动端仅支持导入聊天和总结笔记。若你只需要简单的文字转录而不需要复杂的结构化分析，或者无法配置本地 Whisper 环境，该插件可能显得过于复杂。此外，虽然支持多种输入源，但处理长历史聊天记录时建议缩小时间范围以提高效率。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


