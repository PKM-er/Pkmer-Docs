---
uid: 1796981859484000
title: "Obsidian 插件：Kiln Claude"
tags: ["自动化与AI", "文字处理", "第三方工具集成", "obsidian插件"]
description: "用你自己的 Anthropic API 密钥，和 Claude 聊聊你正在写的笔记，改写选中的内容，或者接着往下写。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Kiln Claude

> [!Note] 插件名片
> - 插件名称：Kiln Claude
> - 插件作者：Rathnam
> - 插件说明：用你自己的 Anthropic API 密钥，和 Claude 聊聊你正在写的笔记，改写选中的内容，或者接着往下写。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '文字处理', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/rathnams089/kiln-claude)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?kiln-claude)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/rathnams089/kiln-claude/master/README.md)



## 概述

Kiln Claude 将 Claude 模型集成到 Obsidian 侧边栏，让你能直接针对当前笔记进行对话、改写选中文本或续写内容。它支持将当前打开的笔记作为上下文发送给模型，你可以通过点击笔记标签来开启或关闭这一功能。此外，插件提供了“改善选区”和“在光标处续写”两个核心命令，前者能直接在编辑器中重写你选中的文字，后者则会将生成的新文本流式插入到光标位置，极大地简化了写作过程中的修改与扩展工作。

想象一下，当你正在撰写一篇长文时，选中一段逻辑略显混乱的段落，运行“改善选区”命令，Claude 会立即优化其表达；或者当你写到一半思路中断，只需执行“续写”命令，模型就会顺着你的语境继续生成后续内容。对于对话产生的回复，你可以选择复制、插入到光标处，甚至直接将其保存为新的独立笔记，方便整理灵感。

相比其他通用的 AI 插件，Kiln Claude 允许你在设置中自由切换 Claude Opus 5.5、Sonnet 5.5 或 Haiku 5.5 模型，并调整努力程度，以平衡响应速度与生成质量。如果你同时安装了 Kiln History 插件，Kiln Claude 会在每次修改笔记前自动创建快照，确保所有由 AI 进行的编辑都是可逆的，这为内容安全提供了一层额外的保障，让你能更放心地让 AI 参与内容创作。

需要注意的是，使用此插件必须拥有 Anthropic API 账户，且费用直接计入该账户，claude.ai 的订阅服务并不包含 API 调用额度。插件仅在发送消息或执行命令时向 api.anthropic.com 发送请求，包含你的消息及可选的笔记内容，无其他遥测数据。如果你不希望将笔记内容发送至外部 API，或者对 API 计费模式敏感，这款插件可能不适合你。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


