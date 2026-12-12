---
uid: 1796981871971000
title: "Obsidian 插件：NoteBridge"
tags: ["发布工具", "第三方工具集成", "文件管理", "obsidian插件"]
description: "通过 GitHub 将选中的笔记和图片发布到 Hexo 仓库。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：NoteBridge

> [!Note] 插件名片
> - 插件名称：NoteBridge
> - 插件作者：zzzhc
> - 插件说明：通过 GitHub 将选中的笔记和图片发布到 Hexo 仓库。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['发布工具', '第三方工具集成', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ckxkx/notebridge)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?notebridge)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ckxkx/notebridge/master/README.md)



## 概述

NoteBridge 将 Obsidian 笔记库直接对接 Hexo 博客，实现从本地 Markdown 到 GitHub 仓库的一站式发布。它集成了文章预览、图片上传、封面与分类设置、部署状态查询及冲突恢复功能，让你无需切换工具或安装额外环境，即可在笔记软件内完成博客内容的管理与上线。

典型场景如撰写技术文章时，直接在 Obsidian 中引用本地图片，插件会自动收集并上传至仓库指定目录，同时支持从正文图片中快速选取 Fluid 主题所需的封面和头图。另一场景是多设备写作，当你在手机和电脑间切换时，插件通过同步记录协调发布状态，若检测到远端文件被修改，可启动冲突比较与合并流程，避免覆盖他人更新。

相比传统手动部署或简单同步插件，NoteBridge 强调“安全发布”与“状态透明”。它在每次写入前强制用户确认预览快照，并区分“GitHub 文件存在”与“网站部署成功”两种状态，通过查询 Actions 工作流实时反馈部署进度。此外，它支持撤回线上文章并同步撤回记录至多端，防止旧设备误恢复已下线内容，且全程无遥测，凭据由 Obsidian 安全存储管理。

使用前需确保拥有 GitHub Fine-grained Token 权限，并熟悉 Hexo 仓库结构。该插件不适合希望完全自动化、无人值守发布的用户，因为所有写入操作均需手动确认；若你的博客非 Hexo 架构，或不需要精细控制封面与分类映射，则无需安装。重要操作前建议备份笔记，以防同步异常。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


