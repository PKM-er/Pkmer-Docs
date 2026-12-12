---
uid: 1796981876873007
title: "Obsidian 插件：Patchwork"
tags: ["图片与PDF", "样式与美化", "界面优化", "obsidian插件"]
description: "围绕你的照片自动排版的画廊和拼贴，裁剪幅度尽可能小。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Patchwork

> [!Note] 插件名片
> - 插件名称：Patchwork
> - 插件作者：Robert Taylor
> - 插件说明：围绕你的照片自动排版的画廊和拼贴，裁剪幅度尽可能小。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '样式与美化', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/rztaylor/Patchwork)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?patchwork)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/rztaylor/Patchwork/master/README.md)



## 概述

Patchwork 专为图片密集的笔记设计，核心功能是将连续排列的图片自动转换为整齐的图片库或拼贴画。它根据每张图片的原始比例智能计算布局，最大程度减少裁剪，让竖版和横版照片能和谐共存。除了批量排版，它还能让单张图片实现类似杂志的左右浮动效果，或限制高度以避免长图占据整个屏幕，从而解决传统 Markdown 排版中图片大小不一、留白尴尬的痛点。

想象你在记录旅行日志，将八张不同构图的照片依次粘贴，Patchwork 会自动将它们排成两行填满页面，并支持添加标题。或者在制作食谱时，用 `[!collage]` 包裹步骤图，插件会自动选择裁剪最少的拼贴布局。你只需在图片后加管道符和文字即可生成说明，无需记忆任何特殊语法。与同类插件相比，Patchwork 的最大特色是“零依赖”和“可视化编辑”。它不发明新的 Markdown 语法，所有设置均保存在 Obsidian 原生的图片链接或笔记属性中。这意味着即使关闭插件或在未安装该插件的设备上打开笔记，图片依然按顺序完整显示，无需清理格式。此外，它提供直观的拖拽编辑器，允许手动调整布局、选择裁剪区域，且每次修改都作为独立的 Markdown 变更保存，可单独撤销。

需要注意的是，Patchwork 主要服务于静态展示，不支持对图片文件本身进行编辑或修改。如果你的需求是复杂的交互式图片画廊、视频嵌入或需要精细控制像素级对齐的专业排版，它可能不是最佳选择。此外，虽然它兼容窄屏显示，但在极小窗口下，拼贴画可能会简化为单列堆叠以保持可读性，而非强制维持复杂布局。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


