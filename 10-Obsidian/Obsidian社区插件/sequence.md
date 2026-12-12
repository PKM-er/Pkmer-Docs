---
uid: 1796981885124005
title: "Obsidian 插件：Sequence Diagram"
tags: ["图表与可视化", "编辑工具", "图片与PDF", "obsidian插件"]
description: "在 Markdown 中离线渲染时序图，支持缩放、全屏、导出图片以及实时编辑。 - 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Sequence Diagram

> [!Note] 插件名片
> - 插件名称：Sequence Diagram
> - 插件作者：Reza Ali
> - 插件说明：在 Markdown 中离线渲染时序图，支持缩放、全屏、导出图片以及实时编辑。 - 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['图表与可视化', '编辑工具', '图片与PDF', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/imrezaalie/Sequence)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?sequence)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/imrezaalie/Sequence/master/README.md)



## 概述

Sequence Diagram 插件旨在解决 Obsidian 中绘制复杂交互流程图的痛点，允许用户直接在 Markdown 笔记里通过纯文本代码块生成时序图。它内置本地渲染引擎，无需依赖外部服务即可将 `seq` 代码块转换为可交互的 SVG 图表，支持从 25% 到 400% 的缩放、拖拽平移以及全屏查看，让文档中的系统架构、API 交互或业务流程变得直观且易于阅读。

典型场景如记录用户登录流程或订单处理逻辑。例如，你可以定义用户、API 和数据库三个参与者，通过箭头表示请求与响应，并利用 `alt` 或 `loop` 片段描述条件分支或循环操作。插件提供的实时编辑器能让你一边修改源码一边预览效果，配合自动补全功能快速输入关键词和参与者名称，极大提升了编写复杂交互文档的效率。

相比其他需要联网或依赖第三方服务的绘图工具，该插件的核心优势在于完全离线运行，确保数据隐私且加载迅速。它深度集成 Obsidian 主题变量，自动适配深色与浅色模式，并支持将图表导出为 PNG 或 SVG 图片，甚至直接复制图像到剪贴板。此外，它保留了用户自定义的缩放偏好，使得在长文档中反复查看同一图表时体验更加连贯。

需要注意的是，该插件仅实现 SequenceDiagram.org 语法的一个子集，部分高级图形样式可能呈现简化效果。语法高亮目前仅在专用编辑器的独立面板中生效，而非原生 Markdown 编辑器内。如果你需要极其复杂的 UML 元素、移动端深度支持，或者期望在普通 Markdown 编辑区域内获得原生的实时语法高亮体验，该插件可能无法满足需求。此外，移动端的兼容性尚未得到独立验证，建议主要用户在桌面端使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


