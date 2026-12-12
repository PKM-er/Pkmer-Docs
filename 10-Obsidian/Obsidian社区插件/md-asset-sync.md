---
uid: 1796981865089000
title: "Obsidian 插件：MdAssetSync"
tags: ["文件管理", "图片与PDF", "效率工具", "obsidian插件"]
description: "导入外部 Markdown 文件时，自动从原始磁盘文件夹中解析图片。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：MdAssetSync

> [!Note] 插件名片
> - 插件名称：MdAssetSync
> - 插件作者：lunan
> - 插件说明：导入外部 Markdown 文件时，自动从原始磁盘文件夹中解析图片。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '图片与PDF', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/wlunan/MdAssetSync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?md-asset-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/wlunan/MdAssetSync/master/README.md)



## 概述

MdAssetSync 专为解决外部 Markdown 文件导入 Obsidian 时图片路径失效的问题而设计。它能在导入笔记的同时，根据原文件所在的磁盘位置解析相对或绝对路径，将引用的本地图片及可选附件自动复制到 Vault 中配置的附件目录。这一机制确保了笔记中的媒体资源在脱离原始文件夹后依然能正常显示，彻底避免了因路径变更导致的“破图”现象。

典型场景包括整理分散在电脑各处的个人笔记，或从其他平台批量迁移文档。例如，当你有一个包含本地截图的项目文档文件夹时，只需选中该文件夹，插件即可递归导入所有 Markdown 文件，并自动将文中引用的图片、PDF 或音频文件同步至 Vault。导入前会提供预览，显示检测到的图片数量和潜在问题，让你确认无误后再执行，极大提升了批量迁移的效率与安全性。

相比仅能移动文本的普通导入工具，MdAssetSync 的特色在于其精细的资源处理策略。它不仅支持标准的 Markdown 图片语法，还能识别 Obsidian 嵌入、HTML 标签及 `file://` 协议。插件提供灵活的附件同步模式，可选择仅同步图片，或包含 PDF、Office 文档等特定类型。此外，它具备智能去重能力，通过 MD5 校验复用相同内容的附件，并针对同名不同内容的文件提供追加后缀、覆盖或跳过等多种处理策略。

需要注意的是，该插件目前仅支持桌面端使用，且依赖本地文件系统访问权限。它不会处理网络图片或 Base64 编码的图片，这些内容在导入后保持原样。如果你主要处理的是纯文本笔记，或不需要管理复杂的本地媒体资源，此插件可能显得过于复杂。此外，导入过程中外部源文件必须保持可读状态，且若目标文件夹已存在同名笔记，插件会自动添加后缀而非覆盖，需留意此行为。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


