---
uid: 1796981857918000
title: "Obsidian 插件：InkMagix"
tags: ["自动化与AI", "图片与PDF", "图表与可视化", "文字处理", "obsidian插件"]
description: "利用 Claude 将手写照片、白板内容或图表转换为 Markdown 笔记，支持 Mermaid 图表或 draw.io 文件。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：InkMagix

> [!Note] 插件名片
> - 插件名称：InkMagix
> - 插件作者：Yaman
> - 插件说明：利用 Claude 将手写照片、白板内容或图表转换为 Markdown 笔记，支持 Mermaid 图表或 draw.io 文件。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '图片与PDF', '图表与可视化', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/yamanor/obsidian-inkmagix)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?inkmagix)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/yamanor/obsidian-inkmagix/master/README.md)



## 概述

InkMagix 是一款利用 Claude 大模型将手写笔记、白板照片或图表图片转化为 Obsidian 内容的工具。它支持两种主要输出格式：一种是包含 Mermaid 代码块的 Markdown 笔记，另一种是可编辑的 draw.io 文件。该插件在桌面端和移动端均可使用，核心功能在于通过 AI 识别图像中的文字与图形结构，自动重建为数字化的笔记或图表，从而省去手动录入和重绘的繁琐过程。

典型使用场景包括将纸质手写笔记数字化，或把会议白板上的系统架构图转化为可维护的数字资产。例如，你可以拍摄一张画在方格纸上的手绘系统图，选择 Mermaid 格式转换后，获得一篇包含清晰 Mermaid 图表的 Obsidian 笔记；若选择 draw.io 格式，则生成一个可在专业编辑器中进一步调整细节的 .drawio 文件，适合需要后续频繁修改图表结构的用户。

相比同类插件，InkMagix 的特色在于同时支持 Mermaid 和 draw.io 两种输出，且允许用户选择不同的 Claude 模型（如 Opus、Sonnet 或 Haiku）以平衡精度与成本。它具备图像预处理能力，会自动调整方向、填充透明背景并压缩图片大小以优化 API 调用效率。此外，插件提供“保留原图”选项，可将原始照片嵌入笔记中作为参考，方便对照检查转换结果的准确性。

使用前需注意，该插件需要配置 Anthropic API Key，且每次转换都会产生 API 调用费用，具体金额取决于所选模型和图像复杂度。由于转换过程依赖云端处理，图片会被发送至 Anthropic 服务器，不适合对数据隐私有极高要求或完全离线使用的场景。另外，draw.io 输出文件需配合其他插件或桌面软件打开，HEIC 格式图片在桌面端需先转为 JPEG 或 PNG 才能正常处理。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


