---
uid: 1796981845842001
title: "Obsidian 插件：Blueee Notes"
tags: ["文件管理", "备份与恢复", "第三方工具集成", "obsidian插件"]
description: "跨设备同步选中的笔记和附件。新用户需要拥有 Blueee Notes 账号，并持有注册邀请码。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Blueee Notes

> [!Note] 插件名片
> - 插件名称：Blueee Notes
> - 插件作者：kristinblues
> - 插件说明：跨设备同步选中的笔记和附件。新用户需要拥有 Blueee Notes 账号，并持有注册邀请码。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '备份与恢复', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kristinblue/blueee-notes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?simple-note-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kristinblue/blueee-notes/master/README.md)



## 概述

Blueee Notes 是一款专为 Obsidian 设计的跨设备同步插件，核心功能是将选定的笔记、附件及社区插件配置在多台设备间保持一致。它支持仅拉取、仅推送或双向同步三种模式，并允许用户自定义同步范围。除了同步 Markdown 笔记，该插件还能同步已安装插件的列表及其 `data.json` 配置文件，确保在不同设备上拥有相似的插件环境。需要注意的是，使用此插件必须拥有 Blueee Notes 账户，且新用户需通过运营方提供的注册邀请码才能完成验证和注册。

典型使用场景包括多设备间的笔记无缝衔接与插件环境复刻。例如，你可以先在台式机上撰写长文并同步至手机，利用碎片时间阅读或补充内容；或者在更换新电脑时，通过插件同步功能快速恢复之前安装的社区插件及其个性化设置，无需手动重新配置每个插件的参数。这种能力对于依赖大量插件工作流的用户尤为实用，能显著减少环境迁移的时间成本。

相比常见的基于 WebDAV 或第三方网盘的同步方案，Blueee Notes 的一大特色是端到端加密机制。笔记内容、文件路径及插件配置均在本地设备加密后上传，服务器仅存储密文，无法获取明文内容或具体路径，隐私安全性较高。此外，它具备智能冲突处理能力，对于有共同基础的小型 Markdown 文件，插件会尝试使用 diff3 算法进行自动合并，只有无法自动解决时才会生成冲突副本，降低了手动处理同步冲突的频率。

在使用前需注意，该服务并非完全免费或开放注册，必须持有有效的注册邀请码才能使用。同步存在文件大小限制，单个文件不得超过 40 MiB，且自动同步仅针对 Markdown 文件，PDF 和图片等附件需手动纳入同步范围。另外，插件同步不会自动启用或禁用插件，用户需在同步后手动操作。如果你需要完全离线、不依赖特定服务商账户的同步方案，或者对邀请制注册流程感到不便，这款插件可能不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


