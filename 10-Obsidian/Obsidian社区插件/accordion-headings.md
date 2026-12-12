---
uid: 1796981843431000
title: "Obsidian 插件：Accordion Headings"
tags: ["界面优化", "样式与美化", "效率工具", "obsidian插件"]
description: "标题支持网站风格的折叠效果：一个旋转的箭头图标，整行都是点击区域，在阅读、实时预览和源码视图下均可用。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Accordion Headings

> [!Note] 插件名片
> - 插件名称：Accordion Headings
> - 插件作者：Stephen Mclin
> - 插件说明：标题支持网站风格的折叠效果：一个旋转的箭头图标，整行都是点击区域，在阅读、实时预览和源码视图下均可用。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['界面优化', '样式与美化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/stevemclin/accordion-headings)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?accordion-headings)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/stevemclin/accordion-headings/master/README.md)



## 概述

Accordion Headings 旨在解决 Obsidian 原生标题折叠交互体验不佳的问题，将传统的左侧箭头和右侧省略号替换为符合网页习惯的手风琴样式。核心功能是在标题文本后提供一个固定的旋转箭头，展开时为向下，折叠时为向右，且位置始终不变。同时，它大幅扩展了点击热区，在阅读视图中允许点击整行标题进行折叠，在编辑视图中则允许点击标题右侧的空白区域操作，让交互更加直观自然。

典型使用场景包括浏览长篇笔记时快速定位章节，以及在编辑时整理文档结构。例如，当你撰写一篇包含多个大章节的教程时，可以通过点击右侧空白处快速收起已完成的部分，保持视野聚焦在当前编辑内容上；或者在阅读模式下，无需精确点击微小的图标，只需点击标题任意位置即可展开或收起详情，提升了操作效率。

相比同类插件，其最大特色在于对交互细节的极致打磨。它不重新实现折叠逻辑，而是直接驱动 Obsidian 原生的折叠状态，确保大纲面板和“全部折叠/展开”功能始终同步，避免状态不同步的困扰。此外，该插件支持高度自定义，用户可以自由选择箭头或加减号图标，设置图标常显或悬停显示，并精确控制 H1 至 H6 各级标题的生效范围，兼顾了美观与实用性。

使用前需注意，该插件仅支持 ATX 风格（# 开头）的标题，Setext 风格标题仍保持默认行为。在编辑视图中，点击标题文字本身会定位光标而非折叠，这是为了保障编辑体验，因此需养成点击箭头或右侧空白区的习惯。如果你主要使用 Setext 标题，或者对点击标题文字直接折叠有强需求，该插件可能不适合你。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


