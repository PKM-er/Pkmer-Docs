---
uid: 1796981848286003
title: "Obsidian 插件：CordPresence"
tags: ["第三方工具集成", "社交与社区", "安全与隐私", "obsidian插件"]
description: "把你的当前仓库和笔记通过 Discord 富媒体状态展示出来，支持自定义模板、文件夹/标签隐私规则以及闲置检测。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：CordPresence

> [!Note] 插件名片
> - 插件名称：CordPresence
> - 插件作者：Joyboy
> - 插件说明：把你的当前仓库和笔记通过 Discord 富媒体状态展示出来，支持自定义模板、文件夹/标签隐私规则以及闲置检测。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '社交与社区', '安全与隐私', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jojoyboy/cord-presence)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?cord-presence)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jojoyboy/cord-presence/master/README.md)



## 概述

CordPresence 将当前正在编辑的 Obsidian 笔记状态同步至 Discord 个人资料，实时展示你所在的仓库、文件名及阅读进度。它支持高度自定义的显示模板，允许通过变量灵活组合细节与状态行，让你能够精准控制好友看到的内容，例如显示具体的章节标题或字数统计，从而让“正在写什么”变得直观且个性化。

想象你正在撰写一篇长文，好友在 Discord 上能看到你正专注于“第三章：系统架构”，且状态栏显示已写 2500 字；或者当你切换至阅读模式浏览旧笔记时，状态自动更新为“回顾笔记”，并附带当前所在文件夹。这种动态反馈不仅展示了你的工作进度，还能通过自定义的 RPC 按钮提供直达链接，方便他人快速访问你正在处理的文档或相关资源，增强协作时的透明度。

相较于依赖过时库的同类插件，CordPresence 采用零依赖的原生 IPC 客户端，直接连接 Discord 桌面端，兼容 macOS、Windows 及 Linux（含 Snap/Flatpak），运行更稳定且无需额外配置。其独特的隐私保护机制允许通过文件夹或标签黑名单全局隐藏敏感内容，甚至支持在笔记的 YAML 头部单独禁用显示或定制特定状态文本，这种细粒度的控制能力在同类插件中较为少见。

使用前请确保 Discord 桌面客户端正在运行，因为该插件仅支持桌面端连接，移动端用户无法使用。此外，若你希望完全隐藏所有笔记状态，或主要需求是展示非 Obsidian 相关活动，此插件可能不适用。对于注重隐私的用户，建议仔细配置隐私规则，避免在公共频道中意外暴露未完成的草稿或私人笔记标题。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


