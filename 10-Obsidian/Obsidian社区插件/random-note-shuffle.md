---
uid: 1796981880339002
title: "Obsidian 插件：Random Note Shuffle"
tags: ["学习与教育", "效率工具", "文件管理", "obsidian插件"]
description: "用加权间隔重复法，从你的仓库里随机打开一篇笔记。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Random Note Shuffle

> [!Note] 插件名片
> - 插件名称：Random Note Shuffle
> - 插件作者：nesoy
> - 插件说明：用加权间隔重复法，从你的仓库里随机打开一篇笔记。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['学习与教育', '效率工具', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nesoy/random-note-shuffle)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?random-note-shuffle)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nesoy/random-note-shuffle/master/README.md)



## 概述

Random Note Shuffle 旨在解决笔记库中大量内容被遗忘、难以主动回顾的问题。它的核心功能是快速打开一篇随机笔记，或者基于间隔重复算法，优先展示那些很久未被查看过的笔记。通过读取笔记 Frontmatter 中的日期属性，插件能智能判断哪篇笔记最“陈旧”，从而将其推送到你的视野中，帮助你打破信息茧房，重新发现被埋没的知识。

想象一下，当你想复习旧知识却不知从何下手时，只需点击左侧边栏的骰子图标，插件就会为你挑选一篇最久未见的笔记。另一个场景是日常碎片时间学习，你可以开启“加权随机”模式，让系统自动避开最近刚看过的内容，专门推送那些几个月前写过但早已模糊的记忆点，实现低成本的被动复习。

与普通的随机跳转插件相比，它的特色在于可配置的加权机制。你可以调整权重强度，从几乎完全随机到强烈偏向旧笔记，灵活控制复习节奏。此外，它支持在打开笔记时自动更新权重属性，这意味着你每看一次，该笔记的“陈旧度”就会重置，下次出现的概率随之降低，形成了一个自动化的间隔重复闭环，而无需手动记录复习时间。

使用前请注意，加权模式依赖笔记 Frontmatter 中存在有效的日期属性（如 `updated` 或 `created`），如果笔记缺少该字段，可能无法正确计算权重。此外，该插件主要用于主动挖掘和回顾已有内容，并不适合用于创建新笔记或管理任务流程。如果你的需求是严格遵循 Anki 式的算法精确度，或者需要复杂的卡片拆分功能，这个插件可能无法满足，它更适合作为一种轻量级的灵感激发和记忆唤醒工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


