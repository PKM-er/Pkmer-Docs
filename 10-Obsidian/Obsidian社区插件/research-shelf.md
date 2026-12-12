---
uid: 1796981881761000
title: "Obsidian 插件：Research Shelf"
tags: ["学术与科研", "搜索与排序", "图片与PDF", "效率工具", "obsidian插件"]
description: "按关键词搜索公开研究报告，并将其保存为 Markdown 笔记，包含 PDF 中的文本和图片。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Research Shelf

> [!Note] 插件名片
> - 插件名称：Research Shelf
> - 插件作者：reallygood83
> - 插件说明：按关键词搜索公开研究报告，并将其保存为 Markdown 笔记，包含 PDF 中的文本和图片。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['学术与科研', '搜索与排序', '图片与PDF', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/reallygood83/labsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?research-shelf)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/reallygood83/labsidian/master/README.md)



## 概述

Research Shelf 旨在解决研究人员在多个分散平台间手动检索、下载并整理文献的繁琐流程。其核心功能允许用户通过关键词一次性搜索多个公开学术源，并将选中的报告直接保存为 Obsidian 笔记。保存过程中，插件会自动提取 PDF 中的文本并转换为 Markdown 格式，同时抓取相关图表，确保笔记包含完整的元数据、摘要及正文内容，实现从“搜索”到“归档”的无缝衔接。

典型使用场景包括快速构建特定主题的文献库。例如，当你需要撰写关于某项政策的报告时，输入关键词即可同时获取韩国电影委员会、KOCCA 及 OpenAlex 等来源的相关资料；或者在笔记中选中一段文字，通过右键菜单直接查找相关研究，将结果一键存入库中，极大提升了资料收集的效率与连贯性。

相比同类插件，Research Shelf 的特色在于其内置的去重机制，能自动识别库中已存在的文献（基于 DOI 或 URL），避免重复保存。此外，它提供可选的 AI 摘要功能，支持接入 Gemini、OpenAI 或 Anthropic API 对长文进行快速总结；还允许用户搭建基于 Firebase 的私有云库，支持团队共享与密码保护，适合需要协作的研究小组。

使用前需注意，该插件仅支持桌面端，且界面主要为韩语。它依赖本地环境进行 PDF 解析，无需额外安装 Node.js 或 Python。然而，如果你主要依赖付费数据库（如 JSTOR）或需要完全离线且无网络请求的环境，此插件可能不适用，因为它的搜索和下载功能必须联网。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


