---
uid: 1796981895322000
title: "Obsidian 插件：Wallabag Sync"
tags: ["第三方工具集成", "数据处理", "效率工具", "obsidian插件"]
description: "将 Wallabag 服务器中的文章、标签、作者和批注同步到笔记中。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Wallabag Sync

> [!Note] 插件名片
> - 插件名称：Wallabag Sync
> - 插件作者：agentoprimus
> - 插件说明：将 Wallabag 服务器中的文章、标签、作者和批注同步到笔记中。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/agentoprimus/obsidian-wallabag-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?wallabag-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/agentoprimus/obsidian-wallabag-sync/master/README.md)



## 概述

Wallabag Sync 将自托管或云端 Wallabag 中的文章、标签、作者及高亮笔记同步为 Obsidian 笔记。它支持选择同步全部、未读、已归档或星标文章，并可限制最近 N 天。默认采用“保留我的笔记”模式，确保你在 Obsidian 中的编辑不会被覆盖。插件提供灵活的笔记与文件名模板，自动处理特殊字符，防止同名文章冲突，同时支持将标签转为 YAML 格式或添加前缀，作者可设为双链，让引用更自然。

典型场景包括：将 Wallabag 中保存的技术文档同步到本地，利用模板变量自动提取发布日期和域名，方便后续检索；或者通过文件夹模板 `Wallabag/{{status}}` 自动将未读文章存入 `unread` 文件夹，归档后自动移至 `archived`，实现状态驱动的笔记管理。此外，你可以直接在 Obsidian 中执行“归档”或“加星”命令，无需切换浏览器，保持工作流连贯。

相比已归档的旧版插件，Wallabag Sync 是全新重写且持续维护的版本，提供了更安全的凭据存储机制，刷新令牌时不会清除已保存的凭证。它支持复杂的标签过滤，例如仅同步含特定标签的文章，或跳过某些标签，适合精细化管理阅读列表。笔记移动功能与 Obsidian 内部链接更新机制兼容，确保笔记在文件夹间移动时，原有的双链引用依然有效，避免了旧插件中常见的链接断裂问题。

使用前需注意，该插件仅连接你指定的 Wallabag 服务器，无遥测数据，但 API 密钥和密码会明文存储在 Vault 的插件设置文件中，请勿将此文件同步至不可信的云存储。它不支持导出 PDF，若你有此需求暂不适用。此外，虽然它兼容旧插件的数据结构，但建议先指向新文件夹进行对比测试，确认模板和文件夹逻辑符合预期后再完全切换，以避免数据混乱。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


