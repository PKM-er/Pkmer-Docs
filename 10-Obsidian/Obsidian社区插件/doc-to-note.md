---
uid: 1796981850667000
title: "Obsidian 插件：Doc to Note"
tags: ["图片与PDF", "文件管理", "文字处理", "效率工具", "obsidian插件"]
description: "把 PDF、Word、PowerPoint 和图片文件一键转成 Obsidian 笔记。插件会提取文本内容，保留原始文件，并将新生成的笔记直接丢进你的收件箱文件夹。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Doc to Note

> [!Note] 插件名片
> - 插件名称：Doc to Note
> - 插件作者：王咪咪卖尾巴
> - 插件说明：把 PDF、Word、PowerPoint 和图片文件一键转成 Obsidian 笔记。插件会提取文本内容，保留原始文件，并将新生成的笔记直接丢进你的收件箱文件夹。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图片与PDF', '文件管理', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/elowenmimi/doc-to-note)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?doc-to-note)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/elowenmimi/doc-to-note/master/README.md)



## 概述

Doc to Note 旨在解决将外部文档高效转化为 Obsidian 笔记的痛点。它支持将 PDF、Word、PowerPoint、纯文本及图片文件一键转换为 Markdown 笔记。核心功能在于精准提取正文内容，同时保留原文件并嵌入笔记中，确保随时可对照原文。转换后的新笔记会自动落入指定的收件箱文件夹，并附带包含来源、转换方式及导入时间的 Frontmatter 元数据，为后续的知识管理打下基础。

典型使用场景包括批量整理学习资料或工作文档。例如，当你下载了多篇 PDF 论文或收到一份 PPT 汇报时，只需将它们拖入插件面板，即可快速生成对应的笔记。另一场景是处理 Word 文档，插件能保留标题层级和表格结构，避免手动复制粘贴导致的格式错乱，让你能专注于内容提炼而非格式调整。

相比同类工具，Doc to Note 的特色在于其稳健性与透明化流程。它提供实时日志反馈，即使文本抽取失败，也会生成带有原文件附件的笔记，确保资料不丢失。此外，它允许自定义目标文件夹和原文件存储路径，默认配置便于衔接其他分类插件。这种“原文嵌入+元数据标记”的设计，使得笔记既独立又与源文件紧密关联，提升了文献管理的可靠性。

使用前需注意，该插件仅限桌面版使用，且依赖本地安装的 Python 3 环境及特定库。它不适合处理扫描版 PDF 或需要 OCR 识别的图片，这类文件仅会被作为附件保存而无文字内容。旧版 .doc 格式也不支持，需先转换为 .docx。如果你主要依赖移动端或需要复杂的版面还原，此插件可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


