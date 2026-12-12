---
uid: 1796981854231000
title: "Obsidian 插件：Hardcover Sync"
tags: ["第三方工具集成", "文件管理", "效率工具", "obsidian插件"]
description: "让你的 Obsidian 读书笔记与 Hardcover 保持同步。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Hardcover Sync

> [!Note] 插件名片
> - 插件名称：Hardcover Sync
> - 插件作者：Jens Mittelbach
> - 插件说明：让你的 Obsidian 读书笔记与 Hardcover 保持同步。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jmiba/hardcover-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?hardcover-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jmiba/hardcover-sync/master/README.md)



## 概述

Hardcover Sync 旨在解决 Obsidian 笔记与 Hardcover 阅读数据脱节的问题。它自动将你的 Hardcover 书库同步到 Obsidian，为每本书生成包含封面、作者、出版信息及阅读状态的笔记。插件不仅同步元数据，还允许你在笔记中直接管理评分、阅读进度和日期，并支持双向同步这些字段，确保你的阅读记录在两个平台间保持一致。

典型场景包括：当你读完一本实体书后，在 Hardcover 更新状态，插件会自动在 Obsidian 中更新对应的笔记，无需手动修改；或者你在 Obsidian 中撰写书评，插件可将其发布回 Hardcover。此外，插件会生成一个“Reading lists.md”总览文件，按“想读”、“在读”和“已读”分组，方便你快速浏览整体阅读进度。

相比其他同步工具，Hardcover Sync 的特色在于精细的字段控制和冲突处理。它允许你选择具体同步哪些字段（如仅同步评分而不同步进度），并在同步前提供预览功能，清晰展示新增、更新及冲突项。若出现数据冲突，插件会暂停并让你选择保留本地或远程数据，避免误覆盖。此外，它支持自动轮询同步，可在 Obsidian 打开时定期更新数据，无需手动操作。

使用前请注意，该插件需要 Hardcover 账号及网络连接，且首次导入前建议备份现有笔记。它不适合那些不需要与 Hardcover 平台交互、仅希望本地管理阅读笔记的用户。另外，进度同步仅支持单次阅读会话，若你在 Hardcover 中有多个未完成的阅读记录，需先在 Hardcover 中整理好，否则可能无法正确同步进度。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


