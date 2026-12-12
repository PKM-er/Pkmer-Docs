---
uid: 1796981886215001
title: "Obsidian 插件：SourceLayer Import"
tags: ["第三方工具集成", "数据处理", "效率工具", "obsidian插件"]
description: "将共享的 SourceLayer 地图或选区导入到新笔记中。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：SourceLayer Import

> [!Note] 插件名片
> - 插件名称：SourceLayer Import
> - 插件作者：Kairos
> - 插件说明：将共享的 SourceLayer 地图或选区导入到新笔记中。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['第三方工具集成', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/troipt4/sourcelayer-obsidian-import)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?sourcelayer-import)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/troipt4/sourcelayer-obsidian-import/master/README.md)



## 概述

SourceLayer Import 旨在解决将 SourceLayer 中整理好的地图或特定选区导入 Obsidian 的痛点。其核心功能是将共享的 SourceLayer 链接转换为 Markdown 笔记，并自动保留 YouTube 时间戳链接。这意味着你无需手动复制粘贴或重新格式化内容，即可在 Obsidian 中直接获得结构清晰、带有精确时间引用的笔记，极大地简化了从视频分析工具到个人知识库的数据迁移流程。

典型的使用场景包括整理视频学习笔记或构建多媒体知识库。例如，当你使用 SourceLayer 对一部纪录片进行详细的时间轴标注后，可以通过该插件将这些标注一键导入 Obsidian，生成一篇包含章节结构和关键时间点的新笔记。另一个场景是团队协作，成员通过共享链接分享特定的 SourceLayer 选区，接收方在 Obsidian 中导入后即可在本地库中查看并进一步编辑，无需安装 SourceLayer 客户端。

相比其他仅支持基础文本导入的工具，该插件的特色在于对 SourceLayer 专有数据结构的深度适配，特别是能够无损保留视频时间戳链接。此外，它具备智能去重与更新机制：每次导入都会创建独立的笔记文件，且重新导入同一链接时，系统会保留你之前对笔记所做的任何手动修改，避免了数据覆盖的风险。这种设计确保了用户可以在导入后自由添加个人注释，而不必担心后续同步会丢失这些内容。

使用前需注意，导入操作依赖于 SourceLayer 共享服务的有效性，链接必须在导入时处于活跃状态。此外，插件会将笔记统一存储在库内的 `SourceLayer/` 文件夹中，若你的 Vault 结构对文件位置有严格限制，可能需要额外整理。该插件仅适用于拥有 SourceLayer 共享链接的用户，不适合需要直接连接本地 SourceLayer 数据库或进行双向实时同步的需求，它本质上是一个单向的导入工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


