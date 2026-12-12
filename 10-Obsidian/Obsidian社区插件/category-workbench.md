---
uid: 1796981846592002
title: "Obsidian 插件：Category Workbench"
tags: ["文件管理", "模板与链接处理", "效率工具", "obsidian插件"]
description: "通过可停靠的工作台管理分类索引、模板、笔记前缀和标签，支持带预览和备份的重命名操作。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Category Workbench

> [!Note] 插件名片
> - 插件名称：Category Workbench
> - 插件作者：circlemoon
> - 插件说明：通过可停靠的工作台管理分类索引、模板、笔记前缀和标签，支持带预览和备份的重命名操作。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/skyswordx/obsidian-category-workbench)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?category-workbench)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/skyswordx/obsidian-category-workbench/master/README.md)



## 概述

Category Workbench 旨在解决 Obsidian 中模板文件名、分类属性、标签及笔记前缀这四个独立命名体系容易混淆的问题。它提供了一个可停靠的工作台，让用户直观地查看这些名称之间的关联，并精准修改真正需要变更的部分。无论是重命名模板文件还是调整未来笔记的前缀，插件都能确保操作只影响预期范围，避免误改现有的笔记内容或分类结构，从而保持库内命名的一致性与逻辑清晰。

典型场景包括整理大量研究笔记时，需要统一将旧模板 `RUATemplate.md` 重命名为 `RUA-Template.md`。此时，插件会预览并更新 Markdown 链接，但保留原有的分类属性和笔记前缀，确保现有笔记不受干扰。另一个场景是创建新的分类页面，你可以独立选择分类名称、Base 过滤器和模板前缀，插件会自动建立正确的索引关联，无需手动编辑复杂的 Base 代码或担心命名冲突。

相比同类工具，其核心特色在于对“四个独立名称”的精细化控制。它明确区分了仅重命名文件、修改未来前缀或编辑分类标签的不同后果。例如，修改前缀仅影响后续新建笔记，现有文件保持不变。此外，所有批量重命名操作都提供完整的前后对比预览，并在应用前重新检查源内容和目标冲突，确保操作的安全性与可逆性，减少了手动编辑出错的风险。

使用前需注意，该插件目前仅支持桌面端，且移动端未进行运行时测试。它依赖 Templater 插件来执行包含动态代码的模板，若未安装 Templater，新建笔记功能将受限。此外，插件不会自动重写自定义脚本、搜索查询或其他插件中保存的模板路径设置，若涉及这些高级配置，用户需手动重新选择重命名后的模板。不适合需要完全自动化处理动态命名脚本或移动端重度使用的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


