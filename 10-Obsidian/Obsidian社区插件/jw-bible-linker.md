---
uid: 1796981858676000
title: "Obsidian 插件：JW Bible Linker"
tags: ["第三方工具集成", "模板与链接处理", "效率工具", "obsidian插件"]
description: "将任意语言输入的圣经经文引用，一键转换为可在 JW Library 中打开的链接，并支持你自选显示语言。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：JW Bible Linker

> [!Note] 插件名片
> - 插件名称：JW Bible Linker
> - 插件作者：Timo Hansman
> - 插件说明：将任意语言输入的圣经经文引用，一键转换为可在 JW Library 中打开的链接，并支持你自选显示语言。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/londonspeed/jw-bible-linker)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?jw-bible-linker)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/londonspeed/jw-bible-linker/master/README.md)



## 概述

JW Bible Linker 的核心功能是将笔记中手写的圣经引用自动转换为可点击链接，点击后直接在 JW Library 应用中打开对应的经文。它支持爱沙尼亚语、英语、俄语、芬兰语和德语等多种语言输入的经文格式，例如 `Joh 3:16` 或 `Иоанна 3:16`，并允许用户在设置中指定 JW Library 的目标语言，实现跨语言阅读。此外，插件还能识别《守望台》等出版物的代码，如 `w24.01`，将其链接至对应的期刊页面，方便快速查阅资料。

典型使用场景包括日常查经笔记整理和会议准备。例如，当你记录灵修心得时，输入 `Mt 24:14-15`，插件会自动将其变为链接，点击即可跳转到 JW Library 查看上下文，无需手动切换应用。另一个例子是引用出版物，输入 `w24.01` 即可链接到 2024 年 1 月的《守望台》，而页码和段落号（如 `lk 12`）会保留为纯文本，不会干扰链接结构，保持笔记整洁。

相比其他圣经插件，该工具的特色在于对 JW Library 生态的深度整合，支持自定义缩写和多种引用风格。它不仅能处理单节经文，还能智能识别相邻节号（如 `Joh 1:1,2` 合并为一个链接）和不同章节的引用（如 `Mt 1:1; 1:5` 分别生成链接）。插件在普通笔记和 Canvas 文本卡片中均有效，且提供灵活设置，允许用户选择生成 JW Library 应用链接或 jw.org 网页链接，适应不同使用习惯。

使用前需注意，该插件并非官方应用，与 jw.org 无直接关联，用户需自行承担使用风险。它主要服务于使用 JW Library 的用户，若你主要使用其他圣经应用或不需要链接到特定出版物，此插件可能不适用。此外，它依赖特定的代码格式（如出版物代码需无空格连接），不符合格式要求的输入（如 `w 24.01`）不会被识别为链接，因此建议熟悉其引用规范后再启用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


