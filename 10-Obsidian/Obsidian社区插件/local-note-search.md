---
uid: 1796981862675000
title: "Obsidian 插件：Local Note Search"
tags: ["搜索与排序", "自动化与AI", "第三方工具集成", "obsidian插件"]
description: "按语义搜索你的笔记，查看相关笔记，并针对它们提问，使用运行在你本地 Ollama 中的模型。笔记文本仅发送到你设置的 Ollama 地址。- 此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Local Note Search

> [!Note] 插件名片
> - 插件名称：Local Note Search
> - 插件作者：Jack Elieson
> - 插件说明：按语义搜索你的笔记，查看相关笔记，并针对它们提问，使用运行在你本地 Ollama 中的模型。笔记文本仅发送到你设置的 Ollama 地址。- 此插件未经 Obsidian 官方人工审核。
> - 插件分类：['搜索与排序', '自动化与AI', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jackelieson/obsidian-local-note-search)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?local-note-search)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jackelieson/obsidian-local-note-search/master/README.md)



## 概述

Local Note Search 让 Obsidian 的搜索不再局限于精确匹配关键词，而是基于语义理解来查找笔记内容。它通过本地运行的 Ollama 模型，将笔记内容转化为向量数据，从而识别出与搜索意图在含义上最接近的段落。除了常规搜索，该插件还支持直接向笔记库提问，由聊天模型基于相关段落生成答案，并自动关联到具体的来源位置，同时能展示与当前打开笔记在语义上相关的其他笔记。

典型场景包括查找那些没有直接包含搜索词但内容相关的笔记。例如，搜索“昆虫破坏我的蔬菜”时，即使笔记中没有这些确切词汇，插件也能找到关于“番茄花园”中“角虫”的段落。另一个场景是快速回顾信息，比如输入“机油 0W-20”，插件会列出所有包含该具体型号机油的段落，并按语义相关性排序，方便你快速定位特定技术细节或记录。

相比依赖云端 API 的同类插件，Local Note Search 的核心优势在于完全本地化运行，笔记文本仅发送到你自行配置的 Ollama 地址，不经过任何第三方云服务，极大提升了隐私安全性。此外，它支持在手机上使用，只要设备能连接到运行 Ollama 的计算机即可。插件代码简洁，无外部依赖，且索引构建后仅对修改过的笔记进行更新，兼顾了性能与数据隐私。

使用前需注意，你需要自行安装并运行 Ollama，并下载嵌入模型（如 embeddinggemma）及可选的聊天模型。首次构建索引耗时较长，且每个设备需独立建立索引，因为索引数据不随 Vault 同步。如果你不需要语义搜索，仅依赖精确关键词匹配，或者无法在本地或内网部署 Ollama 服务，这款插件可能并不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


