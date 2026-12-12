---
uid: 1796981879174000
title: "Obsidian 插件：Prometheus"
tags: ["自动化与AI", "搜索与排序", "安全与隐私", "obsidian插件"]
description: "本地优先的 AI 聊天与语义搜索，直接在你的仓库里跑。不依赖云端 API。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Prometheus

> [!Note] 插件名片
> - 插件名称：Prometheus
> - 插件作者：Artemiadze
> - 插件说明：本地优先的 AI 聊天与语义搜索，直接在你的仓库里跑。不依赖云端 API。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '搜索与排序', '安全与隐私', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/artemiadze/prometheus)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?prometheus)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/artemiadze/prometheus/master/README.md)



## 概述

Prometheus 是一款专为 Obsidian 设计的本地优先 AI 助手，核心功能是在你的笔记库中实现基于语义的自然语言问答与搜索。它不依赖任何云端 API，而是通过本地运行的 Prometheus Runtime 和 Ollama 模型，将你的笔记进行向量化索引。当你提出问题时，插件会先在本地检索最相关的笔记片段，再将这些上下文交给本地大模型生成回答，确保所有数据处理均发生在你的设备上，彻底解决了对隐私安全敏感用户担心笔记泄露给第三方云服务的顾虑。

典型的使用场景包括快速回顾复杂的技术文档或项目笔记。例如，你可以直接询问“如何创建 Git 分支并推送？”，Prometheus 会从你的笔记中检索相关步骤，生成基于你个人笔记内容的回答，并附上具体的来源链接供你点击验证。另一个场景是当笔记库庞大且关键词难以精准匹配时，利用其语义搜索能力，通过描述含义而非精确关键词来定位那些措辞不同但意义相关的笔记，极大地提升了信息检索的效率。

相比其他同类插件，Prometheus 的最大特色在于其严格的“本地化”架构和“有据可依”的回答机制。它强制模型仅基于检索到的笔记上下文作答，如果笔记中缺乏足够信息，它会明确告知而非胡编乱造，有效避免了大模型常见的幻觉问题。此外，它支持增量索引，笔记更新时无需重建整个向量库，且允许用户自由选择已安装的任意 Ollama 模型，而非硬编码单一模型，提供了更高的灵活性和可控性。

需要注意的是，Prometheus 目前仅支持桌面端，移动端无法使用。使用前需先安装 Ollama 并下载本地模型，首次配置时需下载 Runtime 二进制文件。一旦设置完成，即可完全离线使用。它不适合需要移动端同步查询、或希望利用云端强大通用知识回答笔记外问题的用户，因为它的设计初衷是严格限定在本地笔记范围内的知识管理。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


