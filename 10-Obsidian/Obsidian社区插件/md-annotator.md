---
uid: 1796981865036000
title: "Obsidian 插件：MD Annotator"
tags: ["编辑工具", "自动化与AI", "文字处理", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：MD Annotator

> [!Note] 插件名片
> - 插件名称：MD Annotator
> - 插件作者：PM九筒
> - 插件说明：
> - 插件分类：['编辑工具', '自动化与AI', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/aipmwx/obsidian-md-annotator)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?md-annotator)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/aipmwx/obsidian-md-annotator/master/README.md)



## 概述

MD Annotator 旨在解决人工修改 AI 初稿时，通过对话框描述修改位置效率低且易出错的问题。它允许用户在 Markdown 文档中直接选中文字并添加批注，这些意见会以标准的 CriticMarkup 格式写入文件。这种设计让 AI 能精准识别每条意见对应的原文，从而大幅降低人机协作中的沟通成本，实现从“人描述、AI 猜”到“人批注、AI 执行”的转变。

典型场景如审阅 AI 生成的长文初稿。你可以通读全文，对觉得口语化的句子或结构不当的段落直接添加批注，例如“此处补充数据”或“这两段重写”。批注完成后，将整篇文档交给 AI 工具，它便能逐条落实修改并清理标记。这种方式避免了在聊天窗口中反复描述“第三段第二句”的繁琐，让修改过程像审阅同事文档一样直观高效。

相比同类插件，MD Annotator 的核心特色在于其基于标准 CriticMarkup 语法，不绑定任何特定 AI 工具。无论是本地运行的 Cursor、Claude Code，还是网页版的 ChatGPT，只要读取文件内容，都能理解批注。此外，它提供了类似在线文档的右侧卡片栏视图，支持双向联动高亮和跨段落批注，既保证了批注的可视化体验，又确保了数据以纯文本形式跟随文件同步，不会丢失。

需要注意的是，添加和编辑批注必须在“实时预览”模式下进行，阅读模式下仅支持查看。另外，选区若包含代码块、表格或公式，则无法跨这些元素添加批注，以防破坏 Markdown 结构。该插件目前主要面向桌面端设计，手机端尚未专门适配。如果你不需要与 AI 协作改稿，或者习惯直接在文档内重写而非依赖 AI 执行修改，这个插件可能并非必需。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


