---
uid: 1796981857870005
title: "Obsidian 插件：Ink Notebook"
tags: ["图片与PDF", "学术与科研", "自动化与AI", "编辑工具", "obsidian插件"]
description: "在类纸页面上手写，专为电子墨水平板打造。借助 Azure OCR 将手写内容转为 Markdown，让手绘图形实时保留在文本页中，支持 PDF 批注以及导入 arXiv 论文。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Ink Notebook

> [!Note] 插件名片
> - 插件名称：Ink Notebook
> - 插件作者：Stefan Mayer
> - 插件说明：在类纸页面上手写，专为电子墨水平板打造。借助 Azure OCR 将手写内容转为 Markdown，让手绘图形实时保留在文本页中，支持 PDF 批注以及导入 arXiv 论文。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '学术与科研', '自动化与AI', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/stefanmayer06/Obsidian-writing-for-eink)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ink-notebook)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/stefanmayer06/Obsidian-writing-for-eink/master/README.md)



## 概述

Ink Notebook 专为电子墨水屏设备设计，旨在解决在 Obsidian 中手写笔记的体验痛点。它提供类似 Boox Notes 的纸质书写页面，支持钢笔、铅笔等多种笔触及压感识别。核心功能在于将手写内容通过 Azure OCR 实时转换为 Markdown 文本，同时保留手绘图形为动态对象，实现“手写”与“文本”的双向同步，让用户既能享受手写乐趣，又能获得结构化数据的便利性。

典型场景包括会议记录与学术阅读。例如，在参加研讨会时，你可以直接在带格线的页面上快速记录要点，随后切换到文本页查看自动生成的 Markdown 笔记，其中的链接和任务列表可直接编辑。另一个场景是处理 arXiv 论文，插件允许直接导入论文 PDF，在页面上进行高亮、圈注和手写批注，最后导出带有完整注释的 PDF 或整个笔记本，无需在多个应用间切换。

相比同类插件，Ink Notebook 的最大特色是内置独立笔引擎，无需依赖 Excalidraw 等外部库，确保在电子墨水屏上的书写流畅度。它支持将 Mermaid 图表和 Excalidraw 图形库转化为可移动、可填充的墨水对象，且所有页面本质上是两个 Markdown 文件，完美兼容 Obsidian 的双向链接、属性及日常笔记功能。此外，其黑白无动画的界面设计专为护眼优化，在彩色墨水屏上也能正确显示颜色。

使用前需注意，手写识别功能必须配置用户自有的免费 Azure API Key，插件本身不提供云端识别服务。该插件主要面向电子墨水平板用户，若你主要在普通 LCD 屏幕电脑或手机上使用，且不需要手写转文本功能，则可能无需安装。此外，Boox 设备的“即时墨水”功能需额外安装 Bridge 配套应用，目前处于测试阶段，非 Boox 用户无需关注此部分。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


