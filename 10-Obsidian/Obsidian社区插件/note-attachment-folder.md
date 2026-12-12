---
uid: 1796981870981002
title: "Obsidian 插件：Note Attachment Folder"
tags: ["文件管理", "模板与链接处理", "效率工具", "obsidian插件"]
description: "将笔记附件整理到同名文件夹中，并在笔记重命名、移动或删除时同步更新文件夹及链接。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Note Attachment Folder

> [!Note] 插件名片
> - 插件名称：Note Attachment Folder
> - 插件作者：CharlesChou
> - 插件说明：将笔记附件整理到同名文件夹中，并在笔记重命名、移动或删除时同步更新文件夹及链接。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/charleschoux/note-attachment-folder)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?note-attachment-folder)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/charleschoux/note-attachment-folder/master/README.md)



## 概述

Note Attachment Folder 旨在解决 Obsidian 默认附件存储方式导致的目录混乱问题。它通过拦截粘贴或拖入的文件，自动将附件存入与笔记同名的专属文件夹。该插件提供三种可配置的文件夹模式，支持将附件集中存放在根目录、笔记同级目录或带后缀的目录中，确保每个笔记的媒体文件独立且整洁，不再与其他笔记的资源混杂在一起。

典型场景如撰写技术文档时，你粘贴的多张架构图会自动归入该笔记对应的文件夹，而非散落在根目录。当后续调整笔记结构，例如将“项目A”重命名为“项目B”或移动至其他目录时，插件会自动同步重命名或移动其附件文件夹，并静默更新所有 Markdown 和 Canvas 文件中的引用链接，无需手动修复断链。

相比仅能静态存储附件的默认设置，该插件的核心优势在于全生命周期的自动同步。它不仅处理新附件，还能通过历史归档功能整理旧笔记中散落的文件。此外，它具备智能保护机制，在删除笔记时仅清理未被其他笔记共享的附件，避免误删共用资源；在重命名时也能识别文件夹笔记模式，防止误改同名文件夹，确保操作安全。

使用前需注意，该插件主要面向希望实现“一笔记一文件夹”结构的用户。如果你偏好将所有附件统一存放在单一的 `assets` 文件夹中，或者不需要自动同步链接功能，此插件可能并非必需。此外，虽然它支持多语言界面且无网络请求，但批量整理历史附件时建议先备份库，以防因共享附件处理策略（如跳过、复制或移动）不符合预期而导致文件位置变动。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


