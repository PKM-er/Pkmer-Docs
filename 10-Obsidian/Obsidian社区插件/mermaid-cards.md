---
uid: 1796981866020002
title: "Obsidian 插件：Mermaid Cards"
tags: ["图表与可视化", "界面优化", "样式与美化", "obsidian插件"]
description: "支持缩放手柄、尺寸记忆和拖拽缩放查看器的易读 Mermaid 卡片。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Mermaid Cards

> [!Note] 插件名片
> - 插件名称：Mermaid Cards
> - 插件作者：Huseyn K. Najafli
> - 插件说明：支持缩放手柄、尺寸记忆和拖拽缩放查看器的易读 Mermaid 卡片。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图表与可视化', '界面优化', '样式与美化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hnajafli/mermaid-cards)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?mermaid-cards)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hnajafli/mermaid-cards/master/README.md)



## 概述

Mermaid Cards 旨在解决 Obsidian 中 Mermaid 图表预览尺寸固定、难以调整的问题。它让每个图表以自然大小显示，过宽时自动适配笔记栏宽度，并允许用户在桌面端通过拖拽右下角手柄自由调整预览尺寸。调整后的尺寸会被自动保存，重新打开笔记时恢复原状，确保阅读体验的一致性。

典型场景包括处理复杂的系统架构图或流程图。例如，当你需要在一个宽屏笔记中查看大型流程图时，可以将其缩小以适配当前窗口，而无需滚动查看全貌；或者在对比多个小型图表时，将它们放大以便看清细节。这种“所见即所得”的调节方式，让图表布局更符合当前笔记的阅读节奏，而非被插件默认设置强制统一。

相比同类插件，Mermaid Cards 的特色在于其紧凑的查看器与精细的尺寸记忆功能。它保留了 Better Mermaid 的平移缩放查看器，支持滚动平移、Shift+滚动横向移动及 Ctrl+滚动缩放，并能导出 2 倍分辨率 PNG。此外，它完美兼容 Pele 渲染引擎，保留颜色变量与字体样式，并提供浅色/深色主题下统一的近白画布与细微阴影，视觉体验更整洁。首次启动时还可从 Better Mermaid 导入已保存的尺寸设置，实现平滑迁移。

使用前需注意，该插件仅支持桌面端的角落拖拽调整，移动端测试尚不充分，且不支持自定义 CSS 编辑器等高级上游设置。它不适合需要频繁在移动端编辑图表尺寸的用户，或对图表样式有极端定制化需求（如特定语言选择或可读性切换）的场景。另外，配置文件包含笔记路径，请勿公开提交 data.json 文件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


