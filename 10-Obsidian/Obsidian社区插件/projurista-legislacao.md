---
uid: 1796981879121002
title: "Obsidian 插件：Projurista Legislacao"
tags: ["学术与科研", "搜索与排序", "第三方工具集成", "obsidian插件"]
description: "巴西法律条文原文：在笔记中确定性地查询、引用并核验法定条款，同时通过本地 MCP 服务器为 Claude 提供支持。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Projurista Legislacao

> [!Note] 插件名片
> - 插件名称：Projurista Legislacao
> - 插件作者：Jaime Zacarias
> - 插件说明：巴西法律条文原文：在笔记中确定性地查询、引用并核验法定条款，同时通过本地 MCP 服务器为 Claude 提供支持。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['学术与科研', '搜索与排序', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ja1mez/projurista-legislacao)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?projurista-legislacao)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ja1mez/projurista-legislacao/master/README.md)



## 概述

Projurista Legislação 将巴西联邦法律以纯文本形式嵌入 Obsidian，解决法律条文引用依赖记忆或网络检索的痛点。它提供确定性的查询、引用和验证功能，允许用户在笔记中直接插入法条原文，或通过本地 MCP 服务器让 Claude 获取准确法律文本。在撰写法律文书或学术笔记时，你可以输入“art. 1.015, parágrafo único, do CPC”，插件会立即返回该条款的逐字原文及标准引用格式。若需查找特定概念，输入“tutela de urgência”即可定位相关法条。此外，插件能自动检查笔记中所有法律引用的准确性，指出条款是否被废除或转录是否有误。

其核心特色在于“确定性”与“本地化”。插件不依赖大语言模型生成内容，而是通过代码逻辑比对内置数据库，确保引用绝对准确。内置的 71 部联邦法律包含 SHA-256 哈希校验，保证数据完整性。同时，它通过本地 MCP 服务器与 Claude 集成，使 AI 助手能直接调用法律数据库，而非凭空编造法条。

需注意，该插件内置的是特定日期的法律快照，不自动同步最新修订，用户需自行核对近期变更。它仅涵盖联邦法律及少数地方法规，不包含州级或市级法律。此外，验证功能仅识别带编号的法条引用，无法处理仅提及法律主题而无具体条款号的情况。若你的工作流依赖实时法律更新或非联邦法律，此插件可能不适用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


