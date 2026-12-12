---
uid: 1796981886042008
title: "Obsidian 插件：Smart List Tweaks"
tags: ["编辑工具", "界面优化", "效率工具", "obsidian插件"]
description: "可以单独开启或关闭各个列表的行为，无论是否启用 Obsidian 的智能列表设置，包括 Obsidian 1.15 中嵌套项的变更。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Smart List Tweaks

> [!Note] 插件名片
> - 插件名称：Smart List Tweaks
> - 插件作者：kenincan
> - 插件说明：可以单独开启或关闭各个列表的行为，无论是否启用 Obsidian 的智能列表设置，包括 Obsidian 1.15 中嵌套项的变更。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['编辑工具', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kenincan/smart-list-tweaks)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?smart-list-tweaks)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kenincan/smart-list-tweaks/master/README.md)



## 概述

Smart List Tweaks 允许用户独立控制 Obsidian 中“智能列表”的各项具体行为，而无需开启或关闭整个智能列表功能。该插件将缩进、移动行、回车续写以及自动重新编号等行为拆解为独立的开关，让你可以按需组合。无论系统设置中的智能列表是开启还是关闭，插件都会根据你自己的配置生效，默认值通常对应 Obsidian 1.14 的旧版行为，从而提供比原生设置更细粒度的自定义空间。

典型使用场景包括：如果你习惯在嵌套列表中按回车时，新条目直接成为当前项的第一个子项，而非同级项，可以单独开启“作为首个嵌套项添加”；或者当你发现按 Tab 缩进时，子项总是跟随父项移动导致结构混乱，可以关闭“缩进时带动嵌套项”，仅移动当前行。这些设置允许你保留智能列表的便利性，同时消除那些干扰你写作习惯的具体行为。

相比仅能整体开关智能列表的原生功能，该插件的核心特色在于其“混合模式”能力。它能在智能列表关闭时接管部分逻辑，或在开启时替换特定行为。例如，即使关闭了智能列表，你仍可保留“回车续写列表”的功能；或者在开启智能列表时，阻止自动重新编号以保留手动输入的序号。这种灵活性使得用户无需在“完全原生”和“完全禁用”之间做二选一，而是能构建出完全符合个人工作流的列表交互逻辑。

使用前需注意，该插件依赖 Obsidian 内部 API，若未来版本更新导致接口变动，部分功能可能静默回退至默认行为，但不会报错。此外，如果你同时使用了 Outliner 插件，需确保只在其中一个插件中启用 Tab 缩进或移动行功能，否则两者会因加载顺序冲突而表现不可预测。对于不介意 Obsidian 1.15 默认列表行为，或不需要精细控制嵌套项移动逻辑的用户，安装此插件可能并无必要。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


