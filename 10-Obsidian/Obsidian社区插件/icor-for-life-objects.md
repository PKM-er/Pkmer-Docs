---
uid: 1796981856787000
title: "Obsidian 插件：ICOR Objects"
tags: ["模板与链接处理", "图谱", "效率工具", "obsidian插件"]
description: "把笔记当作相互连接的对象来使用：从模板创建任意类型的笔记，只链接到正确类型的笔记，并查看某条笔记连接到了哪些内容。这是 ICOR for Life 套件的一部分。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ICOR Objects

> [!Note] 插件名片
> - 插件名称：ICOR Objects
> - 插件作者：Paperless Movement S.L.
> - 插件说明：把笔记当作相互连接的对象来使用：从模板创建任意类型的笔记，只链接到正确类型的笔记，并查看某条笔记连接到了哪些内容。这是 ICOR for Life 套件的一部分。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['模板与链接处理', '图谱', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/myicor/icor-for-life-objects)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?icor-for-life-objects)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/myicor/icor-for-life-objects/master/README.md)



## 概述

ICOR Objects 将笔记转化为具有明确类型的“对象”，通过读取 `_System/schema.json` 定义笔记类型、字段及关联规则。它允许你在写作时通过 `@` 符号快速创建或链接特定类型的笔记，并自动限制链接指向正确的对象类型，从而构建起结构严谨、连接清晰的笔记网络，让信息不再是孤立的文本，而是相互关联的数据实体。

典型场景如记录人物或项目时，输入 `@person/Maren` 即可直接链接或创建该人物笔记，无需手动查找文件路径；若需记录日期，输入 `@yesterday` 会自动链接到对应的每日笔记，并显示日历视图。此外，你可以直接点击属性字段（如状态、类别）从下拉列表中选取预设值，或即时添加新选项，避免了手动编辑 YAML 属性的繁琐与错误。

相比普通笔记插件，其核心特色在于“类型化”体验：链接和预览卡片会显示对象类型的图标与专属颜色，Bases 视图中的行名也会以对象形式呈现，而非原始文件名。它支持动态定义新类型，并自动同步模板、文件夹及字段配置。这种设计使得笔记库更像是一个轻量级数据库，既保留了 Markdown 的灵活性，又具备了结构化数据的可查询性与可视化优势。

需注意，该插件目前处于 Beta 阶段，且深度依赖 ICOR for Life 套件中的特定文件夹结构。若未配置官方提供的 `_System` 架构文件，部分功能可能无法正常工作。此外，它不适合那些仅需简单双向链接、不需要严格类型定义或字段约束的用户。如果你偏好自由流动的无结构笔记，或希望完全自定义底层 YAML 格式而不受类型徽章干扰，此插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


