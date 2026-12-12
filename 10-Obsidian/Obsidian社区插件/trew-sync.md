---
uid: 1796981891652005
title: "Obsidian 插件：TrewSync"
tags: ["备份与恢复", "文件管理", "第三方工具集成", "obsidian插件"]
description: "自托管仓库同步，支持完整历史记录并内置 MCP。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：TrewSync

> [!Note] 插件名片
> - 插件名称：TrewSync
> - 插件作者：waynehoover
> - 插件说明：自托管仓库同步，支持完整历史记录并内置 MCP。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['备份与恢复', '文件管理', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/waynehoover/trewsync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?trew-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/waynehoover/trewsync/master/README.md)



## 概述

TrewSync 是一款自托管的 Obsidian 同步插件，核心在于将笔记库同步至你自行维护的服务器，并保留所有笔记的历史版本。它不像传统同步工具那样只保留最新状态，而是允许你在 Obsidian 内部直接浏览、对比和恢复任意时间点的笔记内容，甚至包括已删除的文件。此外，服务器内置了 MCP 接口，让 AI 代理能直接读取和编辑你的笔记，且所有 AI 的修改操作均可记录并撤销。

典型场景包括误删重要笔记后，无需依赖外部备份，直接在插件中查看历史版本并一键恢复；或者当你希望让 Claude等 AI 代理协助整理笔记时，通过内置的 MCP 连接，代理能基于同步的同一份数据进行精确编辑，避免产生数据副本，且每次修改都留有痕迹，方便随时回退。

相比 Obsidian Sync 或 LiveSync，TrewSync 的最大特色是“全量历史保留”与“AI 原生集成”。它无需订阅费用，只需承担服务器托管成本，且冲突处理机制更友好，当两端编辑冲突时，系统会保留两个版本供你手动合并，而非直接覆盖。此外，它支持按需加载附件，手机端不会预下载大文件，节省流量和空间，同时还能同步 Obsidian 的设置、主题和插件配置。

需要注意的是，TrewSync 没有端到端加密，服务器以明文存储所有笔记，因此你必须确保服务器磁盘和备份处于加密存储中，并仅信任你愿意共享所有笔记内容的 AI 服务。它目前不支持 Windows 和 iOS 平台，且要求笔记库位于本地存储而非网络文件系统。如果你极度重视隐私且不希望任何服务器读取笔记内容，或者主要依赖 Windows/iOS 设备，这款插件并不适合你。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


