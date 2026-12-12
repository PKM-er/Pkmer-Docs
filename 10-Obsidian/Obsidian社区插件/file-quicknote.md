---
uid: 1796981852281005
title: "Obsidian 插件：File2QuickNote"
tags: ["文件管理", "效率工具", "编辑工具", "obsidian插件"]
description: "在任意文件旁创建同名 Markdown 快捷笔记 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：File2QuickNote

> [!Note] 插件名片
> - 插件名称：File2QuickNote
> - 插件作者：debrwejo17
> - 插件说明：在任意文件旁创建同名 Markdown 快捷笔记 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '效率工具', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/debrwejo17/File2QuickNote)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?file-quicknote)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/debrwejo17/File2QuickNote/master/README.md)



## 概述

File2QuickNote 是一款专为非 Markdown 文件设计的快速笔记生成工具。它的核心功能是在任意非文本文件（如 PDF、图片等）旁创建一个同名 Markdown 笔记，并在笔记中自动插入指向源文件的链接。该插件严格遵循“不覆盖”原则，若同名笔记已存在，它会直接打开现有文件而非重新创建，确保你的笔记内容安全无损。

想象你正在整理课程资料，面对 `Lectures/Databases/Relational Databases.pdf` 这样的文件，只需右键选择“Create QuickNote”，插件会立即在同级目录生成对应的 `.md` 文件。或者，当你在主工作区聚焦于某个视频文件时，通过命令面板运行“Open QuickNote for active file”，即可快速调出或创建配套笔记，实现资料与笔记的即时关联。

相比其他同类插件，File2QuickNote 在文件命名兼容性上表现优异，能完美处理无扩展名文件、嵌套文件夹以及包含空格、变音符号或标点符号的复杂文件名。此外，它具备智能的面板布局逻辑，能根据当前 Obsidian 的窗口分割状态，智能选择最合适的右侧或相邻面板打开笔记，避免干扰你当前的阅读布局，且绝不会错误地替换已占用的标签页。

使用前需注意，该插件仅对非 Markdown 文件生效，且不会修改源文件本身。它不适合那些需要批量重命名文件、自动提取 PDF 文本内容或希望笔记直接嵌入源文件预览的场景。如果你追求的是纯粹的“文件-笔记”一对一映射与快速访问，而非复杂的文档处理，那么这款轻量级插件是一个可靠的选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


