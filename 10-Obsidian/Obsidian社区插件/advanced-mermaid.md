---
uid: 1796981843685000
title: "Obsidian 插件：Advanced Mermaid"
tags: ["图表与可视化", "编辑工具", "样式与美化", "obsidian插件"]
description: "支持 Mermaid 图表的内联编辑、样式覆盖、可复用的预设类，以及 SVG/PNG/Canvas 导出。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Advanced Mermaid

> [!Note] 插件名片
> - 插件名称：Advanced Mermaid
> - 插件作者：indubyagee
> - 插件说明：支持 Mermaid 图表的内联编辑、样式覆盖、可复用的预设类，以及 SVG/PNG/Canvas 导出。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图表与可视化', '编辑工具', '样式与美化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/indubyagee/advanced-mermaid)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?advanced-mermaid)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/indubyagee/advanced-mermaid/master/README.md)



## 概述

Advanced Mermaid 旨在解决 Obsidian 中 Mermaid 图表编辑体验割裂的问题，核心功能是支持在行内和全屏实时编辑器中直接修改图表源码。它允许用户在预览状态下即时调整节点文本或结构，无需切换至源码模式，实现了所见即所得的流畅编辑体验。同时，插件提供样式覆盖和可复用的预设类功能，帮助用户统一图表视觉风格，并支持将图表导出为 SVG 或 PNG 格式，方便分享与发布。

典型使用场景包括快速迭代流程图和架构图。例如，在撰写技术文档时，你可以直接在笔记中绘制一个系统架构流程图，并在阅读预览时实时修改节点名称，图表会立即更新。另一个例子是创建包含多个子图的复杂文档，通过定义预设样式类，确保所有图表的字体、颜色和布局保持一致，无需在每个代码块中重复编写样式代码，极大提升了维护效率。

相比 Obsidian 内置的 Mermaid 支持，Advanced Mermaid 的最大特色在于其深度集成的实时编辑能力和强大的样式系统。它使用 Pele 渲染引擎，虽然布局算法与原生略有不同，但换来了更灵活的样式控制。此外，该插件具备独特能力，可将 Flowchart 和 Agentflow 类型的图表转换为可编辑的 Obsidian Canvas，让用户在画布中继续细化节点，这是其他同类插件较少具备的功能。

使用前需注意，该插件要求 Obsidian 桌面版 1.14.5 或更高版本。由于采用 Pele 渲染器，部分复杂图表的布局可能与原生渲染存在细微差异。如果你主要依赖原生 Mermaid 的特定布局算法，或仅需静态展示而不涉及频繁编辑和样式定制，此插件可能并非必需。此外，插件尚未通过 Obsidian 官方人工审查，建议在使用前备份笔记。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


