---
uid: 1796981844606006
title: "Obsidian 插件：Ask Your Notes"
tags: ["自动化与AI", "文字处理", "效率工具", "obsidian插件"]
description: "用你的笔记作为上下文，和任何兼容 OpenAI 的 LLM 聊天。支持 @ 提及笔记、流式回复、复制、插入和重新生成。- 此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Ask Your Notes

> [!Note] 插件名片
> - 插件名称：Ask Your Notes
> - 插件作者：haochen12
> - 插件说明：用你的笔记作为上下文，和任何兼容 OpenAI 的 LLM 聊天。支持 @ 提及笔记、流式回复、复制、插入和重新生成。- 此插件未经 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/haochen12/obsidian-ask-your-notes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ask-your-notes)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/haochen12/obsidian-ask-your-notes/master/README.md)



## 概述

Ask Your Notes 允许你在 Obsidian 侧边栏中，直接以笔记内容为上下文与任意 OpenAI 兼容的大语言模型对话。它不自动索引整个库，而是让你手动选择当前打开的笔记、选中的文本，或通过 `@` 符号引用其他笔记作为提问背景。回复支持 Markdown、表格、代码和数学公式渲染，你可以直接复制答案、将其插入到光标处，或重新生成最新回答。

典型场景包括快速梳理思路或提取信息。例如，你正在阅读一篇长文，选中其中晦涩的段落，让 AI 用通俗语言解释；或者在写作时，引用三篇相关笔记，让 AI 对比不同观点并生成一份结构化的大纲。你只需在输入框上方确认附带的参考笔记，发送问题即可，无需离开编辑器窗口。

相比其他聊天插件，它的特色在于对上下文来源的精细控制。你可以明确指定哪些笔记参与对话，避免无关信息干扰；同时，它提供“替换笔记”功能，能将 AI 生成的完整内容直接覆盖当前活动笔记（支持撤销），极大地提升了从“提问”到“产出”的效率。此外，插件界面完全遵循 Obsidian 的主题风格，并支持中英文界面，视觉体验统一。

使用前需注意，你需要自行配置 API 密钥和模型端点，且每次请求都会将笔记内容发送至你指定的服务器，请确保信任该服务。该插件不适合需要自动搜索全库、建立长期记忆或处理超长文档（单笔记默认截断 3 万字符）的场景。若你的需求是全自动的知识库问答，而非基于明确引用的交互式对话，此插件可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


