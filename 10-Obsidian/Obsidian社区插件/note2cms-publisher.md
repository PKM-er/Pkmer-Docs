---
uid: 1796981871953000
title: "Obsidian 插件：note2cms Publisher"
tags: ["发布工具", "第三方工具集成", "效率工具", "obsidian插件"]
description: "一键将笔记发布到 note2cms 后端。支持按文件夹或标签发布、离线队列、移动端确认，以及自动保存永久链接。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：note2cms Publisher

> [!Note] 插件名片
> - 插件名称：note2cms Publisher
> - 插件作者：garrul4ik
> - 插件说明：一键将笔记发布到 note2cms 后端。支持按文件夹或标签发布、离线队列、移动端确认，以及自动保存永久链接。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['发布工具', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/garrul4ik/note2cms-publisher)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?note2cms-publisher)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/garrul4ik/note2cms-publisher/master/README.md)



## 概述

note2cms Publisher 旨在解决 Obsidian 笔记向 note2cms 后端同步的繁琐问题，提供一键发布、批量推送及自动发布功能。它支持通过文件夹或标签筛选内容，并具备离线队列机制，确保在网络不稳定时也能暂存待发布笔记，待连接恢复后自动重试，实现从本地到云端的高效流转。

典型场景包括日常博客更新与移动端碎片化记录。例如，你可以在桌面端将指定文件夹下的文章批量推送到网站，或在外出时使用手机快速发布灵感笔记。插件支持预览模式，允许你在正式提交前检查内容，确保发布质量，同时提供已发布文章的搜索、编辑与删除管理功能，方便后续维护。

相比同类插件，其核心特色在于智能 Frontmatter 处理与安全性能优化。它能自动检测并修复 YAML 语法错误、缺失字段或格式问题，通过交互式弹窗让用户选择是否将修正内容写回本地。此外，插件内置 API 令牌加密存储、请求限流及超时保护机制，有效防止因频繁调用导致的服务端限流，确保数据交互的安全与稳定。

使用前需确保已部署 note2cms 后端（如 FastAPI Cloud 或 GitHub Pages）并配置好 API 地址与令牌。该插件不适用于没有自建后端服务或仅需本地笔记管理的用户。若你的工作流不依赖 note2cms 架构，或不需要复杂的 Frontmatter 自动修复功能，则无需安装此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


