---
uid: 1796981865679000
title: "Obsidian 插件：Meeting Notes Everywhere"
tags: ["文件管理", "效率工具", "模板与链接处理", "obsidian插件"]
description: "创建会议笔记，并选择将其归入哪个会议文件夹。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Meeting Notes Everywhere

> [!Note] 插件名片
> - 插件名称：Meeting Notes Everywhere
> - 插件作者：hornhaut
> - 插件说明：创建会议笔记，并选择将其归入哪个会议文件夹。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '效率工具', '模板与链接处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hornhaut/obsidian-meeting-notes-everywhere)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?meeting-notes-everywhere)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hornhaut/obsidian-meeting-notes-everywhere/master/README.md)



## 概述

Meeting Notes Everywhere 专为解决多项目环境下会议纪要分散管理的痛点而设计。它会自动扫描整个库中所有名为“meetings”的文件夹，让你通过一条命令快速创建新的会议笔记。你只需在模糊搜索列表中选择目标文件夹，输入标题，笔记便会立即生成在对应位置，彻底告别手动切换文件夹或记忆路径的繁琐操作。

想象一下，当你同时负责“网站重构”和“产品发布”两个项目时，每个项目根目录下都设有独立的 meetings 文件夹。以往你需要手动导航到具体项目路径新建文件，现在只需运行命令，列表会清晰显示 `Projects/Website relaunch` 等父级路径，帮助你准确定位。此外，如果某个新项目尚未建立会议文件夹，你可以直接在列表中点击“新建会议文件夹”，即时创建结构，无需退出当前流程。

相比其他通用笔记创建工具，该插件的核心优势在于对同名文件夹的上下文感知能力。由于所有会议文件夹名称相同，插件会在列表中明确标注其所在的父文件夹名称，避免混淆。同时，它支持高度自定义的文件命名规则，内置日期、时间、父文件夹名等占位符，并可结合 Templater 插件执行动态模板。此外，它还支持右键文件夹直接新建笔记，且界面完全跟随 Obsidian 的语言设置，支持包括简体中文在内的 15 种语言。

使用前请注意，该插件仅识别你指定的文件夹名称（默认为 meetings，可配置多个名称），因此请确保你的库结构符合这一命名习惯。它专注于“创建”环节，不提供会议内容的自动整理、转录或后续追踪功能。如果你需要的是复杂的会议管理系统，或希望插件能自动从录音生成纪要，那么它可能无法满足需求。对于仅需快速归档会议记录的用户，这是一个轻量且高效的辅助工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


