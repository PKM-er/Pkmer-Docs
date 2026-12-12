---
uid: 1796981886152005
title: "Obsidian 插件：SoftMatcha Search"
tags: ["搜索与排序", "移动端优化", "效率工具", "obsidian插件"]
description: "快速、强大的本地向量搜索。不仅能匹配精确词汇，还能找到语义相关的段落，并高亮显示匹配内容。支持英语和日语，兼容桌面端和移动端。无需 API 密钥或服务器。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：SoftMatcha Search

> [!Note] 插件名片
> - 插件名称：SoftMatcha Search
> - 插件作者：Yuiga Wada
> - 插件说明：快速、强大的本地向量搜索。不仅能匹配精确词汇，还能找到语义相关的段落，并高亮显示匹配内容。支持英语和日语，兼容桌面端和移动端。无需 API 密钥或服务器。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['搜索与排序', '移动端优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/yuigawada/obsidian-softmatcha)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?softmatcha-search)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/yuigawada/obsidian-softmatcha/master/README.md)



## 概述

SoftMatcha Search 是一款专为 Obsidian 打造的本地向量搜索插件，旨在解决用户因遗忘确切词汇而无法定位笔记内容的问题。它通过结合精确匹配与基于相似度的短语搜索，能够识别同义词及表达变体，从而找到相关段落。该插件完全在本地运行，无需 API 密钥或外部服务器，支持英语和日语，并兼容桌面端与移动端，确保搜索过程快速且私密。

想象一下，你记得某篇笔记里提到过“咖啡”和“提神”，但忘记了具体是“美式”还是“拿铁”，或者日语笔记中关于“会议”的不同表述。SoftMatcha Search 能帮你跨越这些词汇障碍，直接高亮显示相关片段。找到目标后，你可以选择在新标签页打开原文，或通过键盘快捷键直接插入双链，无缝衔接后续写作，保持心流不断。

相比传统关键词搜索，该插件的核心特色在于其底层采用 Rust 和 WebAssembly 技术，并在后台工作线程中执行，极大提升了响应速度。它允许用户独立启用英语或日语模型，若两者均关闭，则退化为纯精确搜索。此外，搜索结果不仅提供高亮摘录，还支持直接导航至源文件的具体行号，这种精准定位能力在同类插件中颇具竞争力。

使用前需注意，首次启用特定语言搜索时，插件会在后台自动从 GitHub 下载对应的语言模型，之后即可离线使用，且笔记与查询数据绝不上传。如果你主要依赖简单的全文精确匹配，或者不需要跨语言、跨同义词的模糊搜索能力，那么这款插件可能显得功能过剩。此外，由于涉及模型下载，初始设置可能需要少量网络带宽和时间。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


