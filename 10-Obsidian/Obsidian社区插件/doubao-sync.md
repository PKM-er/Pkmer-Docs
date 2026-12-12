---
uid: 1796981850817000
title: "Obsidian 插件：Doubao Sync"
tags: ["第三方工具集成", "自动化与AI", "文件管理", "obsidian插件"]
description: "将你的豆包对话同步到本地 Markdown 笔记中。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Doubao Sync

> [!Note] 插件名片
> - 插件名称：Doubao Sync
> - 插件作者：Andy Zheng（公众号：关山的月儿）
> - 插件说明：将你的豆包对话同步到本地 Markdown 笔记中。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '自动化与AI', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/andyzhengyan/obsidian-doubao-importer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?doubao-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/andyzhengyan/obsidian-doubao-importer/master/README.md)



## 概述

Doubao Sync 将豆包网页端的对话记录同步为本地 Markdown 笔记，解决 AI 助手对话难以长期归档的问题。核心功能包括网页登录认证、按时间范围手动同步及定时自动同步，支持在 Obsidian 中直接检索和回顾历史问答。

典型场景如：你与豆包讨论过复杂的编程逻辑或长篇文案，希望将其存入知识库以便日后复用；或者你希望定期备份重要的咨询记录，避免云端数据变动导致丢失。通过设置“最近 7 天”或“不限时间”的范围，你可以灵活控制同步粒度，将碎片化的对话转化为结构化的个人资产。

相比同类工具，该插件采用增量同步机制，通过记录会话版本哈希值，仅更新发生变化的内容，保留你手动添加的批注和非插件字段。它具备完善的容错能力，同步过程中可随时取消且保留已完成部分，日志系统清晰展示成功、跳过及失败详情，确保数据同步的透明可控。

需注意，该插件依赖豆包非公开接口，若接口变动可能导致同步失败；且目前仅保留图片和文件的原始链接，不会下载至本地。它不适合需要完全离线操作、或对云端数据有极高实时性要求、以及希望自动下载媒体文件的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


