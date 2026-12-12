---
uid: 1796981845451000
title: "Obsidian 插件：Bases Preview"
tags: ["表格", "界面优化", "效率工具", "obsidian插件"]
description: "在 Bases 表格行内直接预览笔记内容，还能快速新建笔记。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Bases Preview

> [!Note] 插件名片
> - 插件名称：Bases Preview
> - 插件作者：codybontecou
> - 插件说明：在 Bases 表格行内直接预览笔记内容，还能快速新建笔记。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['表格', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/codybontecou/obsidian-bases-preview)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bases-preview)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/codybontecou/obsidian-bases-preview/master/README.md)



## 概述

Bases Preview 为 Obsidian 的 Bases 视图提供了一种增强体验，核心在于让表格行直接显示笔记内容的预览。它不再仅仅展示属性字段，而是通过一个专门的“预览”列，呈现每篇笔记正文的前 N 个字符。当笔记内容发生变化时，预览会自动刷新，确保你看到的摘要始终是最新的，从而在浏览数据库时能快速把握每篇笔记的核心信息，无需频繁点开文件。

典型的使用场景包括快速审阅大量笔记或管理项目状态。例如，当你维护一个包含数十个任务的项目库时，可以在表格中直接看到每个任务笔记开头的描述，判断进度或内容是否相关；或者在整理知识库时，通过预览列快速扫描多篇文献的摘要部分。此外，表格下方的“新建笔记”按钮允许你一键创建新笔记，并自动预填当前 Bases 视图的过滤条件（如状态为“进行中”），极大简化了数据录入流程。

相比其他仅展示属性的插件，Bases Preview 的特色在于其灵活的内容源配置。你可以选择预览笔记的完整正文（自动去除 Frontmatter），或者指定仅提取某个特定标题下的文本，这对于结构固定的笔记模板非常实用。预览长度也可在设置中自定义，默认显示 200 字符，用户可根据屏幕空间调整。悬停在预览单元格上时，还能展开查看更长的摘录，这种交互设计在保持表格整洁的同时提供了足够的信息深度。

使用前需注意，该插件依赖 Obsidian 1.13 或更高版本，且目前推荐手动安装。它主要服务于基于 Bases 视图的工作流，如果你不使用 Bases 功能，或者需要预览非文本媒体（如图片、音频），此插件并不适用。此外，由于它通过读取缓存生成预览，对于极大文件的实时性可能略有延迟，建议将预览长度设置在合理范围内以优化性能。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


