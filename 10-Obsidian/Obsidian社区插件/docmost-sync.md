---
uid: 1796981850680000
title: "Obsidian 插件：Docmost Sync"
tags: ["第三方工具集成", "文件管理", "备份与恢复", "obsidian插件"]
description: "将 Docmost 空间与你仓库中的文件夹进行双向同步，包括图片和附件。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Docmost Sync

> [!Note] 插件名片
> - 插件名称：Docmost Sync
> - 插件作者：mrweschy
> - 插件说明：将 Docmost 空间与你仓库中的文件夹进行双向同步，包括图片和附件。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mrweschy/obsidian-docmost-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?docmost-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mrweschy/obsidian-docmost-sync/master/README.md)



## 概述

Docmost Sync 实现了 Obsidian 本地文件夹与 Docmost 空间之间的双向同步，核心功能是将 Docmost 的页面树结构映射为 Obsidian 中的 Markdown 笔记，并完整同步其中的图片和附件。它支持将本地编辑、重命名及新建的笔记推送回 Docmost 成为新页面或更新内容，同时自动下载 Docmost 端的媒体文件到本地，确保两端数据在文档内容和媒体资源上保持一致。

典型场景包括团队协作文档的离线编辑与多端同步。例如，你可以在办公室使用 Docmost 网页端编写项目文档，回家后在 Obsidian 中继续修改细节，插件会自动将变更同步回服务器；或者在 Obsidian 中整理个人知识库时，将特定文件夹映射为 Docmost 空间，方便向同事分享经过本地精心排版的文档，同时保留本地独有的笔记不被上传。

相比其他同步工具，该插件的一大特色是原生支持 Docmost 的 Draw.io 图表，允许直接在 Obsidian 内编辑并即时保存，无需切换应用。此外，它具备智能冲突检测机制，绝不会静默覆盖本地修改，并在同步时自动处理文件名兼容性，确保跨平台路径一致。自动同步策略灵活，支持启动、定时及编辑后触发，且仅同步指定空间文件夹内的内容，严格隔离本地其他笔记。

使用前需注意，该插件需要 Docmost 服务器支持 Markdown API（2026年 3 月后版本），且登录方式受限于 API密钥（需企业版）或邮箱密码（社区版，不支持 MFA/SSO）。它仅同步指定空间文件夹内的笔记，其他位置的笔记不会被上传或修改。如果你主要依赖 Docmost 的高级权限管理功能，或需要 iOS/iPadOS 端同步，此插件目前尚不支持，可能不适合这类需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


