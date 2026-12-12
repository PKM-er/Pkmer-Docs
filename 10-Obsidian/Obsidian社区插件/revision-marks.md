---
uid: 1796981882058000
title: "Obsidian 插件：Revision Marks"
tags: ["编辑工具", "日历与时间", "效率工具", "obsidian插件"]
description: "编辑会话结束后，更新时间戳和可选的修订次数。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Revision Marks

> [!Note] 插件名片
> - 插件名称：Revision Marks
> - 插件作者：Committed Sins
> - 插件说明：编辑会话结束后，更新时间戳和可选的修订次数。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['编辑工具', '日历与时间', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/committed-sins/obsidian-plugin-revision-marks)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?revision-marks)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/committed-sins/obsidian-plugin-revision-marks/master/README.md)



## 概述

Revision Marks 旨在解决笔记元数据更新时机不当的问题，它通过监测实际内容变化，在编辑会话结束后自动更新笔记的时间戳和可选的修订计数。该插件会等待你离开笔记、切换至阅读视图或显式保存时，才执行元数据写入，从而避免干扰正常的打字流程。如果内容未发生实质改变或执行了完全撤销，插件不会触发任何更新，确保元数据始终反映真实的编辑状态。

在典型场景中，当你完成一段长文写作并切换到其他笔记时，插件会自动将当前笔记的“更新时间”刷新为最新时刻，若启用计数功能，修订号也会随之递增。例如，你在整理项目文档时修改了多个文件，插件能准确区分哪些是实质性内容编辑，哪些只是格式调整或链接自动更新，仅对前者记录修订历史，让你清晰掌握文档的演变脉络。

相比其他自动时间戳插件，Revision Marks 的核心特色在于其严格的“会话边界”判定机制和精细的属性保护能力。它不仅支持自定义 `created`、`updated` 和 `revision` 属性名称，还能智能保留手动排列的前置属性块，避免破坏原有的 Frontmatter 结构。此外，它具备活动日志功能，允许用户查看最近 500 次元数据变更的详细原因，便于排查异常，同时支持在桌面端退出时完成未保存的会话，确保数据不丢失。

使用前需注意，该插件不会批量修改现有笔记，仅在新内容编辑完成后生效，因此不适合需要立即为所有旧笔记补全时间戳的需求。建议先在临时笔记中测试，确认配置无误后再应用于工作库。另外，若你依赖其他插件自动写入这些属性，需先禁用它们以避免冲突。对于不需要修订计数、仅希望简单记录最后修改时间的用户，可将计数功能关闭，仅保留时间戳更新功能。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


