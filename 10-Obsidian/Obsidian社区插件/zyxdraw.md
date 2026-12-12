---
uid: 1796981897774000
title: "Obsidian 插件：Zyx Draw"
tags: ["图表与可视化", "编辑工具", "编程与脚本", "obsidian插件"]
description: "SVG 超集。图形编辑器与“代码即绘图”的完美结合。—— 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Zyx Draw

> [!Note] 插件名片
> - 插件名称：Zyx Draw
> - 插件作者：Kapil Sharma
> - 插件说明：SVG 超集。图形编辑器与“代码即绘图”的完美结合。—— 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '编辑工具', '编程与脚本', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kapilsharma/ZyxDraw)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?zyxdraw)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kapilsharma/ZyxDraw/master/README.md)



## 概述

ZyxDraw 是一款 Obsidian 插件，它将“代码绘图”与“鼠标绘图”相结合，允许用户通过编写易读的文本或直接在画布上拖拽来创建图形，且两者始终保持同步。

**核心功能：**
*   **双向同步编辑：** 输入文本时图形即时更新；拖拽图形时，仅重绘发生变化的数值。*   **易读语法：** 使用类似英语的简短语句定义图形（如 `api is service(label="API", right-of=web 80)`），无需编程知识。
*   **AI 友好：** 文本简短且错误提示清晰，方便 AI 助手生成、修改图形并修复问题。
*   **通用导出：** 始终导出为纯 SVG 或 PNG 格式，确保文件在任何地方都能打开，且不再使用插件后图形依然保留。
*   **形状库复用：** 支持创建自定义形状并存入库中，可在不同绘图间共享使用。
*   **笔记集成：** 绘图文件以文本形式存储在 Vault 中，支持搜索、链接和嵌入。

**适用场景：**
该插件旨在作为笔记辅助工具，用于绘制系统设计图、应用线框图、故事结构图（如英雄之旅）或矢量插画（如翠鸟、泰迪熊）。它不试图取代专业的绘图或设计软件，而是与它们共存，满足快速记录和可视化需求。

**技术细节：**
*支持路径绘制（线条、曲线、弧线），并可将路径步骤化编写以提高可读性。
*   提供语法高亮、自动补全、错误下划线提示及布局错误提示（如文本溢出、形状出界）。
*   提供形状面板、属性面板、图层管理及帮助选项卡。
*   提供 npm 包 `@zoeynyxx/zyxd`，支持命令行检查（`check`）和渲染（`render`）。

**注意：**
该插件尚未经过 Obsidian 官方手动审查。安装前可在浏览器中试用其在线演示。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


