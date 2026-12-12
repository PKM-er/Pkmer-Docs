---
uid: 1796981844691004
title: "Obsidian 插件：Attachment Follower"
tags: ["文件管理", "效率工具", "图片与PDF", "obsidian插件"]
description: "将附件保存到可自定义的每篇笔记专属文件夹中，并随笔记一起移动。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Attachment Follower

> [!Note] 插件名片
> - 插件名称：Attachment Follower
> - 插件作者：zentrix566
> - 插件说明：将附件保存到可自定义的每篇笔记专属文件夹中，并随笔记一起移动。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '效率工具', '图片与PDF', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zentrix566/obsidian-attachment-follower)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?attachment-follower)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zentrix566/obsidian-attachment-follower/master/README.md)



## 概述

Attachment Follower 旨在解决 Obsidian 中附件分散存储导致的文件管理混乱问题。其核心功能是让每个笔记拥有独立的附件文件夹，并支持自定义文件夹路径模板。当你在笔记中粘贴图片或拖入本地文件时，插件会自动将文件保存至该笔记专属的文件夹中，并在当前光标位置插入正确的文件链接，实现附件与笔记的紧密绑定。

典型使用场景包括整理项目文档或记录会议笔记。例如，当你在 `Projects/Meeting notes.md` 中插入一张截图时，插件会默认将其保存至 `Projects/images/Meeting notes/` 目录下。你可以根据需求修改模板，如设置为 `media/images-{note}`，从而灵活控制附件在库中的具体位置，保持目录结构清晰有序。

相比其他附件管理插件，Attachment Follower 的最大特色是“跟随”机制。当笔记被重命名或移动位置时，插件会自动根据原始模板计算新位置，并同步移动对应的附件文件夹，确保附件始终与笔记保持关联。此外，它支持从旧插件 `note-attachment-folder` 迁移，能自动接管现有的附件文件夹，简化了切换成本。

需要注意的是，该插件仅适用于桌面版 Markdown 编辑器，Canvas 画布、文件资源管理器及其他插件导入的文件不受其管理。如果目标文件夹已存在或包含笔记、Canvas 文件，插件会保留原位置并提示，不会强制覆盖。删除笔记时，其附件文件夹会被保留在原地，不会自动删除。因此，如果你需要严格的“笔记删除即清理所有附件”逻辑，或主要在移动端使用，此插件可能不完全符合需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


