---
uid: 1796981843205002
title: "Obsidian 插件：115 Cloud"
tags: ["文件管理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "浏览并管理你的115网盘，并通过本地MCP端点向你的智能体暴露安全的115工具。- 此插件尚未经过Obsidian官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：115 Cloud

> [!Note] 插件名片
> - 插件名称：115 Cloud
> - 插件作者：myskygoogle
> - 插件说明：浏览并管理你的115网盘，并通过本地MCP端点向你的智能体暴露安全的115工具。- 此插件尚未经过Obsidian官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/myskygooglee/cloud-netdisk)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?cloud-netdisk)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/myskygooglee/cloud-netdisk/master/README.md)



## 概述

115 Cloud 插件允许你在 Obsidian 内部直接浏览和管理 115 网盘，无需切换浏览器。其核心功能包括侧边栏文件树导航、名称搜索及容量显示，同时通过本地 MCP 端点将 115 的读写能力暴露给 AI Agent，实现从笔记应用直接调用网盘工具。

典型场景如：在撰写文档时，直接通过侧边栏查找并引用网盘中的资料；或配置 AI助手，让其通过 MCP 接口自动整理115 中的文件结构。例如，你可以让 Agent 列出特定文件夹内容，或在人工确认后执行文件移动操作，从而将网盘管理融入日常知识工作流。

该插件最显著的特色是“硬编码安全策略”。与依赖提示词自律不同，它在代码层面强制限制批量操作、删除隔离及写操作限速，防止 Agent 误删或滥用权限。此外，它与 Python 批处理脚本共享跨进程锁，确保批量任务运行期间插件拒绝所有请求，保障数据一致性，所有操作均记录审计日志。

使用前需注意，该插件仅限桌面端，且写工具默认关闭，需手动开启。它不适合需要高频批量上传或无监督自动化处理的场景，因为连续三次写操作会强制暂停等待确认。若你仅希望将115 作为静态存储备份，而不希望 AI 介入管理，则无需启用此插件的 MCP 功能。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


