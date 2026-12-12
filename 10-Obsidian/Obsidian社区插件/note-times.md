---
uid: 1796981871909000
title: "Obsidian 插件：Note Times"
tags: ["日历与时间", "导航与状态栏", "界面优化", "效率工具", "obsidian插件"]
description: "在笔记内联位置（属性上方、属性面板内或编辑视图顶部）、右侧边栏以及状态栏中，显示当前笔记的创建和修改时间。该功能为只读显示，并提供一键命令将时间写入 frontmatter。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Note Times

> [!Note] 插件名片
> - 插件名称：Note Times
> - 插件作者：liufree
> - 插件说明：在笔记内联位置（属性上方、属性面板内或编辑视图顶部）、右侧边栏以及状态栏中，显示当前笔记的创建和修改时间。该功能为只读显示，并提供一键命令将时间写入 frontmatter。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['日历与时间', '导航与状态栏', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/liufree/obsidian-note-times)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?note-times)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/liufree/obsidian-note-times/master/README.md)



## 概述

Note Times 旨在解决笔记时间信息分散且难以快速获取的问题，核心功能是在状态栏、笔记视图顶部或属性面板内，以及右侧边栏中，集中展示当前笔记的创建与修改时间。它采用只读设计，确保在浏览时不干扰笔记内容，同时提供一键命令，可将当前时间戳写入笔记的 Frontmatter 中，方便后续检索或自动化处理。

典型使用场景包括快速回顾笔记的历史记录。例如，当你打开一篇旧笔记时，无需查看系统属性，直接在状态栏或笔记顶部即可看到它最后被修改的时间；或者在整理知识库时，通过右侧边栏面板快速核对多篇笔记的时间来源，判断是依据 Frontmatter 还是文件系统时间。

相比同类插件，Note Times 的特色在于其灵活的时间源策略。它优先读取笔记 Frontmatter 中的 `created` 和 `modified` 字段，若缺失则自动回退到文件系统的 `ctime` 和 `mtime`，且字段名可自定义。此外，它支持在属性面板上方显示时间栏，或直接将只读时间行注入属性面板内部，适配阅读与编辑多种视图模式。

使用前需注意，笔记内展示和侧边栏均为只读，不会修改笔记正文。其中“注入属性面板”模式依赖 Obsidian 内部 DOM 结构，未来版本更新后可能需要插件适配。该插件不适合需要自动同步时间到外部数据库或复杂时间线可视化的需求，它专注于本地笔记的时间信息展示与轻量级管理。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


