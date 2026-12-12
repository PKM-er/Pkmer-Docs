---
uid: 1796981861236000
title: "Obsidian 插件：Lektor"
tags: ["自动化与AI", "文字处理", "效率工具", "obsidian插件"]
description: "用大模型帮你回顾笔记，它只能看到你共享的内容：校对、标记难懂的句子、事实核查，每一处修改都按块逐一审批。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Lektor

> [!Note] 插件名片
> - 插件名称：Lektor
> - 插件作者：aneesh-mulye
> - 插件说明：用大模型帮你回顾笔记，它只能看到你共享的内容：校对、标记难懂的句子、事实核查，每一处修改都按块逐一审批。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/aneesh-mulye/obsidian-lektor)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?lektor)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/aneesh-mulye/obsidian-lektor/master/README.md)



## 概述

Lektor 是一款在 Obsidian 侧边栏提供 AI 辅助写作的插件，核心功能是基于语言模型对笔记进行校对、标记难懂语句及事实核查。它支持连接本地模型（如 Ollama）或已有的 Claude Code、Codex 订阅，无需额外购买 API 服务。插件严格遵循“最小权限”原则，模型仅能访问你明确添加为上下文的笔记、选区或文件，若需更多信息会主动询问，且所有修改建议均以差异对比形式呈现，必须经你逐块确认后才生效，确保笔记内容不被自动篡改。

典型场景包括日常写作润色与深度事实核查。例如，你可以将一篇长文作为上下文，让模型指出其中逻辑跳跃或表述晦涩的句子（Garden paths），并直接在笔记中高亮显示；或者在引用数据时，启用事实核查预设，模型会联网搜索并核对信息来源，对于非搜索来源的网页抓取，插件会先请求你的批准，防止误读无关内容。

相比同类插件，Lektor 的最大特色在于极致的隐私控制与安全的执行环境。它没有遥测或自动更新检查，所有网络请求均限于你配置的模型服务器和搜索提供商。若使用 Claude Code 或 Codex，插件会在系统临时目录创建隔离的空文件夹运行程序，禁用其文件读写和 Shell 工具，仅保留访问 Obsidian 笔记的专用接口，从技术层面杜绝了模型读取 Vault 外文件或执行恶意命令的风险。

使用前需注意，该插件仅支持桌面端 Obsidian，因为依赖本地安装的 CLI 工具。若你追求全自动批量修改笔记，或希望 AI 直接访问 Vault 内所有文件以进行全局重构，Lektor 的“逐块确认”机制可能显得繁琐。此外，使用 Claude Code 或 Codex 时，回复会消耗你现有订阅的额度；若使用本地模型，则需确保本地算力足以支撑流畅的对话体验。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


