---
uid: 1796981877192002
title: "Obsidian 插件：Pen Ink"
tags: ["白板", "移动端优化", "编辑工具", "obsidian插件"]
description: "在阅读视图中，你可以用 Apple Pencil、触控笔、手指或鼠标在笔记上涂鸦、高亮和添加形状。墨迹会单独保存，绝不会改动你的笔记内容。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Pen Ink

> [!Note] 插件名片
> - 插件名称：Pen Ink
> - 插件作者：Zach H
> - 插件说明：在阅读视图中，你可以用 Apple Pencil、触控笔、手指或鼠标在笔记上涂鸦、高亮和添加形状。墨迹会单独保存，绝不会改动你的笔记内容。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['白板', '移动端优化', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zhuff99/pen-ink)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pen-ink)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zhuff99/pen-ink/master/README.md)



## 概述

Pen Ink 允许你在 Obsidian 的阅读视图中直接进行手写、高亮和图形绘制，完美复刻纸质笔记的体验。其核心机制是将笔迹独立保存为 JSON 文件，悬浮于笔记之上，确保底层的 Markdown 源码始终保持原样，不会被任何手写内容污染或修改。

典型场景包括在复习时圈出重点概念、用荧光笔标记关键句子，或绘制文本难以描述的示意图。例如，你可以在 iPad 上用 Apple Pencil 流畅地画出箭头和方框，或者在手机上用手指快速勾勒草图。这些标注能精准跟随文字段落，即使你后续修改了笔记内容，笔迹也会自动适配位置，无需手动重新对齐。

相比同类插件，Pen Ink 的特色在于其“智能跟随”能力。当屏幕宽度变化导致文字换行时，高亮和笔迹会自动贴合新的文字位置，而不是僵化地留在原坐标。此外，它支持精细的压力感应钢笔、多种手绘风格图形，以及独特的“按住变直”功能，让线条既自然又整洁。所有操作均本地处理，无网络请求，且支持跨设备同步。

需要注意的是，该插件目前主要经过 iPad 和 Mac 的深度测试，Android 和 Windows 笔设备的支持尚未完全确认。如果你依赖严格的版本控制且不希望 Vault 中出现额外的 JSON 文件，或者需要在编辑视图（而非阅读视图）中进行实时手写，那么 Pen Ink 可能不是最佳选择。它专为阅读和批注设计，而非替代传统的 Markdown 编辑流程。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


