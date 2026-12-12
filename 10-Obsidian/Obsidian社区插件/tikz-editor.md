---
uid: 1796981888408000
title: "Obsidian 插件：TikZ Editor"
tags: ["图表与可视化", "编辑工具", "学术与科研", "obsidian插件"]
description: "采用上游 TikZ Editor 的画布和引擎，提供紧凑的原生 TikZ 编辑体验。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：TikZ Editor

> [!Note] 插件名片
> - 插件名称：TikZ Editor
> - 插件作者：moshe kalman weinstock
> - 插件说明：采用上游 TikZ Editor 的画布和引擎，提供紧凑的原生 TikZ 编辑体验。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '编辑工具', '学术与科研', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kalmanmoshe/obsidian-tikz-editor)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?tikz-editor)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kalmanmoshe/obsidian-tikz-editor/master/README.md)



## 概述

TikZ Editor 为 Obsidian 提供了原生的可视化绘图体验，让你无需离开笔记软件即可绘制复杂的矢量图形。它支持在画布上直接拖拽节点、绘制箭头和路径，并实时同步更新底层的 LaTeX 源码。这种双向编辑机制允许你既可以通过鼠标直观调整图形布局，也可以直接在源码中修改坐标或样式，画布会即时反映这些变化，极大降低了绘制学术级图表的门槛。

在实际写作中，你可以直接编辑笔记中已有的 `tikz` 代码块。例如，在撰写论文时，右键点击包含状态机或数学轮廓图的代码块，选择“Edit TikZ code block”，即可在侧边栏打开编辑器。你可以拖动状态节点以优化间距，或调整曲线控制点，完成后保存即可更新笔记。此外，你也可以创建独立的 `.tikz` 文件，将复杂图形作为独立资源管理，方便在不同笔记中复用。

相比传统的在线编辑器或纯文本编写，该插件的核心优势在于本地化运行与双向同步。它完全在 Obsidian 桌面端本地渲染，无需联网，保护了隐私且响应迅速。特别值得一提的是“Live editing”功能，开启后画布上的每一次拖动都会实时写入笔记，避免了频繁手动保存的繁琐。同时，插件支持在多个分屏中同时编辑不同的代码块，适合需要同时对照多个图表进行复杂排版的场景。

需要注意的是，该插件仅支持 Obsidian 桌面版，移动端无法使用。此外，由于它是基于特定引擎实现的，并非所有 LaTeX 宏包或高级 TikZ 库都能被完美渲染。如果你的图形依赖非常冷门或复杂的扩展库，预览效果可能与最终 PDF 编译结果存在差异。因此，它最适合用于日常常见的流程图、示意图和基础数学图形，对于极度依赖特殊 LaTeX 环境的复杂排版，建议仍保留传统的编译流程作为备选。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


