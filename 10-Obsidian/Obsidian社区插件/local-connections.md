---
uid: 1796981862591000
title: "Obsidian 插件：Local Connections"
tags: ["自动化与AI", "搜索与排序", "图谱", "obsidian插件"]
description: "通过本地 Ollama 嵌入模型，发现笔记和块之间的 vectorspace 关系。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Local Connections

> [!Note] 插件名片
> - 插件名称：Local Connections
> - 插件作者：Paul Durham
> - 插件说明：通过本地 Ollama 嵌入模型，发现笔记和块之间的 vectorspace 关系。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['自动化与AI', '搜索与排序', '图谱', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/alt-n1tro/local-connections)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?local-connections)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/alt-n1tro/local-connections/master/README.md)



## 概述

Local Connections 利用本地运行的 Ollama 嵌入模型，在 Obsidian 中构建笔记间的向量空间关系。它彻底摆脱了云端依赖，确保你的笔记数据永不离开本机，且无需支付任何订阅费用。插件的核心在于通过语义相似度，精准识别当前阅读笔记与其他笔记或段落之间的深层联系，而非仅仅依赖关键词匹配。

想象你正在撰写一篇长篇日记或技术文档，其中某一段落突然关联到了库中另一处毫不相干的旧笔记。此时，侧边栏的“Blocks”标签页会即时显示这些跨笔记的段落匹配，而“Notes”标签页则列出主题相关的其他文章。此外，“Pairs”标签页专门挖掘标题差异巨大但内容高度相似的笔记，帮你发现那些意想不到的知识连接，让碎片化的信息重新串联。

相比同类插件，Local Connections 主打极简与稳定，旨在解决部分竞品可能导致的图形冻结问题。它提供了独特的“Drift”功能，评估笔记标题与正文内容的契合度，以及“Gravity”功能，追踪你近期反复引用的核心笔记。所有索引过程均在本地完成，没有任何数据收集行为，用户拥有完全的控制权，界面设计去除了多余干扰，专注于内容本身。

需要注意的是，该插件仅支持 Windows、macOS 和 Linux 桌面端，无法在移动端使用。使用前必须在本机安装 Ollama 并下载约 1.2 GB 的 bge-m3 模型，且 Ollama 服务需保持运行状态。如果你的笔记库极大，首次索引可能需要较长时间，且内存占用会随笔记数量线性增长。如果你不需要语义搜索，或希望完全离线且不想配置本地模型环境，这款插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


