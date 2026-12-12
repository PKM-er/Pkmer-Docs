---
uid: 1796981894940000
title: "Obsidian 插件：Vaultsmith"
tags: ["编辑工具", "模板与链接处理", "数据处理", "obsidian插件"]
description: "基于自定义模式和目录，创建并编辑结构化笔记。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vaultsmith

> [!Note] 插件名片
> - 插件名称：Vaultsmith
> - 插件作者：nihadcommits
> - 插件说明：基于自定义模式和目录，创建并编辑结构化笔记。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '模板与链接处理', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nihadcommits/Vaultsmith)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vaultsmith)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nihadcommits/Vaultsmith/master/README.md)



## 概述

Vaultsmith 旨在解决长期积累的知识库中笔记格式混乱、属性命名不一致导致难以检索的问题。它允许用户通过自定义 JSON 文件定义笔记类型、字段及允许的值列表，从而为不同种类的笔记确立固定结构。创建或编辑笔记时，插件仅提供与该类型相关的字段，生成规范的 YAML 属性，并提供状态栏辅助管理笔记从“待写”到“完成”的生命周期。

典型场景适用于需要长期维护且包含重复事实类型的知识库。例如，在管理个人研究笔记时，你可以定义“书籍”类型，固定包含作者、年份和状态字段，确保所有书籍笔记结构一致；或者在构建世界设定时，为“人物”和“地点”设定专属字段。这种结构使得后续使用 Obsidian 的 Bases 功能查询“哪些画作笔记尚未完成”或“哪些素食食谱耗时少于 30 分钟”时，能获得准确可靠的结果。

与同类插件相比，Vaultsmith 的核心特色在于其配置完全由用户掌控，所有类型和目录以纯 JSON 形式存储在库内，即使卸载插件，笔记结构和配置依然可读可用。它支持通过别名搜索链接（如输入“Physik”可匹配“physics”），并具备重复保护机制，在创建笔记时警告已存在的标题或别名。此外，它完全离线运行，不访问网络、不收集数据，仅读写库内文件，确保隐私安全。

需要注意的是，该插件仅支持桌面端。它不适合日记、会议速记等无固定结构的自由形式笔记，这类需求使用 Obsidian 核心模板即可满足。使用前需理解 JSON 配置逻辑，若未定义好类型结构，插件无法发挥最大效用。对于仅需简单模板且不需要严格属性约束的用户，此插件可能显得过于复杂。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


