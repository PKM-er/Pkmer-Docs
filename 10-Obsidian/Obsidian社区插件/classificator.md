---
uid: 1796981846999002
title: "Obsidian 插件：Classificator"
tags: ["文件管理", "界面优化", "效率工具", "obsidian插件"]
description: "在创建笔记时自动分类，并在文件浏览器和笔记头部显示其分类。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Classificator

> [!Note] 插件名片
> - 插件名称：Classificator
> - 插件作者：Nico Blum
> - 插件说明：在创建笔记时自动分类，并在文件浏览器和笔记头部显示其分类。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nblum/obsidian-classificator)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?classificator)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nblum/obsidian-classificator/master/README.md)



## 概述

Classificator 旨在解决笔记库中文件缺乏统一安全标识的问题，它通过为 Markdown 笔记和附件自动或手动分配分类标签，并在文件资源管理器及笔记头部直观展示这些状态。该插件将分类信息以 `classification` 属性形式保存于 YAML 前言中，默认提供未分类、公开、内部和机密四种状态，帮助用户在视觉上快速区分不同敏感程度的内容，从而建立清晰的文件权限边界。

在实际工作中，你可以利用文件夹规则为新创建的笔记自动继承上级目录的安全级别，例如将“客户资料”文件夹下的所有新笔记默认标记为“机密”。此外，当需要批量调整权限时，你可以在资源管理器中选中多个文件，通过右键菜单一次性应用新的分类，并预览变更后再确认保存，避免了逐个打开文件修改属性的繁琐操作。

与仅用于检索的标签插件不同，Classificator 的核心价值在于其作为元数据接口的能力。它将分类信息标准化存储，使得其他插件（如 Langdock Sync）能够读取该属性来决定同步策略。同时，它支持对 PDF、图片等附件进行独立分类，并将这些记录统一存储在所在文件夹的 `_meta.md` 文件中，实现了笔记与附件权限管理的分离与精细化控制。

需要注意的是，该插件本身不执行文件加密或访问控制，仅负责标记和展示，真正的安全策略需依赖其他同步或备份插件配合。此外，若你主要依赖复杂的嵌套标签体系进行知识管理，而非简单的安全分级，此插件可能并非最佳选择。对于需要高度自动化且涉及大量非标准文件类型的用户，建议先测试其与现有工作流的兼容性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


