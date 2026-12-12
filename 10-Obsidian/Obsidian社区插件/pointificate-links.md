---
uid: 1796981878724000
title: "Obsidian 插件：Pointificate Links"
tags: ["模板与链接处理", "文字处理", "编辑工具", "obsidian插件"]
description: "解码 URL 编码的 Markdown 链接，并用尖括号包裹起来。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Pointificate Links

> [!Note] 插件名片
> - 插件名称：Pointificate Links
> - 插件作者：Eran Meir
> - 插件说明：解码 URL 编码的 Markdown 链接，并用尖括号包裹起来。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['模板与链接处理', '文字处理', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/eranmeir/obsidian-pointificate-links)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pointificate-links)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/eranmeir/obsidian-pointificate-links/master/README.md)



## 概述

Pointificate Links 旨在解决 Obsidian 在关闭 Wikilink 功能时，将 Markdown 链接中的空格编码为 `%20` 导致可读性差的问题。该插件的核心功能是自动解码这些 URL 编码字符，并将链接目标包裹在尖括号 `< >` 中。这种格式不仅符合 CommonMark 规范，更让包含空格的笔记文件名在源码视图中清晰易读，无需手动反复修改。

典型使用场景包括日常笔记编辑与整理。例如，当你通过自动补全或粘贴插入指向“我的 笔记.md”的链接时，插件会立即将其转换为 `[我的 笔记](<我的 笔记.md>)`，避免你看到 `[我的 笔记](我的%20笔记.md)` 这样难以辨认的代码。此外，对于已经存在大量编码链接的旧笔记，你可以运行手动命令，一键清理当前文档中所有的编码链接，提升阅读体验。

相比其他仅做文本替换的插件，Pointificate Links 的自动转换机制深度集成在编辑器的输入流程中。无论是链接自动补全、粘贴还是拖拽文件，转换都会即时发生，且作为同一步撤销操作的一部分，光标位置保持不变，操作流畅自然。插件仅在本地运行，不发送任何网络请求，也不收集遥测数据，完全尊重用户隐私，仅处理当前打开的笔记内容。

需要注意的是，该插件仅自动处理在编辑器内进行的修改。如果你通过 Obsidian 的文件系统功能重命名或移动文件，Obsidian 直接在磁盘上更新其他笔记中的链接，这些变更不会经过编辑器，因此插件无法自动修复，需手动运行命令处理。此外，若链接目标包含无法安全解码的字符（如换行符或尖括号），插件会跳过以避免破坏格式。它不适合需要处理外部 URL 编码或复杂脚本逻辑的场景，仅专注于优化本地 Markdown 链接的可读性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


