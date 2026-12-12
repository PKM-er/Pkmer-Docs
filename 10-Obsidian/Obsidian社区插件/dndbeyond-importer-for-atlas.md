---
uid: 1796981850647000
title: "Obsidian 插件：DnD Beyond Importer for Atlas"
tags: ["第三方工具集成", "数据处理", "效率工具", "obsidian插件"]
description: "将 D&D Beyond 上的公开角色导入你的仓库，生成兼容 Atlas VTT 的属性块。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：DnD Beyond Importer for Atlas

> [!Note] 插件名片
> - 插件名称：DnD Beyond Importer for Atlas
> - 插件作者：young-george
> - 插件说明：将 D&D Beyond 上的公开角色导入你的仓库，生成兼容 Atlas VTT 的属性块。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/young-george/dnd-beyond-importer-for-atlas)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?dndbeyond-importer-for-atlas)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/young-george/dnd-beyond-importer-for-atlas/master/README.md)



## 概述

DnD Beyond Importer for Atlas 专为使用 Atlas VTT 的跑团玩家设计，核心功能是将 D&D Beyond 上的公开角色卡一键导入 Obsidian 库，并自动转换为 Atlas VTT 可直接使用的属性块（Statblock）。它解决了手动整理角色数据繁琐的问题，让你无需在两个平台间反复切换，即可在本地笔记中管理角色信息，并在虚拟桌面中直接调用。

典型场景如：当你准备一场战役，需要快速将队友或自己的角色卡放入 Obsidian 以便随时查阅和修改。例如，你可以粘贴角色 ID 或链接，插件便会抓取数据，生成包含技能、法术和特征的详细笔记。若角色属性在 D&D Beyond 上更新，你只需打开笔记或重启 Obsidian，插件即可自动同步最新数据，确保本地记录始终与线上保持一致。

该插件的特色在于与 Atlas VTT 的深度集成，支持通过 Frontmatter 自定义属性块模板，并可选择嵌入原始 D&D Beyond 页面以便快速回溯。此外，它提供了灵活的同步策略，允许用户选择是否自动同步，以及是否使用 Atlas 自动计算的技能修正值，从而适应不同的规则偏好。这种“本地优先”的设计，让 Obsidian 成为角色数据的可靠存档中心。

需要注意的是，该插件依赖 D&D Beyond 的非官方内部接口，虽然目前稳定，但未来可能因接口变动而失效，且仅能读取公开角色卡，私有卡无法导入。如果你不打算使用 Atlas VTT，或者需要频繁修改 D&D Beyond 上的角色数据，此插件可能不适合你，因为它仅支持单向读取，无法将本地修改写回 D&D Beyond。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


