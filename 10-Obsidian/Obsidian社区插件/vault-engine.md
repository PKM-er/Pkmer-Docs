---
uid: 1796981892956000
title: "Obsidian 插件：Vault Engine Tools"
tags: ["第三方工具集成", "自动化与AI", "效率工具", "obsidian插件"]
description: "把你的仓库变成工作流引擎：在侧边栏或笔记内嵌视图中，直接运行 Composio 的工具、代码块和自动化流程。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault Engine Tools

> [!Note] 插件名片
> - 插件名称：Vault Engine Tools
> - 插件作者：jaminsmoke
> - 插件说明：把你的仓库变成工作流引擎：在侧边栏或笔记内嵌视图中，直接运行 Composio 的工具、代码块和自动化流程。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jaminsmoke/obsidian-vault-engine)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vault-engine)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jaminsmoke/obsidian-vault-engine/master/README.md)



## 概述

Vault Engine Tools 将你的 Obsidian 库转化为工作流引擎，核心在于无缝集成 Composio 平台。它允许你直接在笔记中浏览、执行已连接应用（如 GitHub、Gmail 等）的工具，无需切换窗口。插件提供侧边栏面板用于快速搜索和运行工具，并支持在笔记中嵌入代码块，将 API 返回的数据渲染为表格、列表、图表或表单，实现数据与文档的实时同步。

典型场景包括自动化内容生成与数据可视化。例如，你可以在笔记中插入一个 `composio` 代码块，指定获取某个 GitHub 仓库的星标数，插件会自动调用 API 并将结果以数字形式嵌入笔记，方便追踪项目热度。另一个场景是构建工作流页面，通过 `.workpage` 文件定义事件与工具调用，点击“运行工作流”按钮即可批量处理数据并输出结果，适合定期报告或数据监控任务。

相比其他仅支持简单 API 调用的插件，其特色在于强大的本地缓存机制与逻辑工作流支持。插件会在磁盘上缓存应用目录和工具列表，确保面板打开时无需等待网络响应，提升操作流畅度。此外，它支持在 Canvas 中可视化连接事件、工具调用与输出，形成可复用的逻辑工作流，且所有数据块共享基于工具与参数键值的缓存策略，支持 TTL 刷新与变量注入，极大提升了重复调用时的性能与灵活性。

使用前需注意，该插件仅支持桌面版 Obsidian，且必须拥有 Composio 账户并配置好项目 API 密钥。它严格只与 Composio API 通信，无遥测功能，密钥通过系统级加密存储，安全性较高。然而，它不适合需要完全离线运行或不想依赖第三方云平台（Composio）中转 API 请求的用户。如果你希望直接在本地调用原生 API 而不经过 Composio 的中间层，或者对数据隐私有极端的本地化要求，此插件可能不符合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


