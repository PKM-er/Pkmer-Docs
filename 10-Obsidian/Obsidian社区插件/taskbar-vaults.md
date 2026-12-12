---
uid: 1796981887623010
title: "Obsidian 插件：Taskbar Vaults"
tags: ["界面优化", "效率工具", "第三方工具集成", "obsidian插件"]
description: "让每个仓库都拥有专属的 Windows 任务栏分组、自定义图标，以及一键固定到任务栏的快捷启动方式。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Taskbar Vaults

> [!Note] 插件名片
> - 插件名称：Taskbar Vaults
> - 插件作者：Nolan
> - 插件说明：让每个仓库都拥有专属的 Windows 任务栏分组、自定义图标，以及一键固定到任务栏的快捷启动方式。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['界面优化', '效率工具', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nolandrago/obsidian-taskbar-vaults)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?taskbar-vaults)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nolandrago/obsidian-taskbar-vaults/master/README.md)



## 概述

Taskbar Vaults 专为 Windows 用户解决多库管理痛点，让每个 Obsidian 库在任务栏拥有独立图标和分组。它利用系统原生机制，无需额外后台程序，即可实现类似 Chrome 多配置文件的视觉隔离，让不同用途的笔记库一目了然。

典型场景如同时开启工作、个人和项目三个库。启用插件后，它们不再堆叠在同一个紫色图标下，而是各自显示独立的徽标或自定义图片。你可以将常用库“固定”到任务栏，关闭所有窗口后，点击该图标能直接重启并进入指定库，彻底告别 Alt-Tab 时的猜测游戏。

相比同类工具，该插件无需安装 Windhawk 或运行辅助进程，完全在 Obsidian 内部运行。它支持自动生成的单字母徽章、自定义图片（自动转换为多分辨率 ICO）以及在默认图标上叠加角标。此外，它完美支持中文、日文等非 ASCII 字符及重复库名，通过路径哈希避免冲突，且对 macOS 和 Linux 用户保持静默，同步配置不会报错。

请注意，此功能仅限 Windows 系统，其他平台插件会自动禁用。若修改了已固定图标的样式，需先取消固定再重新固定以刷新缓存。如果你不需要在任务栏区分不同库，或主要在非 Windows 系统使用，则无需安装此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


