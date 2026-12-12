---
uid: 1796981852565000
title: "Obsidian 插件：Fluent 2 Windows Native"
tags: ["样式与美化", "界面优化", "obsidian插件"]
description: "为 Fluent 2 主题应用 Windows 11 原生的 Mica、Mica Alt 或 Acrylic 窗口材质，并同步系统强调色配色方案。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Fluent 2 Windows Native

> [!Note] 插件名片
> - 插件名称：Fluent 2 Windows Native
> - 插件作者：zyraxi
> - 插件说明：为 Fluent 2 主题应用 Windows 11 原生的 Mica、Mica Alt 或 Acrylic 窗口材质，并同步系统强调色配色方案。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['样式与美化', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zyraxi21/fluent2-windows-native)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?fluent-windows-native)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zyraxi21/fluent2-windows-native/master/README.md)



## 概述

Fluent 2 Windows Native 专为 Windows 11 用户设计，旨在解决 Obsidian 桌面端无法原生呈现系统窗口材质与主题色的问题。作为 Fluent 2 主题的官方配套插件，它直接调用系统底层 API，让 Obsidian 窗口支持 Mica、Mica Alt 和 Acrylic 三种原生背景材质。同时，它能实时读取 Windows 11 个性化设置中的七阶系统强调色，并自动映射到笔记界面中，确保你的 Obsidian 外观与当前系统主题完美同步，无需手动调整颜色变量。

想象一下，当你更换了 Windows 11 的桌面壁纸或系统主题色后，Obsidian 的窗口背景会立刻呈现出柔和的云母质感，按钮和链接的颜色也会随之改变，无需重启应用。例如，在深色模式下，插件会自动计算并应用高对比度的前景文字颜色，确保在深色云母背景上阅读笔记时依然清晰舒适。这种联动让 Obsidian 不再是一个孤立的白色方框，而是真正融入你的 Windows 11 桌面环境。

相比其他仅能模拟模糊效果的插件，本插件的核心优势在于“零依赖”与“原生调用”。它不通过 CSS 滤镜伪造材质，而是直接利用 Electron 内核能力，因此性能开销极低且视觉效果最真实。此外，它具备独特的“接管”机制，启用后会自动锁定 Fluent 2 主题中冲突的材质与颜色设置，避免用户因配置冲突导致界面异常，并支持将材质同步至独立设置窗口和弹出笔记窗口，细节处理更为周全。

需要注意的是，该插件仅适用于 Windows 11 22H2 及以上系统，且必须搭配 Fluent 2 主题使用才能获得完整体验。在非 Windows 平台下插件会自动休眠，不会产生副作用。此外，启用原生材质后，页面内部分元素的 CSS 模糊效果会因浏览器限制而失效，插件已通过注入 SVG 滤镜进行补偿，但大面积表面如命令面板仍会保持接近不透明的底色以保证可读性。如果你不需要系统色同步，或使用的是 macOS/Linux，则无需安装此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


