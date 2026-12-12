---
uid: 1796981857777001
title: "Obsidian 插件：Inbox Classifier"
tags: ["文件管理", "模板与链接处理", "自动化与AI", "效率工具", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Inbox Classifier

> [!Note] 插件名片
> - 插件名称：Inbox Classifier
> - 插件作者：王咪咪卖尾巴
> - 插件说明：
> - 插件分类：['文件管理', '模板与链接处理', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/elowenmimi/inbox-classifier)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?inbox-classifier)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/elowenmimi/inbox-classifier/master/README.md)



## 概述

Inbox Classifier 专为解决 Get 笔记同步后堆积在收件箱的混乱问题而设计。它通过定时扫描新笔记，依据预设的关键词规则自动建议归档目录与标签。在用户确认方案后，插件会执行文件移动、更新内部链接、补充双链，并重建知识库的 ASCII 目录树，实现从“杂乱无章”到“结构清晰”的自动化流转。

典型场景包括日常知识管理：当你从 Get 同步了一批关于“项目 A 复盘”的笔记时，插件会根据规则将其归入 `10-work/11-project-a` 并打上 `type/retrospective` 标签；或者当子笔记同步进来时，它们会自动跟随母题所在的文件夹，无需手动调整。这种机制特别适合处理批量同步的外部内容，让整理工作从“逐篇手动拖拽”变为“批量审核确认”。

相比同类整理插件，Inbox Classifier 的核心特色在于其谨慎的标签管理策略：新标签仅作为提议出现，且只针对这批笔记中反复出现的词汇，绝不擅自添加，有效防止标签体系膨胀。此外，它具备“记忆”能力，若你手动修改了某笔记的归档目录，该标题与目录的对应关系会被记住，下次同标题笔记将自动照此归档。规则文件缺失或错误时，插件会直接停止操作而非乱动文件，提供了较高的安全性。

需要注意的是，该插件基于关键词匹配而非语义理解，因此规则文件需要定期维护以适配新的笔记类型；它仅处理 Markdown 笔记，不支持其他格式。如果你希望完全自动化、无需人工确认标签，或者笔记内容极度发散、难以用关键词概括，这款插件可能不适合你。它更适合那些愿意花少量时间维护规则，以换取长期高效归档体验的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


