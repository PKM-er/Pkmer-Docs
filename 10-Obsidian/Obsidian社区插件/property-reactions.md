---
uid: 1796981879339000
title: "Obsidian 插件：Property Reactions"
tags: ["数据处理", "自动化与AI", "效率工具", "obsidian插件"]
description: "当其他属性发生变化时，自动更新笔记属性。你可以查看并撤销这些自动编辑。 - 该插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Property Reactions

> [!Note] 插件名片
> - 插件名称：Property Reactions
> - 插件作者：Eric
> - 插件说明：当其他属性发生变化时，自动更新笔记属性。你可以查看并撤销这些自动编辑。 - 该插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['数据处理', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/xeric7/obsidian-property-reactions)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?property-reactions)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/xeric7/obsidian-property-reactions/master/README.md)



## 概述

Property Reactions 是一款基于规则引擎的自动化插件，旨在解决笔记属性手动维护繁琐的问题。它通过监听文件及元数据事件，当笔记内容、标签或属性满足特定触发条件时，自动更新 YAML 属性。无论是编辑笔记正文、在 Bases 表格中修改数据，还是重命名和移动文件，插件都能实时响应，实现属性状态的同步与自动化流转。

典型场景包括任务管理自动化：例如，当笔记的 `status` 属性变为 `done` 且包含 `#task` 标签时，自动将 `completed` 属性设置为当前日期。另一个例子是项目归档，当笔记移动到特定文件夹且状态为 `closed` 时，自动填充归档时间戳。这种机制允许用户通过简单的条件组合，实现复杂的属性联动逻辑，无需编写代码即可构建个性化的笔记工作流。

相比同类插件，Property Reactions 的核心优势在于其严谨的“变更历史”与“撤销”机制。每次自动编辑都会记录时间戳、规则来源及前后值，用户可随时查看并一键撤销错误操作，极大降低了自动化带来的风险。此外，其规则编辑器支持 AND/OR 逻辑及嵌套分组，能处理复杂的条件判断，且界面语言跟随 Obsidian 设置，中文环境显示简体中文，体验友好。

使用前需注意，新创建的规则默认处于禁用状态，需手动启用。该插件主要服务于需要批量、自动化维护笔记元数据的用户，不适合仅用于简单静态笔记管理的场景。若你的工作流不涉及属性间的逻辑依赖，或不需要对自动修改进行精细化的回溯控制，则可能无需安装。建议先在测试库中验证规则逻辑，确保触发条件符合预期后再应用于主库。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


