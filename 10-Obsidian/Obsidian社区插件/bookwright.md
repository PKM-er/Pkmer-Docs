---
uid: 1796981845950001
title: "Obsidian 插件：Bookwright"
tags: ["图片与PDF", "第三方工具集成", "发布工具", "效率工具", "obsidian插件"]
description: "通过 Pandoc 将笔记导出为 EPUB 格式，并将所有 Mermaid 图表（以及其他任何 SVG 图形）光栅化为 PNG 图片，确保在 Kindle 等电子阅读器上能正常显示。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Bookwright

> [!Note] 插件名片
> - 插件名称：Bookwright
> - 插件作者：arda
> - 插件说明：通过 Pandoc 将笔记导出为 EPUB 格式，并将所有 Mermaid 图表（以及其他任何 SVG 图形）光栅化为 PNG 图片，确保在 Kindle 等电子阅读器上能正常显示。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图片与PDF', '第三方工具集成', '发布工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ardahamamcioglu/Bookwright)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bookwright)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ardahamamcioglu/Bookwright/master/README.md)



## 概述

Bookwright 是一款专为 Obsidian 设计的导出插件，核心功能是将笔记或整个库转换为 EPUB 电子书，并直接通过 USB 同步到 Kindle。它利用 Pandoc 进行格式转换，最关键的能力是将 Mermaid 图表及其他 SVG 矢量图自动渲染为 PNG 图片。这一机制解决了电子阅读器字体缺失或矢量支持不佳导致图表显示异常的问题，确保复杂的流程图、架构图在 Kindle 上也能清晰呈现。

典型使用场景包括将技术文档或学习笔记整理成电子书。例如，你可以创建一篇主笔记，通过嵌入语法 `![[chapter-1]]` 串联多个章节，然后一键导出为 EPUB。插件支持递归内联嵌入笔记，非常适合将分散的笔记整合成结构完整的书籍。此外，它还支持导出 Canvas 画布，将画布中的分组自动转换为标题，图片按阅读顺序排列，方便将可视化思维笔记转化为线性阅读内容。

相比其他导出插件，Bookwright 提供了针对 Kindle 优化的深度图像处理选项。你可以将图片转换为 1 位黑白抖动模式以节省空间并提高对比度，或将图表编码为调色板 PNG 以大幅减小文件体积而不损失画质。插件还能自动将 Emoji 和特殊符号转换为图片，避免 Kindle 字体缺失导致的乱码。对于 macOS 用户，它还能自动检测 Homebrew 安装路径，解决了 Obsidian 无法继承 Shell 环境变量导致的工具找不到问题。

使用前需确保本地已安装 Pandoc，若需 USB 同步 Kindle 则需安装 Calibre。该插件仅支持桌面端 Obsidian，移动端无法使用。如果你的笔记主要包含大量高分辨率照片且对色彩还原要求极高，其黑白抖动功能可能不适合；若你不需要导出到 Kindle 或仅使用 PDF 格式，此插件的核心优势将无法发挥。此外，Mermaid 渲染是异步过程，极少数未渲染成功的图表会保留为代码块。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


