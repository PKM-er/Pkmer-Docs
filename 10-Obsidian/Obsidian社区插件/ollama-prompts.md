---
uid: 1796981875759000
title: "Obsidian 插件：Ollama Prompts"
tags: ["自动化与AI", "第三方工具集成", "编辑工具", "obsidian插件"]
description: "右键选中一段文字，从你的提示词文件里挑一个，用本地的 Ollama 模型跑一下。改改或者整个换掉都行。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Ollama Prompts

> [!Note] 插件名片
> - 插件名称：Ollama Prompts
> - 插件作者：Soulbits
> - 插件说明：右键选中一段文字，从你的提示词文件里挑一个，用本地的 Ollama 模型跑一下。改改或者整个换掉都行。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['自动化与AI', '第三方工具集成', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/soulbits-vibe/Obsidian-Ollama-Prompts)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ollama-prompts)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/soulbits-vibe/Obsidian-Ollama-Prompts/master/README.md)



## 概述

Ollama Prompts 允许你在 Obsidian 中选中任意文本，通过右键菜单直接调用本地 Ollama 模型进行改写。它没有复杂的聊天界面或云端账号，而是将你的提示词（Prompt）作为普通的 Markdown 笔记存储在库中。你只需选中文字、选择对应的提示文件，插件便会运行模型并生成预览，让你可以修改或替换原文，实现了从选中文本到本地 AI 处理的最短路径。

典型场景包括快速优化文档片段或批量处理特定格式的内容。例如，你可以创建一个名为“学术润色”的笔记，里面写好要求保持原意但提升专业度的指令。当你在阅读论文时选中一段晦涩的描述，右键选择该提示，模型会立即给出更流畅的版本供你审阅。另一个例子是代码注释生成，你可以准备一个“解释代码逻辑”的提示文件，选中一段代码后快速获得自然语言解释，无需切换窗口或复制粘贴到网页端。

与市面上大多数依赖云端 API 或提供通用聊天框的插件不同，Ollama Prompts 完全基于本地运行，确保数据隐私。其最大特色在于“提示词即文件”的设计理念：你无需在复杂的设置界面中编写指令，而是直接编辑 Markdown 笔记来定义任务。这种分离使得提示词易于版本控制、分享和复用。此外，它支持在预览阶段对结果进行微调，你可以输入具体的修改要求（如“语气更正式”），模型会基于上下文再次生成，直到满意为止，这种迭代能力比一次性生成更灵活。

使用前需注意，该插件仅支持 Obsidian 桌面版，且必须在本机安装并运行 Ollama服务，同时拉取好对应的模型。它不适合需要实时联网搜索、处理超长文档或依赖特定云端大模型能力的用户。如果你希望数据完全留在本地，且对响应速度有较高要求，这是一个理想选择；但若你依赖云端模型的强大推理能力或需要移动端支持，则应考虑其他方案。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


