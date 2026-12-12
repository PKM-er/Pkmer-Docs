---
uid: 1796981846263004
title: "Obsidian 插件：Callout Tools"
tags: ["模板与链接处理", "编辑工具", "移动端优化", "obsidian插件"]
description: "Callout 模板与复制按钮：通过快捷键插入预设的 Callout 或 Admonition（支持类型、自定义标题、可折叠），并包裹选中文本；将嵌套 Callout 的内容复制到剪贴板。支持移动端。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Callout Tools

> [!Note] 插件名片
> - 插件名称：Callout Tools
> - 插件作者：yujia
> - 插件说明：Callout 模板与复制按钮：通过快捷键插入预设的 Callout 或 Admonition（支持类型、自定义标题、可折叠），并包裹选中文本；将嵌套 Callout 的内容复制到剪贴板。支持移动端。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['模板与链接处理', '编辑工具', '移动端优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/rainajia716/obsidian-callout-tools)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?custom-callout)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/rainajia716/obsidian-callout-tools/master/README.md)



## 概述

Callout Tools 旨在简化 Obsidian 中 Callout 的创建与内容提取流程。它提供了一套预设模板系统，允许用户通过快捷键或命令面板快速插入特定类型、标题及折叠状态的 Callout，无需手动输入繁琐的 Markdown 语法。同时，它在 Callout 标题栏增加了一键复制功能，能精准提取内部纯文本内容，自动去除 `>` 和 `[!type]` 等标记，确保复制出的文字干净整洁，可直接用于其他场景。

典型场景包括：当你需要频繁插入“摘录”或“AI 提示词”时，只需绑定快捷键，即可一键生成预设好的折叠或展开式 Callout；若选中了一段文字，插件还能自动将其包裹进 Callout 中。另一个常见需求是将存储在 Callout 中的提示词复制到聊天软件中，此时点击标题栏的复制按钮，即可得到不含任何 Markdown 符号的纯文本，避免了手动删除符号的麻烦。

相比同类插件，该工具在细节处理上更为严谨。插入模板时会自动在 Callout 上下添加空行，防止其与上下文的引用块或段落意外合并。复制功能基于源文件行号读取，因此在长文档中也能准确定位，且支持嵌套 Callout 的提取。在移动端，由于没有悬停效果，复制按钮会常显但颜色较淡，确保触屏操作的便利性。此外，在实时预览模式下，它智能隐藏了 Obsidian 原生的编辑按钮，避免界面拥挤。

使用前需注意，该插件主要服务于 Callout 的标准化插入与内容导出，并不涉及复杂的样式自定义或高级排版功能。如果你需要频繁修改 Callout 的视觉样式，或依赖非标准 Markdown 结构，此插件可能无法满足需求。另外，虽然它支持中英文界面并跟随系统语言，但模板管理需在设置面板中完成，初次使用建议根据高频需求配置好默认模板，以提升日常效率。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


