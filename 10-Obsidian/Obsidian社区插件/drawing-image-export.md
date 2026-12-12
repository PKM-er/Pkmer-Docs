---
uid: 1796981845148000
title: "Obsidian 插件：Automated Drawing Exporter"
tags: ["自动化与AI", "图片与PDF", "效率工具", "obsidian插件"]
description: "自动将 tldraw 绘图导出为 SVG 和 PNG 格式。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Automated Drawing Exporter

> [!Note] 插件名片
> - 插件名称：Automated Drawing Exporter
> - 插件作者：Anmol Dash
> - 插件说明：自动将 tldraw 绘图导出为 SVG 和 PNG 格式。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['自动化与AI', '图片与PDF', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/anmoldash98/drawing-image-export)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?drawing-image-export)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/anmoldash98/drawing-image-export/master/README.md)



## 概述

Automated Drawing Exporter 是一款专为 tldraw 社区插件设计的桌面伴侣工具，旨在解决矢量绘图难以直接嵌入笔记的痛点。它利用已安装的 tldraw 渲染器，自动将可编辑的 tldraw 图形导出为 SVG 和 PNG 格式的图片，并保存在源文件旁。用户可以选择透明、浅色或深色背景，确保导出的图像能完美融入不同主题的笔记页面中，实现从“可编辑草图”到“静态展示图”的无缝转换。

典型的使用场景包括在撰写技术文档或项目复盘时，需要将复杂的架构图或流程图以高清静态图片形式插入正文。例如，当你完成一个名为 `SystemDesign.md` 的 tldraw 绘图后，只需在笔记中引用 `![[SystemDesign.md.svg]]`，即可直接查看清晰的矢量图。另一个场景是制作演示文稿，通过导出带深色背景的 PNG 图片，确保在深色模式下的幻灯片或网页中，图表依然清晰可见且背景协调。

相比其他仅支持手动截图或单一格式的导出工具，该插件的核心特色在于“自动化”与“智能保护”。它支持在切换标签页后继续完成导出，无需全程盯着绘图窗口。更关键的是，它通过记录校验和来保护文件，如果检测到图片已被手动编辑、预先存在或通过同步服务修改，插件会自动跳过覆盖，避免意外丢失你的手动调整。此外，当源文件重命名时，新导出会跟随新名称，而旧图片保留在原路径，防止链接断裂。

需要注意的是，该插件必须与 tldraw 社区插件配合使用，且仅支持 Obsidian 桌面版。由于它依赖 tldraw 的内部接口，当 tldraw 插件更新时，可能需要等待本插件同步更新才能正常工作。此外，如果你需要导出带有复杂外部链接或动态交互效果的网页截图，或者希望导出其他格式（如 PDF），此插件并不适用。它专注于静态矢量与位图的自动同步，适合追求工作流自动化、不希望频繁手动保存图片的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


