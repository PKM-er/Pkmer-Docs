---
uid: 1796981845924000
title: "Obsidian 插件：Booklet"
tags: ["编辑工具", "效率工具", "学习与教育", "obsidian插件"]
description: "以独立视图打开小册子笔记，并将其中填写的答案写入笔记的记录部分。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Booklet

> [!Note] 插件名片
> - 插件名称：Booklet
> - 插件作者：Benjamin Armstrong III
> - 插件说明：以独立视图打开小册子笔记，并将其中填写的答案写入笔记的记录部分。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['编辑工具', '效率工具', '学习与教育', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/benthepsychologist/booklet-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?booklet)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/benthepsychologist/booklet-obsidian/master/README.md)



## 概述

Booklet 将符合特定格式的 Markdown 笔记转化为交互式学习界面。它利用 Obsidian 原生渲染器展示内容，提供按钮、文本框等交互组件，让静态笔记变成可操作的练习册。用户填写的答案会自动写入笔记末尾的 records 区域，所有数据均保留在本地文件中，无需依赖外部数据库或云端服务，确保数据完全由用户掌控。

典型场景包括制作课程讲义或自我测试。例如，你可以创建一个包含多个章节的复习笔记，每个章节下设若干选择题或填空题。打开笔记时，它会以卡片形式展示各模块，点击即可进入具体活动页面进行作答。完成练习后，答案即时记录在笔记中，方便后续回顾或导出，适合用于个人知识管理或教学准备。

与同类插件相比，Booklet 的核心优势在于“数据本地化”与“原生集成”。它不创建额外的数据库文件，答案直接嵌入笔记本身，因此笔记依然可以被全文搜索、同步和编辑。此外，它支持移动端适配，作者已在 iPhone 上测试，确保在手机宽度下也能正常浏览和交互，这在同类插件中较为少见。

使用前需注意，笔记必须包含 `booklet: "0.20"` 的 front matter 标记才能被识别。该插件仅支持 Booklet 0.20 格式，旧版本或不符合规范的结构可能无法正确渲染。它不适合需要复杂工作流、自动评分或多人协作的场景，主要服务于个人化的、基于 Markdown 的静态内容交互需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


