---
uid: 1796981845950005
title: "Obsidian 插件：Boot to Tray"
tags: ["界面优化", "快捷键", "效率工具", "obsidian插件"]
description: "在 Windows 上直接启动到系统托盘，关闭窗口时最小化到托盘而不是退出，并可通过全局快捷键呼出。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Boot to Tray

> [!Note] 插件名片
> - 插件名称：Boot to Tray
> - 插件作者：mjcaywt
> - 插件说明：在 Windows 上直接启动到系统托盘，关闭窗口时最小化到托盘而不是退出，并可通过全局快捷键呼出。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['界面优化', '快捷键', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mjcaywt/boot-to-tray)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?boot-to-tray)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mjcaywt/boot-to-tray/master/README.md)



## 概述

Boot to Tray 专为 Windows 桌面版 Obsidian 设计，旨在解决软件关闭后同步中断的痛点。它允许 Obsidian 在登录时自动启动并直接隐藏至系统托盘，同时支持将常规的关闭操作转化为后台驻留。这意味着即使你点掉了窗口，Obsidian 依然在后台运行，确保文件同步等任务持续进行，无需手动退出程序。

想象一下，你每天开机后无需手动打开 Obsidian，它已静静地在托盘区待命，随时准备同步最新笔记。当你需要快速查阅时，只需按下默认的全局快捷键（如 Ctrl+Alt+O），窗口即刻弹出；阅读完毕再次按下，窗口便自动隐藏。这种“随叫随到”的体验，让 Obsidian 像常驻工具一样融入工作流，无需反复启动和关闭。

与同类插件相比，Boot to Tray 的亮点在于其精细的后台逻辑。它不仅处理主窗口，还会让设置窗口和弹出窗口跟随主窗口一起隐藏或显示，保持界面整洁。此外，它具备智能重连机制，若因网络未就绪导致 Self-hosted LiveSync 断开，插件会在后台自动重启同步，且不会干扰当前窗口状态。它还支持多语言界面，并提供了防止重复启动窗口的机制，确保操作流畅。

需要注意的是，该插件仅适用于 Windows 桌面版，移动端用户无法使用。如果你希望彻底释放内存或完全停止所有后台活动，它并不适合，因为它的核心逻辑就是保持进程常驻。另外，全局快捷键可能与某些游戏或输入法冲突，若遇冲突需手动更换组合键。对于不依赖实时同步、习惯完全关闭软件以节省资源的用户，此插件带来的后台驻留可能并非必需。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


