---
uid: 1796981851333000
title: "Obsidian 插件：Editor Enhancer"
tags: ["编辑工具", "界面优化", "移动端优化", "效率工具", "obsidian插件"]
description: "支持 Notion 风格的块拖拽、折叠列表、右键菜单优化、滚动位置记忆，以及移动端表格链接跳转。每个功能组都可以独立开关。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Editor Enhancer

> [!Note] 插件名片
> - 插件名称：Editor Enhancer
> - 插件作者：paipa03
> - 插件说明：支持 Notion 风格的块拖拽、折叠列表、右键菜单优化、滚动位置记忆，以及移动端表格链接跳转。每个功能组都可以独立开关。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '界面优化', '移动端优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/paipa03/obsidian-editor-enhancer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?editor-enhancer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/paipa03/obsidian-editor-enhancer/master/README.md)



## 概述

Editor Enhancer 旨在解决 Obsidian Live Preview 模式下编辑体验不够直观的问题，核心功能是引入 Notion 风格的块级交互。它允许用户通过悬停出现的 ⋮⋮ 手柄直接拖拽段落、列表或图片，无需反复剪切粘贴即可调整内容位置。此外，插件支持将任意文本或标题转换为可折叠的 Toggle 列表，点击即可展开或隐藏其下的嵌套内容，让长文档的结构管理更加清晰高效。

对于从 Notion 迁移过来的用户，这种拖拽操作能极大降低适应成本；对于习惯处理长笔记的用户，Toggle 列表功能尤为实用。例如，在整理旅行清单时，你可以将“行李准备”设为标题，点击折叠后只保留标题，展开后则显示护照、相机等具体条目。这种交互方式让层级管理变得直观，避免了传统 Markdown 中手动添加标记的繁琐。

相比其他同类插件，Editor Enhancer 的最大特色在于其“无锁定”机制。Toggle 列表在底层仍存储为普通 Markdown 文本配合不可见注释，这意味着即使卸载插件或在不支持该插件的设备上打开笔记，内容依然完整可见，不会造成数据兼容性问题。同时，插件还优化了右键菜单逻辑，防止光标意外移动，并具备滚动位置记忆功能，切换笔记后能自动回到上次阅读的位置，细节体验更贴合直觉。

需要注意的是，所有增强功能仅在 Live Preview 模式下生效，阅读视图不受影响。如果你主要使用纯源码模式编辑，或者对笔记的底层数据结构有极其特殊的定制化要求，可能不适合安装此插件。此外，虽然支持移动端，但拖拽块级元素主要依赖鼠标或触控板操作，在手机和平板上，拖拽体验可能不如桌面端流畅，主要推荐使用其 Toggle 列表和滚动记忆功能。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


