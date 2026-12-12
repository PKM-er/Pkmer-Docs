---
uid: 1796981887324008
title: "Obsidian 插件：Tagging Folder"
tags: ["文件管理", "自动化与AI", "效率工具", "obsidian插件"]
description: "根据笔记所在的文件夹自动添加标签。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Tagging Folder

> [!Note] 插件名片
> - 插件名称：Tagging Folder
> - 插件作者：Dryden Bryson
> - 插件说明：根据笔记所在的文件夹自动添加标签。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/dryd33n/obsidian-tagging-folder)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?tagging-folder)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/dryd33n/obsidian-tagging-folder/master/README.md)



## 概述

Tagging Folder 旨在解决笔记标签维护繁琐的痛点，核心功能是建立文件夹与标签的自动映射关系。你只需右键点击文件夹并设定对应标签，插件便会接管后续工作：新建笔记自动打标，移入笔记即时获得标签，移出笔记则根据设置移除或保留标签。它仅修改笔记的 `tags` 属性，绝不触碰正文内容，确保数据修改的安全性与可追溯性。

典型场景适用于按项目或领域管理笔记库的用户。例如，在 `Projects/Work` 文件夹设置 `#work` 标签后，该文件夹下新建的所有工作笔记都会自动带上此标签；若将笔记从 `Projects` 移至 `Archive`，插件会提示是否移除旧标签。对于嵌套文件夹，如 `Projects/Work/ClientA`，笔记会同时获得 `#project` 和 `#work` 标签，实现层级化分类，无需手动逐个添加。

相比同类插件，其特色在于对文件夹结构变动的同步能力。重命名或移动文件夹时，标签规则随之更新，且移动整个文件夹时仅触发一次确认，而非逐篇询问。此外，它支持“包含子文件夹”选项，并能在启用时一键为现有笔记补打标签。插件还具备容错机制，当模板填充耗时过长可能覆盖标签时，它依然能保持基础打标逻辑的稳定运行。

使用前需注意，手动添加的标签可能在禁用自动打标或移出文件夹时被移除，建议提前备份或谨慎操作。该插件仅支持 Markdown 笔记，Canvas、PDF 等其他文件类型会被忽略，且无法对库根目录进行自动打标。若你在 Obsidian 关闭期间通过同步工具或文件管理器移动了笔记，插件不会自动感知，需手动使用“重新应用标签”功能来同步状态。因此，它不适合需要跨文件类型统一打标或依赖外部工具频繁变动文件结构的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


