---
uid: 1796981877146000
title: "Obsidian 插件：PDF++ Region Editor"
tags: ["图片与PDF", "编辑工具", "效率工具", "obsidian插件"]
description: "调整并移动 PDF++ 区域以更新源 Markdown 链接，使其与 Canvas 卡片及原生 Excalidraw 的 PDF 裁剪区域保持一致。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：PDF++ Region Editor

> [!Note] 插件名片
> - 插件名称：PDF++ Region Editor
> - 插件作者：Jie Tang
> - 插件说明：调整并移动 PDF++ 区域以更新源 Markdown 链接，使其与 Canvas 卡片及原生 Excalidraw 的 PDF 裁剪区域保持一致。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tang-jay/obsidain-pdf-rect-editor)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pdf-rect-editor)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tang-jay/obsidain-pdf-rect-editor/master/README.md)



## 概述

PDF++ Region Editor 解决了 PDF++ 插件中已插入选区难以调整的问题。它允许用户直接拖拽现有选区的边框或角落手柄，实现移动和缩放，并在松开鼠标后自动更新源 Markdown 笔记中的链接参数。这一过程无需重新绘制选区或再次插入，极大简化了对已有 PDF 片段位置的微调工作，让阅读体验更加连贯。

典型场景包括修正论文插图在笔记中的对齐位置，或调整 Excalidraw 画布中 PDF 裁剪图的显示范围。例如，当你在 Markdown 中引用了某页的公式，但发现选区稍微偏下，只需右键点击选区选择“编辑选区”，拖动边缘手柄扩大范围，保存后笔记中的嵌入图片即刻更新。同样，在画布中调整 PDF 卡片大小时，它也能同步更新图像裁剪、链接及独立框架尺寸，保持视觉一致性。

与仅能创建新选区的工具不同，该插件专注于“编辑”现有内容，并具备跨文件同步能力。当修改 Markdown 中的选区时，它会智能同步引用同一 PDF 页面和原始区域的 Canvas 卡片及 Excalidraw 裁剪图，即使这些画布处于关闭状态。此外，它支持保留链接中的颜色、别名等参数，并能在源文件变动时拒绝过时的保存操作，确保数据一致性。

需要注意的是，该插件仅支持桌面版 Obsidian，且必须同时启用 PDF++ 和 Excalidraw 插件才能发挥全部功能。它不支持远程 PDF 或 PDF++ 的虚拟 PDF文件，也不支持包含注释参数的链接。如果你需要从零开始创建新的 PDF 选区链接，或者主要使用移动端 Obsidian，则不适合安装此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


