---
uid: 1796981843670000
title: "Obsidian 插件：Advanced HTML Export"
tags: ["发布工具", "文件管理", "效率工具", "obsidian插件"]
description: "将笔记导出为功能强大的独立 HTML 文件。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Advanced HTML Export

> [!Note] 插件名片
> - 插件名称：Advanced HTML Export
> - 插件作者：fnumatic
> - 插件说明：将笔记导出为功能强大的独立 HTML 文件。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['发布工具', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/fnumatic/obsidian-advanced-html-export)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?advanced-html-export)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/fnumatic/obsidian-advanced-html-export/master/README.md)



## 概述

Advanced HTML Export 将 Obsidian 笔记转换为完全自包含的 HTML 文件，彻底解决分享时链接失效或样式缺失的痛点。它不仅能导出单篇笔记，还能将整个互相关联的笔记网络打包成一个便携文件，内置所有 CSS 与资源，确保在任何浏览器中打开都能获得一致且完整的阅读体验。

典型场景包括向非 Obsidian 用户分享技术文档或课程材料。例如，你可以将包含 Dataview 表格、Kanban 看板甚至 Excalidraw 手绘图的复杂笔记，一键导出为单个 HTML 文件发送给朋友。对方无需安装任何软件，直接双击文件即可浏览，且能通过侧边栏在多篇关联笔记间无缝跳转，如同使用单页应用般流畅。

相比 Obsidian 内置导出功能，该插件的核心优势在于对插件渲染结果的完整保留。它能准确捕捉并导出其他插件生成的动态内容，如数据库视图或图表，同时生成极小体积的 HTML 文件。此外，它支持通过 frontmatter 精细控制导出行为，包括按标签、文件夹或特定链接排除笔记，以及自定义时间戳文件名，满足归档与版本管理的细粒度需求。

使用前需注意，若需导出 Excalidraw 图形，必须先在 Excalidraw 插件中开启“导出为原生 SVG”选项，否则图形可能显示为空。该插件不适合需要频繁在线协作编辑的场景，因为导出结果是静态文件。此外，虽然支持自动保存至指定文件夹，但默认行为仍是浏览器下载，需手动配置以避免每次导出都弹出保存对话框。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


