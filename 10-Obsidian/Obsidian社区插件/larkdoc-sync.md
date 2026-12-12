---
uid: 1796981860474002
title: "Obsidian 插件：larkdoc-sync"
tags: ["第三方工具集成", "文件管理", "发布工具", "obsidian插件"]
description: "将 Markdown 笔记、文件夹和 PDF 发布到飞书/Lark 文档，并通过本地 lark-cli 保持同步。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：larkdoc-sync

> [!Note] 插件名片
> - 插件名称：larkdoc-sync
> - 插件作者：penn
> - 插件说明：将 Markdown 笔记、文件夹和 PDF 发布到飞书/Lark 文档，并通过本地 lark-cli 保持同步。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '发布工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jipengju-github/larkdoc-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?larkdoc-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jipengju-github/larkdoc-sync/master/README.md)



## 概述

Larkdoc-sync 是一款将 Obsidian 笔记单向同步至飞书或 Lark 文档的工具，核心功能是通过本地 lark-cli 实现 Markdown 笔记、文件夹及 PDF 的发布与更新。它解决了本地笔记与云端文档内容不一致的痛点，允许用户在 Obsidian 中编写内容，一键发布到团队共享空间，并在笔记修改后自动或手动更新远端文档，确保团队协作时看到的内容始终是最新的。

典型场景包括日常知识共享与项目文档维护。例如，你可以将个人知识库中的某篇技术笔记同步到团队 Wiki，当本地笔记更新后，远端文档会自动刷新；或者将整个项目文件夹同步至飞书，插件会保留文件夹层级结构，并将笔记间的 Wikilinks 转换为有效的远程链接，方便团队成员直接点击跳转。

相比同类插件，其特色在于提供了本地发布日志，可清晰查看哪些文件已发布、同步或覆盖，并记录失败详情，无需离开 Obsidian 即可排查问题。此外，它支持将笔记中引用的本地文件（如 PDF、ZIP）自动转换为文档末尾的可下载原生卡片，且凭据仅保存在本地 CLI 中，不经过插件设置或笔记内容，隐私性较好。

需注意该插件仅支持 Obsidian 到飞书/Lark 的单向同步，远端修改不会回传，若需保留远端编辑，须先手动合并至本地。它不适合需要双向实时协作或依赖远端评论、深度链接保持的场景，因为默认同步策略可能会重写文档。此外，配置需依赖 Node.js 环境，且草稿可通过 .feishuignore 规则排除同步。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


