---
uid: 1796981844792000
title: "Obsidian 插件：Audience"
tags: ["文件管理", "自动化与AI", "效率工具", "obsidian插件"]
description: "查看应用隐藏的那些脚本和其他文件，在正确的文件夹里启动 AI，并给笔记打上标记，注明是为你写的还是为 AI 写的。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Audience

> [!Note] 插件名片
> - 插件名称：Audience
> - 插件作者：jeremym
> - 插件说明：查看应用隐藏的那些脚本和其他文件，在正确的文件夹里启动 AI，并给笔记打上标记，注明是为你写的还是为 AI 写的。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jeremym/obsidian-audience)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?audience)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jeremym/obsidian-audience/master/README.md)



## 概述

Audience 专为与 AI 工具协同工作的 Obsidian 库设计，核心功能是揭示 Obsidian 默认隐藏的文件。它会在文件列表中为脚本、数据等非笔记文件添加带计数的“!”徽章，点击即可直接打开文件或在对应文件夹启动 AI 工具。此外，插件通过 `audience` 属性将笔记标记为“给人看”、“给 AI 看”或“两者皆可”，并据此在侧边栏自动分类，让你清晰掌握每篇笔记的受众。

典型场景包括：当你在库中运行自动化脚本时，若发现某些隐藏文件未被 Obsidian 列出，可通过徽章快速定位并检查；或者当你需要在特定项目目录下启动 Claude Code 等 AI 助手时，无需手动切换终端路径，只需点击插件按钮，它会自动在正确的磁盘目录或 Git worktree 中启动终端，极大简化了开发环境切换。

相比同类插件，Audience 的特色在于其“配置即笔记”的设计理念，所有设置都写入普通笔记中，方便 AI 读取并解释你的配置。同时，它具备严格的安全审批机制：任何通过笔记修改的命令或路径，必须经用户在 Obsidian 内手动批准后才能执行，防止 AI 误操作。此外，它支持自定义启动按钮，允许用户指定任意命令和终端应用，灵活性极高。

需要注意的是，该插件仅限桌面端使用，其中启动 AI 的功能在 macOS 和 Linux 上已稳定，Windows 支持尚未经过充分测试。它不适合那些不希望 AI 访问本地文件系统、或不需要管理隐藏脚本文件的纯阅读型用户。如果你主要使用移动端，或希望完全隔离 AI 与本地代码环境，则无需安装此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


