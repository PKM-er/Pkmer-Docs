---
uid: 1796981871846001
title: "Obsidian 插件：Note Schema"
tags: ["数据处理", "效率工具", "文件管理", "obsidian插件"]
description: "根据 JSON Schema 规则检查笔记属性和标签，找出需要关注的笔记。- 此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Note Schema

> [!Note] 插件名片
> - 插件名称：Note Schema
> - 插件作者：Brian Sunter
> - 插件说明：根据 JSON Schema 规则检查笔记属性和标签，找出需要关注的笔记。- 此插件未经 Obsidian 官方人工审核。
> - 插件分类：['数据处理', '效率工具', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/briansunter/obsidian-schema)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?note-schema)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/briansunter/obsidian-schema/master/README.md)



## 概述

Note Schema 是一款专注于笔记元数据一致性的检查工具，核心功能是将笔记的属性（Properties）和标签与 JSON Schema 规则进行比对。它允许用户定义一套标准化的数据规范，自动扫描库中所有笔记，快速定位那些缺失必要字段或格式不符合预期的文件。通过这种机制，你可以确保关键信息如状态、作者或分类始终存在且格式正确，从而解决长期积累后笔记结构混乱、难以检索的问题。

在典型使用场景中，你可以为不同类别的笔记设定专属规则。例如，要求所有标记为“book”的笔记必须包含“author”属性，或者规定“project”类笔记的“status”字段只能从预设的枚举值（如 planned, active, done）中选择。当某篇笔记缺少作者信息或状态填写错误时，插件会在侧边栏清晰列出问题，点击即可直接跳转到该文件进行修正，无需手动逐个排查。

相比其他仅做简单检查的工具，Note Schema 支持完整的 JSON Schema Draft 7 标准，提供了极高的灵活性。它具备强大的选择器机制，可以基于标签、文件名路径或特定属性组合来精准触发规则，避免对不相关的笔记产生误报。此外，所有验证均在本地运行，不依赖网络，且支持在元数据变更时自动重新验证，无需手动刷新，兼顾了性能与隐私安全。

需要注意的是，该插件主要校验 Frontmatter 属性和标签，目前不支持对笔记正文内容进行验证。如果你需要检查正文中的特定文本模式或复杂逻辑，此插件无法满足需求。另外，由于规则基于严格的 JSON Schema，配置过程需要一定的逻辑基础，不适合完全零代码门槛的用户。对于仅需简单标签统计或无需严格数据规范的用户，可能会觉得其配置略显复杂。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


