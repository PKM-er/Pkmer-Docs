---
uid: 1796981849357000
title: "Obsidian 插件：Decimator"
tags: ["编辑工具", "文字处理", "效率工具", "obsidian插件"]
description: "轻松创建和缩进多级十进制列表（如 1.1、1.2、1.2.1）！- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Decimator

> [!Note] 插件名片
> - 插件名称：Decimator
> - 插件作者：Henry Condon
> - 插件说明：轻松创建和缩进多级十进制列表（如 1.1、1.2、1.2.1）！- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['编辑工具', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/henrycondon/decimator)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?decimator)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/henrycondon/decimator/master/README.md)



## 概述

Decimator 让 Obsidian 中的十进制编号列表（如 1.1、1.2.1）像原生列表一样智能运作。它自动处理编号、缩进和重排，当你输入新条目时，后续项目会自动更新序号，子项也会跟随父项移动。这解决了 Obsidian 默认将此类编号视为纯文本、缺乏结构化交互的痛点，使层级大纲的编辑变得流畅且无需手动调整。

在撰写技术文档、法律合同或复杂项目计划时，该插件尤为实用。例如，在“1.2 范围”下新增一个子项时，直接按 Enter 即可生成“1.2.1”，后续内容自动顺延；若需调整层级，使用 Tab 或 Shift-Tab 可快速嵌套或移出条目，Alt方向键则能带着子项整体上下移动，极大提升了长文档的结构调整效率。

相比仅支持基础 Markdown 列表的插件，Decimator 的特色在于对非标准十进制语法的深度支持。它能在阅读视图中保持缩进和颜色高亮，并提供“重排与重新缩进”命令一键修复全文件编号错误。此外，它支持将现有的无序或有序 Markdown 列表直接转换为十进制列表，且能兼容从 0 或 1 开始的子层级编号习惯，灵活性高于许多同类工具。

需要注意的是，由于十进制编号并非标准 Markdown 语法，在 Obsidian Publish或其他不支持该插件的应用中，列表会显示为无缩进的纯文本行。此外，任何以十进制数字开头的行（包括正文中的“3.14”）都会被识别为列表项，若需暂时禁用，可通过侧边栏图标关闭。因此，它不适合需要频繁在多种 Markdown 渲染器间无缝共享格式的场景，也不适合对纯文本行首数字极度敏感且不愿手动切换状态的写作环境。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


