---
uid: 1796981878996009
title: "Obsidian 插件：Print Section"
tags: ["图片与PDF", "效率工具", "文字处理", "obsidian插件"]
description: "只打印笔记的一部分——选中的内容，或光标所在的章节——通过系统打印对话框输出为纸质版或 PDF，渲染效果与阅读视图一致，并包含页码。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Print Section

> [!Note] 插件名片
> - 插件名称：Print Section
> - 插件作者：Charette-AI-Group
> - 插件说明：只打印笔记的一部分——选中的内容，或光标所在的章节——通过系统打印对话框输出为纸质版或 PDF，渲染效果与阅读视图一致，并包含页码。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图片与PDF', '效率工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/charette-ai-group/print-section)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?print-section)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/charette-ai-group/print-section/master/README.md)



## 概述

Print Section 解决了 Obsidian 原生仅能导出整篇笔记为 PDF 的局限，允许用户直接打印选中的文本或光标所在的章节。它通过系统打印对话框，将内容以阅读视图的样式渲染出来，支持保存为 PDF 或直接发送至打印机，并自动添加页码和页眉。

典型场景包括需要提交部分文档时，例如只打印笔记中的“预算”章节，或选中某段代码和表格进行分享。在编辑模式下，右键菜单会明确显示即将打印的内容，如“打印章节‘Budget 2026’”，避免了手动复制粘贴到 Word 再调整的繁琐过程。此外，通过命令面板或侧边栏图标，你可以快速触发打印，无需离开当前编辑状态。

相比其他导出工具，该插件具备智能修复片段渲染的能力。如果选中的内容位于表格、代码块或 Callout 中间，它会自动补全表头、保留代码语言标识或 Callout 标题，确保打印结果与屏幕所见一致。同时，它强制使用浅色主题打印以节省墨水，并优化了分页逻辑，确保标题不孤行、表格和代码块不被跨页截断，且支持自定义页边距和页码格式。

需要注意的是，该插件仅支持桌面端，移动端无法使用。打印过程依赖操作系统的原生打印对话框，在对话框打开期间 Obsidian 主界面会暂时无响应，若未看到对话框请检查是否被其他窗口遮挡。如果你需要的是将笔记转换为 HTML 文件、同步到云端或进行复杂的排版设计，此插件并不适用，它专注于将 Markdown 片段快速、整洁地输出为纸质文档或标准 PDF。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


