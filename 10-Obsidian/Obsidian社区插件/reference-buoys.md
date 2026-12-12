---
uid: 1796981880817000
title: "Obsidian 插件：Reference Buoys"
tags: ["学术与科研", "导航与状态栏", "效率工具", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Reference Buoys

> [!Note] 插件名片
> - 插件名称：Reference Buoys
> - 插件作者：Change
> - 插件说明：
> - 插件分类：['学术与科研', '导航与状态栏', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/changeuu/ReferenceBuoys)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?reference-buoys)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/changeuu/ReferenceBuoys/master/README.md)



## 概述

Reference Buoys 旨在解决在 Obsidian 中阅读和编写包含大量公式、图表及章节引用的笔记时，频繁跳转导致阅读位置丢失的问题。其核心功能是通过简单的标签语法（如 `@{1.13a}`）引用当前或同文件夹内其他笔记中的特定内容。用户可以在桌面端悬停预览、固定多个预览窗口进行对照，或在移动端点击展开紧凑预览，并通过可堆叠的浮标标记快速返回原阅读位置，从而保持阅读连贯性。

典型使用场景包括阅读物理或数学教材类笔记。例如，当你在第三章笔记中引用第二章的某个关键公式时，无需手动切换标签页查找，只需悬停即可预览公式及其上下文，确认无误后继续阅读当前章节。另一个场景是跨笔记对比数据，你可以同时固定两个不同笔记中的表格预览，并排查看以分析差异，处理完毕后通过浮标一键返回刚才中断的阅读进度。

相比同类插件，Reference Buoys 的特色在于对 Live Preview 模式的深度适配，支持手动编号及子标签（如 1.13a 和 1.13b）。它不仅能处理自定义的公式和图表引用，还兼容 Obsidian 原生的标题链接（如 `[[#Energy]]`），为这些链接也提供了预览和返回标记功能。此外，它支持“展开上下文”功能，允许用户从标题位置向上或向下滚动阅读整个章节，突破了仅显示标题下内容的限制。

使用前需注意，该插件目前主要支持 Windows 和 Android（实验性），且界面及示例笔记为简体中文。它不适合需要在全库范围内自动搜索引用编号的场景，跨笔记引用必须明确指定同文件夹下的目标笔记文件名。如果你依赖自动化的全库引用解析，或者需要在 Mac/Linux 上使用，该插件可能无法满足需求。此外，旧版本用户升级时需手动修改引用语法以适配新的跨笔记引用规则。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


