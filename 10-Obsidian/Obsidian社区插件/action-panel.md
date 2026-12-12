---
uid: 1796981843476002
title: "Obsidian 插件：Action Panel"
tags: ["自定义命令", "效率工具", "界面优化", "obsidian插件"]
description: "为当前笔记配置自定义操作。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Action Panel

> [!Note] 插件名片
> - 插件名称：Action Panel
> - 插件作者：Aleksandr L 
> - 插件说明：为当前笔记配置自定义操作。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自定义命令', '效率工具', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/alexanderleo0/obsidian-action-panel)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?action-panel)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/alexanderleo0/obsidian-action-panel/master/README.md)



## 概述

Action Panel 允许用户在 Obsidian 中针对当前打开的 Markdown 笔记执行可配置的 Codex 操作。其核心功能是通过本地 Codex CLI 处理笔记内容，例如“摘要”动作会在原笔记旁生成一个新的 Markdown 文件，并在面板中提供直达链接。该插件界面为俄语，旨在将 AI 生成能力直接集成到笔记工作流中，实现从原始内容到结构化输出的快速转换。

典型场景包括处理会议记录或长文草稿。例如，打开一份名为“计划”的会议笔记后，点击“摘要”按钮，插件会在同一目录下创建“摘要 — 计划”文件，用户可直接通过面板链接查看生成的精简版本。这种工作流适合需要快速提炼信息、生成衍生文档或进行内容重组的用户，无需手动复制粘贴文本至外部 AI 工具。

相比通用 AI 插件，Action Panel 的特色在于其隔离性与安全性。它在 Vault 外部使用独立的 Codex 配置文件，避免干扰常规 Codex 会话。此外，插件在生成前会获取笔记的最新未保存编辑，确保处理的是最新内容。若发生文件名冲突，系统会自动添加数字后缀以避免覆盖，并在出错时提供基于已获取文本的重新保存选项，增强了操作的稳定性。

使用前需注意，该插件依赖桌面版 Obsidian 1.12.7 及以上版本，且必须单独安装 Codex CLI 并拥有支持 Codex 的 ChatGPT 账户。由于生成过程涉及向 OpenAI 发送笔记全文，用户需关注数据隐私及潜在的 API 费用。该插件不适合移动端用户，也不适用于不需要本地 CLI 环境或希望完全离线运行 AI 功能的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


