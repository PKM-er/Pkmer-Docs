---
uid: 1796981869015000
title: "Obsidian 插件：Multi-Note PDF Printer"
tags: ["图片与PDF", "文件管理", "效率工具", "obsidian插件"]
description: "将笔记或整个文件夹打印成单个 PDF，支持文本选择，还可以选择让每篇笔记从新的一页开始。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Multi-Note PDF Printer

> [!Note] 插件名片
> - 插件名称：Multi-Note PDF Printer
> - 插件作者：p2kkx
> - 插件说明：将笔记或整个文件夹打印成单个 PDF，支持文本选择，还可以选择让每篇笔记从新的一页开始。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图片与PDF', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/p2kkx/obsidian-android-pdf-printer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?multi-note-pdf-printer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/p2kkx/obsidian-android-pdf-printer/master/README.md)



## 概述

Multi-Note PDF Printer 旨在解决 Obsidian 移动端无法直接生成高质量 PDF 的痛点，其核心功能是将单篇笔记或整个文件夹的内容合并导出为一份可选择的文本 PDF。该插件特别针对 Android 设备优化，无需依赖 Electron 或 Node 环境即可运行，支持通过长按文件资源管理器中的条目或命令面板快速触发打印操作，极大地简化了从数字笔记到正式文档的转换流程。

典型使用场景包括整理个人知识库或分享工作文档。例如，当你完成一个项目的多篇笔记后，可以直接将该文件夹导出为一份结构清晰的 PDF，方便发送给同事或归档；或者在移动设备上临时需要打印当前正在编辑的笔记时，无需连接电脑，直接通过插件即可生成文件。此外，插件允许在打印前手动调整文件夹内笔记的顺序，确保最终 PDF 的逻辑连贯性。

相比其他导出工具，该插件生成的 PDF 始终为浅色模式，不受 Obsidian 深色主题影响，且文本完全支持选中复制，便于后续编辑。它完美支持标题、表格、代码块、Callouts 等常见 Markdown 元素，但会忽略 Frontmatter 和文件名。值得注意的是，该插件不支持 Dataview、Mermaid 图表以及嵌入的音视频或 Canvas 内容，这些元素在导出时会被自动跳过。

在使用前需注意，该插件主要服务于 Android 移动端用户，若你的笔记大量依赖 Dataview 动态查询或复杂的 Mermaid 流程图，导出效果可能不完整。此外，PDF 文件会直接保存在 Vault 内对应笔记或文件夹旁，并自动调起系统分享面板。如果你需要导出包含动态数据或复杂视觉图表的完整笔记，或者主要使用桌面端且已有成熟的打印方案，此插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


