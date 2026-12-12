---
uid: 1796981851726000
title: "Obsidian 插件：Excali Canvas Optimizer"
tags: ["图表与可视化", "界面优化", "导航与状态栏", "效率工具", "obsidian插件"]
description: "Excalidraw 导航小地图，支持丝滑缩放和平移，哪怕画了几千笔也照样流畅。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Excali Canvas Optimizer

> [!Note] 插件名片
> - 插件名称：Excali Canvas Optimizer
> - 插件作者：changxi4848
> - 插件说明：Excalidraw 导航小地图，支持丝滑缩放和平移，哪怕画了几千笔也照样流畅。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['图表与可视化', '界面优化', '导航与状态栏', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/changxi4848/excalidraw-canvas-optimizer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?excalidraw-canvas-optimizer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/changxi4848/excalidraw-canvas-optimizer/master/README.md)



## 概述

Excali Canvas Optimizer 专为解决 Excalidraw 画布在复杂场景下的性能瓶颈而设计。当笔记中的绘图元素达到数千笔时，原生 Excalidraw 会出现缩放模糊、平移卡顿以及无法快速定位全局的问题。该插件通过引入导航小地图和手势优化机制，在不修改文档内容、不干扰撤销栈的前提下，仅对视图层进行干预，确保你在处理高密度图形时依然拥有流畅的操作体验。

想象你正在绘制一张包含数百个组件的系统架构图，或者在白板中记录长篇会议要点。此时，你可以直接拖拽右下角的小地图蓝框来快速跳转至特定区域，无需反复缩小再放大。在进行大范围平移或缩放时，插件会将当前画面冻结为位图进行移动，只有在你停止操作后才执行一次高清重绘。这种机制彻底消除了逐帧重绘带来的延迟，让手势操作如丝般顺滑。

相比 Excalidraw 原生功能，该插件的小地图仅渲染色块与折线，而非真实笔画，因此在处理海量元素时几乎不消耗额外性能。它还能自动适配深色模式，确保背景与元素颜色与 Excalidraw 保持一致，避免视觉割裂。此外，状态栏提供常驻的 FPS 监控与详细诊断数据，方便用户随时掌握画布运行状态，这是同类插件中较少见的透明化设计。

需要注意的是，该插件目前仅支持 Windows 桌面端，且必须安装并启用 Excalidraw 插件才能运行。在手势操作过程中，画面会暂时呈现为冻结位图，放大时可能略显模糊，松手后即恢复清晰。如果你主要在 macOS 或 Linux 上使用 Obsidian，或者你的绘图内容极少、从未遇到卡顿问题，那么安装此插件可能没有必要。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


