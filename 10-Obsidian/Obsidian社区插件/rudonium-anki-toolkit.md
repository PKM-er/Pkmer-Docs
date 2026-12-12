---
uid: 1796981882332002
title: "Obsidian 插件：Rudonium Anki Toolkit"
tags: ["ANKI", "学习与教育", "第三方工具集成", "效率工具", "obsidian插件"]
description: "将 Markdown 闪卡与 Anki 同步，审阅计划中的变更，并检查牌组中缺失的笔记和冲突。Rudonium 基于 Pseudonium 及上游贡献者开发的 Obsidian_to_Anki 3.6.0。- 此插件未经 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Rudonium Anki Toolkit

> [!Note] 插件名片
> - 插件名称：Rudonium Anki Toolkit
> - 插件作者：dashiwak
> - 插件说明：将 Markdown 闪卡与 Anki 同步，审阅计划中的变更，并检查牌组中缺失的笔记和冲突。Rudonium 基于 Pseudonium 及上游贡献者开发的 Obsidian_to_Anki 3.6.0。- 此插件未经 Obsidian 官方团队人工审核。
> - 插件分类：['ANKI', '学习与教育', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/dashiwak/rudonium-anki-toolkit)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?rudonium-anki-toolkit)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/dashiwak/rudonium-anki-toolkit/master/README.md)



## 概述

Rudonium Anki Toolkit 旨在解决 Obsidian 笔记与 Anki 记忆卡片之间的同步难题，核心功能是将 Markdown 笔记转化为 Anki 间隔重复卡片。它支持多种卡片编写格式，包括单行、标记块或专用页面，并允许用户通过正则表达式自定义笔记类型。插件不仅支持单向导出，还具备双向同步能力，能在 Anki 中编辑关联字段后自动更新 Obsidian 中的对应文本，确保两端内容一致。

典型使用场景包括日常知识积累与复习。例如，你在阅读时随手记录一个概念，只需在笔记中用特定格式写下问题和答案，即可通过预览功能检查目标卡组，确认无误后同步至 Anki。另一个场景是定期审计卡组，当发现某些笔记在 Anki 中缺失或存在冲突时，插件能定位具体错误并引导你修复链接，避免复习时出现断档。

相比基于 Obsidian_to_Anki 开发的同类插件，Rudonium 的最大特色在于极致的性能优化。它通过维护文件索引来加速重复导出，在包含两万个未变更文件的基准测试中，单向扫描耗时仅 0.16 秒，而原版插件需 54.1 秒。此外，它提供了强大的卡组审计工具，能自动检测缺失链接、重复首字段及 ID 冲突，并支持从其他插件迁移现有卡片文件，保留原有的 Anki 链接和复习历史。

使用前需注意，该插件依赖桌面版 Anki 及 AnkiConnect 插件，且要求 Obsidian 版本在 1.15.1 及以上。它不适合仅需简单单向导出、对性能无特殊要求或希望完全离线同步的用户。若你主要使用移动端 Obsidian，由于 AnkiConnect 通常运行在桌面端，移动端体验可能受限。此外，虽然支持迁移，但建议先备份数据，以确保从旧格式转换时的链接完整性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


