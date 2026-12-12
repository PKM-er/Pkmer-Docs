---
uid: 1796981858125000
title: "Obsidian 插件：Installation Limitter"
tags: ["效率工具", "文件管理", "界面优化", "obsidian插件"]
description: "根据你仓库里的文件数量，限制已安装插件的数量，帮你保持专注。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Installation Limitter

> [!Note] 插件名片
> - 插件名称：Installation Limitter
> - 插件作者：Arthur Kh
> - 插件说明：根据你仓库里的文件数量，限制已安装插件的数量，帮你保持专注。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['效率工具', '文件管理', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mainarthur/obsidian-plugins-limitter)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?plugins-limitter)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mainarthur/obsidian-plugins-limitter/master/README.md)



## 概述

Installation Limitter 旨在解决 Obsidian 用户容易陷入“生产力拖延”的问题，即花费大量时间浏览和配置插件，却忽略了核心的笔记创作。该插件通过设定一个基于库内文件数量的插件安装上限，强制用户将注意力回归到内容产出上。其核心逻辑是“以产定耗”，只有当你积累了足够的笔记文件时，才能解锁安装新插件的权限，从而将插件使用过程游戏化，鼓励用户先创作后拓展。

在实际使用中，这种机制能显著改变你的工作流。例如，当你刚建好一个包含 50 个笔记的新库时，插件允许你最多安装 10 个社区插件；若你试图安装第 11 个插件，按钮会被禁用并提示你“去写更多笔记”。另一个场景是，如果你删除了大量笔记导致文件总数下降，原本可用的插件槽位可能会变红，提醒你当前插件数量已超出库容量，需卸载部分插件或重新创作以恢复平衡。

相比其他单纯管理插件的插件，Installation Limitter 的特色在于其独特的动态配额算法。它并非静态限制，而是根据 `5 + 文件总数/10` 的公式实时计算上限，且已禁用但未卸载的插件依然占用槽位。设置页面提供了直观的仪表盘，用绿、黄、红三色清晰展示当前剩余槽位、距离解锁下一个槽位所需的文件数，以及哪些禁用插件仍在占用资源，让你对“生产力配额”一目了然。

需要注意的是，该插件主要适合希望克制自己“插件收集癖”、追求极简工作流的个人用户。它不适合那些依赖大量插件构建复杂自动化工作流、或频繁切换不同库进行专业协作的用户，因为严格的文件数挂钩机制可能会阻碍你快速部署必要工具。此外，由于它是通过禁用按钮来强制限制，如果你处于“超限”状态，将无法安装任何新插件，直到你通过创作或卸载来调整平衡。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


