---
uid: 1796981878996004
title: "Obsidian 插件：PRG Viewer"
tags: ["图表与可视化", "图谱", "文件管理", "obsidian插件"]
description: "Project Graph .prg 文件的只读查看器。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：PRG Viewer

> [!Note] 插件名片
> - 插件名称：PRG Viewer
> - 插件作者：woolaof
> - 插件说明：Project Graph .prg 文件的只读查看器。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '图谱', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/woolaof/obsidian-prg-viewer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?prg-viewer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/woolaof/obsidian-prg-viewer/master/README.md)



## 概述

PRG Viewer 是一款专为 Obsidian 打造的只读查看器，核心功能是将 Project Graph 生成的 `.prg` 文件以可视化图表的形式呈现。它通过解析文件内的 MessagePack 数据，利用 Canvas 2D 技术绘制出节点与连线，让用户无需安装 Project Graph 软件即可在笔记库中直接审阅项目结构。该插件严格遵循只读原则，不修改原文件、不执行脚本且完全离线运行，确保了数据的安全性与纯净性。

典型的使用场景包括快速预览项目进度和将图表嵌入文档。例如，当收到同事发来的 `.prg` 文件时，你可以直接双击打开，通过滚轮缩放或拖动平移来检查整体布局；或者在撰写项目周报时，利用 Ribbon 按钮或代码块将特定阶段的图表预览嵌入 Markdown 笔记中，方便团队在文档内直接查看关键节点，无需切换软件。

相比同类工具，PRG Viewer 的最大特色在于其极致的轻量与安全。它仅支持 `2.7.0` 版本的文件，专注于渲染文本、章节、点、线等六种核心对象，避免了复杂依赖。插件完美适配 Obsidian 的亮暗主题，并提供了独特的“收起”功能，可将嵌入预览压缩为 40px 高的横条，极大节省笔记空间。此外，它支持多种路径引用方式，并严格限制文件访问范围，拒绝越权访问，体现了对隐私的尊重。

使用前需注意，该插件不支持编辑、导出或搜索功能，且仅兼容特定版本的文件，旧版文件无法直接打开。它目前仅针对桌面端优化，移动端未经验证。如果你需要修改图表内容、处理包含图片或涂鸦的复杂文件，或者期望像素级还原 Project Graph 的视觉效果，这款插件可能无法满足需求。它更适合那些只需快速查看和分享静态项目结构图的轻量级用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


