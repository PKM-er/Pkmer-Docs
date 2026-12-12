---
uid: 1796981881491000
title: "Obsidian 插件：Replacio"
tags: ["编辑工具", "效率工具", "文字处理", "obsidian插件"]
description: "100% 本地运行的文本扩展与代码片段引擎，支持智能大小写、动态占位符、退格撤销、Markdown 上下文保护，以及 JSON/CSV/plist/AHK 格式的导入与导出。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Replacio

> [!Note] 插件名片
> - 插件名称：Replacio
> - 插件作者：markuslitz
> - 插件说明：100% 本地运行的文本扩展与代码片段引擎，支持智能大小写、动态占位符、退格撤销、Markdown 上下文保护，以及 JSON/CSV/plist/AHK 格式的导入与导出。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编辑工具', '效率工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/markuslitz/obsidian-replacio)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?replacio)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/markuslitz/obsidian-replacio/master/README.md)



## 概述

Replacio 是一款完全本地运行的文本扩展与片段引擎，旨在解决重复输入相同长文本的繁琐问题。它通过定义触发词，在输入空格、Tab 或标点符号时自动展开为预设内容。核心功能包括智能大小写匹配、动态占位符支持以及针对 Markdown 语境的智能保护，确保在代码块、链接或数学公式中不会误触发，从而保持笔记结构的完整性。

典型使用场景包括快速插入常用联系方式或法律免责声明。例如，输入 `;mail` 可自动展开为完整的邮箱地址，输入 `omw` 则根据上下文智能调整为 `On my way!` 或 `ON MY WAY!`。它还支持动态内容插入，如在签名档中自动填入当前日期 `{{date}}` 或当前笔记标题 `{{title}}`，极大提升了撰写邮件、会议记录或文档模板时的效率。

相比同类插件，Replacio 的特色在于其强大的导入导出能力，支持 JSON、CSV、macOS 文本替换及 AutoHotkey 格式，方便用户迁移现有规则库。此外，它具备“设备本地激活”机制，默认在新设备上关闭，避免同步库时意外改变其他设备的输入体验。其 O(1) 编译索引确保即使拥有数千条规则，设置界面依然流畅，且支持双语界面自动适配。

使用前需注意，该插件默认处于关闭状态，需手动在设置或状态栏开启“本机激活”。它不适合需要云端同步规则或依赖网络服务的场景，因为所有数据均存储在本地且不进行任何遥测。若你的工作流不涉及大量重复文本输入，或主要依赖系统级全局文本替换而非笔记内编辑，此插件可能并非必需。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


