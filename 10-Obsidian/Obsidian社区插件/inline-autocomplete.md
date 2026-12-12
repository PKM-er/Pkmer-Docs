---
uid: 1796981857964001
title: "Obsidian 插件：Inline Autocomplete"
tags: ["编辑工具", "效率工具", "文字处理", "obsidian插件"]
description: "快速离线地以内联幽灵文本和弹出建议的形式，自动补全单词、短语、笔记标题和代码片段。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Inline Autocomplete

> [!Note] 插件名片
> - 插件名称：Inline Autocomplete
> - 插件作者：blursedperf
> - 插件说明：快速离线地以内联幽灵文本和弹出建议的形式，自动补全单词、短语、笔记标题和代码片段。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编辑工具', '效率工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/blursedperf/obsidian-inline-autocomplete)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?inline-autocomplete)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/blursedperf/obsidian-inline-autocomplete/master/README.md)



## 概述

Inline Autocomplete 是一款专注于提升输入效率的离线自动补全插件，它通过内联幽灵文本和弹窗建议两种形式，帮助用户快速补全单词、短语、笔记标题及自定义片段。该插件完全基于本地运行，不依赖任何网络请求，确保在输入过程中数据隐私得到绝对保护，同时利用内置的约五万词英语词典和库内内容，实现即时响应的补全体验。

在典型使用场景中，当你撰写长文或整理知识库时，输入“spaced r”即可自动提示“repetition algorithms”，极大减少重复打字。此外，如果你经常使用特定的笔记模板，可以设置自定义片段，例如输入“callout”直接展开为标准的 Callout 语法结构，并自动将光标定位到需要填写内容的地方，让写作流程更加连贯。

相比同类插件，其核心特色在于极致的离线安全与智能上下文感知。插件内置了自动化离线审计机制，确保没有任何网络 API 调用，适合对隐私敏感或需要在断网环境下（如开卷考试）使用的用户。同时，它具备智能避让能力，在 Wikilinks、Markdown 链接或标签输入时会自动让位给 Obsidian 原生菜单，避免干扰，并支持根据前缀自动匹配大小写格式。

需要注意的是，为了提供基于库内容的建议，插件需要读取库中的 Markdown 文件以建立内存索引，但绝不会将数据写入磁盘或外传。如果你完全不需要基于库内容的补全，可以在设置中关闭相关源以停止文件读取。此外，该插件主要面向英文环境优化，虽然支持自定义词表，但对于纯中文输入的补全效果可能不如英文显著，且它不提供云端同步功能，仅适用于本地离线工作流。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


