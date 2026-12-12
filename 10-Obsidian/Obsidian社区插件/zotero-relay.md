---
uid: 1796981897704000
title: "Obsidian 插件：Zotero Relay"
tags: ["zotero", "学术与科研", "第三方工具集成", "移动端优化", "文件管理", "obsidian插件"]
description: "在桌面端和移动端导入 Zotero 文献笔记，已验证与 Zotero Integration 模板兼容，并支持保护个人内容区域。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Zotero Relay

> [!Note] 插件名片
> - 插件名称：Zotero Relay
> - 插件作者：Dev
> - 插件说明：在桌面端和移动端导入 Zotero 文献笔记，已验证与 Zotero Integration 模板兼容，并支持保护个人内容区域。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['zotero', '学术与科研', '第三方工具集成', '移动端优化', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hackrlife/Zotero-Relay)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?zotero-relay)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hackrlife/Zotero-Relay/master/README.md)



## 概述

Zotero Relay 致力于打通 Zotero 与 Obsidian 的文献管理流程，支持在桌面端和移动端同步导入文献笔记。它直接运行你现有的 Zotero Integration 模板，自动提取元数据、摘要、高亮及标签，并生成结构化的笔记。无论是通过本地 API 读取桌面 Zotero，还是使用 Web API 键连接云端库，该插件都能确保文献信息准确无误地转化为 Obsidian 中的 Markdown 文件，实现文献库的无缝迁移。

典型场景包括：在手机上快速查阅文献时，无需安装 Zotero 客户端，只需配置好 API 键即可直接导入最新笔记；或者在写作过程中，需要频繁更新某篇文献的标注和评论时，使用“Update this note”命令即可刷新内容，同时保留你之前添加的个人笔记。此外，它还能在笔记中插入 Pandoc 引用或按特定 CSL 样式生成参考文献列表，极大简化了学术写作的引用管理。

相比同类插件，Zotero Relay 的核心优势在于对“个人内容”的极致保护。它通过 `persist` 块机制，确保在重新导入文献时，你手动编写的文字不会被覆盖，而是与最新的高亮和注释共存。此外，它内置了模板医生功能，能检测模板语法错误，并支持从 Zotero Integration 平滑迁移，兼容 Nunjucks 模板语言，让习惯旧模板的用户无需重写配置即可继续使用。

使用前需注意，桌面端需开启 Zotero 的本地通信权限，移动端则需创建只读 API 键并先同步云端数据。该插件不适合需要完全自动化、无人值守批量导入的场景，因为批量更新前会要求确认，且遇到标记损坏或歧义的笔记时会跳过而非强行覆盖。如果你依赖 Zotero 的复杂本地插件功能，或希望笔记内容完全由程序生成而不保留个人修改，这可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


