---
uid: 1796981850291006
title: "Obsidian 插件：Diagram Ink"
tags: ["图表与可视化", "编辑工具", "图片与PDF", "obsidian插件"]
description: "在本地编辑 PlantUML 和 Mermaid 图表，支持持久化文本草稿、缩放，以及导出为静态 HTML 或 PDF。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Diagram Ink

> [!Note] 插件名片
> - 插件名称：Diagram Ink
> - 插件作者：xczs666
> - 插件说明：在本地编辑 PlantUML 和 Mermaid 图表，支持持久化文本草稿、缩放，以及导出为静态 HTML 或 PDF。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '编辑工具', '图片与PDF', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/xczs666/obsidian-diagram-ink)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?diagram-ink)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/xczs666/obsidian-diagram-ink/master/README.md)



## 概述

Diagram Ink 允许你在 Obsidian 中直接查看和编辑 PlantUML 与 Mermaid 图表，核心在于支持双击图表标签进行原位文本修改，并自动保存草稿。它解决了传统插件仅能渲染静态图片、修改源码需切换代码块且易丢失上下文的痛点，让图表编辑像编辑普通文本一样流畅，同时保留了对主题颜色的适配。

典型场景包括快速修正流程图中的节点名称，或调整时序图里的对话内容。例如，当你在阅读笔记时发现某个步骤描述过时，只需双击该标签，输入新内容并按快捷键提交，无需手动定位代码块。另一场景是导出汇报材料，你可以一键将当前图表导出为独立的 HTML 或 PDF 文件，方便分享给不使用 Obsidian 的同事，且导出过程完全在本地完成。

相比同类插件，Diagram Ink 的特色在于其“草稿持久化”与“本地化渲染”机制。即使切换笔记或重启软件，未提交的修改也会保留为草稿，防止误操作导致内容丢失。此外，它不依赖远程渲染服务，所有处理均在本地执行，保护隐私且无网络延迟。对于 PlantUML 用户，它还能智能处理布局依赖，即使缺少部分图形库，序列图等基础功能依然可用。

使用前需注意，该插件目前仅支持桌面端，移动端和平板无法使用。若需完整体验 PlantUML 功能，需单独安装指定版本的 PlantUML 可执行文件及 Graphviz，插件本身不自动下载这些依赖。此外，它不适合需要频繁在移动端查看图表的用户，也不适合希望完全免配置、开箱即用的轻量级需求，因为环境配置稍显繁琐。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


