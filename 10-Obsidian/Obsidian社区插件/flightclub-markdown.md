---
uid: 1796981852471004
title: "Obsidian 插件：FlightClub Markdown"
tags: ["第三方工具集成", "文件管理", "编辑工具", "效率工具", "obsidian插件"]
description: "双向同步 Google Drive（以 Drive 为主），支持 Markdown 和 Canvas 的实时协作，团队插件列表，直接生成网页编辑器链接，嵌入 YouTube 视频，以及站点引用。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：FlightClub Markdown

> [!Note] 插件名片
> - 插件名称：FlightClub Markdown
> - 插件作者：flight club
> - 插件说明：双向同步 Google Drive（以 Drive 为主），支持 Markdown 和 Canvas 的实时协作，团队插件列表，直接生成网页编辑器链接，嵌入 YouTube 视频，以及站点引用。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nevernighty/flightclub-markdown)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?flightclub-markdown)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nevernighty/flightclub-markdown/master/README.md)



## 概述

FlightClub Markdown 专为 FlightClub 团队设计，核心在于实现 Obsidian 与 Google Drive 的双向同步。它不仅能同步 Markdown 笔记、Canvas 画板和附件，还能在本地保留冲突快照，确保数据一致性。此外，插件支持实时协作，提供光标共享、在线状态显示以及针对 Canvas 卡片和分组的人性化差异对比与一键合并功能，让多人编辑变得直观高效。

想象一下，团队正在共同编辑一份项目路线图 Canvas，成员 A 调整了节点位置，成员 B 同时修改了卡片内容，插件会即时显示这些变更并辅助解决冲突。或者，当你在笔记中插入 `[[user:...]]` 或 `[[drive:...]]` 引用时，可以直接点击跳转至对应的 Google Docs 或网页编辑器，无需手动查找链接，极大地提升了跨平台工作的流畅度。

相比通用同步工具，该插件的最大特色在于严格的角色权限控制。服务器端强制实施角色层级，从访客到管理员，不同权限只能看到对应层级的文档，确保敏感数据（如 OPSEC 信息）仅对特定高级角色可见。同时，它支持团队插件列表同步，管理员可 curated 推荐插件列表，队友可直接从 Obsidian 官方目录安装，保持团队工具链统一。

需要注意的是，使用此插件必须配对经过批准的 FlightClub 账号，且所有同步和协作功能均依赖该账号的权限。它不适合需要完全离线使用、不依赖特定团队后端服务，或希望同步非 FlightClub 授权文件夹的用户。如果你没有 FlightClub 团队身份，该插件的核心同步与协作功能将无法启用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


