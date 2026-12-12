---
uid: 1796981845461000
title: "Obsidian 插件：Bases Sheets Sync"
tags: ["表格", "第三方工具集成", "数据处理", "效率工具", "obsidian插件"]
description: "Obsidian Bases 与 Google Sheets 双向同步。将表格行拉取到笔记中，推送 frontmatter 更新，并预览冲突。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Bases Sheets Sync

> [!Note] 插件名片
> - 插件名称：Bases Sheets Sync
> - 插件作者：chilipeppers
> - 插件说明：Obsidian Bases 与 Google Sheets 双向同步。将表格行拉取到笔记中，推送 frontmatter 更新，并预览冲突。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['表格', '第三方工具集成', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/chi-li-peppers/obsidian-bases-sheets-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bases-sheets-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/chi-li-peppers/obsidian-bases-sheets-sync/master/README.md)



## 概述

Bases Sheets Sync 实现了 Obsidian Bases 笔记与 Google Sheets 表格之间的双向同步。其核心功能在于将电子表格中的行数据拉取为笔记，或将笔记 Frontmatter 中的属性更新推送回表格。通过可视化的列映射功能，你可以将表格列与笔记属性进行类型匹配，支持文本、数字、布尔值、日期及列表等多种数据格式，确保数据在两种格式间准确转换。

典型使用场景包括团队协作文档管理和个人数据维护。例如，当团队成员在 Google Sheets 中更新项目进度或客户信息时，插件能自动将这些变更同步到对应的 Obsidian 笔记中；反之，若你在笔记中修改了元数据，这些更新也会实时反映在共享表格中，无需手动复制粘贴，极大提升了数据一致性。

相比其他同步工具，该插件最大的特色在于内置的“快速模式”，无需配置复杂的 Google Cloud Console 即可通过 Apps Script 模板在几分钟内完成连接。此外，它提供了强大的冲突处理机制，支持在应用更改前通过“Dry-Run”预览模式查看所有即将创建的笔记、行及字段级冲突，并允许用户选择“询问”、“以表格为准”或“以笔记为准”等策略，有效防止数据覆盖错误。

需要注意的是，该插件尚未通过 Obsidian 官方人工审核，使用前需自行部署 Apps Script 并配置密钥。它主要服务于需要结构化数据双向同步的用户，如果你仅需要单向导出笔记为表格，或者不涉及 Frontmatter 属性的复杂同步需求，此插件可能显得过于复杂，不建议安装。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


