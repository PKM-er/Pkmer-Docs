---
uid: 1796981859793000
title: "Obsidian 插件：Knowledge Base Manager"
tags: ["文件管理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "在侧边栏中管理知识库、查看变更并同步各个 Git 仓库。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Knowledge Base Manager

> [!Note] 插件名片
> - 插件名称：Knowledge Base Manager
> - 插件作者：psiqaq
> - 插件说明：在侧边栏中管理知识库、查看变更并同步各个 Git 仓库。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/psiqaq/obsidian-kb-manager)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?knowledge-base-manager)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/psiqaq/obsidian-kb-manager/master/README.md)



## 概述

Knowledge Base Manager 允许你在同一个 Obsidian 仓库中管理多个独立的“知识库”，每个库拥有专属文件夹、模板和 Git 历史。它解决了多项目笔记混杂、版本管理混乱的问题，让你能像管理代码一样管理笔记。你可以为研究、阅读或工作项目分别建立库，每个库独立提交更改，互不干扰，确保不同领域的笔记保持整洁且可追溯。

典型场景包括并行推进多个项目。例如，你可以同时维护一个“学术研究库”和一个“个人阅读库”。在研究库中，你使用特定的证据映射模板记录文献来源；而在阅读库中，则使用卡片盒笔记法整理永久笔记。当你在研究库中提交一次更新时，阅读库的内容完全不受影响，避免了误操作导致的其他笔记变动。

相比其他 Git 插件，该插件的核心特色在于内置了 18 种针对特定用途的模板，如“知识花园”或“世界构建”，并附带自动检查功能。例如，它能检测世界构建笔记中的非法日期，或标记出标记为共享但包含私有引用的笔记。这种“模板+检查”机制不仅规范了笔记结构，还通过内置的 Git 工作区提供了可视化的差异对比和分块暂存功能，使版本控制更直观。

使用前需注意，桌面端需安装系统 Git，部分高级检查和离线 CLI 功能依赖 Node.js。它不适合那些只需要简单笔记同步、不需要严格版本控制或结构化模板管理的用户。如果你只是希望将笔记备份到云端，而不关心提交历史或模板合规性，该插件可能过于复杂。此外，它主要面向桌面端用户，移动端支持情况未在说明中强调，建议先确认设备兼容性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


