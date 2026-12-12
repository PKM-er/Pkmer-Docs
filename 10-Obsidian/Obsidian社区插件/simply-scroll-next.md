---
uid: 1796981885779006
title: "Obsidian 插件：simply-scroll-next"
tags: ["界面优化", "导航与状态栏", "效率工具", "obsidian插件"]
description: "只记录文件的滚动位置，不记录光标位置。没有闪烁，也没有跳动。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：simply-scroll-next

> [!Note] 插件名片
> - 插件名称：simply-scroll-next
> - 插件作者：QuincyLeo
> - 插件说明：只记录文件的滚动位置，不记录光标位置。没有闪烁，也没有跳动。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['界面优化', '导航与状态栏', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/quincy-leo/obsidian-simply-scroll-next)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?simply-scroll-next)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/quincy-leo/obsidian-simply-scroll-next/master/README.md)



## 概述

Simply-Scroll-Next 专注于解决 Obsidian 中切换笔记后无法回到上次浏览位置的问题。它仅记录 Markdown 文件的滚动位置，不记录光标位置，从而避免了因光标恢复导致的画面闪烁或跳动。启用后无需任何配置，插件会自动在滚动时保存位置，并在重新打开文件时精准恢复，实现平滑的视觉体验。

典型场景包括在长文档中深入阅读后，切换去处理其他任务，返回时直接停留在刚才的段落，无需重新滚动寻找；或者在快速切换多个笔记时，保持每个笔记的阅读进度独立且准确。无论是阅读视图还是编辑模式，都能无缝衔接你的浏览习惯。

相比同类插件，其核心特色在于“无缝遮蔽”与“焦点抑制”技术。在恢复位置前，笔记内容会短暂隐藏并淡入，防止看到从顶部跳动的过程；同时编辑器保持非聚焦状态，避免焦点抢夺引发的二次跳动。此外，它智能识别跳转目标，当通过标题链接或搜索结果打开文件时，会优先遵循 Obsidian 的默认定位逻辑，确保导航功能正常运作。

使用前需注意，该插件仅处理 Markdown 视图，不支持 PDF、Canvas 等其他类型。文件开头约前 10 行的位置可能无法被记忆，且恢复过程会使打开速度略微增加约 40 毫秒，部分用户可能会察觉这一细微延迟。如果你需要记录光标精确位置，或主要使用非 Markdown 格式笔记，此插件可能不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


