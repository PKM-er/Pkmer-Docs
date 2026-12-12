---
uid: 1796981845480000
title: "Obsidian 插件：Bases to HTML"
tags: ["数据处理", "发布工具", "样式与美化", "obsidian插件"]
description: "把 Obsidian Bases 变成可交互、响应式且独立的 HTML 页面。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Bases to HTML

> [!Note] 插件名片
> - 插件名称：Bases to HTML
> - 插件作者：Hossein Fard
> - 插件说明：把 Obsidian Bases 变成可交互、响应式且独立的 HTML 页面。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['数据处理', '发布工具', '样式与美化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/fardm/bases-to-html)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bases-to-html)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/fardm/bases-to-html/master/README.md)



## 概述

Bases to HTML 将 Obsidian 中的 Bases 视图转换为独立、交互式且响应式的 HTML 页面。它完整保留了你原有的 Bases 配置，包括视图、属性、过滤器、分组、排序、标签及徽章。导出的页面并非静态快照，而是具备完整交互能力的独立网页，支持深色/浅色主题切换、页面宽度调整、自定义字体（Google Fonts 或本地字体）以及通过自定义 CSS 进行深度样式定制。目前支持卡片和表格两种视图，未来计划支持更多视图类型。

典型场景包括将个人知识库中的项目清单或读书笔记分享给非 Obsidian 用户，或将其部署到个人博客网站。例如，你可以将一份带有复杂过滤条件的“待办事项 Bases”导出为 HTML，发送给同事，他们无需安装任何软件即可在浏览器中实时搜索、调整筛选条件并查看笔记详情。另一个例子是制作一个动态的个人作品集页面，利用卡片视图展示作品，点击即可查看渲染后的 Markdown 内容，且页面布局能自适应手机和电脑屏幕。

相比其他仅生成静态报告的插件，Bases to HTML 的核心优势在于导出页面的“活”交互性。查看者可以在导出页面上直接进行实时搜索、切换分组、调整排序和更改视图，这些操作状态会通过浏览器的 localStorage 自动保存，刷新页面后依然保持。此外，它提供灵活的导出格式：既可以是嵌入所有脚本、样式和图片的单文件 HTML，便于直接发送；也可以是结构化的多文件文件夹，适合部署到 Web 服务器。点击卡片或行还能弹出笔记详情模态框，显示属性或渲染后的 Markdown 内容，具体显示范围可配置。

使用前需注意，Bases 中的自定义汇总公式在导出后仅作为静态数值显示，不会随筛选条件变化而重新计算，因为目前不支持独立的公式引擎。此外，导出的交互状态依赖浏览器本地存储，不同设备或浏览器间不共享。如果你需要完全静态、无交互的 PDF 报告，或者依赖复杂的动态公式计算，该插件可能不是最佳选择。它更适合需要分享动态数据视图、且希望接收方拥有良好浏览体验的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


