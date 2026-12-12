---
uid: 1796981854362000
title: "Obsidian 插件：Herdr Mission Control"
tags: ["自动化与AI", "第三方工具集成", "编程与脚本", "obsidian插件"]
description: "在仓库内运行 Herdr 持久化代理工作区和交互式 PTY 终端，同时通过本地 Vault Control Bridge 让编码代理安全地查看、编辑和导航笔记。 - 此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Herdr Mission Control

> [!Note] 插件名片
> - 插件名称：Herdr Mission Control
> - 插件作者：Agrici Daniel
> - 插件说明：在仓库内运行 Herdr 持久化代理工作区和交互式 PTY 终端，同时通过本地 Vault Control Bridge 让编码代理安全地查看、编辑和导航笔记。 - 此插件未经 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '第三方工具集成', '编程与脚本', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/agricidaniel/obsidian-herdr)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?herdr-obs)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/agricidaniel/obsidian-herdr/master/README.md)



## 概述

Herdr Mission Control 将持久化代理工作区与交互式 PTY 终端引入 Obsidian，允许你在笔记库中直接运行 Claude Code、Codex 等十余种编码代理。核心功能在于通过本地 Vault Control Bridge 让代理安全地检查、编辑和导航笔记，同时提供 Mission Control 面板实时监控代理状态。所有操作均记录日志，支持一键撤销，确保代理对笔记的修改既高效又可控，无需离开 Obsidian 界面即可管理复杂的编码任务。

典型场景包括让代理在后台持续处理代码重构，即使你关闭标签页或重新加载 Obsidian，代理会话依然保持运行，不会中断工作流。例如，你可以启动多个代理并行处理不同笔记中的代码块，通过 Mission Control 查看哪个代理被阻塞并点击解锁，或者让代理直接修改笔记内容，利用 Obsidian 原生机制保持链接完整，避免手动复制粘贴带来的格式错乱。

相比同类插件，其特色在于代理不仅能读写笔记，还能在启用“完全控制”权限后，像人类用户一样截取屏幕、点击按钮、输入文本和触发快捷键，从而操作 Obsidian 界面本身。此外，插件具备严格的安全边界，自动屏蔽设置、终端等受保护区域，并为每次 UI 操作提供验证证明，确保代理行为透明可追溯。这种深度集成使得代理能够处理仅通过应用界面才能完成的任务，而不仅仅是文本编辑。

使用前需注意，该插件依赖外部安装的 Herdr 程序，且仅限桌面版 Obsidian 使用，因为需要启动本地进程。它不适合需要云端同步或纯移动端使用的场景，也不适合希望完全隔离代理权限、禁止其接触任何 UI 操作的保守用户。若你主要使用 Flatpak 版本，退出 Obsidian 会终止代理，需留意这一限制。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


