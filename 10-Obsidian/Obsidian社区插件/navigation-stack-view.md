---
uid: 1796981869379000
title: "Obsidian 插件：Navigation History"
tags: ["导航与状态栏", "效率工具", "界面优化", "obsidian插件"]
description: "在侧边栏以可点击的堆栈形式展示你的后退/前进导航历史，点击即可跳转到任意条目，还能在最近两个笔记之间快速切换。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Navigation History

> [!Note] 插件名片
> - 插件名称：Navigation History
> - 插件作者：Marshall
> - 插件说明：在侧边栏以可点击的堆栈形式展示你的后退/前进导航历史，点击即可跳转到任意条目，还能在最近两个笔记之间快速切换。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['导航与状态栏', '效率工具', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zyx954/obsidian-navigation-stack-view)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?navigation-stack-view)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zyx954/obsidian-navigation-stack-view/master/README.md)



## 概述

Navigation History 将侧边栏变为可视化的导航栈，让你清晰看到可回退和前进的笔记列表。它解决了 Obsidian 原生前后导航只能按顺序点击、无法直观查看历史路径的痛点，核心功能是提供可点击的历史堆栈，支持从任意条目直接跳转，并能在当前笔记与上一篇之间快速切换。

典型场景包括整理长文时的回溯：当你连续阅读多篇笔记后，想回到刚才读过的某一篇，无需反复点击“后退”，直接在侧边栏点击目标条目即可一步到位。另一个场景是快速对比：利用“切换上一篇笔记”功能，可以在当前笔记和上一篇之间来回切换，且不会累积冗余的历史记录，适合快速核对前后内容。

相比同类插件，它的特色在于“智能跟随”与“安全覆盖”。当笔记重命名或删除时，历史列表会自动更新或移除对应条目，保持数据同步。此外，它提供可选的“覆盖核心导航”设置，能接管 Obsidian 原生的前后命令，确保侧边栏显示与实际跳转完全一致，且该设置完全可逆，不影响快捷键绑定，也不会在非 Markdown 视图（如 PDF、画布）中干扰原生行为。

使用前需注意，该插件仅追踪 Markdown 笔记，PDF、图片、画布等视图不会记录在历史栈中。另外，历史数据仅存在于内存中，重启 Obsidian 后会清空，因此不适合需要长期保存浏览轨迹的用户。如果你主要依赖非笔记类视图的导航，或希望历史持久化存储，此插件可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


