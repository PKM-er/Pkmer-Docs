---
uid: 1796981876669000
title: "Obsidian 插件：Paper Manager++"
tags: ["学术与科研", "图片与PDF", "表格", "自动化与AI", "效率工具", "obsidian插件"]
description: "整理、导入并总结科学论文：为 Bases 和 collections 提供论文表格，支持从链接、标题和参考文献列表导入，处理 PDF 文件，支持 BibTeX，并可选使用 LLM 生成摘要。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Paper Manager++

> [!Note] 插件名片
> - 插件名称：Paper Manager++
> - 插件作者：Philip Müller
> - 插件说明：整理、导入并总结科学论文：为 Bases 和 collections 提供论文表格，支持从链接、标题和参考文献列表导入，处理 PDF 文件，支持 BibTeX，并可选使用 LLM 生成摘要。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['学术与科研', '图片与PDF', '表格', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/muelphil/obsidian-paper-manager)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?paper-manager-plus)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/muelphil/obsidian-paper-manager/master/README.md)



## 概述

Paper Manager++ 是一款专为科研工作者设计的文献管理插件，它摒弃了传统数据库的黑盒模式，将每篇论文直接存储为带有属性标签的普通笔记。其核心功能在于构建一个可视化的文献表格，支持对论文进行排序、筛选、状态标记及批量操作。通过这种透明化的数据结构，用户不仅能高效整理文献库，还能利用内置的 BibTeX 导出功能，无缝衔接学术写作流程，实现从阅读管理到引用生成的闭环。

在日常科研工作中，该插件能显著简化文献导入与阅读跟踪。例如，你可以直接粘贴 DOI、arXiv ID 或 BibTeX 字符串，插件会自动抓取元数据并下载 PDF，甚至能协助处理通过图书馆代理访问的付费墙资源。此外，针对长篇综述或深度研究报告，插件支持一键导入文中提及的参考文献并自动建立链接。配合阅读清单功能，每个复选框都与论文状态同步，让你能直观地追踪阅读进度，轻松管理大量文献的阅读节奏。

相比同类工具，Paper Manager++ 的最大特色在于其“无隐藏数据库”的架构与灵活的 AI 集成能力。它完全兼容 Obsidian Bases，允许用户利用原生功能进行高级筛选。插件提供可选的 AI 功能，支持接入用户自有的大语言模型，实现自动摘要、标签生成及语义搜索，且所有 AI 操作均基于用户配置，不强制依赖云端服务。此外，内置的 MCP 服务器允许外部 AI 助手直接搜索和编辑你的文献库，极大拓展了自动化工作流的边界。

在使用前需注意，该插件仅在触发特定功能（如在线查询或 AI 请求）时才会联网，无后台数据收集或遥测，隐私性较好。然而，它并不适合需要离线完全隔离且对网络依赖极度敏感的场景，因为文献元数据抓取和 PDF 下载必须依赖网络连接。同时，AI 功能并非默认开启，需用户自行配置模型接口，若仅希望进行基础文献整理，可完全忽略 AI 相关设置。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


