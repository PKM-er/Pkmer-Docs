---
uid: 1796981849185000
title: "Obsidian 插件：Date Tags Automation"
tags: ["日历与时间", "自动化与AI", "文件管理", "obsidian插件"]
description: "为在 Obsidian 中编辑的笔记维护创建和修改时间戳，以及每日日期标签。 - 此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Date Tags Automation

> [!Note] 插件名片
> - 插件名称：Date Tags Automation
> - 插件作者：bobthearsonist
> - 插件说明：为在 Obsidian 中编辑的笔记维护创建和修改时间戳，以及每日日期标签。 - 此插件未经 Obsidian 官方人工审核。
> - 插件分类：['日历与时间', '自动化与AI', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bobthearsonist/obsidian-date-tags)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?date-tags)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bobthearsonist/obsidian-date-tags/master/README.md)



## 概述

Date Tags Automation 旨在解决笔记中时间元数据缺失或格式混乱的问题，核心功能是自动维护 Markdown 笔记的创建与修改时间戳，并生成层级化的日期标签。它会在笔记的 Frontmatter 中自动写入 `created`、`modified` 字段，同时根据编辑日期添加如 `date/2026/11/03` 这样的标签。这些标签仅存储在元数据中，不会污染正文内容，且插件会智能处理逻辑，确保创建日期标签始终位于列表首位，并避免重复添加同一天的标签，从而保持元数据的整洁与一致性。

典型场景适用于需要长期追踪笔记演变历史的用户。例如，在撰写日记或项目复盘时，你只需正常编辑，插件便会在你停止输入几秒后自动更新 `modified` 时间并打上当日日期标签；或者当你使用模板创建新笔记时，它能等待模板引擎执行完毕后再注入初始时间戳，避免模板覆盖时间数据。这种自动化机制让你无需手动记录“今天改了什么”，通过搜索日期标签即可快速回溯特定时间段内的所有修改记录。

相比同类插件，其特色在于对编辑行为的精细控制与生态兼容性。它支持配置空闲阈值和防抖延迟，仅在确认编辑结束后才处理，避免频繁写入干扰写作体验。此外，它明确区分了用户编辑与同步、文件系统变更，后者不会触发标签更新，防止数据污染。插件还深度集成 Templater 和 Linter，可等待模板完成后再处理，或将时间戳管理权委托给 Linter，提供了灵活的协作空间。

使用前请注意，该插件仅追踪通过 Obsidian 编辑器或特定 CLI 命令产生的编辑，外部同步或文件变动不会触发标签更新。它会自动修改笔记的 Frontmatter，建议启用前备份库文件。如果你需要追踪非 Markdown 文件，或希望时间戳随每次微小变动即时刷新（无防抖），此插件可能不适合你。此外，它依赖 Obsidian 1.5.0 及以上版本，且完全离线运行，无网络请求或遥测数据。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


