---
uid: 1796981850405000
title: "Obsidian 插件：Dictate Bar"
tags: ["文字处理", "界面优化", "效率工具", "obsidian插件"]
description: "将 Dictate Bar 的听写内容渲染为带易读时间戳和原生 Markdown 格式的文本。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Dictate Bar

> [!Note] 插件名片
> - 插件名称：Dictate Bar
> - 插件作者：Brave New Design
> - 插件说明：将 Dictate Bar 的听写内容渲染为带易读时间戳和原生 Markdown 格式的文本。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文字处理', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bravenewdesign/DictateBar-Obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?dictatebar)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bravenewdesign/DictateBar-Obsidian/master/README.md)



## 概述

Dictate Bar 插件专为使用 Dictate Bar 语音输入工具的用户设计，旨在解决 Obsidian 中原始时间戳难以阅读的问题。它不改变笔记的 Markdown 源码，而是在阅读视图中将 Dictate Bar 插入的 ISO 格式时间戳渲染为符合你系统语言习惯的粗体日期和时间。同时，插件会保留原有的 Markdown 格式，如加粗、链接和任务列表，确保你在回顾语音记录时，既能看清内容，又能直观地把握时间脉络。

想象一下，你在会议中通过 Dictate Bar 快速记录要点，笔记里充满了类似 `[2026-09-13T19:30:00-04:00]` 的机器时间。启用该插件后，在阅读视图中，这些条目会显示为 **10/21/2026 9:31 AM** 这样友好的格式，并自动适配你的时区。如果你将语音记录粘贴在 `dictatebar` 代码块中，插件也能正确渲染其中的时间戳和格式，让你无需手动整理即可直接阅读。

与普通的 Markdown 渲染不同，该插件具备智能识别能力，仅在 Dictate Bar 管理的区域或专用代码块内生效，避免干扰笔记中的其他普通文本。它支持自定义显示设置，你可以独立控制开始和结束分隔线的显隐，并自由选择12 小时或 24 小时制、系统语言或 ISO 日期格式。此外，插件能兼容旧版的时间格式，并将悬停提示指向原始时间戳，兼顾了美观性与数据准确性。

需要注意的是，该插件目前仅在桌面端 Obsidian 1.15.1 及以上版本支持，且阅读视图主要在 macOS 上经过验证，Windows、Linux 及移动端尚未完全测试。它不负责语音捕获或网络请求，仅负责本地渲染。如果你不使用 Dictate Bar 工具，或者主要依赖 Live Preview 和 PDF 导出功能，该插件可能无法提供预期的完整体验，因为部分样式在这些视图下尚待验证。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


