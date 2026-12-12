---
uid: 1796981886590000
title: "Obsidian 插件：Study Cards"
tags: ["学习与教育", "效率工具", "obsidian插件"]
description: "把 Markdown 笔记变成闪卡，自测一下，重做错题，还能用间隔重复来复习。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Study Cards

> [!Note] 插件名片
> - 插件名称：Study Cards
> - 插件作者：verf1x
> - 插件说明：把 Markdown 笔记变成闪卡，自测一下，重做错题，还能用间隔重复来复习。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['学习与教育', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/verf1x/obsidian-study-cards)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?study-cards)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/verf1x/obsidian-study-cards/master/README.md)



## 概述

Study Cards 将你的 Markdown 笔记转化为结构化的学习卡片，并自动将其组织成独立的学习单元。它支持从整篇笔记或特定标题层级提取内容，在连接笔记前提供完整的 Markdown 预览功能，让你能确认表格、代码块等复杂格式是否正确解析。核心流程包括连接笔记、开始练习、查看结果及重试错题，形成完整的自我测试闭环。

典型场景如备考或复习技术文档。例如，你可以将一篇包含 HTTP 协议定义的长笔记连接为学习区，插件会将其拆分为若干卡片；在 Android 设备上，你可以先进行自由检查，通过空格键显示参考答案，再根据记忆准确度进行评分。对于答错的题目，系统会提供重试选项，帮助你针对性地巩固薄弱环节，直到完全掌握。

相比其他闪卡插件，Study Cards 的特色在于对 Markdown 复杂内容的原生支持及灵活的来源管理。它允许通过笔记属性 `qcards_source: true` 自动将新笔记加入现有文件夹来源，无需手动重新连接。此外，插件提供列表、表格和答案预览三种目录视图，并支持基于 UUID 的进度追踪，确保笔记移动后学习记录不丢失。其数据存储在 Vault 内的 JSON 文件中，便于通过 Obsidian Sync 同步或手动导出快照备份。

使用前需注意，该插件目前未经过 Obsidian 官方团队的人工审查，且 macOS 和 iOS 平台的兼容性尚未得到验证，主要建议在 Windows、Linux 和 Android 上使用。它不适合需要高度自动化间隔重复算法（如 Anki 级别）的用户，因为当前的复习策略主要依赖手动评分和重试机制。此外，若笔记路径发生变动，需使用“重连”功能更新来源路径，否则卡片进度可能无法正确关联。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


