---
uid: 1796981856516000
title: "Obsidian 插件：HTML Frame"
tags: ["样式与美化", "界面优化", "效率工具", "obsidian插件"]
description: "将笔记中嵌入的 HTML 文件渲染为带边框的卡片：内容独立隔离、高度自动适配，并支持可调整大小的展开查看器。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：HTML Frame

> [!Note] 插件名片
> - 插件名称：HTML Frame
> - 插件作者：Marcus Wu
> - 插件说明：将笔记中嵌入的 HTML 文件渲染为带边框的卡片：内容独立隔离、高度自动适配，并支持可调整大小的展开查看器。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['样式与美化', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/astudymachine/obsidian-html-frame)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?html-frame)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/astudymachine/obsidian-html-frame/master/README.md)



## 概述

HTML Frame 允许将本地 HTML 文件以卡片形式嵌入 Obsidian 笔记中，在阅读视图和实时预览中直接渲染。它支持独立样式隔离，自动测量内容高度并限制在可配置范围内，同时提供可调整大小的扩展查看器。用户无需离开笔记即可预览网页内容，解决了传统嵌入方式中样式冲突或无法交互的问题。

典型场景包括嵌入生成的数据报告或交互式图表。例如，将一份包含 CSS 样式的 HTML 报告嵌入月度总结笔记，通过调整卡片宽度适配页面布局；或嵌入一个交互式表单页面，在卡片内直接填写数据，无需切换浏览器。

相比其他嵌入插件，HTML Frame 支持为同一文件的不同嵌入实例设置独立尺寸，并允许通过工具栏实时调整宽高。它提供丰富的卡片外观自定义选项，如边框、圆角和背景色，且支持通过 `prefers-color-scheme` 适配深色模式。此外，插件具备隔离沙箱机制，默认禁用 JavaScript，仅在用户明确授权后运行，确保安全性。

使用前需注意，该插件仅支持本地 HTML 文件链接，不支持内联 HTML 或远程 URL。若需使用 JavaScript功能，必须手动为特定文件授权，且编辑后需重新授权。插件不包含后端服务，离线使用时需确保所有资源引用相对路径。不适合需要复杂浏览器 API（如本地存储）或高频动态交互的场景，此类需求建议直接通过系统浏览器打开。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


