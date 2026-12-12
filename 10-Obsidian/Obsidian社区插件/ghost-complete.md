---
uid: 1796981853274000
title: "Obsidian 插件：Ghost Complete"
tags: ["自动化与AI", "编辑工具", "效率工具", "obsidian插件"]
description: "用行内 AI 建议补全你的想法。在桌面端按 Tab 键，或在移动端点击对勾，即可接受下一个词。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Ghost Complete

> [!Note] 插件名片
> - 插件名称：Ghost Complete
> - 插件作者：James Hicks
> - 插件说明：用行内 AI 建议补全你的想法。在桌面端按 Tab 键，或在移动端点击对勾，即可接受下一个词。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/carradine-io/ghost-complete)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ghost-complete)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/carradine-io/ghost-complete/master/README.md)



## 概述

Ghost Complete 是一款为 Obsidian 提供行内 AI 续写建议的插件，其核心机制类似 VS Code 中的 GitHub Copilot。它在 Markdown 编辑器中实时生成灰色的“幽灵文本”，预测你接下来可能输入的内容。你只需按下 Tab 键即可接受整行建议，或使用右方向键逐词接受，按 Esc 键则可直接忽略。该功能默认开启，旨在通过智能补全减少打字负担，让写作流程更加连贯。

典型使用场景包括撰写长篇文档或代码笔记时。例如，当你输入一段复杂的逻辑描述或代码片段后停顿片刻，插件会在光标处显示灰色的续写内容，你可以快速按 Tab 确认，无需重新构思完整句子。在移动端，你可以将“接受建议”按钮添加到工具栏，在键盘上方轻点对勾即可插入建议，特别适合在手机上快速记录灵感或完成简短回复。

相比其他 AI 插件，Ghost Complete 的特色在于其轻量级的上下文处理与隐私保护机制。它仅发送光标前后有限窗口的文本（默认前 2000 字符、后 400 字符），并支持通过“排除文件夹”功能屏蔽敏感笔记，避免私密内容被发送至云端。此外，它支持 OpenRouter 和 Groq 两种提供商，允许用户灵活切换模型，且插件本身不收集任何遥测数据，仅在内存中缓存近期建议以提升响应速度。

使用前需注意，该插件依赖网络连接，且需要配置有效的 API 密钥才能工作。如果网络请求已发出但用户继续输入，旧请求仍可能完成并产生费用，因此建议在使用时保持专注。它不适合对隐私极度敏感、完全依赖离线环境或需要生成整篇长文而非局部续写的用户。对于希望完全掌控 AI 交互节奏、不想要自动弹窗干扰的用户，建议关闭自动补全功能，仅保留手动触发命令。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


