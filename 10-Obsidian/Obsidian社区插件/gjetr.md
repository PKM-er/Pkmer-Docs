---
uid: 1796981853545000
title: "Obsidian 插件：Gjetr"
tags: ["自动化与AI", "第三方工具集成", "编程与脚本", "obsidian插件"]
description: "使用 herdr 或 herdr-core，在本地或远程于你的仓库中运行持久化代理。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Gjetr

> [!Note] 插件名片
> - 插件名称：Gjetr
> - 插件作者：Lasse Jellum
> - 插件说明：使用 herdr 或 herdr-core，在本地或远程于你的仓库中运行持久化代理。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['自动化与AI', '第三方工具集成', '编程与脚本', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nytafar/obsidian-herdr)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?gjetr)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nytafar/obsidian-herdr/master/README.md)



## 概述

Gjetr 将 Obsidian 变身为一个智能体工作区，让你能在本地或远程直接运行持久化的 AI 代理。它不接管代理的运行环境，而是通过 herdr 或 herdr-core 框架，利用你已有的 CLI 工具和配置来执行任务。最核心的功能是将代理的实时终端或原生 Markdown 视图嵌入到笔记旁边，使 AI 能够直接读取、修改你的笔记内容，并在 Obsidian 关闭后继续后台运行，确保知识工作的连续性。

想象一下，你正在撰写一篇关于植物药用的笔记，旁边开启一个 Claude Code 代理的会话。你可以直接在笔记旁查看代理对每种植物用途的校验结果，并通过原生视图中的卡片回答代理提出的权限请求或计划确认。另一个场景是，当你外出时，可以通过手机上的 Obsidian 查看正在运行的代理状态，阅读它生成的草稿，甚至发送新的提示词，实现跨设备的无缝协作。

相比同类插件，Gjetr 的最大特色在于其“原生视图”能力。对于 Claude Code 和 Codex，它不再只是显示枯燥的终端日志，而是将会话渲染为带有双链、提示框和主题样式的 Obsidian Markdown，让 AI 的输出与你的笔记风格完全融合。此外，它支持语音输入与朗读，并具备强大的移动端支持，允许你在手机或平板上通过中继连接远程代理，查看状态、回答提问或发送指令，这在同类工具中较为罕见。

需要注意的是，Gjetr 依赖 herdr 或 herdr-core 等外部运行时环境，且原生视图目前主要适配 Claude Code 和 Codex，其他代理工具仅支持终端模式。它不适合那些希望完全离线、无需配置外部 CLI 工具，或仅需要简单问答而不涉及复杂文件操作的用户。如果你追求极致的开箱即用体验，或者对移动端远程连接的安全性有较高顾虑，可能需要重新评估其适用性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


