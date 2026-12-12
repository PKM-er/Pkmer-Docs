---
uid: 1796981849952004
title: "Obsidian 插件：Default Properties"
tags: ["模板与链接处理", "文件管理", "效率工具", "obsidian插件"]
description: "自动将选中的空属性字段添加到新笔记中，支持可选的文件夹范围限制。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Default Properties

> [!Note] 插件名片
> - 插件名称：Default Properties
> - 插件作者：sk-obsidian
> - 插件说明：自动将选中的空属性字段添加到新笔记中，支持可选的文件夹范围限制。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['模板与链接处理', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/sunwookwak-polisci/Default-Properties)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?default-properties)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/sunwookwak-polisci/Default-Properties/master/README.md)



## 概述

Default Properties 旨在解决新建笔记时手动添加固定属性字段的繁琐问题。它允许用户预设一组空的属性名称，当创建新 Markdown 笔记时，插件会自动将这些字段插入到笔记的属性视图中。值得注意的是，插件仅添加属性键名，值部分保持为空，以便用户后续填写。这种机制确保了笔记结构的标准化，同时保留了内容填写的灵活性，无需每次新建文件时重复输入相同的元数据框架。

在日常知识管理或项目管理中，该插件能显著提升效率。例如，若你习惯为每篇日记添加 `status` 和 `due date` 字段，启用这两个属性后，新建日记时会自动生成包含这两个空字段的 YAML 头部，你只需直接输入具体状态和日期即可。另一个场景是维护项目文档，通过限定文件夹范围，确保只有特定项目下的新笔记自动携带 `project_id` 等关键字段，避免无关笔记被污染。

相比同类插件，Default Properties 提供了精细化的文件夹作用域控制。你可以选择让属性应用于所有笔记、仅限指定文件夹、或排除指定文件夹，且支持子文件夹递归匹配。此外，插件具备智能合并能力：如果新笔记已存在前置元数据（如来自模板），缺失的字段会被追加在现有字段之后，而不会覆盖或重复已有的键值对。这种非破坏性的添加方式，使其能与模板插件或其他自动化工具良好共存，保护了原有数据的安全性。

使用前需注意，该插件仅影响你手动创建的新笔记，通过同步、复制或恢复进入库中的文件内容不会被修改。非 Markdown 文件也会被忽略。如果你的需求是自动填充属性值（如自动设置创建日期），或者需要复杂逻辑判断来动态生成字段，此插件可能无法满足，因为它只负责静态的空字段注入。此外，若选择“仅限这些文件夹”但未列出任何路径，则没有任何笔记会收到属性，配置时需仔细检查路径设置。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


