---
uid: 1796981871777002
title: "Obsidian 插件：Note Peek"
tags: ["界面优化", "导航与状态栏", "效率工具", "obsidian插件"]
description: "只展示另一篇笔记的一瞥：开头或结尾的几行，或者某个章节，并附上链接指向其余部分。支持在提示框（callouts）和警告框（admonitions）内使用。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Note Peek

> [!Note] 插件名片
> - 插件名称：Note Peek
> - 插件作者：pesstudios
> - 插件说明：只展示另一篇笔记的一瞥：开头或结尾的几行，或者某个章节，并附上链接指向其余部分。支持在提示框（callouts）和警告框（admonitions）内使用。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['界面优化', '导航与状态栏', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/pesstudios/note-peek)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?note-peek)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/pesstudios/note-peek/master/README.md)



## 概述

Note Peek 解决了 Obsidian 中标准嵌入（`![[note]]`）必须显示整篇笔记的局限，允许用户仅展示笔记的前几行、后几行或特定章节。它通过代码块语法实现“窥视”功能，在显示有限内容的同时，自动附带一个指向剩余内容的链接。这种机制让长列表或日志能紧凑地嵌入到仪表盘、提示框（Callouts）或 Admonition 块中，避免了页面被冗长内容撑爆，同时保留了快速访问完整笔记的能力。

想象你正在维护一个家庭购物清单，希望在主仪表盘上只看到最近添加的几项，而不必展开整个列表；或者你有一篇按时间倒序排列的日记，希望只预览最新的一条记录。使用 Note Peek，你可以设置 `lines: 4` 显示前四行，或设置 `from: end` 显示最后几行。当需要查看完整内容时，点击下方的“更多行”链接即可就地展开，无需跳转页面，阅读体验流畅且上下文连贯。

与 Dataview 等需要复杂查询的插件不同，Note Peek 无需配置数据库或编写复杂代码，只需简单的 Markdown 代码块即可生效。它的一个显著优势是动态更新能力：当源笔记内容发生变化时，预览窗口会自动同步刷新，无需手动刷新。此外，它支持通过 `section` 参数精准定位到笔记中的特定标题或块 ID，并能灵活控制是否包含代码块或嵌入行，提供了比标准嵌入更精细的内容过滤粒度。

需要注意的是，Note Peek 主要服务于“预览”场景，不适合用于需要频繁编辑嵌入内容的情况，因为展开后的内容仍属于源笔记，编辑操作会直接修改原文件。此外，它不存储任何数据，也没有全局设置界面，所有行为均由代码块内的参数决定。如果你需要的是双向链接的自动反向引用列表，或者基于元数据的复杂视图聚合，Note Peek 并非最佳选择，它更专注于轻量级的内容片段展示。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


