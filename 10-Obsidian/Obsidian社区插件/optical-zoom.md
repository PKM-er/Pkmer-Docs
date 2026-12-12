---
uid: 1796981876173000
title: "Obsidian 插件：Optical Zoom"
tags: ["界面优化", "移动端优化", "效率工具", "obsidian插件"]
description: "真正的 GPU 加速双指缩放和长按放大镜，专为公式、图表、图片、自定义行宽 CSS 以及非西方文字设计，全面支持 Linux、Windows、macOS、Android 和 iOS。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Optical Zoom

> [!Note] 插件名片
> - 插件名称：Optical Zoom
> - 插件作者：Bara Zalloum
> - 插件说明：真正的 GPU 加速双指缩放和长按放大镜，专为公式、图表、图片、自定义行宽 CSS 以及非西方文字设计，全面支持 Linux、Windows、macOS、Android 和 iOS。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['界面优化', '移动端优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/vipersurf/obsidian-optical-zoom)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?optical-zoom)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/vipersurf/obsidian-optical-zoom/master/README.md)



## 概述

Optical Zoom 是一款专为 Obsidian 打造的 GPU 加速光学放大插件，核心在于提供“无重排”的视觉缩放体验。与 Obsidian 内置的缩放功能不同，它不改变字体大小或触发文本重新排版，而是通过 GPU 变换直接放大已渲染的笔记表面。这意味着无论是复杂的 LaTeX 公式、Mermaid 图表、SVG 图像，还是密集的 CJK、阿拉伯文等非西方脚本，都能在保持原始比例和布局的前提下被清晰放大，彻底解决了小字号下细节难以辨认的痛点。

典型使用场景包括在移动端阅读包含大量数学推导或复杂图表的笔记时，通过双指捏合操作，让光标下的特定公式或像素点保持静止，周围内容随之平滑放大，便于逐字核对。另一场景是在桌面端使用放大镜功能，按住 Alt 键并移动鼠标，即可在 1.5 倍至 2.5 倍之间局部放大特定区域，而笔记其余部分保持原状，非常适合快速检查密集表格或代码细节，无需反复调整全局视图。

相比同类插件，Optical Zoom 的特色在于其“光学”本质与精细的交互控制。它支持焦点缩放，确保手指或光标下的内容不随缩放移动，且具备磁性吸附功能，在 96% 至 104% 区间释放时会自动回弹至 100%，避免视图错位。此外，它实现了分栏隔离，多窗口下互不干扰，且完全本地运行，零网络请求、零遥测，隐私安全性极高。

使用前需注意，该插件主要解决视觉放大需求，若你需要改变阅读时的字体大小或行距，它并非合适选择，因为缩放后文本不会重新排版。另外，从 1.1.x 版本升级至 1.2.0 时，插件 ID 发生变更，需手动删除旧文件夹并重新安装，原有设置将重置为默认值。对于仅需简单调整全局字体大小的用户，使用 Obsidian 内置设置可能更为直接。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


