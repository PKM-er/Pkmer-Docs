---
uid: 1796981846372001
title: "Obsidian 插件：Canvas in Flow"
tags: ["界面优化", "白板", "效率工具", "obsidian插件"]
description: "在画布中缩小视图时，保持原始卡片布局可见。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Canvas in Flow

> [!Note] 插件名片
> - 插件名称：Canvas in Flow
> - 插件作者：menomemo
> - 插件说明：在画布中缩小视图时，保持原始卡片布局可见。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['界面优化', '白板', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/menomemo/obsidian-canvas-in-flow)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?canvas-lod)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/menomemo/obsidian-canvas-in-flow/master/README.md)



## 概述

Canvas in Flow 解决了 Obsidian 画布在缩小视图时文字变得不可读、布局混乱的痛点。它允许你在同一画布上流畅地阅读、编辑和绘图，核心能力是保持卡片原始布局在缩放时的可见性。即使将视图缩小至 21%，卡片内的标题、列表、链接和图片依然保持原有排版，且不同长度的笔记在相同缩放级别下拥有统一的正文字号，让你能清晰看到卡片间的逻辑关系，再双击放大即可无缝继续编辑。

想象你正在整理一份复杂的课程笔记，画布上散布着数十张卡片。你可以先缩小视图，快速检查整体结构和卡片间的箭头连接，确认逻辑通顺后，再双击某张卡片放大阅读细节。此时，你可以直接用笔在文字下划线或圈注重点，这些标记会跟随文字移动。例如，当你把“first draft”改为“first rough draft”时，原本的下划线会自动拉伸以覆盖新词；若卡片变窄导致文字换行，圆圈标记也会智能地分裂到两行，始终贴合内容。

相比原生画布或其他插件，该工具最大的特色在于“墨迹跟随文本”的智能机制，以及独立的功能容错设计。即使比例缩放功能因故无法启动，绘图功能依然可用；“复制卡片”与“重复”功能也是独立运行的，确保在极端情况下你仍能复制卡片到其他画布。此外，它支持将 Excalidraw 图形嵌入卡片或画布，且界面语言会随 Obsidian 设置自动切换，中文用户可获得原生中文标签体验。

需要注意的是，该插件主要增强现有画布体验，并非替代画布功能，因此不适合那些完全不需要在画布上进行手写批注或复杂布局管理的用户。使用前请确保 Obsidian 版本满足最低要求，并留意插件尚未经过官方人工审核。若遇到功能异常，可通过命令面板运行“Probe the open canvas”来诊断当前缩放级别和功能状态，以便快速定位问题。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


