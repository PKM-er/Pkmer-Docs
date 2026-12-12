---
uid: 1796981847340000
title: "Obsidian 插件：Code Block Parameter Fold"
tags: ["界面优化", "编辑工具", "效率工具", "obsidian插件"]
description: "将代码块中的 [options] 折叠为可点击的标签，或者在悬停时以弹窗形式显示选项和注释。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Code Block Parameter Fold

> [!Note] 插件名片
> - 插件名称：Code Block Parameter Fold
> - 插件作者：zonvon
> - 插件说明：将代码块中的 [options] 折叠为可点击的标签，或者在悬停时以弹窗形式显示选项和注释。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['界面优化', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zhongxiaguchen/code-block-context-fold)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?code-block-context-fold)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zhongxiaguchen/code-block-context-fold/master/README.md)



## 概述

Code Block Parameter Fold 专为解决代码块中冗长参数列表干扰阅读的问题而设计。它能够将形如 `name[options]` 的长文本折叠为简洁的可点击标签，支持两种显示模式：普通折叠模式点击即可展开详情，选项弹窗模式则在悬停时列出所有选项及注释。该插件适用于 Shader 属性、引擎设置、CLI 标志或枚举值等任何“名称加选项列表”的结构，让代码块保持整洁。

典型场景如编写 Shader 时，面对 `Cull 选项[back/Front/Off]` 这类长参数，折叠后仅显示下划线的 `Cull 选项`，需要时点击展开；或者使用弹窗模式，悬停标签即可快速查看每个选项的具体含义，无需反复滚动查找。此外，通过右键菜单或命令面板，你可以直接编辑选项内容、切换显示模式或移除折叠，操作直观高效。

相比同类插件，其核心特色在于折叠状态在编辑视图和阅读视图中均能完美保留，甚至支持 PDF 导出时保持标签可点击。插件提供全局概览功能，允许你搜索并管理库中所有折叠项，且支持中英文界面。数据完全本地存储，无网络访问，隐私安全。折叠位置具有锚点记忆功能，即使笔记重命名或内容微调，折叠位置也能准确恢复，极大提升了长期维护文档的稳定性。

使用前需注意，该插件目前仅支持桌面端，移动端未经验证。参数名称和选项中不能包含方括号或换行符，注释也必须是单行。如果你需要折叠非代码块中的普通文本，或者对移动端使用有强需求，此插件可能不适合你。此外，阅读视图中的展开操作是一次性的，不会写回编辑器，适合快速查阅而非修改。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


