---
uid: 1796981847905003
title: "Obsidian 插件：Components"
tags: ["模板与链接处理", "编辑工具", "效率工具", "obsidian插件"]
description: "为你的笔记打造可复用的模板，内容始终保持最新。用 Markdown 写一次组件，然后在不同笔记中传入不同的参数。只要编辑一次，所有引用该组件的笔记都会自动同步更新——此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Components

> [!Note] 插件名片
> - 插件名称：Components
> - 插件作者：Raindown
> - 插件说明：为你的笔记打造可复用的模板，内容始终保持最新。用 Markdown 写一次组件，然后在不同笔记中传入不同的参数。只要编辑一次，所有引用该组件的笔记都会自动同步更新——此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['模板与链接处理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/rainpour/obsidian-components)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?components)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/rainpour/obsidian-components/master/README.md)



## 概述

Components 插件旨在解决笔记中重复内容难以统一维护的痛点，其核心功能是将 Markdown 片段定义为可复用的组件。你只需编写一次模板，即可在任意笔记中通过传入不同参数来调用它。当修改组件模板时，所有引用该组件的笔记都会自动同步更新，从而实现了“一处修改，全局生效”的高效管理体验。

典型的使用场景包括构建标准化的书籍卡片或项目状态徽章。例如，你可以定义一个 `Book` 组件，通过传入书名和 ISBN 参数，自动生成包含封面图片和评分的展示块；或者创建一个 `Footer` 组件，统一所有笔记底部的导航链接和免责声明。这种模式特别适合那些需要在多篇笔记中保持格式一致，但具体内容各异的模块化内容。

相比传统的嵌入（Embeds）或模板插件，Components 的独特优势在于其输出直接写入笔记本身，呈现为纯 Markdown 文本。这意味着即使禁用插件，笔记内容依然完整可读，且在 GitHub 或其他 Markdown 应用中也能正常显示，彻底避免了厂商锁定。此外，它还支持条件判断、列表循环以及插槽（Slots）功能，允许在组件内部动态展示笔记中的特定内容，灵活性远超简单的文本替换。

需要注意的是，该插件目前尚未通过 Obsidian 官方的人工审核，使用前建议自行备份数据。它不适合用于需要复杂逻辑查询的场景，这类需求更适合使用 Dataview 插件。另外，如果你同时安装了 Raindown 插件，Components 会自动禁用，因为 Raindown 涵盖了其所有功能并提供了更多高级特性。对于仅需静态复制粘贴、无需后续统一修改的场景，使用普通文本复制即可，无需引入此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


