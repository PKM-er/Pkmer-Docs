---
uid: 1796981848018000
title: "Obsidian 插件：Contact Links"
tags: ["第三方工具集成", "模板与链接处理", "效率工具", "obsidian插件"]
description: "从 Microsoft 365 同步联系人（或导入 CSV/vCard），并支持自动补全为链接。首次提及某人时，会自动创建一个极简的人物笔记。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Contact Links

> [!Note] 插件名片
> - 插件名称：Contact Links
> - 插件作者：A B
> - 插件说明：从 Microsoft 365 同步联系人（或导入 CSV/vCard），并支持自动补全为链接。首次提及某人时，会自动创建一个极简的人物笔记。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/au2mater/obsidian-contacts)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?outlook-contacts-autocomplete)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/au2mater/obsidian-contacts/master/README.md)



## 概述

Contact Links 将你的联系人转化为 Obsidian 中可自动补全的人物链接。它支持从 Microsoft 365、Google 同步联系人，或导入 CSV 和 vCard 文件。当你在笔记中输入 `[[` 或 `@` 后键入名字时，插件会提供匹配建议，选中后自动插入链接。若同一人出现在多个来源，插件会智能合并去重，确保建议列表的整洁性。

想象你在撰写项目周报，需要提及同事 Søren Jensen。只需输入 `@so`，插件便会列出匹配项，选中后直接生成 `[[Søren Jensen]]` 链接。首次链接某人时，插件会在 `People` 文件夹下自动创建包含邮箱、公司等元数据的最小化人物笔记。这意味着你无需手动建立人物档案，所有链接、别名和反向链接均能像普通笔记一样正常工作，极大简化了人际关系的记录流程。

相比同类插件，Contact Links 的核心优势在于其强大的多源合并能力与灵活的别名支持。它能自动识别 Outlook 昵称作为别名，并支持手动在人物笔记中定义别名，输入别名时会自动生成带别名的链接格式。此外，它允许将现有笔记“移动”至人物文件夹以关联联系人，或为同名不同人创建独立笔记，避免了重复建档的困扰，让知识图谱中的人物节点更加精准。

使用前需注意，同步 Microsoft 365 和 Google 均需自行配置 OAuth 应用注册，且 Google 登录仅限桌面端。该插件旨在自动化人物链接，若你不需要将联系人转化为笔记实体，或希望完全手动管理人物档案结构，则可能无需安装。此外，同步是只读的，不会修改云端联系人数据，适合希望保持本地笔记与云端联系人同步的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


