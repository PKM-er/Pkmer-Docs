---
uid: 1796981880417006
title: "Obsidian 插件：Readable"
tags: ["图片与PDF", "文件管理", "效率工具", "文字处理", "obsidian插件"]
description: "将 PDF、扫描件、录音和 Office 文件一键转为笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Readable

> [!Note] 插件名片
> - 插件名称：Readable
> - 插件作者：LyraGen
> - 插件说明：将 PDF、扫描件、录音和 Office 文件一键转为笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '文件管理', '效率工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/lyra-gen/readable)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?readable)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/lyra-gen/readable/master/README.md)



## 概述

Readable 将 PDF、扫描件、录音及 Office 文档转化为结构化的 Markdown 笔记。它利用本地模型自动提取文件内容，生成包含标题、标签和摘要的笔记，并嵌入原文、表格及图片。所有处理均在本地完成，无需联网上传数据，确保隐私安全。生成的笔记为纯文本格式，能被 Obsidian 搜索及 AI 工具直接索引，解决了非文本文件难以检索和复用的痛点。

典型场景包括整理会议录音和归档技术文档。例如，将一段 MP3 会议录音拖入库中，Readable 会调用 Whisper 模型生成逐字稿，并自动提炼出关键决议作为笔记摘要；或者将一份复杂的 Excel 报表导入，插件会提取其中的数据表格并保留格式，同时根据内容自动打上“季度财务”等标签，方便后续通过关键词快速定位。

相比仅做 OCR 或简单转码的工具，Readable 的核心优势在于“语义理解”与“全本地化”。它不仅提取文字，还通过本地 LLM 生成智能摘要和标签，让搜索从“文件名匹配”升级为“内容语义匹配”。此外，它支持接入 Ollama 或 LM Studio 等现有本地模型服务，无需额外部署复杂环境，且完全离线运行，无遥测、无账号、无付费层级，适合对数据隐私有极高要求的用户。

使用前需注意硬件门槛：推荐16GB 以上内存以流畅运行默认模型，且首次安装需下载约 2GB 的 Docling 引擎及数 GB 的模型文件，占用较多磁盘空间。该插件仅支持桌面端，移动端不可用。如果你只需要简单的 PDF 转文本，或希望使用云端 API 处理超大文件，Readable 可能显得笨重；它更适合希望将非结构化数据彻底转化为可检索、可编辑笔记的本地化工作流用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


