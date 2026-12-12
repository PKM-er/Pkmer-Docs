---
uid: 1796981885558002
title: "Obsidian 插件：Sieve"
tags: ["文件管理", "效率工具", "搜索与排序", "obsidian插件"]
description: "在仓库索引之前排除文件和文件夹。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Sieve

> [!Note] 插件名片
> - 插件名称：Sieve
> - 插件作者：Constantine Travkin
> - 插件说明：在仓库索引之前排除文件和文件夹。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '效率工具', '搜索与排序', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ctravkin/Sieve)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?sieve)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ctravkin/Sieve/master/README.md)



## 概述

Sieve 在 Obsidian 索引库之前过滤文件和文件夹，将生成文件、依赖树等无关内容排除在文件浏览器、搜索及元数据索引之外。它通过早期过滤机制跳过被排除的子树，减少大型文件夹的索引工作量，且不会移动或删除原始文件，确保数据源保持完整。

典型场景包括清理代码仓库或大型项目库。例如，你可以设置规则忽略 `node_modules` 或 `build` 目录，避免它们干扰搜索和文件列表；或者使用 `*.tmp` 规则自动隐藏临时文件。这样，你的库视图只保留真正重要的笔记，同时底层文件依然存在于磁盘上，随时可被其他工具访问。

Sieve 的特色在于其 Syncthing 兼容的规则语法，支持包含例外、目录锚点及大小写处理，且遵循“首条匹配规则生效”的逻辑。它还提供库显示名称功能，允许在不改变路径或库 ID 的情况下，自定义库标签和切换菜单中的名称。此外，配置具备安全性检查，保留一份有效配置用于恢复，防止因错误设置导致库无法打开。

使用前请注意，Sieve 仅在重新打开库后激活早期过滤功能。若配置无效，库将以未过滤状态打开并显示错误提示。该插件不适合需要实时动态过滤或依赖网络同步规则的场景，因为其规则完全本地运行。此外，macOS、iOS 和 Android 平台虽共享实现，但未经过设备验证，建议桌面用户优先使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


