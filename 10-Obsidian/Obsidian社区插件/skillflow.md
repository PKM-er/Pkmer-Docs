---
uid: 1796981885886000
title: "Obsidian 插件：SkillFlow"
tags: ["自动化与AI", "效率工具", "自定义命令", "obsidian插件"]
description: "在笔记上以一键菜单操作运行 LLM 驱动的 AI 技能——无需打开聊天窗口，即可实现提示词自动化和工作流快捷操作。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：SkillFlow

> [!Note] 插件名片
> - 插件名称：SkillFlow
> - 插件作者：lucas
> - 插件说明：在笔记上以一键菜单操作运行 LLM 驱动的 AI 技能——无需打开聊天窗口，即可实现提示词自动化和工作流快捷操作。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['自动化与AI', '效率工具', '自定义命令', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tcyeee/obsidian-skillflow)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?skillflow)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tcyeee/obsidian-skillflow/master/README.md)



## 概述

SkillFlow 将 AI 技能转化为 Obsidian 状态栏或侧边栏中的一键菜单项，彻底摒弃了传统的聊天窗口交互模式。它允许用户直接对当前笔记或选中的文本执行预设的 AI 任务，无需每次重新输入相同的提示词指令。通过这种设计，插件解决了 AI 聊天插件中重复输入指令的摩擦，以及纯模板插件缺乏执行与输出处理能力的痛点，让 AI 能力真正融入日常笔记工作流，实现即点即用的自动化操作。

典型使用场景包括日常写作辅助与元数据管理。例如，你可以创建“笔记纠错”技能，一键修正当前文档中的拼写、标点及语法错误；或者使用“标签整理”功能，让 AI 阅读笔记内容后自动建议标签，并与现有 Frontmatter 中的标签去重合并。此外，你也可以自定义如“将笔记翻译为英文”或“根据内容生成待办清单”等技能，点击后 AI 会基于当前上下文立即处理并返回结果，极大提升了重复性任务的效率。

相比同类插件，SkillFlow 的核心特色在于其“先预览后写入”的安全机制。任何涉及修改笔记内容的操作，都会以字符级高亮的差异对比形式展示，用户确认无误后才会真正保存，避免了 AI 误改重要内容。此外，它支持通过简单的自然语言描述快速生成新技能，并兼容 OpenAI、Anthropic、DeepSeek 及本地 Ollama 等多种模型提供商，提供了灵活的底层配置能力。

需要注意的是，该插件依赖外部 LLM API 或本地模型，使用前需在设置中配置相应的 API 密钥。它适合希望简化 AI 交互流程、注重数据安全与可控性的用户。然而，如果你需要复杂的实时对话式推理、多轮上下文交互，或者不介意每次手动输入提示词，那么传统的 AI 聊天插件可能更合适，SkillFlow 并非为替代实时对话场景而设计。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


