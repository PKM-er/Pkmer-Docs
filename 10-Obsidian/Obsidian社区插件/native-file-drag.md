---
uid: 1796981869243000
title: "Obsidian 插件：Native File Drag"
tags: ["文件管理", "效率工具", "界面优化", "obsidian插件"]
description: "在 macOS 和 Windows 上，你可以直接从文件浏览器中把 Markdown 笔记和附件拖出来。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Native File Drag

> [!Note] 插件名片
> - 插件名称：Native File Drag
> - 插件作者：crisxuan
> - 插件说明：在 macOS 和 Windows 上，你可以直接从文件浏览器中把 Markdown 笔记和附件拖出来。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '效率工具', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/crisxuan/native-file-drag)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?native-file-drag)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/crisxuan/native-file-drag/master/README.md)



## 概述

Native File Drag 解决了 Obsidian 笔记难以直接拖拽至系统外部应用的问题。它允许用户将 Markdown 笔记及附件从文件浏览器直接拖出，放入 Finder、Windows 资源管理器或其他支持文件接收的应用中。操作无需按住任何修饰键，只需悬停在文件上，抓住右侧带有向上箭头的拖拽手柄即可向外拖动；若需移动文件至 Obsidian 内部的其他文件夹，则直接拖动文件名即可。

典型场景包括将笔记中的图片附件直接拖入邮件客户端或聊天软件发送，或者将多篇笔记批量拖入 Word 进行排版。例如，你可以选中多篇笔记，抓住其中任意一篇的拖拽手柄，一次性将它们拖入桌面文件夹进行备份，或拖入浏览器窗口进行预览。这种原生拖拽体验比传统的“复制-粘贴”或“导出”流程更加直观和高效。

与同类插件相比，其核心特色在于对“原生拖拽”的精细控制。它明确区分了“向外拖出”和“内部移动”两种手势，避免了误操作。此外，插件支持批量拖拽，即使部分文件滚动出可视区域，只要处于选中状态即可一同拖出。它通过 Electron 桥接实现，确保文件路径在传递给操作系统前经过校验，所有处理均在本地完成，无遥测数据上传，隐私安全性较高。

使用前需注意，该插件目前为预览版，依赖 Obsidian 桌面版的内部接口，未来版本更新可能导致兼容性问题。如果选中项包含文件夹，插件会提示错误而非导出部分文件，需取消选择文件夹后重试。它不适合需要频繁在 Obsidian 内部进行复杂重命名或批量修改文件名的场景，因为这些操作仍由 Obsidian 原生功能处理。若你主要需求是在 Obsidian 内部整理文件结构，而非与外部系统交互，此插件的必要性较低。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


