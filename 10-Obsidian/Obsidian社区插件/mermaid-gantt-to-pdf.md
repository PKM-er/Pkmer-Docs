---
uid: 1796981866278001
title: "Obsidian 插件：MermaidGantt2PDF"
tags: ["图表与可视化", "图片与PDF", "自动化与AI", "obsidian插件"]
description: "检测到变更时，自动将 Mermaid 甘特图导出为 PDF。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：MermaidGantt2PDF

> [!Note] 插件名片
> - 插件名称：MermaidGantt2PDF
> - 插件作者：zak799
> - 插件说明：检测到变更时，自动将 Mermaid 甘特图导出为 PDF。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '图片与PDF', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zak799/MermaidGantt2PDF)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?mermaid-gantt-to-pdf)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zak799/MermaidGantt2PDF/master/README.md)



## 概述

MermaidGantt2PDF 旨在解决 Obsidian 中 Mermaid 甘特图难以直接分享或打印的痛点。它通过监听指定 Markdown 文件的变化，自动将渲染好的甘特图导出为 PDF 格式。除了自动化导出，它还支持通过命令面板手动触发导出，并允许用户自定义图表源文件和 PDF 输出的具体路径，生成的文件会直接保存在你的 Vault 库中，方便随时调用或分享。

典型的使用场景是项目进度管理。例如，你可以创建一个包含 DataviewJS 甘特图代码的笔记，将其路径配置为插件的源文件。当你修改项目任务的时间节点或状态后，插件会在短暂延迟后自动更新对应的 PDF 文件。另一个场景是定期汇报，你可以将生成的 PDF 直接发送给团队或客户，无需每次手动截图或复制粘贴，确保接收者看到的始终是最新的项目进度视图。

相比其他仅支持静态图片导出的插件，MermaidGantt2PDF 的核心优势在于“自动检测变更”与“PDF 直接生成”的结合。它依赖于 Dataview 插件环境，能够精准识别 DataviewJS 块中的甘特图渲染结果，避免了手动操作带来的遗漏。这种自动化机制特别适合那些频繁更新计划、需要保持文档与代码同步的场景，减少了重复劳动，提高了工作流的连贯性。

使用前请注意，该插件强依赖 Dataview 插件，且要求甘特图必须位于 DataviewJS 代码块内，普通的 Mermaid 代码块可能无法被识别。此外，它主要面向需要频繁更新和自动同步 PDF 的用户。如果你的需求仅是偶尔将静态图表转为图片，或者不使用 Dataview 插件，那么此插件可能并非最佳选择，且其自动化导出功能在文件变动频繁时可能会产生短暂的延迟。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


