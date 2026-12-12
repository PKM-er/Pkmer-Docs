---
uid: 1796981850682000
title: "Obsidian 插件：Docs Mirror"
tags: ["文件管理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "将多个仓库的文档文件夹单向同步到一个小型仓库中。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Docs Mirror

> [!Note] 插件名片
> - 插件名称：Docs Mirror
> - 插件作者：Johannes Kaindl
> - 插件说明：将多个仓库的文档文件夹单向同步到一个小型仓库中。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/johannes-kaindl/docs-mirror)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?docs-mirror)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/johannes-kaindl/docs-mirror/master/README.md)



## 概述

Docs Mirror 将本地多个代码仓库中的文档文件夹单向同步到一个独立的 Obsidian 库中，使其成为纯粹的只读视图。它会自动识别源根目录下所有匹配模式的文档文件夹，无需为每个新仓库单独配置。同步过程严格遵循“仓库为源，库为镜像”的原则，确保原始代码仓库的数据完整性不受影响，同时让你能在 Obsidian 中集中查阅分散在各处的技术文档。

典型场景适用于维护多个项目文档或需要频繁查阅开源库说明的用户。例如，当你同时开发几个内部工具时，可以将它们的 `docs` 文件夹统一镜像到手机或桌面端的 Obsidian 中，通过 Obsidian Sync 在移动端随时阅读。另一个例子是，当你在编写新文档时，希望快速回顾旧项目的 API 说明，无需切换窗口查找文件，直接在镜像库中搜索即可。

相比其他同步工具，Docs Mirror 的核心特色在于其谨慎的“同步计划”机制。每次同步前，它会在侧边栏生成详细计划，列出新增、修改、删除及冲突文件，首次运行或遇到高风险操作时必须手动确认。它仅管理由插件镜像的文件，绝不触碰库中其他个人笔记，且通过临时文件写入机制防止数据损坏，这种对数据安全的细致保护是其显著优势。

需要注意的是，该插件仅限桌面端使用，移动端需依赖 Obsidian Sync 读取镜像库，插件本身不具备跨设备同步能力。此外，它要求使用一个独立的空库作为镜像目标，不能直接在工作库中运行。如果你需要双向编辑文档，或者希望插件自动处理复杂的文件冲突而非人工确认，那么 Docs Mirror 可能不适合你的工作流。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


