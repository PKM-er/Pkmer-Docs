---
uid: 1796981843827000
title: "Obsidian 插件：Agency OS Sync"
tags: ["第三方工具集成", "文件管理", "自动化与AI", "obsidian插件"]
description: "让你的客户文件夹与 Agency OS 保持同步：将你的客户笔记发送进去，并把 Agency OS 写回的摘要归档到它专属的文件夹中。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Agency OS Sync

> [!Note] 插件名片
> - 插件名称：Agency OS Sync
> - 插件作者：Agency Think Tank
> - 插件说明：让你的客户文件夹与 Agency OS 保持同步：将你的客户笔记发送进去，并把 Agency OS 写回的摘要归档到它专属的文件夹中。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/agencythinktank/obsidian-aos-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?aos-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/agencythinktank/obsidian-aos-sync/master/README.md)



## 概述

Agency OS Sync 旨在解决本地 Obsidian 笔记与 Agency OS 平台间的数据同步难题。其核心功能是将你指定的客户文件夹中的笔记发送至 Agency OS，作为历史背景供其生成摘要、简报和客户更新；同时，它会将 Agency OS 生成的最新客户状态、关系脉络及更新记录，自动写回到你库内由该插件专属管理的特定文件夹中，实现双向数据流转。

想象一下，当你为某客户撰写完最新的沟通记录后，插件会自动将其同步至平台，让 AI 基于此上下文生成更精准的周报；随后，平台生成的最新客户画像会被自动归档到你本地的对应文件夹中。你无需手动复制粘贴，只需在 Obsidian 中查看即可获取最新的客户动态，确保本地文档与云端智能分析始终保持一致。

相比其他通用同步工具，该插件具备严格的边界控制与防覆盖机制。它仅同步匹配的客户文件夹，且绝不读取库内其他无关文件。更重要的是，它采用“非覆盖”策略：若你手动修改了 Agency OS 生成的文件，同步时会保留你的版本并报告差异，而非强制覆盖；反之，你的笔记在平台端仅作为历史存档，也不会覆盖人工录入的客户资料。这种设计确保了人工编辑的权威性。

使用前必须拥有 Agency OS 账户，且需具备管理权限以完成连接授权。该插件会将笔记内容发送至云端，因此对数据隐私敏感或完全离线工作的用户不适用。此外，若文件夹名称无法自动匹配到平台客户，插件不会猜测映射，而是要求手动配置，这意味着初期可能需要一定的设置工作。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


