---
uid: 1796981862731000
title: "Obsidian 插件：Local Tags"
tags: ["搜索与排序", "编辑工具", "文件管理", "obsidian插件"]
description: "支持文件内标签，提供自动补全、高亮显示以及层级化搜索视图。 - 该插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Local Tags

> [!Note] 插件名片
> - 插件名称：Local Tags
> - 插件作者：mstksb
> - 插件说明：支持文件内标签，提供自动补全、高亮显示以及层级化搜索视图。 - 该插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['搜索与排序', '编辑工具', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mstksb/obsidian-local-tags)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?local-tags)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mstksb/obsidian-local-tags/master/README.md)



## 概述

Local Tags 插件为 Obsidian 引入了文件级本地标签功能，使用 `##` 前缀定义仅在当前笔记内生效的标签。它提供独立的自动补全、高亮显示以及层级化搜索视图，确保每个笔记拥有独立的标签词汇表，避免不同文档间的标签混淆或建议干扰。

典型场景如撰写项目计划时，可在同一文件中定义 `##people/Alex` 等层级标签。当你在不同笔记间切换时，补全建议和标签面板会随当前文件动态更新，仅显示该文件内的标签。若需快速定位，点击面板中的标签即可在当前文件内搜索，或按住 Shift 点击以循环高亮该标签的所有出现位置。

相比标准的全库 `#` 标签，Local Tags 的核心特色在于“文件隔离”与“局部装饰”。你可为每个笔记单独设置标签的颜色、背景及字体样式，并支持从父级标签继承样式。此外，插件允许在标签旁添加简短描述，这些描述会在补全建议和悬停提示中显示，帮助快速理解标签含义，而无需查阅全局标签列表。

需注意，该插件目前仅支持桌面版 Obsidian，且对非英语（如中文）输入法的兼容性未经全面验证。如果你依赖全库统一的标签体系进行跨文档检索，或需要移动端支持，此插件可能不适用。它更适合需要精细管理单篇文档内部结构、且希望保持标签语义局部化的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


