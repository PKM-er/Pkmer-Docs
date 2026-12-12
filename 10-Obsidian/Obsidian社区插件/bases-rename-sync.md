---
uid: 1796981845451005
title: "Obsidian 插件：Bases Rename Sync"
tags: ["文件管理", "模板与链接处理", "效率工具", "obsidian插件"]
description: "重命名或移动笔记时，保持基础过滤器和公式正常运作：自动更新 .base 文件及基础块中的 link()、[[链接]] 和文件名检查。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Bases Rename Sync

> [!Note] 插件名片
> - 插件名称：Bases Rename Sync
> - 插件作者：prometheus-maker
> - 插件说明：重命名或移动笔记时，保持基础过滤器和公式正常运作：自动更新 .base 文件及基础块中的 link()、[[链接]] 和文件名检查。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/prometheus-maker/bases-rename-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bases-rename-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/prometheus-maker/bases-rename-sync/master/README.md)



## 概述

Bases Rename Sync 专门解决 Obsidian 中重命名或移动笔记后，Bases 数据库引用失效的问题。当笔记名称变更时，Obsidian 原生机制会更新普通笔记中的链接，但不会同步更新 `.base` 文件及笔记内 base 代码块中的过滤条件和公式。该插件会自动监测这些操作，并精准修正 base 文件内的 `link()` 函数、`[[双链]]` 以及基于文件名的过滤规则，确保你的数据库视图在笔记改名后依然能正常检索到对应内容，避免数据静默丢失。

典型场景包括：当你将“项目A”重命名为“项目A 2024”时，插件会自动将 base 中 `link("项目A")` 更新为新名称，同时修正 `file.basename == "项目A"` 这类硬编码检查。另一个例子是移动整个文件夹，插件会同步更新 base 中涉及该文件夹下所有笔记的完整路径引用。每次修改后，插件会弹出通知告知你具体变更了哪些引用，让你对数据库状态的改变一目了然。

与同类工具相比，该插件具备极高的安全性与精准度。它严格区分相似名称，例如重命名“Apollo”时，绝不会误改“Apollonia”的引用；若库中仍存在旧名称的其他文件，基于裸名的引用将保持原样以防误判，仅全路径引用会被强制更新。此外，它不处理文件夹过滤器或视图名称，且无需任何网络访问或复杂配置，通过原子化编辑确保文件写入的安全性与稳定性。

需要注意的是，该插件仅处理 Bases 相关的引用同步，如果你主要依赖文件夹结构过滤（如 `file.inFolder`），可能需要搭配其他插件使用。它不适合那些频繁手动编辑 base 代码且不希望自动覆盖的场景。此外，插件目前未经 Obsidian 官方人工审核，建议在重要库中先备份再启用，以确保数据万无一失。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


