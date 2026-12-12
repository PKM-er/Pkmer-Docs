---
uid: 1796981852471007
title: "Obsidian 插件：Float Search Window"
tags: ["搜索与排序", "界面优化", "效率工具", "obsidian插件"]
description: "在浮动窗口中打开原生搜索，预览匹配结果，并使用中文输入法进行快速搜索。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Float Search Window

> [!Note] 插件名片
> - 插件名称：Float Search Window
> - 插件作者：AiurArtanis
> - 插件说明：在浮动窗口中打开原生搜索，预览匹配结果，并使用中文输入法进行快速搜索。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['搜索与排序', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/aiurartanis/Obsidian-Float-Search-Window)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?float-search-window)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/aiurartanis/Obsidian-Float-Search-Window/master/README.md)



## 概述

Float Search Window 将 Obsidian 的原生搜索功能从侧边栏解放出来，以浮动窗口的形式呈现在当前笔记上方。它支持使用 `path:` 或 `tag:` 等查询语法缩小搜索范围，并允许在选中搜索结果时直接在旁边预览原文内容。此外，插件还内置了快速搜索模式，通过双击 `Shift` 键即可唤起，支持按文件名、标题或正文片段进行极速跳转，让查找过程不再需要切换视图或打断当前阅读流。

典型场景包括在撰写长文时，需要频繁引用其他笔记中的具体段落。你可以直接发起全局搜索，利用 `Tab` 键在右侧预览命中内容，确认无误后再打开文件，无需手动滚动查找。另一个场景是快速定位特定笔记，例如想找某篇阅读清单，双击 `Shift` 输入关键词，结果会实时匹配标题或正文，选中后直接跳转到对应位置，效率远高于传统的文件树浏览。

相比同类插件，该工具对中文输入法做了专门优化，快速搜索会等待选词上屏后再更新结果，避免了拼音输入过程中的干扰。它作为原 Floating Search 的独立续作，保留了原作者的核心逻辑，同时适配了 Obsidian 1.15.1 的相关性排序，并改进了正则搜索和预览体验。筛选栏支持灵活控制是否包含数据库和白板文件，还能按收藏状态、大小写敏感及正则模式进行精细过滤，兼顾了通用性与专业性。

使用前需注意，若曾启用过旧版 Floating Search，请先停用以避免冲突。该插件主要服务于高频搜索和快速跳转需求，不适合那些仅偶尔使用搜索功能、或更依赖侧边栏固定视图进行多任务管理的用户。此外，虽然支持通过 URI 从外部应用发起搜索，但核心体验仍集中在 Obsidian 内部的操作流畅度上，若你的工作流极少涉及跨应用搜索，其 URI 功能可能显得多余。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


