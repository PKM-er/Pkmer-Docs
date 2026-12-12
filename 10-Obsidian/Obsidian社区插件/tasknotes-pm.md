---
uid: 1796981887691001
title: "Obsidian 插件：Tasknotes-PM"
tags: ["任务管理", "样式与美化", "日历与时间", "obsidian插件"]
description: "TaskNotes 的项目排期与项目卡片样式定制。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Tasknotes-PM

> [!Note] 插件名片
> - 插件名称：Tasknotes-PM
> - 插件作者：WT
> - 插件说明：TaskNotes 的项目排期与项目卡片样式定制。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['任务管理', '样式与美化', '日历与时间', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/xylemflo/tasknotes-pm)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?tasknotes-pm)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/xylemflo/tasknotes-pm/master/README.md)



## 概述

Tasknotes-PM 是 TaskNotes 的配套插件，核心功能是自动化项目排期与可视化。它识别任务层级，自动建立子任务间的“完成-开始”依赖关系，并根据子任务状态动态计算父任务的持续时间与截止日期。插件提供甘特图视图，让复杂的项目进度一目了然，同时保持项目颜色在不同视图间的一致性，解决手动维护任务日期繁琐且易出错的问题。

典型场景包括多阶段项目管理和截止日期管控。例如，当你设定一个硬性截止日期时，插件会自动反向推算所有子任务的开始时间，确保最后一步在截止日前一天完成。若发现工作需提前开始，插件会发出警告并允许你选择调整截止日期或接受逾期。另一个场景是日常进度追踪，通过甘特图直观查看任务重叠情况，点击任务条即可直接打开对应的笔记进行编辑。

相比同类插件，Tasknotes-PM 的最大特色在于其“只增不减”的安全机制。当任务不再作为子任务时，它不会自动删除依赖关系，避免误删用户手动创建的其他关联。此外，它支持精确到小时的时间计算，并将精确时间存储在内部字段，仅在显示时转换为日期，确保排期逻辑的严谨性。颜色系统也经过优化，前十个颜色使用标准分类色板，后续颜色自动最大化视觉区分度，方便快速识别不同项目。

使用前需注意，该插件必须配合 TaskNotes 使用，且要求 TaskNotes 具备特定的运行时 API 权限。它仅在本地运行，不收集数据，但若启用 Google 日历同步，需确保 TaskNotes 已配置好 OAuth 凭据。该插件不适合需要频繁手动微调依赖关系或希望插件自动清理无效关联的用户，因为它倾向于保守处理，保留所有历史依赖记录，以避免数据丢失风险。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


