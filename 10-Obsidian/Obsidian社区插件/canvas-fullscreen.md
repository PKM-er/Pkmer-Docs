---
uid: 1796981846357007
title: "Obsidian 插件：Canvas Fullscreen"
tags: ["界面优化", "效率工具", "白板", "obsidian插件"]
description: "在应用窗口中最大化画布或选区，或将其全屏显示。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Canvas Fullscreen

> [!Note] 插件名片
> - 插件名称：Canvas Fullscreen
> - 插件作者：daisen4
> - 插件说明：在应用窗口中最大化画布或选区，或将其全屏显示。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['界面优化', '效率工具', '白板', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/daisen4/obsidian-canvas-fullscreen)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?canvas-fullscreen)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/daisen4/obsidian-canvas-fullscreen/master/README.md)



## 概述

Canvas Fullscreen 旨在解决 Obsidian 画布视图空间受限的问题，允许用户通过一键操作将整个画布或选中的卡片组最大化显示。它支持两种显示模式：默认在应用工作区内最大化，不改变窗口布局；或切换为操作系统级全屏，提供沉浸式的查看体验。退出时只需按 Esc 键或再次点击图标，即可无缝恢复到之前的视口状态，操作逻辑简洁直观。

典型场景包括在整理复杂知识图谱时，需要临时放大查看局部细节，避免频繁缩放干扰思路；或者在演示分享时，将特定的卡片组合全屏展示，突出核心内容。例如，当你选中一组关联笔记卡片时，点击工具栏旁的扩展图标，它们会立即占据整个屏幕，方便阅读长文本或复杂图表，结束后按 Esc 即返回原状。

相比同类插件，该工具的核心特色在于其轻量级与隐私保护。它不发送任何遥测数据，不写入笔记内容，也不进行网络请求，仅本地保存显示模式偏好。此外，它直接操作原始画布对象，意味着在全屏状态下进行的编辑会正常保存，而非只读副本。这种设计确保了数据一致性，同时避免了因复制画布带来的同步延迟或冲突风险。

使用前需注意，该插件仅支持桌面端，且依赖 Obsidian 内部 API，未来版本更新可能导致兼容性问题。它不支持将画布移动至弹出窗口中使用，也不支持嵌套全屏操作。如果你需要跨平台移动设备支持，或依赖复杂的窗口管理功能，此插件可能无法满足需求。此外，若其他元素（如视频）处于全屏状态，需先退出该状态再使用本插件，否则无法强制接管。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


