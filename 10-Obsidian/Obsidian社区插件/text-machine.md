---
uid: 1796981888098000
title: "Obsidian 插件：TextMachine"
tags: ["第三方工具集成", "效率工具", "文字处理", "obsidian插件"]
description: "连接 Gmail 并选择 TextMachine 的源标签。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：TextMachine

> [!Note] 插件名片
> - 插件名称：TextMachine
> - 插件作者：Thierry Crouzet
> - 插件说明：连接 Gmail 并选择 TextMachine 的源标签。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '效率工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tcrouzet/textmachine)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?text-machine)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tcrouzet/textmachine/master/README.md)



## 概述

TextMachine 旨在解决信息碎片化问题，将 Gmail中的 Google Alerts、Scholar 等来源整合，自动抓取文章并生成带引用的新闻简报。插件利用 AI 撰写正文、翻译标题并生成原创插图，最终在 Obsidian 中输出一篇结构完整的 Markdown 笔记。对于无法访问的内容，它会单独归入“En bref”栏目，确保简报既丰富又整洁。

典型场景如每周制作行业简报：你无需手动复制粘贴，只需让插件读取 Gmail 中标记为特定标签的未读邮件及 RSS 订阅源。它会自动去重、提取全文，并由 AI 按照预设风格（如 AI、写作或出版业）进行编辑。例如，插件能将分散的链接转化为一篇约 1500 字符的综述，包含引用和插图，你只需在发布前稍作润色。

相比同类工具，TextMachine 的独特之处在于其“本地化”与“可控性”。生成的简报完全保留在你的 Vault 中，而非直接发送。它提供高度可定制的 Prompt 系统，允许你修改选择、写作和修订阶段的指令。此外，插件内置法语排版修正功能，自动处理引号、空格等细节，无需额外安装其他插件，且通过历史记录避免重复报道相同主题。

使用前需注意，该插件依赖 Gmail 标签过滤机制，需配置 OAuth 客户端文件才能连接。它不适合需要实时推送或完全自动化发送的场景，因为最终产物是静态笔记，需人工复核。若你的信息源不经过 Gmail 或不需要 AI 辅助写作，此插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


