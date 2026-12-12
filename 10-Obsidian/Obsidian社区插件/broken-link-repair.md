---
uid: 1796981846075001
title: "Obsidian 插件：Broken Link Repair"
tags: ["模板与链接处理", "文件管理", "效率工具", "obsidian插件"]
description: "一键找出指向不存在笔记的链接，并将它们全部指向正确的笔记。查看笔记被哪些别名链接，并将缺失的别名添加到其“别名”属性中。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Broken Link Repair

> [!Note] 插件名片
> - 插件名称：Broken Link Repair
> - 插件作者：Alex Daniel Herrera Sánchez
> - 插件说明：一键找出指向不存在笔记的链接，并将它们全部指向正确的笔记。查看笔记被哪些别名链接，并将缺失的别名添加到其“别名”属性中。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['模板与链接处理', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/strakes99/broken-link-repair)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?broken-link-repair)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/strakes99/broken-link-repair/master/README.md)



## 概述

Broken Link Repair 旨在解决笔记库中因名称变更或拼写错误导致的“死链”问题。它不仅能扫描出所有指向不存在笔记的链接，还能智能匹配最相似的现有笔记，让你一键批量修复。此外，它提供别名管理面板，自动识别笔记在链接中实际使用的各种称呼，并建议将这些常用名添加到笔记的 `aliases` 属性中，从而保持链接文本与笔记属性的一致性。

想象一下，你曾将角色链接为 `[[Axel]]`，但后来将其重命名为 `Alex`，导致旧链接失效。此时，插件会列出这些断链，并建议指向 `Alex`。你可以选择保留 `Axel` 作为显示文本（变为 `[[Alex|Axel]]`），或者直接将 `Axel` 添加为 `Alex` 的别名。另一个场景是，当链接指向尚未创建的笔记时，插件也能识别出其他链接中已使用的相似名称，帮助你统一命名规范。

与仅列出断链的插件不同，Broken Link Repair 提供了“修复”与“别名”的双重工作流。它支持忽略特定建议以避免误操作，并能在修复前预览所有受影响的文件。其特色在于能处理嵌入链接、Markdown 链接等多种格式，且允许其他插件（如 TTRPG 插件）接入其修复视图，实现跨插件的链接管理。

需要注意的是，该插件界面目前仅支持英文。它主要处理指向笔记的链接，不涵盖笔记内部缺失章节或块的链接，也不处理附件文件。由于修复操作会直接修改笔记内容，虽然支持撤销，但建议重要操作前备份。如果你只是偶尔手动重命名笔记，或不需要批量处理大量断链，此插件可能显得功能过剩。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


