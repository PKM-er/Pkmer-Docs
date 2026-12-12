---
uid: 1796981847589003
title: "Obsidian 插件：ColorNote Importer"
tags: ["第三方工具集成", "备份与恢复", "数据处理", "obsidian插件"]
description: "从加密的 ColorNote 备份文件中导入笔记，包括清单和锁定笔记。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ColorNote Importer

> [!Note] 插件名片
> - 插件名称：ColorNote Importer
> - 插件作者：Vladislav Dashtu
> - 插件说明：从加密的 ColorNote 备份文件中导入笔记，包括清单和锁定笔记。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['第三方工具集成', '备份与恢复', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ladosha/obsidian_colornote_importer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?colornote-importer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ladosha/obsidian_colornote_importer/master/README.md)



## 概述

ColorNote Importer 旨在解决从加密的 ColorNote 备份文件向 Obsidian 迁移笔记的难题。该插件直接读取 `.backup` 文件，无需安装 ColorNote 应用、在线账户或第三方转换工具。它支持当前及旧版备份格式，能将笔记、清单和锁定笔记完整转换为纯 Markdown 格式，并保留创建时间、修改时间、颜色标签及 ColorNote 唯一标识等元数据，确保数据迁移的完整性与可追溯性。

典型场景包括整理长期积累的待办事项或生活记录。例如，你可以将 ColorNote 中带有“每周提醒”的购物清单导入 Obsidian，插件会自动将其转换为任务列表，并保留重复提醒规则；或者将标记为“锁定”的私密笔记导入，插件会解锁内容并添加 `locked: true` 属性，方便你在 Obsidian 中通过搜索或插件进一步管理这些敏感信息。

相比其他导入工具，该插件的最大特色在于对提醒系统的深度兼容。它不丢弃 ColorNote 的时间闹钟、全天提醒或状态栏固定设置，而是将其转换为 Note Pin 插件可识别的格式。若配合 Note Pin 使用，这些提醒在 Obsidian 中依然有效，甚至在 Android 端 Obsidian 关闭时也能通过配套应用发送通知。此外，插件具备幂等性，能识别已存在的笔记 UUID，支持增量导入新备份，避免重复数据。

使用前需注意，由于 Android 11 及以上系统的隐私限制，需先将备份文件从 ColorNote 私有目录复制到 Obsidian 可访问的位置（如云盘或文件管理器）才能导入。该插件完全本地运行，无网络请求，密码不存储，隐私安全。但它仅负责数据迁移，不负责后续笔记的同步或双向更新；如果你需要实时同步 ColorNote 与 Obsidian 的内容，此插件并不适合，因为它是一次性的导入工具而非同步引擎。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


