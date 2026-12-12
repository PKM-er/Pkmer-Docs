---
uid: 1796981861980006
title: "Obsidian 插件：Links in New Tabs"
tags: ["模板与链接处理", "界面优化", "效率工具", "obsidian插件"]
description: "默认在新标签页中打开内部链接，支持同笔记标题链接、标签页复用，以及通过 Cmd/Ctrl+点击 切换行为。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Links in New Tabs

> [!Note] 插件名片
> - 插件名称：Links in New Tabs
> - 插件作者：blursedperf
> - 插件说明：默认在新标签页中打开内部链接，支持同笔记标题链接、标签页复用，以及通过 Cmd/Ctrl+点击 切换行为。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['模板与链接处理', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/blursedperf/obsidian-links-in-new-tabs)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?links-in-new-tabs)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/blursedperf/obsidian-links-in-new-tabs/master/README.md)



## 概述

Links in New Tabs 旨在解决 Obsidian 默认点击内部链接会替换当前标签页，导致阅读上下文丢失的问题。该插件将 Wiki链接、Markdown 链接、属性链接、反向链接、图谱节点及 Canvas 链接的默认行为改为在新标签页中打开。它支持将新链接打开为独立标签页、右侧分栏或弹出窗口，并允许用户通过快捷键快速切换默认行为，从而让多文档并行阅读成为常态，不再需要频繁在标签页间切换或手动新建。

在整理复杂知识库或进行文献综述时，这一特性尤为实用。例如，当你在阅读一篇笔记时，需要同时参考多个引用的来源，点击这些链接会依次生成新的标签页，你可以像浏览器一样在多个文档间快速跳转对比，而无需担心丢失当前正在阅读的位置。此外，如果你正在撰写长文并频繁查阅相关条目，这种模式能让你保持主文档的专注度，同时随时调出辅助资料进行核对。

相比同类插件，Links in New Tabs 具备更细致的智能处理机制。它能识别当前笔记内的标题或块引用链接，点击时仅在当前标签页内滚动定位，避免产生重复标签页。同时，它支持“标签页复用”选项，若目标笔记已打开，则直接聚焦而非新建。此外，插件支持 Cmd/Ctrl+Click 行为反转，允许用户根据习惯选择按住修饰键在当前页打开或在新页打开，且完全兼容多窗口布局，确保在分屏或弹出窗口中也能正常工作。

该插件完全离线运行，不发起任何网络请求，适合对隐私和数据安全有极高要求的用户，如考试场景或敏感资料处理。需要注意的是，它主要改变链接打开方式，并不提供链接管理或批量编辑功能。如果你习惯于单标签页线性阅读，或主要依赖移动端使用 Obsidian，该插件带来的多标签页管理可能反而增加操作负担，因此建议桌面端重度多文档用户优先考虑安装。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


