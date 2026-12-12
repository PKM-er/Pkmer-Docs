---
uid: 1796981863744008
title: "Obsidian 插件：Mapdown"
tags: ["思维导图", "编辑工具", "图表与可视化", "obsidian插件"]
description: "把任意 Markdown 笔记变成思维导图，文字和导图实时同步。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Mapdown

> [!Note] 插件名片
> - 插件名称：Mapdown
> - 插件作者：ianjin
> - 插件说明：把任意 Markdown 笔记变成思维导图，文字和导图实时同步。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['思维导图', '编辑工具', '图表与可视化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/leftlive/mapdown)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?mapdown)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/leftlive/mapdown/master/README.md)



## 概述

Mapdown 允许用户直接以思维导图的形式编辑 Markdown 笔记，核心在于保持文本与图形视图的实时同步。它不依赖独立的文件格式，而是将标题和列表直接映射为导图节点，所有修改均实时保存回同一个 `.md` 文件。这意味着你的笔记依然保持纯 Markdown 格式，原有的链接、搜索、同步及版本历史功能完全不受影响，实现了“一份笔记，两种视角”的无缝体验。

在实际使用中，你可以利用分屏功能同时查看文本和导图：点击导图节点，右侧 Markdown 会自动跳转至对应行；反之，在文本中移动光标，导图也会同步高亮。此外，通过 `![[My map]]` 语法，你可以将导图作为嵌入式对象插入到普通笔记中，甚至只嵌入特定分支。这种嵌入方式支持缩放和交互，让复杂的知识结构能直观地展示在文档流中，适合用于项目规划或知识梳理。

相比其他同类插件，Mapdown 的特色在于对 Obsidian 生态的深度整合与高性能表现。节点内支持渲染 Markdown、图片及 `[[wikilinks]]`，并具备悬停预览功能。它引入了“焦点模式”，按 F 键即可隐藏无关分支，聚焦当前思路；同时支持任务进度统计，父节点会自动显示子任务的完成比例。性能方面，它能流畅处理数千个节点的大图，并在桌面、手机和平板上提供一致的触控与键盘操作体验，无需额外配置即可跨设备使用。

使用前需注意，若将普通笔记转换为导图，系统会先备份原文，但建议提前确认转换逻辑。该插件不适合需要频繁在 XMind 等外部软件间往返编辑且依赖复杂非 Markdown 格式的场景，尽管它支持 XMind 导入导出，但核心优势仍在于 Obsidian 内部的纯 Markdown 工作流。若你的需求是纯图形化设计而非笔记管理，此插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


