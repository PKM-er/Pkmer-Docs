---
uid: 1796981886402005
title: "Obsidian 插件：Start in Tray at Login"
tags: ["效率工具", "界面优化", "obsidian插件"]
description: "从 Linux 桌面登录开始，仓库会隐藏在系统托盘里。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Start in Tray at Login

> [!Note] 插件名片
> - 插件名称：Start in Tray at Login
> - 插件作者：Faust
> - 插件说明：从 Linux 桌面登录开始，仓库会隐藏在系统托盘里。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['效率工具', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/whyfaust/obsidian-start-in-tray)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?faust-login-tray)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/whyfaust/obsidian-start-in-tray/master/README.md)



## 概述

Start in Tray at Login 专为 Linux 桌面环境设计，旨在解决 Obsidian 启动时窗口直接弹出、打断工作流的问题。其核心功能是在用户登录系统时自动启动 Obsidian，并立即将主窗口隐藏至系统托盘。这意味着 Obsidian 会在后台静默运行，仅保留一个托盘图标，既实现了快速访问，又避免了视觉干扰，让笔记应用像常驻服务一样存在。

典型场景适用于将 Obsidian 作为日常快速笔记入口的用户。例如，当你登录 Ubuntu 桌面后，无需手动点击图标，Obsidian 已自动在后台就绪；当你需要记录灵感时，只需点击托盘图标即可唤起窗口，记录完毕关闭后它又自动回到托盘。这种“无感启动”特别适合那些希望笔记工具始终在线，但不希望它占据屏幕空间或干扰当前专注任务的用户。

相比其他仅实现“开机自启”的插件，该插件的独特之处在于与“关闭到托盘”行为的深度整合。它依赖于 Keep Open in Tray 插件提供的托盘支持，确保启动即隐藏的逻辑闭环。此外，该插件在安全性上表现克制，它仅通过本地 `gdbus` 命令检查托盘状态，不接触任何网络服务，且仅在用户自启动目录中写入一个标准的 `.desktop` 文件，不修改系统核心配置，对系统侵入性极低。

需要注意的是，该插件仅适用于 Linux 系统，且必须预先安装并启用 Keep Open in Tray 插件才能正常工作。如果系统托盘不可用，Obsidian 将回退为普通启动模式，不会隐藏窗口。此外，卸载插件前务必在设置中关闭“登录时启动”选项，以手动移除自启动条目，否则重启后 Obsidian 仍会自动启动。它不适合需要每次启动都显示完整窗口、或依赖复杂启动脚本的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


