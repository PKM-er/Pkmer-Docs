---
uid: 1796981875945000
title: "Obsidian 插件：Open Backlink Note"
tags: ["模板与链接处理", "导航与状态栏", "效率工具", "obsidian插件"]
description: "打开链接到当前文件的笔记；如果有多个，则让你从中选择一个。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Open Backlink Note

> [!Note] 插件名片
> - 插件名称：Open Backlink Note
> - 插件作者：Michael Naumov
> - 插件说明：打开链接到当前文件的笔记；如果有多个，则让你从中选择一个。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['模板与链接处理', '导航与状态栏', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mnaoumov/obsidian-open-backlink-note)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?open-backlink-note)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mnaoumov/obsidian-open-backlink-note/master/README.md)



## 概述

Open Backlink Note 旨在解决从附件或文件快速返回来源笔记的痛点。其核心功能是识别当前打开的文件（如图片、PDF 或任意文件）被哪些笔记引用，并直接打开对应的笔记。若只有一个来源，它会自动跳转；若有多个来源，则弹出列表供你选择；若无来源，则提示无关联笔记。

典型场景包括处理嵌入的图片或 PDF。例如，你在查看一张截图时，想快速回到记录该截图的笔记中，只需执行命令即可直达。另一个场景是当多个笔记引用同一份文档时，你可以通过路径列表快速定位到特定的一篇，而无需手动搜索。

相比同类插件，它的特色在于直接导航至引用笔记，而非创建中间视图或移动文件。它能识别正文、嵌入块及属性中的链接，且菜单项仅在文件确实被引用时显示，界面更简洁。此外，它无需依赖特定的属性字段，适用于附件和笔记，比依赖特定属性的插件更通用。

使用前需注意，默认行为是用来源笔记替换当前标签页，若希望保留当前文件，需在设置中开启“在新标签页打开”。该插件不适合需要批量移动文件至引用者文件夹的需求，也不适合那些希望查看完整反向链接视图而非直接跳转的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


