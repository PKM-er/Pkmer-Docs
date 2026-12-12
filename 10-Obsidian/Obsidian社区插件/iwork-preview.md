---
uid: 1796981858268000
title: "Obsidian 插件：iWork Preview"
tags: ["第三方工具集成", "图片与PDF", "效率工具", "obsidian插件"]
description: "在 Obsidian 中预览 Apple iWork 文件（Pages / Numbers / Keynote）：高清封面、缩放/平移、内嵌媒体浏览器，以及一键导出。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：iWork Preview

> [!Note] 插件名片
> - 插件名称：iWork Preview
> - 插件作者：ChuanfuChen
> - 插件说明：在 Obsidian 中预览 Apple iWork 文件（Pages / Numbers / Keynote）：高清封面、缩放/平移、内嵌媒体浏览器，以及一键导出。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '图片与PDF', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/chuanfuchen/obsidian-iwork-preview)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?iwork-preview)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/chuanfuchen/obsidian-iwork-preview/master/README.md)



## 概述

iWork Preview 专为在 Obsidian 中直接预览 Apple iWork 文档而设计，支持 Pages、Numbers 和 Keynote 格式。其核心功能包括自动选取容器内最大的封面候选图，并通过高达 3 倍的高质量画布重采样与亮度锐化技术，显著提升图像清晰度。插件还支持缩放与平移操作，状态栏会实时显示真实分辨率及当前比例，让你无需离开笔记界面即可快速审阅文档内容。

典型场景适用于频繁处理 Apple 生态文档的用户。例如，当你在笔记中引用一份 `.pages` 报告时，可直接查看其封面以确认内容；若文档中嵌入了大量图表，你可以通过侧边栏浏览这些嵌入媒体，并一键导出所有图片到指定文件夹，方便后续引用或归档。此外，若你在 iWork 文件旁放置了同名 PDF，插件会自动切换至矢量渲染，解决位图模糊问题。

相比同类插件，iWork Preview 的最大特色在于其“完全本地”的处理机制，所有解析均在内存中完成，不发起任何网络请求，确保隐私安全。它独特的“侧边 PDF 优先”策略能自动利用同名 PDF 提供矢量级清晰预览，这是许多竞品不具备的能力。此外，当无法获取预览图时，插件会列出容器内的文件结构，帮助用户判断文件是否损坏，并内置诊断命令以排查扩展占用等潜在问题。

需要注意的是，由于 iWork 格式内部通常仅存储一张约 724×1024 像素的位图封面，插件的锐化功能仅能优化观感，无法突破原始像素的物理限制。若追求极致清晰度，建议手动导出同名 PDF 并置于同目录。该插件不适合需要在线协作、实时编辑文档或依赖云端同步功能的用户，它仅作为本地静态预览工具存在。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


