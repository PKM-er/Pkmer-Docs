---
uid: 1796981851753000
title: "Obsidian 插件：Excalidraw MCP"
tags: ["自动化与AI", "图表与可视化", "第三方工具集成", "白板", "obsidian插件"]
description: "通过本地 MCP 桥接，让 AI 智能体直接操控 Excalidraw 绘图，支持布局检查与图片导出。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Excalidraw MCP

> [!Note] 插件名片
> - 插件名称：Excalidraw MCP
> - 插件作者：quangliz
> - 插件说明：通过本地 MCP 桥接，让 AI 智能体直接操控 Excalidraw 绘图，支持布局检查与图片导出。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '图表与可视化', '第三方工具集成', '白板', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/quangliz/excalidraw-mcp-obsidian-plugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?excalidraw-mcp-antidian)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/quangliz/excalidraw-mcp-obsidian-plugin/master/README.md)



## 概述

Excalidraw MCP 让 AI 助手直接操控 Obsidian 中的 Excalidraw 画板，实现图形创建、编辑与布局校验。它通过本地 MCP 桥接协议，使 AI 能够绘制形状、添加文本、连接箭头，甚至生成 Mermaid 图表。每次编辑后，插件会自动检查图形重叠、文字溢出容器、箭头穿过无关方框或断连等布局问题，确保图表结构清晰规范。

典型场景如：让 AI 根据需求文档自动生成系统架构图，并自动调整元素对齐与间距；或让具备视觉能力的 AI 导出当前画板为 PNG/SVG 图片，直观检查渲染效果是否符合预期。你也可以让 AI 搜索特定文本或类型的元素，快速定位并修改复杂图表中的局部内容，无需手动在画板上逐个查找。

相比仅能生成代码或静态图片的插件，Excalidraw MCP 的核心优势在于“闭环验证”与“精细控制”。它不仅负责绘制，还内置布局检查工具，能主动发现并提示视觉缺陷；同时支持将导出的图像直接保存至 Vault 供 Markdown 引用。此外，它提供丰富的整理工具，如自动对齐、均匀分布、调整图层顺序及视口平移缩放，让 AI 生成的图表在视觉上更加整洁专业。

使用前需确保已安装并启用 Excalidraw 社区插件，且仅限桌面端使用。若你的 AI 客户端仅支持 stdio 协议，需额外下载 Node.js 脚本并配置环境，稍显繁琐。该插件不适合需要完全离线、无本地服务依赖的场景，也不适合对网络安全有极高要求、禁止本地端口监听的严格环境。若你只需简单的静态图片生成，无需 AI 实时交互编辑，此插件可能并非必需。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


