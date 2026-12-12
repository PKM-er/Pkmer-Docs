---
uid: 1796981886791002
title: "Obsidian 插件：Swak Heading Jump"
tags: ["界面优化", "导航与状态栏", "编辑工具", "obsidian插件"]
description: "在实时预览或源码模式下，从大纲跳转至标题时，将标题对齐到编辑器顶部。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Swak Heading Jump

> [!Note] 插件名片
> - 插件名称：Swak Heading Jump
> - 插件作者：keigookubo
> - 插件说明：在实时预览或源码模式下，从大纲跳转至标题时，将标题对齐到编辑器顶部。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['界面优化', '导航与状态栏', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/swak-inc/obsidian-swak-heading-jump)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?swak-heading-jump)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/swak-inc/obsidian-swak-heading-jump/master/README.md)



## 概述

Swak Heading Jump 专门解决在实时预览或源码模式下，通过大纲跳转时标题未自动对齐编辑器顶部的问题。它确保每次点击大纲中的标题，该标题都会精准地定位在编辑器顶端下方 8 像素处，从而消除光标移动但视觉焦点未对齐的困扰，让阅读和编辑的视线始终聚焦于当前章节。

想象你正在撰写一篇包含复杂表格或引用块的长文档，通过大纲快速跳转到某个二级标题。如果没有该插件，标题可能停留在屏幕中部，你需要手动滚动才能看清上下文。使用 Swak Heading Jump 后，标题会自动吸附到顶部，即使文档中存在渲染延迟的组件，插件也会持续检测并修正位置，确保你无需额外操作即可直接开始编辑。

相比同类跳转插件，其核心特色在于对动态渲染内容的自适应能力。当表格或调用块因加载延迟导致页面高度变化时，插件会在约 0.6 秒内持续监控并自动校正标题位置，防止错位。此外，它完全基于 Obsidian 内置的标题索引获取位置，不读写笔记文件，也不创建任何设置文件，且无任何网络通信，隐私安全性极高。

需要注意的是，该插件仅适用于实时预览和源码模式，阅读模式仍保持 Obsidian 默认行为。如果在自动校正期间进行滚动、点击或输入操作，校正过程会立即停止，以避免干扰用户操作。如果你主要依赖阅读模式进行笔记浏览，或者对标题在屏幕中的具体垂直位置没有严格对齐需求，这款插件可能并非必需。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


