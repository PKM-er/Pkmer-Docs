---
uid: 1796981886274000
title: "Obsidian 插件：specgit"
tags: ["第三方工具集成", "备份与恢复", "效率工具", "社交与社区", "obsidian插件"]
description: "实时协作，自动同步你的仓库（笔记、Canvas、Bases）到 GitHub。在桌面、手机、浏览器或配合 AI 代理上实时编辑笔记，支持行内评论，无论是单人还是团队，都能轻松审阅或发布。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：specgit

> [!Note] 插件名片
> - 插件名称：specgit
> - 插件作者：FnFirst
> - 插件说明：实时协作，自动同步你的仓库（笔记、Canvas、Bases）到 GitHub。在桌面、手机、浏览器或配合 AI 代理上实时编辑笔记，支持行内评论，无论是单人还是团队，都能轻松审阅或发布。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '备份与恢复', '效率工具', '社交与社区', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/fnfirst/specgit-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?specgit)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/fnfirst/specgit-obsidian/master/README.md)



## 概述

specgit 旨在解决 Obsidian 笔记库在多设备同步及团队协作中手动 Git 操作繁琐、并发编辑冲突难以处理的问题。它核心功能是将 GitHub 作为笔记库的可靠后端，实现实时多人协作与自动同步。用户可以在桌面、移动设备或浏览器中共同编辑笔记、Canvas 画板和 Bases 文件，通过可视化的界面直接管理提交、审查与发布流程，无需再依赖复杂的命令行工具或手动处理分支合并。

典型使用场景包括团队共同维护技术文档或个人跨设备同步笔记。例如，两名开发者在 Obsidian 中同时编辑同一篇架构文档，specgit 会显示彼此的实时光标，若发生行级冲突，系统会弹出卡片让用户选择保留哪一方的修改，避免数据丢失。另一个场景是内容创作者在 Obsidian 中撰写文章，通过插件直接提交给同事审查，审批通过后一键发布到 GitHub，若仓库关联了网站部署，还能在插件内直接预览渲染效果。

相比传统 Git 插件或纯本地同步方案，specgit 的特色在于将 Markdown 编辑与 GitHub 工作流无缝融合，提供内联评论功能，评论仅作为视觉标记不改变原文。它支持通过 MCP 协议连接 AI 代理（如 Claude、ChatGPT），让 AI 参与实时编辑或评论。此外，插件采用“零内容保留”策略，不存储用户文档副本，且支持将本地库免费一键上传至 GitHub，自动忽略敏感配置，确保隐私安全。

使用需注意，specgit 需要 GitHub 账号，且部分高级功能如 AI 实时共编需订阅 Pro 计划。它不适合完全离线环境，因为实时协作和同步依赖网络连接。若你的需求仅是本地笔记备份，不涉及多人协作或 GitHub 版本管理，此插件可能过于复杂。此外，Canvas 的实时编辑和特定写作模式需在 specgit.com 网页端使用，插件内仅提供入口跳转。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


