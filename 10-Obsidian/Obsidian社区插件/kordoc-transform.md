---
uid: 1796981860234000
title: "Obsidian 插件：KorDoc Transform"
tags: ["文字处理", "图片与PDF", "数据处理", "第三方工具集成", "obsidian插件"]
description: "将韩文 HWP、HWPX 和 HWPML 文档，以及 PDF、Excel、Word 和 PowerPoint 文件转换为 Markdown，支持 HWPX 的预览与编辑，并可在离线状态下将 Markdown 导出为 HWPX。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：KorDoc Transform

> [!Note] 插件名片
> - 插件名称：KorDoc Transform
> - 插件作者：everydaymind
> - 插件说明：将韩文 HWP、HWPX 和 HWPML 文档，以及 PDF、Excel、Word 和 PowerPoint 文件转换为 Markdown，支持 HWPX 的预览与编辑，并可在离线状态下将 Markdown 导出为 HWPX。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文字处理', '图片与PDF', '数据处理', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/everydaymind/obsidian-kordoc-transform)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?kordoc-transform)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/everydaymind/obsidian-kordoc-transform/master/README.md)



## 概述

KorDoc Transform 是一款专为处理韩国办公文档设计的本地转换工具，核心功能是将 HWP、HWPX、HWPML、PDF、Excel、Word 及 PowerPoint 文件直接转换为 Obsidian 中的 Markdown 笔记。它不仅能保留表格、脚注和标题结构，还能自动提取图片并支持批量转换或文件夹监控。此外，该插件允许用户直接在 Obsidian 内预览和编辑 HWPX 文件，并将修改后的 Markdown 笔记离线导出为 HWPX 格式，所有转换过程均在本地完成，无需联网。

典型使用场景包括整理韩文资料或处理跨国办公文档。例如，当你收到一份包含复杂表格的韩文 HWPX 报告时，可以一键将其转为 Markdown，方便在 Obsidian 中检索和编辑；或者在撰写完笔记后，直接导出为符合官方文档预设（如纸张大小、字体、审批框）的 HWPX 文件，无需切换至韩国专用软件。对于需要频繁在韩中办公环境间切换的用户，这种无缝的工作流能显著减少格式转换带来的繁琐操作。

相比同类插件，KorDoc Transform 的最大特色在于其强大的离线能力和对 HWPX 格式的双向支持。它内置了完整的转换引擎，无需依赖外部服务，确保隐私安全。除了基础转换，它还提供了文档对比、表单字段分析、印章放置、个人信息公开以及生成 RAG 数据块等高级工具。此外，插件支持通过本地 MCP 服务器或 agentinterop 协议与 AI 代理交互，让 AI 能够读取文档信息，进一步提升了自动化处理文档的效率。

使用前需注意，该插件仅支持桌面版 Obsidian，且 HWPX 编辑功能仅限修改文本，无法重构文档结构，也不支持生成旧版 HWP 5.0 二进制文件。若文档包含复杂布局、手写内容或扫描页，且未安装可选的 OCR 组件（仅支持 Windows x64），转换质量可能受限，需手动修正。此外，处理大型文档时，由于在主线程运行，Obsidian 界面可能会出现短暂卡顿。如果你主要处理的是纯文本或简单格式，且不需要韩文文档的特殊格式支持，则可能不需要安装此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


