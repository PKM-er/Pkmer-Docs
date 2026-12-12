---
uid: 1796981891537001
title: "Obsidian 插件：Treelights"
tags: ["样式与美化", "编程与脚本", "界面优化", "obsidian插件"]
description: "用 Tree-sitter 精准高亮代码块，支持主题、颜色预览和安全警告。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Treelights

> [!Note] 插件名片
> - 插件名称：Treelights
> - 插件作者：james-s-pearson
> - 插件说明：用 Tree-sitter 精准高亮代码块，支持主题、颜色预览和安全警告。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['样式与美化', '编程与脚本', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/james-s-pearson/treelights)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?treelights)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/james-s-pearson/treelights/master/README.md)



## 概述

Treelights 利用 Tree-sitter 解析库为 Obsidian 中的代码块提供高精度的语法高亮，支持 Bash、Python、SQL 等 31 种语言。它不仅能在 Live Preview 和阅读视图中准确渲染代码，还能识别嵌套结构，如 Lua 中的 Vim 命令或注释中的正则表达式。此外，插件内置了多种代码主题，允许用户跟随 Obsidian 主题，或选择 Tokyo Night、Catppuccin 等预设风格，甚至支持导入自定义的 Helix 主题文件，让笔记中的代码片段在视觉上更加清晰美观。

在日常写作中，当你记录系统日志或编写脚本时，Treelights 能自动识别并高亮其中的 IP 地址、文件路径、CVE 编号等安全敏感信息，并以醒目的徽章形式展示。例如，在粘贴一段包含 API 密钥的配置代码后，插件会立即用危险条纹标记出潜在的泄露密钥，提醒你分享前删除敏感数据。这种即时反馈机制特别适用于技术文档整理、安全审计笔记或日常开发记录，帮助你在写作过程中直观地掌握代码内容与安全风险。

相比仅关注美观的代码高亮插件，Treelights 的核心特色在于其集成的安全检测能力。它能识别零宽字符、文本方向控制符等隐藏字符，防止“特洛伊木马”式攻击，并解码用于向 AI 工具隐藏指令的文本。同时，插件支持在颜色代码（如 `#fff` 或 `hsl()`）上直接显示对应色块，方便设计类笔记的校对。这种将语法解析与安全审计结合的设计，使其在技术笔记场景中具有独特的实用价值。

需要注意的是，该插件目前仅支持桌面端（macOS、Windows、Linux），手机和平板用户暂时无法使用。由于内置了所有语法规则，插件文件体积约为 4 MB，且部分较新或冷门的语法（如 KQL）可能因规则更新滞后而存在高亮偏差。如果你主要在手机端使用 Obsidian，或对代码高亮没有安全检测需求，仅追求轻量级体验，那么 Treelights 可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


