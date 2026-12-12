---
uid: 1796981852542000
title: "Obsidian 插件：Flow Linear"
tags: ["第三方工具集成", "任务管理", "效率工具", "obsidian插件"]
description: "把 Linear 工单添加到 Flow 的专注列表，并在 Linear 中完成时同步标记为已完成。 - 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Flow Linear

> [!Note] 插件名片
> - 插件名称：Flow Linear
> - 插件作者：tavva
> - 插件说明：把 Linear 工单添加到 Flow 的专注列表，并在 Linear 中完成时同步标记为已完成。 - 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['第三方工具集成', '任务管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tavva/flow-linear)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?flow-linear)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tavva/flow-linear/master/README.md)



## 概述

Flow Linear 将 Linear 工单直接接入 Flow 插件的 Focus 清单，实现任务状态的自动同步。核心功能是允许用户通过粘贴链接将 Linear 工单添加为 Focus 步骤，并在 Linear 中完成或取消工单后，自动标记对应的 Focus 项为已完成。这一机制解决了手动维护外部任务状态与本地笔记清单一致性的痛点，让工作流更聚焦于执行本身。

典型场景包括跨平台任务管理：例如，你在 Linear 中指派了一个前端开发任务，通过 Flow Linear 将其加入 Obsidian 的今日 Focus。当你在 Linear 中点击“Done”后，无需回到 Obsidian 手动勾选，该 Focus 项会在几分钟内自动完成。另一个场景是团队协作，当工单被取消或移至其他团队时，插件会自动更新 Focus 项的状态或重新关联，避免清单中出现失效或错误的任务条目。

相比其他集成插件，Flow Linear 的特色在于其“只读”的安全设计与自动化的状态追踪。它仅从 Linear 读取数据，绝不修改任何工单、标签或属性，确保源数据不被意外更改。此外，它具备智能的状态监控能力，能识别工单被删除、取消或跨团队移动的情况，并相应调整 Focus 项，这种细致的状态同步能力在同类插件中较为少见，能有效减少手动清理无效任务的负担。

使用前需注意，该插件强依赖 Flow 插件，且要求所有同步该库的设备上的 Flow 版本必须较新，否则旧版 Flow 可能会在刷新时删除 Linear 生成的 Focus 项并同步到所有设备，造成数据丢失。此外，它不适合需要双向同步（如在 Obsidian 中修改 Linear 工单详情）或不需要自动状态更新、仅希望手动记录任务链接的用户。如果工作流不涉及 Linear，或希望完全离线管理任务，此插件并非必要选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


