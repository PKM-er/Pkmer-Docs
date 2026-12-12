---
uid: 1796981879824005
title: "Obsidian 插件：QMD Vault Search"
tags: ["搜索与排序", "效率工具", "自动化与AI", "obsidian插件"]
description: "用专属的 QMD 索引搜索你的仓库：支持混合关键词与语义搜索、按需深度搜索，还能发现相关笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：QMD Vault Search

> [!Note] 插件名片
> - 插件名称：QMD Vault Search
> - 插件作者：dingzy53
> - 插件说明：用专属的 QMD 索引搜索你的仓库：支持混合关键词与语义搜索、按需深度搜索，还能发现相关笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['搜索与排序', '效率工具', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/dingzy53/obsidian-qmd)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?qmd-vault-search)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/dingzy53/obsidian-qmd/master/README.md)



## 概述

QMD Vault Search 利用 QMD 索引为 Obsidian 笔记库提供混合搜索能力，核心在于将关键词匹配与语义理解结合在同一结果列表中。插件在本地运行 QMD 服务，无需额外运行时依赖，即可实现快速检索。除了基础搜索，它还支持按需触发的深度搜索，通过 LLM 扩展查询意图，并能在侧边栏实时显示与当前笔记语义相关的关联笔记，帮助发现笔记间的隐性联系。

典型场景包括处理大型知识库时的模糊查询。例如，当你只记得某个概念的大致描述而非精确术语时，语义搜索能找出相关笔记；或者在撰写新笔记时，利用关联笔记面板快速回顾之前记录的相关背景，避免重复劳动。此外，选中一段文字直接发送搜索，也能迅速定位该片段在库中的其他出现位置或相关讨论。

相比同类插件，其特色在于“暖服务器”机制，保持嵌入模型常驻内存，使混合搜索响应时间缩短至 0.3–0.7 秒，远快于传统 CLI 调用。索引自动在启动后及每日定时刷新，确保数据同步。结果展示注重细节，如数学公式完整渲染、支持文件夹过滤及精确短语搜索，且状态栏清晰指示索引健康度，便于用户掌控搜索状态。

使用前需注意，该插件仅支持桌面端（Linux 和 macOS 已测试，Windows 未测试），且必须预先在库中初始化 QMD 索引。首次使用深度搜索或嵌入功能时，需下载数百 MB 至 GB 级的模型文件，低内存机器上深度搜索可能耗时较长。若你仅需简单的关键词全文检索，或处于资源受限的 Windows 环境，此插件可能并非最佳选择，因为其架构更偏向于复杂的语义分析场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


