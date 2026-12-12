---
uid: 1796981887616000
title: "Obsidian 插件：Task Sweeper"
tags: ["任务管理", "效率工具", "编辑工具", "obsidian插件"]
description: "将已完成的一级任务移至笔记底部的“已完成”管理区域。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Task Sweeper

> [!Note] 插件名片
> - 插件名称：Task Sweeper
> - 插件作者：Bryan Hogan
> - 插件说明：将已完成的一级任务移至笔记底部的“已完成”管理区域。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['任务管理', '效率工具', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bryanhogan/task-sweeper)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?task-sweeper)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bryanhogan/task-sweeper/master/README.md)



## 概述

Task Sweeper 旨在解决 Obsidian 笔记中已完成任务堆积、干扰阅读的问题。它的核心功能是将标记为完成的顶层任务自动移至笔记底部的 `## Done` 区域，并自动添加完成日期。未完成的任务保留在原位，保持列表整洁，同时保留了完成记录以便回顾，无需手动删除或整理。

典型场景如购物清单或项目待办：当你勾选“咖啡豆”后，该条目会立即从“杂货”标题下消失，出现在底部的“Done”区域并附上日期。若开启自动扫描，每次勾选任务时都会即时整理；也可通过命令手动触发，适合在整理笔记前统一清理已完成事项，让当前待办一目了然。

相比其他任务管理插件，Task Sweeper 极度轻量，无外部依赖，不发起网络请求，也不扫描整个库，仅处理当前笔记。它严格保持纯 Markdown 格式，即使禁用插件，笔记内容依然可读。此外，它支持精细的作用域控制，可指定仅在特定文件或文件夹中生效，避免干扰其他笔记结构。

使用前需注意，该插件仅识别 `[x]` 或 `[X]` 为完成状态，其他状态符号或编号任务不受影响。若任务已有日期，插件不会重复添加。它不适合需要复杂任务依赖、跨笔记统计或高级状态管理的场景。对于只需简单归档已完成项、追求极简体验的用户，这是一个高效且低干扰的选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


