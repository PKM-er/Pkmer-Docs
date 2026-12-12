---
uid: 1796981894264001
title: "Obsidian 插件：Vault Problems"
tags: ["文件管理", "效率工具", "obsidian插件"]
description: "已弃用：请改用 Vault Caretaker。此插件仅指向该插件，无其他功能。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault Problems

> [!Note] 插件名片
> - 插件名称：Vault Problems
> - 插件作者：Michael Naumov
> - 插件说明：已弃用：请改用 Vault Caretaker。此插件仅指向该插件，无其他功能。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mnaoumov/obsidian-vault-problems)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vault-problems)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mnaoumov/obsidian-vault-problems/master/README.md)



## 概述

Vault Problems 已正式停止维护，其核心功能——检测库中的断链和 Frontmatter 错误、自动修复无歧义问题以及提供统一的问题视图——已全部迁移至其继任者 Vault Caretaker。当前版本的 Vault Problems 不再执行任何检查或修复操作，也不注册任何命令，它存在的唯一目的是引导用户安装 Vault Caretaker，并保留旧版设置数据以便新插件无缝继承。

对于曾依赖该插件进行库健康检查的用户，典型场景是发现笔记间链接失效或元数据格式错误时，通过插件快速定位并修复。现在，这些场景完全由 Vault Caretaker 覆盖。例如，当你批量重命名笔记后出现大量断链，或 Frontmatter 字段缺失导致模板失效时，Vault Caretaker 能提供与旧版 Vault Problems 完全一致的实时检查、自动修复及问题列表视图，确保你的库结构保持整洁。

相比其他同类插件，Vault Caretaker 继承了 Vault Problems 的所有检查逻辑，并在此基础上进行了品牌重塑。它最大的特色在于无缝的迁移体验：首次启动时会自动导入 Vault Problems 的 `data.json` 设置，用户无需重新配置阈值或忽略规则。这种设计确保了从旧版到新版的过渡平滑无感，避免了因插件更换导致的工作流中断或配置丢失。

需要注意的是，安装 Vault Problems 不会带来任何实际益处，反而可能因残留文件造成混淆。如果你需要库检查功能，请直接安装 Vault Caretaker，并在启用后卸载 Vault Problems。该插件不适合希望继续使用旧版界面或特定旧版行为的用户，因为自 2.0.0 版本起，所有功能性代码均已移除。对于仅需简单链接检查且不需要自动修复功能的用户，也应考虑更轻量级的替代方案，而非安装此已废弃的中间插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


