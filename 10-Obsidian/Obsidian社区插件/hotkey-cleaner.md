---
uid: 1796981856391000
title: "Obsidian 插件：Hotkey Cleaner"
tags: ["快捷键", "效率工具", "界面优化", "obsidian插件"]
description: "找出那些命令已不存在的快捷键，并让你选择删除、重新映射或保留它们。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Hotkey Cleaner

> [!Note] 插件名片
> - 插件名称：Hotkey Cleaner
> - 插件作者：Michael Naumov
> - 插件说明：找出那些命令已不存在的快捷键，并让你选择删除、重新映射或保留它们。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['快捷键', '效率工具', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mnaoumov/obsidian-hotkey-cleaner)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?hotkey-cleaner)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mnaoumov/obsidian-hotkey-cleaner/master/README.md)



## 概述

Hotkey Cleaner 专注于清理 Obsidian 中失效的快捷键绑定。当插件被卸载、命令被重命名或核心功能被关闭后，原有的快捷键配置会残留在系统中，导致按键无响应或产生冲突。该插件能自动扫描这些“僵尸”绑定，明确告知每条失效原因，并提供移除、重映射或保留三种处理选项，帮助用户快速恢复快捷键系统的整洁与高效。

典型场景包括：当你卸载某个不再使用的插件后，其原本占用的组合键无法被其他命令使用；或者某个插件更新后修改了命令 ID，导致旧快捷键失效。此时运行 Hotkey Cleaner，你可以选择将旧按键直接删除，或者将其自动迁移到该插件的新命令上，无需手动在设置中逐条排查，极大简化了维护工作。

与 Advanced Hotkeys 或 Hotkey Helper 等插件相比，Hotkey Cleaner 的核心差异在于它专门处理“命令已消失”的绑定。其他插件通常侧重于添加新快捷键、检测冲突或展示当前有效绑定，而无法识别那些指向不存在命令的残留配置。此外，该插件具备启动检查功能，默认在 Obsidian 启动时若发现待处理项会主动提示，且所有操作均需用户手动确认“应用”，确保数据安全。

需要注意的是，该插件仅针对失效绑定进行清理或迁移，不具备导入导出快捷键配置或自定义新快捷键的功能。如果你希望批量管理快捷键配置、生成快捷键速查表，或者需要更复杂的按键映射逻辑，此插件无法满足需求，建议搭配其他同类工具使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


