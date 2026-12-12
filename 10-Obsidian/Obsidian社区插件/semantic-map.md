---
uid: 1796981885058001
title: "Obsidian 插件：Semantic Map"
tags: ["图谱", "搜索与排序", "自动化与AI", "obsidian插件"]
description: "利用缓存的嵌入向量，查找并可视化相关的 Markdown 笔记。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Semantic Map

> [!Note] 插件名片
> - 插件名称：Semantic Map
> - 插件作者：nkyeah
> - 插件说明：利用缓存的嵌入向量，查找并可视化相关的 Markdown 笔记。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图谱', '搜索与排序', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nkyeah/obsidian-semantic-map)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?semantic-map)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nkyeah/obsidian-semantic-map/master/README.md)



## 概述

Semantic Map 通过计算笔记的向量嵌入，在右侧边栏顶部展示当前笔记周围语义最相关的 10 篇笔记。它解决了传统关键词搜索难以发现隐性关联的问题，利用缓存机制避免重复计算，让笔记间的深层逻辑联系以可视化图谱的形式直观呈现，帮助用户快速梳理知识脉络。

想象你正在撰写一篇关于“机器学习”的长文，插件会自动在图谱中显示与之语义相近的“神经网络”或“数据预处理”笔记，即使这些笔记中没有出现完全相同的词汇。或者当你回顾旧笔记时，它能即时提示那些在主题上高度相关但平时容易被忽略的条目，辅助你构建更紧密的知识网络。

相比仅依赖文本匹配的插件，Semantic Map 默认使用轻量级本地编码器，无需联网即可运行，保护隐私且响应迅速。若需更精准的语义理解，它支持切换至 SiliconFlow 等远程模型。此外，图谱采用固定距离层级展示相似性，支持鼠标滚轮缩放，并在状态栏实时反馈编码进度，兼顾了性能与交互体验。

使用远程模型时，插件会将笔记开头部分发送至指定 API 端点，因此涉及敏感信息的用户应谨慎选择或坚持使用离线模式。该插件主要服务于发现笔记间关联，并不适合用于大规模全文检索或需要精确匹配特定短语的场景。若你的工作流完全依赖离线环境且对语义深度要求不高，内置的本地编码器是最佳选择；反之，若对隐私极度敏感且无法接受任何数据外发，则需权衡是否启用远程服务。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


