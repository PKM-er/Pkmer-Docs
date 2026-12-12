---
uid: 1796981895356000
title: "Obsidian 插件：WaveDrom Diagrams"
tags: ["图表与可视化", "编程与脚本", "学术与科研", "obsidian插件"]
description: "从 WaveDrom 代码块中渲染时序图、寄存器图和逻辑图。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：WaveDrom Diagrams

> [!Note] 插件名片
> - 插件名称：WaveDrom Diagrams
> - 插件作者：ezbysm
> - 插件说明：从 WaveDrom 代码块中渲染时序图、寄存器图和逻辑图。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '编程与脚本', '学术与科研', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ezbysm/obsidian-wavedrom)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?wavedrom-diagrams)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ezbysm/obsidian-wavedrom/master/README.md)



## 概述

WaveDrom Diagrams 允许在 Obsidian 笔记中直接渲染 WaveDrom 时序图、逻辑电路图和寄存器位域布局。它通过识别 `wavedrom` 代码块，利用官方 WaveDrom 引擎将 JSON5 格式的源码转化为可视化的矢量图形。这意味着你无需离开笔记软件，即可在编辑或阅读视图中查看标准的硬件设计图表，保持了与 WaveDrom 在线编辑器一致的视觉效果。

典型场景包括记录数字电路设计或编写技术文档。例如，你可以直接粘贴 WaveDrom 教程中的 `signal` 代码来展示时钟与数据信号的时序关系，或者使用 `reg` 代码块清晰定义硬件寄存器的位域分配及读写属性。此外，对于复杂的逻辑门电路，`assign` 功能也能将其转化为直观的示意图，方便在笔记中快速回顾设计细节。

该插件的一大特色是性能优化与兼容性。它通过预编译皮肤、符号修剪和缓存机制，显著降低了渲染大型 SVG 图表时的资源消耗，确保编辑和滚动时的流畅体验。同时，它采用同步渲染避免布局跳动，并隔离图表 ID 与 CSS 作用域，确保同一笔记中多个不同皮肤的图表互不干扰。此外，插件完全离线运行，不收集任何数据，隐私安全性高。

使用前需注意，源码必须严格遵循 JSON5 数据格式，不支持包含函数调用或表达式的 JavaScript 代码，这与在线编辑器的部分动态功能有所不同。如果你需要执行复杂的脚本逻辑或依赖 WaveDrom 编辑器特有的动态交互功能，此插件可能无法满足需求。此外，若安装了其他处理 `wavedrom` 语言代码块的插件，建议禁用其中一个以避免冲突。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


