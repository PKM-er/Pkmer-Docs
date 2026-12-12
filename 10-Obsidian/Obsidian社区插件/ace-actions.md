---
uid: 1796981843451004
title: "Obsidian 插件：ACE Actions"
tags: ["文件管理", "模板与链接处理", "效率工具", "obsidian插件"]
description: "创建带类型的笔记，将它们链接到地图，按类别归档，并启动 Efforts，遵循 ACE 文件夹框架。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ACE Actions

> [!Note] 插件名片
> - 插件名称：ACE Actions
> - 插件作者：Adam Pearce
> - 插件说明：创建带类型的笔记，将它们链接到地图，按类别归档，并启动 Efforts，遵循 ACE 文件夹框架。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/adamhp/obsidian-ace)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ace-actions)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/adamhp/obsidian-ace/master/README.md)



## 概述

ACE Actions 旨在解决笔记管理中分类混乱与行动脱节的问题，其核心功能是建立基于“类型”的笔记体系。它允许用户定义不同的笔记种类，如人物、书籍或概念，并自动将新笔记归档到对应文件夹。通过设置笔记的“Kind”属性，插件能引导用户填写特定字段，并将笔记链接至相关的主题地图（Maps），从而在保持文件夹结构扁平的同时，实现知识的有序关联与快速检索。

典型使用场景包括构建个人知识图谱与追踪项目进展。例如，当你阅读一本书时，可以创建“书籍”类型的笔记，填写作者与状态，并将其加入“阅读”地图，插件会自动将其存入指定目录。当你决定深入研读时，可执行“Make effort”操作，系统会生成一个带有强度标记（如“进行中”）的努力笔记，并将其与原始书籍笔记双向链接，方便你随时查看当前正在推进的任务及其来源。

相比同类插件，ACE Actions 的最大特色在于其高度的可配置性与数据纯净度。所有配置均通过 Markdown 笔记和 YAML 属性完成，无需编写代码或依赖复杂的数据库。这意味着即使卸载插件，你的笔记依然保持标准的 Markdown 格式，完全兼容其他工具。此外，它严格遵循 ACE 框架，将知识（Atlas）、时间（Calendar）与行动（Efforts）分离，帮助用户清晰区分“我知道什么”与“我正在做什么”。

使用前需注意，该插件依赖特定的文件夹结构（如 Atlas、Efforts），需确保 Vault 中已建立相应目录，否则部分归档功能可能失效。它不适合需要复杂数据库查询、自动化工作流或频繁修改笔记物理路径的用户。如果你的工作流更倾向于线性记录或不需要将行动与知识显式关联，此插件可能会增加不必要的操作负担。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


