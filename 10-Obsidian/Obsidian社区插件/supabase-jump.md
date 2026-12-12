---
uid: 1796981886668000
title: "Obsidian 插件：SupaBase Jump"
tags: ["第三方工具集成", "备份与恢复", "效率工具", "obsidian插件"]
description: "实时同步你的仓库到 Supabase。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：SupaBase Jump

> [!Note] 插件名片
> - 插件名称：SupaBase Jump
> - 插件作者：brianstm
> - 插件说明：实时同步你的仓库到 Supabase。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['第三方工具集成', '备份与恢复', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/brianstm/obsidian-supabase-jump)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?supabase-jump)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/brianstm/obsidian-supabase-jump/master/README.md)



## 概述

SupaBase Jump 将你的 Obsidian 库与自建的 Supabase 项目实时同步，核心功能是实现类似 Google Docs 的多人实时协作编辑。它通过 Supabase Realtime 技术，让同一篇笔记在不同设备上的输入能即时合并，并显示彩色光标和在线状态徽章。除了实时协作，它还提供了完整的版本历史、离线编辑自动上传、附件同步以及设置项（如主题、快捷键）的跨设备跟随功能，确保数据始终保存在你自己的数据库中。

典型场景包括在 Mac 和 iPad 上同时编辑同一篇长文，双方能看到对方的光标移动和文字变化，互不干扰；或者在手机离线状态下修改笔记，待网络恢复后自动同步至云端及其他设备。此外，它支持通过 SQL 查询笔记的 Frontmatter 和标签，适合需要对自己笔记进行结构化数据检索的用户，让笔记管理从简单的文本存储升级为可查询的数据库应用。

相比官方 Obsidian Sync，该插件的最大特色是数据完全由用户掌控，支持自托管于本地服务器、NAS 或树莓派，保护隐私且无订阅费用。其冲突处理机制较为智能，能自动合并包含关系的版本，仅在真正冲突时生成副本。此外，它具备“版本暂停”机制，当某设备插件版本过旧时会自动暂停同步，防止数据损坏，并提示用户更新，这一细节在同类插件中较为少见。

需要注意的是，这是一个非官方插件，未通过 Obsidian 官方审核，稳定性与安全性需自行评估。它不适合对数据实时性要求极高且无法容忍任何潜在冲突的用户，也不适合完全不懂 Supabase 或 SQL 基础概念的新手，因为初始配置需要创建项目、生成密钥并运行数据库设置脚本。如果你追求开箱即用的官方体验，或不想处理任何技术配置，官方 Sync 服务可能是更稳妥的选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


