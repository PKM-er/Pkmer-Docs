---
uid: 1796981843906002
title: "Obsidian 插件：AI Actions"
tags: ["自动化与AI", "效率工具", "编辑工具", "obsidian插件"]
description: "将 AI 操作融入你的笔记工作流。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：AI Actions

> [!Note] 插件名片
> - 插件名称：AI Actions
> - 插件作者：ivan-mezentsev
> - 插件说明：将 AI 操作融入你的笔记工作流。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '效率工具', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ivan-mezentsev/obsidian-ai-actions)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ai-actions)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ivan-mezentsev/obsidian-ai-actions/master/README.md)



## 概述

AI Actions 将 AI 文本处理能力深度融入 Obsidian 笔记工作流，核心在于提供可自定义的 AI 动作。它允许用户配置多种 AI 提供商，如 OpenAI、Gemini、Anthropic 或本地运行的 Ollama，并针对特定任务创建预设指令。无论是生成摘要、续写文本、优化语气还是自动打标签，你都能通过简单的命令触发这些操作，让写作过程从手动编辑转向智能辅助，实现从内容生成到格式化的自动化处理。

典型场景包括快速整理会议记录和日常写作辅助。例如，在记录完冗长的会议笔记后，你可以直接选中全文，运行“提取行动项”动作，AI 会自动生成待办清单并插入文档末尾；或者在撰写文章卡壳时，使用“专业重写”动作优化选中的段落，提升表达的清晰度与专业性。此外，其“快速提示”功能允许你在不创建永久动作的情况下，随时弹窗询问 AI 问题，适合临时性的信息查询或灵感激发。

相比同类插件，AI Actions 的特色在于高度的灵活性与本地化支持。它不仅支持云端 API，还兼容 Ollama 和 LM Studio 等本地模型，确保数据隐私安全，适合对隐私敏感的用户。其输出位置控制非常细致，你可以选择将结果替换选中文本、追加到文档末尾，甚至直接写入指定的特定文件（如 Tasks.md）。这种细粒度的控制让用户能构建复杂的自动化工作流，而不仅仅是简单的问答交互。

使用前需注意，自 0.6.0 版本起系统提示词默认启用，若使用 Gemma 等特定模型出现异常，需在设置中手动关闭“启用系统提示词”选项。该插件不适合仅需简单聊天或完全依赖云端且无本地部署需求的用户，因为配置多个提供商和模型需要一定的初始设置成本。如果你希望 AI 仅作为独立聊天窗口存在，而非嵌入笔记编辑流程，则此插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


