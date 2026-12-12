---
uid: 1796981844321000
title: "Obsidian 插件：Anki Desk"
tags: ["ANKI", "学习与教育", "第三方工具集成", "效率工具", "模板与链接处理", "obsidian插件"]
description: "在笔记里写闪卡，然后在 Anki 里复习。通过 AnkiConnect 实现增量同步，用命令定义卡片模板，数学公式稳得一批，而且数据永远不会被误删。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Anki Desk

> [!Note] 插件名片
> - 插件名称：Anki Desk
> - 插件作者：AJ
> - 插件说明：在笔记里写闪卡，然后在 Anki 里复习。通过 AnkiConnect 实现增量同步，用命令定义卡片模板，数学公式稳得一批，而且数据永远不会被误删。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['ANKI', '学习与教育', '第三方工具集成', '效率工具', '模板与链接处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/arangutambo/obsidian-anki-desk)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?anki-desk)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/arangutambo/obsidian-anki-desk/master/README.md)



## 概述

Anki Desk 允许你在 Obsidian 笔记中直接编写闪卡，并同步至 Anki 进行复习。它采用增量同步机制，仅读取指定卡片文件夹或带有特定 frontmatter 的笔记，不扫描整个库，确保大型库同步效率稳定。插件提供多种内置卡片模板（如基础、填空、序列等），支持自定义模板命令，并在插入前提供草稿编辑和质量检查，确保卡片内容准确。

典型场景包括：在生物学笔记中，选中一段关于细胞膜电位的文本，使用“Bridge Basic”模板快速生成正反面卡片，并自动关联来源笔记；或在复习时，通过仪表盘查看今日各卡组预计耗时，选择“10分钟”限时会话，在 Anki 中专注复习，结束后收到温和提醒而非强制中断。

相比同类插件，Anki Desk 具备强大的数学公式处理能力，能正确区分代码与 LaTeX 公式，避免解析错误。它采用“永不删除”策略，从笔记移除的卡片在 Anki 中仅标记为孤儿而非删除，保留历史数据。此外，它兼容 Obsidian_to_Anki 的语法，可无缝迁移现有笔记及复习记录，并拥有基于实际复习时长的智能学习仪表盘。

使用前需确保桌面端安装 Anki 及 AnkiConnect 插件，同步功能仅限桌面端，移动端仅支持写卡。该插件不适合需要云端同步或跨设备实时同步复习进度的用户，也不适合依赖复杂自动化工作流或需要插件间深度 API 交互的非标准场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


