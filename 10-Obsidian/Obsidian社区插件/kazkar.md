---
uid: 1796981858839002
title: "Obsidian 插件：Kazkar"
tags: ["第三方工具集成", "模板与链接处理", "效率工具", "obsidian插件"]
description: "把你在 Kazkar 里的桌游战报和设定集（NPC、地点、物品、阵营）同步成 Obsidian 里的关联笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Kazkar

> [!Note] 插件名片
> - 插件名称：Kazkar
> - 插件作者：Kazkar
> - 插件说明：把你在 Kazkar 里的桌游战报和设定集（NPC、地点、物品、阵营）同步成 Obsidian 里的关联笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/d1h1/kazkar-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?kazkar)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/d1h1/kazkar-obsidian/master/README.md)



## 概述

Kazkar 插件将桌面角色扮演游戏（TRPG）的会话记录与设定资料从 Kazkar 平台同步至 Obsidian库中，生成包含会话编年史及 NPC、地点、物品、阵营等设定词条的关联笔记。它解决了游戏记录分散在 Discord 或网页端、难以与个人笔记体系融合的问题，通过自动化同步让战役笔记、准备材料与会话记录在同一知识图谱中联动，实现数据集中管理。

典型场景如：跑团结束后，插件自动将 Discord 机器人生成的会话摘要拉取到库中，生成带日期的会话笔记，其中提及的 NPC 和地点自动转换为双链；同时，战役维基中的角色、物品等实体生成独立笔记，并建立与会话的时间线关联。例如，当你在会话笔记中点击“Mira”这一链接，可直接跳转至该 NPC 的详细档案，查看其属性、关系及在不同会话中的行为时间线，无需手动整理。

相比同类插件，Kazkar 强调“非破坏性同步”与“灵活重构”。笔记末尾设有保护标记，标记下方的用户自定义内容在同步时绝不被覆盖；笔记通过唯一 ID 匹配，允许用户自由移动或重命名笔记而不影响后续更新。此外，实体别名被写入属性字段，确保 Obsidian 的链接建议功能能识别昵称；会话中的行动项自动转为待办任务，可直接被任务查询插件捕获，提升后续跟进效率。

使用前需注意，该插件依赖 Kazkar 付费订阅（最低 $6/月）及个人 API 密钥，仅适用于使用 Kazkar 作为跑团记录工具的用户。若你使用其他 TTRPG 记录服务，或无需 AI 自动生成摘要与维基功能，此插件不适用。插件仅在同步时连接 Kazkar 服务器，不上传库内其他内容，密钥存储于系统钥匙串，隐私安全性较高，但需确保账户权限符合预期，玩家账号无法同步 GM 专属转录内容。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


