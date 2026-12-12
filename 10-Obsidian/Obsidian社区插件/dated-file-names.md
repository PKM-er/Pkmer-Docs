---
uid: 1796981849192000
title: "Obsidian 插件：Dated File Names"
tags: ["文件管理", "日历与时间", "效率工具", "obsidian插件"]
description: "保持带日期笔记的命名格式一致。修复了开头日期后连字符的问题，例如“2026-12-04 - Meeting”，并为主要包含带日期笔记的文件夹中新建的笔记自动添加今天的日期。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Dated File Names

> [!Note] 插件名片
> - 插件名称：Dated File Names
> - 插件作者：Philipp Reichelt
> - 插件说明：保持带日期笔记的命名格式一致。修复了开头日期后连字符的问题，例如“2026-12-04 - Meeting”，并为主要包含带日期笔记的文件夹中新建的笔记自动添加今天的日期。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '日历与时间', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/reicheltmediadesign/obsidian-dated-file-names)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?dated-file-names)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/reicheltmediadesign/obsidian-dated-file-names/master/README.md)



## 概述

Dated File Names 致力于解决带日期笔记命名格式不统一的问题。它会自动将日期后的连字符、破折号或下划线统一替换为标准的短破折号，并在缺失分隔符时自动补全。此外，当你在以日期命名的文件夹中新建笔记时，插件会自动在标题前添加当天的日期，确保命名规范的一致性。

想象一下，你刚开完会准备记录，只需输入“Meeting”并确认，插件就会将其重命名为“2026-12-04 – Meeting”，省去了手动输入日期的麻烦。或者，当你从其他设备同步笔记到本地时，那些格式混乱的文件名也会被自动修正，无需逐个手动调整。

与同类插件相比，它的特色在于“不越权”和“智能识别”。它只在新建笔记时添加一次日期，之后无论你怎么修改或移除日期，它都不会再干预。同时，它能自动识别哪些文件夹属于“日期文件夹”，你也可以手动指定某些文件夹永远添加或永远不添加日期。所有重命名操作都通过 Obsidian 原生机制完成，确保内部链接自动更新，且全程离线运行，不收集任何数据。

需要注意的是，该插件仅处理以 `YYYY-MM-DD` 或 `YYYY-MM` 开头的文件名，纯日期笔记（如日记）和日期不在开头的笔记不会被修改。如果你希望插件在每次重命名时都强制添加日期，或者需要处理非标准日期格式，它可能无法满足需求。此外，如果关闭了 Obsidian 的“自动更新内部链接”选项，修正文件名时可能会触发两次链接更新确认，建议保持该选项开启以获得更流畅的体验。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


