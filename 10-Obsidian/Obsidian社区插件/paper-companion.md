---
uid: 1796981876630006
title: "Obsidian 插件：Paper Companion"
tags: ["zotero", "学术与科研", "自动化与AI", "搜索与排序", "效率工具", "obsidian插件"]
description: "按语义搜索你的 Zotero 文献库，创建文献笔记，并通过本地模型（Ollama）获取带页码引用的阅读笔记及针对任意论文的解答。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Paper Companion

> [!Note] 插件名片
> - 插件名称：Paper Companion
> - 插件作者：Tony Peonio
> - 插件说明：按语义搜索你的 Zotero 文献库，创建文献笔记，并通过本地模型（Ollama）获取带页码引用的阅读笔记及针对任意论文的解答。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['zotero', '学术与科研', '自动化与AI', '搜索与排序', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tonypeonio/obsidian-paper-companion)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?paper-companion)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tonypeonio/obsidian-paper-companion/master/README.md)



## 概述

Paper Companion 专为使用 Zotero 管理文献的研究者设计，核心功能是实现基于语义的本地文献检索与自动化笔记生成。它通过嵌入整个 Zotero 库的标题和摘要，让用户能用自然语言（如“关于蛋白质折叠的论文”）精准查找文献，而非仅依赖关键词。同时，插件能自动为每篇论文创建包含元数据、引用格式和摘要的结构化文献笔记，并调用本地模型生成带有页码引用的阅读笔记，确保所有数据处理均在本地完成，无需上传云端。

典型场景包括快速定位模糊记忆中的文献，例如当你只记得某篇论文讨论了“注意力机制在折叠中的应用”时，语义搜索能直接命中目标，无需回忆具体标题。另一个场景是深度阅读辅助：打开某篇论文的文献笔记后，运行“撰写阅读笔记”命令，插件会逐页解析 PDF，自动提取主张、方法、数据、结果、局限性等关键信息，并在每个要点后标注具体页码（如 [p. 12]），方便后续引用和核对。

相比同类插件，其最大特色在于完全离线且注重引用准确性。它不依赖外部 API 或账号，所有计算由本地 Ollama 模型执行，保护数据隐私。此外，它生成的阅读笔记强制包含页码引用，解决了 AI 生成内容常出现的“幻觉”或无法溯源问题。插件还具备“跨论文查找引文”功能，可针对一个问题从整个库中检索最相关的几篇论文，并提取原文句子及页码，极大提升了文献综述的效率。

使用前需注意，该插件仅支持桌面版 Obsidian，且要求 Zotero 7 及以上版本开启本地 API，或提供 CSL JSON 导出文件作为备选。你需要在本地安装 Ollama 并拉取特定的聊天和嵌入模型，这对硬件有一定要求。如果你主要使用移动端 Obsidian，或者不希望配置本地模型环境，仅依赖云端服务的用户，此插件可能不适合你。此外，它侧重于文献管理和阅读辅助，不具备直接编辑 PDF 或复杂的文献计量分析功能。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


