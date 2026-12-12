---
uid: 1796981851211000
title: "Obsidian 插件：ecu-terminal"
tags: ["编程与脚本", "效率工具", "自定义命令", "obsidian插件"]
description: "Obsidian 内置终端，支持分屏显示，还能把命令输出直接写入笔记。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ecu-terminal

> [!Note] 插件名片
> - 插件名称：ecu-terminal
> - 插件作者：Eren Can
> - 插件说明：Obsidian 内置终端，支持分屏显示，还能把命令输出直接写入笔记。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编程与脚本', '效率工具', '自定义命令', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/erencanucarr/ecu-terminal)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ecu-terminal)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/erencanucarr/ecu-terminal/master/README.md)



## 概述

ecu-terminal 为 Obsidian 桌面端提供了一个内置的独立终端，基于 xterm.js 和 node-pty 构建，无需依赖其他插件。它支持在笔记底部或右侧停靠显示，也可作为全屏标签页使用。核心功能包括多窗口网格布局、命令输出捕获至笔记，以及跨窗口的批量命令执行，让终端操作与知识管理无缝结合。

典型场景如：在撰写技术文档时，直接在笔记下方运行测试脚本，并将执行结果一键插入当前笔记作为代码块；或者在调试服务器时，利用分屏功能同时监控多个日志流，通过 MultiExec 功能向所有窗口同步输入重启指令，极大提升运维效率。

相比普通终端插件，其特色在于 MobaXterm 风格的灵活分屏网格，支持拖拽调整大小及自动均分。长命令运行时会触发系统通知，避免错过重要输出。此外，它具备智能命令历史记忆功能，能自动过滤并拒绝保存包含密码、API 密钥等敏感信息的命令，保障数据安全。

请注意，该插件仅限 macOS、Windows 和 Linux 桌面版使用，不支持移动端。首次打开终端时需下载约 25KB 至 600KB 的引擎文件，这是唯一的网络请求。若你使用的是 Linux 的 Flatpak 或 Snap 沙盒版 Obsidian，终端将受限于沙盒环境，无法访问完整系统权限，建议改用 AppImage 或 .deb 版本以获得完整体验。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


