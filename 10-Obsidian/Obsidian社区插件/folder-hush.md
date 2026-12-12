---
uid: 1796981852684002
title: "Obsidian 插件：Folder Hush"
tags: ["文件管理", "界面优化", "效率工具", "obsidian插件"]
description: "把不常用的文件和文件夹从文件浏览器里藏起来，不用删除也不用挪地方。隐藏的内容照样能搜到、能链接。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Folder Hush

> [!Note] 插件名片
> - 插件名称：Folder Hush
> - 插件作者：zuojinxin
> - 插件说明：把不常用的文件和文件夹从文件浏览器里藏起来，不用删除也不用挪地方。隐藏的内容照样能搜到、能链接。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zuojinxin/obsidian-folder-hush)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?folder-hush)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zuojinxin/obsidian-folder-hush/master/README.md)



## 概述

Folder Hush 旨在解决 Obsidian 文件资源管理器中杂乱无章的问题，其核心功能是隐藏不常使用的文件和文件夹。它通过修改显示样式实现视觉上的“隐身”，而非物理删除或移动文件。被隐藏的项目依然保留在库中，完全不影响全文搜索、内部链接跳转或外部程序访问，确保数据完整性与可访问性。

典型场景适用于管理大量附件或归档笔记。例如，你可以隐藏 `attachments/` 文件夹以清理侧边栏，但依然能通过搜索找到其中的图片；或者隐藏 `Archive/` 目录，让当前活跃的项目笔记更突出。若需临时查看隐藏内容，只需点击状态栏图标或执行“临时显示”命令即可，无需修改规则或重启插件。

相比同类插件，Folder Hush 支持精确路径、前缀、Glob 及正则表达式四种规则类型，并允许为规则设置作用域。它具备自动跟随重命名功能，当文件移动时规则自动同步，避免手动维护。此外，插件提供隐藏项清单和失效规则清理功能，帮助用户追踪哪些文件被隐藏以及规则是否仍有效，兼顾了灵活性与可维护性。

使用本插件完全离线，无网络请求或遥测，注重隐私安全。它仅改变文件浏览器的显示，不读取或写入文件内容。然而，它不适合需要彻底移除文件以节省空间或防止误操作修改的场景，因为文件本身并未被隔离或锁定。若你的需求是权限控制或物理归档，此插件并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


