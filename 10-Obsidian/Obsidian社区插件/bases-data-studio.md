---
uid: 1796981845402002
title: "Obsidian 插件：Bases Data Studio"
tags: ["数据处理", "表格", "数据分析", "搜索与排序", "obsidian插件"]
description: "将 CSV 和 JSON 记录导入笔记，并用 Bases 进行探索。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Bases Data Studio

> [!Note] 插件名片
> - 插件名称：Bases Data Studio
> - 插件作者：baixuefei
> - 插件说明：将 CSV 和 JSON 记录导入笔记，并用 Bases 进行探索。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['数据处理', '表格', '数据分析', '搜索与排序', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/xiaofeialen/bases-data-studio)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bases-data-studio)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/xiaofeialen/bases-data-studio/master/README.md)



## 概述

Bases Data Studio 允许用户将本地的 CSV 和 JSON 文件直接导入 Obsidian 笔记，并生成可在 Bases 中探索的数据视图。该插件完全在本地运行，不会向服务器发送任何数据，确保隐私安全。核心流程包括选择数据源、指定目标文件夹、设置唯一标识键、映射字段，并在导入前预览新增、更新、跳过及冲突记录。用户可精确控制哪些属性被更新，未选中的属性和笔记正文将保持原样，避免意外覆盖。

典型场景包括整理个人知识库中的结构化数据，例如将 Excel 导出的客户列表（CSV）导入笔记，通过 Bases 快速筛选和统计；或导入 JSON 格式的项目配置数据，便于在 Obsidian 内直接查询和关联。每次导入后，插件会保存上次的文件夹、键字段和映射设置，下次导入相同类型数据时可快速复用，减少重复配置。

与同类插件相比，其特色在于提供详细的导入预览，明确区分新增、更新、跳过和冲突记录，并允许用户逐项确认更新内容，降低误操作风险。此外，插件通过 `bases_data_studio_key` 和 `bases_data_studio_source` 属性追踪笔记来源，即使笔记被移动或重命名也能识别，增强数据一致性。但需注意，更新操作并非自动同步，且无内置撤销功能，日志仅记录数量和错误，不保存旧值。

使用前务必备份库，尤其在更新重要笔记时。该插件不适合需要实时同步、自动撤销或复杂冲突自动解决的场景。若从 0.1.0 版本升级，旧数据键值可能被修剪，需手动核对并修正属性以匹配新记录。每个数据集应使用独立的目标文件夹，并保持键字段一致，否则会导致身份识别失败。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


