---
uid: 1796981891962000
title: "Obsidian 插件：Typed Links"
tags: ["模板与链接处理", "文件管理", "效率工具", "obsidian插件"]
description: "输入 @<类型> 即可基于仓库自身的类型/子类型属性，对笔记进行链接、创建或分类。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Typed Links

> [!Note] 插件名片
> - 插件名称：Typed Links
> - 插件作者：Amit K
> - 插件说明：输入 @<类型> 即可基于仓库自身的类型/子类型属性，对笔记进行链接、创建或分类。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['模板与链接处理', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ak0r/object-oriented-notes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?object-oriented-notes)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ak0r/object-oriented-notes/master/README.md)



## 概述

Typed Links 将笔记库中已有的 `types` 和 `subtypes` 属性转化为高效的链接工具。它不引入新的属性或强制的文件夹结构，而是直接利用现有的分类体系，让你通过输入 `@` 符号快速定位、创建或归类笔记。所有生成的链接均为标准的 `[[wikilink]]`，即使日后禁用或卸载插件，这些链接依然有效，彻底避免了格式锁定问题。

在日常写作中，当你需要引用某类特定对象时，无需离开键盘即可操作。例如，输入 `@people/ami` 可以迅速筛选并链接到“人物”类型下名为“Ami”的笔记；若该笔记尚不存在，插件会提供从模板创建新笔记或仅插入未解析链接的选项。此外，你还可以在编辑器内直接创建新的类型或子类型，并为其配置图标、颜色及默认模板，实现分类体系的即时扩展。

该插件的核心优势在于其“零配置”特性与跨平台兼容性。它自动识别笔记库中现有的类型定义，无需预先设置文件夹或特定格式，且完全支持移动端使用，不依赖任何桌面端专属 API。与同类插件相比，它强调对现有元数据的无缝整合，而非要求用户重构笔记结构，使得分类管理更加轻量且灵活。

需要注意的是，Typed Links 依赖笔记库中已存在的 `types` 或 `subtypes` 属性来识别分类。如果你的笔记库尚未建立此类分类体系，或者不使用基于属性的分类方法，该插件可能无法发挥其核心价值。此外，虽然它支持自定义图标和颜色，但这些仅用于视觉展示，底层数据仍保持为纯文本链接，适合追求数据纯净性和长期可维护性的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


