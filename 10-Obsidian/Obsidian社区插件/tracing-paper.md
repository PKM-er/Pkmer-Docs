---
uid: 1796981890871000
title: "Obsidian 插件：Tracing Paper"
tags: ["图表与可视化", "第三方工具集成", "效率工具", "obsidian插件"]
description: "一条命令，把你所有的 Excalidraw 绘图转换成 tldraw。布局、线条粗细、填充和颜色都会原样保留，而且不会动到原始文件。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Tracing Paper

> [!Note] 插件名片
> - 插件名称：Tracing Paper
> - 插件作者：Ronny Wilson
> - 插件说明：一条命令，把你所有的 Excalidraw 绘图转换成 tldraw。布局、线条粗细、填充和颜色都会原样保留，而且不会动到原始文件。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/onchito-walks/tracing-paper)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?tracing-paper)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/onchito-walks/tracing-paper/master/README.md)



## 概述

Tracing Paper 旨在解决用户从 Excalidraw 迁移至 tldraw 时，需逐个复制粘贴的繁琐问题。它提供了一键批量转换功能，能将整个仓库中的 Excalidraw 绘图文件快速转化为 tldraw 格式，同时完整保留原有的布局、线条粗细、填充颜色及文字位置，确保视觉一致性。

想象你积累了多年的 Excalidraw 笔记，如今想全面转向 tldraw。以往手动迁移需耗费数小时，而现在只需运行一次命令，数秒内即可完成全部转换。转换后的文件会生成在原文件旁，你可以直接对比效果，若不满意可随时删除新生成的文件，无需担心迁移过程会破坏原有数据。

该插件的核心优势在于它并非自行开发转换逻辑，而是直接调用 tldraw 官方插件内置的 Excalidraw 导入器。这意味着转换结果与你在 tldraw 中手动粘贴的效果完全一致，避免了第三方工具可能出现的形状解析错误。此外，它具备精细的还原能力，例如精确保留非预设的线条粗细，并将不同颜色的轮廓与填充自动分组，确保在 tldraw 中移动时整体不变形。

使用前需确保已安装 tldraw 插件。需要注意的是，由于两款软件底层机制不同，字体风格、自定义颜色的精确度以及手绘线条的抖动效果可能会有细微差异，且矩形圆角无法保留。此外，Web 嵌入、LaTeX 公式及外部链接图片无法转换，这些内容会在生成的报告中列出。该插件仅适合从 Excalidraw 单向迁移至 tldraw 的用户，不支持反向转换。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


