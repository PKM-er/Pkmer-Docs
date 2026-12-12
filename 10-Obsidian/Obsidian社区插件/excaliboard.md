---
uid: 1796981851727000
title: "Obsidian 插件：Excaliboard"
tags: ["白板", "图表与可视化", "编辑工具", "obsidian插件"]
description: "在仓库里用 Excalidraw 编辑器画画吧。每幅画都存成一个普通的 .excalidraw 文件，excalidraw.com 能直接打开，而且只有当你改动它时才会写入。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Excaliboard

> [!Note] 插件名片
> - 插件名称：Excaliboard
> - 插件作者：Wilson Neto
> - 插件说明：在仓库里用 Excalidraw 编辑器画画吧。每幅画都存成一个普通的 .excalidraw 文件，excalidraw.com 能直接打开，而且只有当你改动它时才会写入。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['白板', '图表与可视化', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/wilsonneto-swe/excaliboard-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?excaliboard)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/wilsonneto-swe/excaliboard-obsidian/master/README.md)



## 概述

Excaliboard 允许你在 Obsidian 中直接使用官方 Excalidraw 编辑器绘制图形。它生成的每个绘图都是标准的 `.excalidraw` JSON 文件，与 excalidraw.com 完全兼容，这意味着你的图形可以轻松在网页端打开、通过 Git 进行版本控制，或随笔记库同步。该插件不引入任何私有格式，也不在文件中添加额外数据，确保你的绘图始终是纯净、可移植的标准文件。

典型场景包括绘制系统架构图或整理思维导图。例如，你可以利用内置的 15 种系统设计图形（如数据库、队列、LLM 等），快速搭建清晰的技术拓扑图；或者在笔记中通过链接直接跳转到特定绘图，实现文档与视觉内容的无缝衔接。由于绘图就是普通文件，你可以像管理笔记一样管理这些图形，无需担心格式封闭或数据丢失。

相比同类插件，Excaliboard 的核心特色在于其“零网络依赖”与“按需写入”机制。编辑器及字体完全内置，无需联网即可使用，保护了隐私并提升了离线可用性。此外，它只在内容发生实际更改时才写入文件，打开、滚动或缩放操作不会触发保存，避免了不必要的文件变动。它还提供了会话备份机制，确保即使在意外退出时也能防止绘图损坏，且支持在图形上添加指向笔记或网页的链接。

需要注意的是，该插件在移动端仅支持只读查看，编辑功能仅限桌面端使用。如果你需要双向链接笔记与图形、OCR 识别、LaTeX 支持或复杂的脚本自动化，Excaliboard 并不具备这些功能。此外，它不包含 Excalidraw 的 AI 工具和 Mermaid 导入功能。对于追求极致轻量、标准文件格式兼容性及离线绘图体验的用户，这是一个理想选择；但依赖高级交互或移动端编辑的用户可能需要考虑其他方案。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


