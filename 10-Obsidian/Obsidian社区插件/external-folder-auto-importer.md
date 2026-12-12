---
uid: 1796981851922000
title: "Obsidian 插件：External Folder Auto-Importer"
tags: ["文件管理", "自动化与AI", "效率工具", "obsidian插件"]
description: "监控仓库或外部文件夹，自动导入新文件并打开。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：External Folder Auto-Importer

> [!Note] 插件名片
> - 插件名称：External Folder Auto-Importer
> - 插件作者：luli
> - 插件说明：监控仓库或外部文件夹，自动导入新文件并打开。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ep-luli/obsidian-external-folder-auto-importer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?external-folder-auto-importer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ep-luli/obsidian-external-folder-auto-importer/master/README.md)



## 概述

External Folder Auto-Importer 的核心作用是自动监听指定目录，将新出现的文件导入 Vault 并立即打开。它支持监控 Vault 内部路径或桌面端的外部绝对路径，通过轮询机制检测变化。插件允许用户配置导入目标文件夹、文件扩展名过滤以及递归扫描选项，确保只有符合规则的新文件会被处理。导入完成后，文件会根据设置自动在新标签页、阅读视图或源码模式下打开，实现了从外部输入到笔记库的无缝衔接。

典型场景包括处理来自其他应用的输出。例如，你可以将 Markdown 编辑器或写作工具的保存目录设为监听对象，一旦在外部软件中保存文章，Obsidian 会自动将其拉入指定文件夹并打开预览，无需手动复制粘贴。另一个场景是管理每日简报，若外部脚本每天生成一份报告存入特定文件夹，插件会自动导入并打开最新文件，让你启动 Obsidian 时即可直接阅读，省去手动查找步骤。

相比同类文件同步插件，该工具具备精细的冲突处理策略，支持跳过、覆盖或保存为带编号副本，避免意外覆盖重要笔记。它引入了文件稳定性检查，防止导入正在写入中的不完整文件。此外，插件提供会话暂停功能，可在不重启应用的情况下临时停止扫描，重启后自动恢复。它完全离线运行，无遥测、无网络请求，且支持自定义侧边栏快捷方式，操作灵活且隐私安全。

使用前需注意，外部文件夹监听模式仅支持桌面端，移动端用户必须将监听目录设置在 Vault 内部。若首次启用时希望避免导入所有现有文件，需关闭“首次运行导入历史”选项。该插件不适合需要双向同步或实时网络协作的场景，它仅负责单向导入本地文件。对于依赖复杂文件结构或需要高级版本控制的用户，此插件的功能可能过于简化，建议搭配其他版本管理工具使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


