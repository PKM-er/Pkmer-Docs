---
uid: 1796981858858000
title: "Obsidian 插件：Keep Open in Tray"
tags: ["界面优化", "效率工具", "导航与状态栏", "obsidian插件"]
description: "在 GNOME 上，将仓库隐藏到系统托盘，并通过面板菜单将其调出。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Keep Open in Tray

> [!Note] 插件名片
> - 插件名称：Keep Open in Tray
> - 插件作者：Faust
> - 插件说明：在 GNOME 上，将仓库隐藏到系统托盘，并通过面板菜单将其调出。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['界面优化', '效率工具', '导航与状态栏', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/whyfaust/obsidian-close-to-tray)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?faust-close-to-tray)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/whyfaust/obsidian-close-to-tray/master/README.md)



## 概述

Keep Open in Tray 专为 Linux GNOME 用户设计，旨在解决关闭 Obsidian 窗口后后台同步中断的问题。它允许你在点击窗口关闭按钮时，将应用隐藏至系统托盘而非完全退出，从而确保数据同步等后台任务持续运行。通过这种方式，你可以像最小化窗口一样管理 Obsidian，同时保持其核心功能在线，避免频繁重启带来的延迟和数据同步风险。

典型使用场景包括需要长时间保持同步连接的用户，例如使用 Obsidian Sync 或 Git 插件进行多设备协作时。例如，当你暂时离开电脑但希望笔记实时同步到云端时，只需关闭窗口，Obsidian 会在后台静默运行；当你回到桌面前，点击顶部面板的 Obsidian 图标并选择“显示/隐藏”即可快速恢复窗口。这种工作流特别适合需要频繁切换任务且依赖实时数据一致性的知识工作者。

相比其他仅支持 Windows 或 macOS 的托盘插件，Keep Open in Tray 针对 Linux 的 D-Bus 和 AppIndicator 机制进行了专门适配，无需依赖复杂的中间件。它通过本地 Python 脚本注册托盘图标，不消耗网络资源，且具备容错机制：若系统托盘注册丢失，插件会自动恢复隐藏窗口，防止应用“失联”。此外，它支持自定义托盘图标，并可与配套插件实现登录时自动在托盘启动，进一步简化了日常使用流程。

需要注意的是，该插件仅适用于 Linux 系统，且要求系统预装 Python 3、PyGObject、GTK 3 及 Ayatana AppIndicator 3 等依赖，Windows 和 macOS 用户无法使用。如果你不需要后台同步功能，或希望完全退出应用以释放内存，此插件并非必需。此外，由于它依赖系统托盘环境，若你的桌面环境未启用 AppIndicators 支持，插件可能无法正常工作，建议先确认系统兼容性再安装。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


