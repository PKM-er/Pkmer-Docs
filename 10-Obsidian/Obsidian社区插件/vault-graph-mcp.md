---
uid: 1796981892985000
title: "Obsidian 插件：Vault Graph MCP"
tags: ["自动化与AI", "图谱", "搜索与排序", "obsidian插件"]
description: "通过本地只读 MCP 端点，将你的仓库链接图谱提供给 AI 助手：包括反向链接、链接路径、枢纽节点、孤立节点以及关键词搜索。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault Graph MCP

> [!Note] 插件名片
> - 插件名称：Vault Graph MCP
> - 插件作者：Rahul Gupta
> - 插件说明：通过本地只读 MCP 端点，将你的仓库链接图谱提供给 AI 助手：包括反向链接、链接路径、枢纽节点、孤立节点以及关键词搜索。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '图谱', '搜索与排序', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/rrocketter/obsidian-vault-graph)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vault-graph-mcp)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/rrocketter/obsidian-vault-graph/master/README.md)



## 概述

Vault Graph MCP 让 AI 助手直接读取你 Obsidian 库的链接图谱，提供本地只读接口。核心功能是向 Claude Code、Cursor 等工具暴露笔记间的反向链接、路径连接、枢纽节点、孤立笔记及关键词搜索结果。它内置了开源图谱引擎，无需额外安装 Node.js 或配置复杂环境，让 AI 能像查询数据库一样理解你笔记的结构化关系。

典型场景包括快速梳理知识脉络或审计笔记质量。例如，你可以问“我的 Home 笔记被哪些笔记引用”，或“Aurora Survey 和 Moon Phases 之间如何连接”，AI 会基于图谱给出具体路径。此外，当你想清理库时，可以询问“哪些笔记完全没有链接”或“哪些链接指向不存在的笔记”，从而快速定位孤立内容或断链，辅助整理工作。

相比同类插件，其特色在于深度集成图谱分析能力，不仅限于全文搜索，还能提供邻居节点、子图提取等结构化视图。所有工具均为只读，确保 AI 不会意外修改你的笔记内容。插件在本地回环地址运行，不发送任何外部请求，且支持多库并行，每个库独立占用端口，适合管理多个不同主题的知识库。

使用前需注意，该插件仅支持桌面端（macOS, Windows, Linux），移动端不可用。当前版本仅支持关键词搜索，不支持语义搜索或嵌入模型，且索引在内存中构建，重启 Obsidian 时需重新加载。如果你需要 AI 直接写入笔记或进行复杂的向量语义检索，此插件并不适合，建议考虑其独立服务器版本或其他支持写入功能的工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


