---
uid: 1796981852768000
title: "Obsidian 插件：Folio Shelf"
tags: ["图片与PDF", "文件管理", "效率工具", "obsidian插件"]
description: "Obsidian 中的远程 PDF 库，支持笔记和阅读进度管理。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Folio Shelf

> [!Note] 插件名片
> - 插件名称：Folio Shelf
> - 插件作者：Klaus
> - 插件说明：Obsidian 中的远程 PDF 库，支持笔记和阅读进度管理。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/klawns/folio-shelf)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?folio-shelf)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/klawns/folio-shelf/master/README.md)



## 概述

Folio Shelf 将你的 PDF 书籍库引入 Obsidian，让你无需离开笔记软件即可浏览、阅读并管理电子藏书。它支持通过标题或作者搜索，按分类和阅读状态筛选，并在网格与列表视图间切换。核心功能包括记录阅读进度、标记书籍状态（如收藏、隐藏或完成），以及为每本书创建关联的 Markdown 学习笔记，实现藏书管理与知识沉淀的一体化。

想象你正在研读一本厚重的专业教材，Folio Shelf 允许你从上次中断的页面继续阅读，并通过“确认页面”功能手动保存位置。当你读到关键章节时，可直接创建笔记并链接到该书籍，后续复习时能迅速从笔记跳转回原文。若你使用远程服务器，还能在移动端访问同一书库，查看生成的封面和元数据，实现跨设备的无缝阅读体验。

相较于仅作为文件浏览器的插件，Folio Shelf 的独特之处在于其“笔记联动”能力，能将书籍与 Vault 中的文件夹及笔记模板深度绑定。此外，它支持本地文件夹和远程服务器两种模式，后者可展示 PDF 元数据和自定义封面。插件本身不含遥测代码，注重隐私保护，且可与 Fast Note Sync 配合，在不同设备间同步目录、进度和笔记，形成完整的个人知识工作流。

使用前需注意，该插件必须配合 PDF++ 插件使用，且要求 Obsidian 版本不低于 1.13.0。若使用远程服务器模式，需自行部署并配置 HTTPS 地址，且服务器默认无内置认证，建议通过私有网络或代理限制访问。它不适合那些希望完全离线且无需任何外部依赖的极简用户，也不适合对 PDF 编辑有重度需求的场景，因为其主要聚焦于阅读进度追踪与笔记关联，而非文档修改。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


