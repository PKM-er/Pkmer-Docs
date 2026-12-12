---
uid: 1796981880246001
title: "Obsidian 插件：QYY Folder Notes"
tags: ["文件管理", "备份与恢复", "效率工具", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：QYY Folder Notes

> [!Note] 插件名片
> - 插件名称：QYY Folder Notes
> - 插件作者：QYY542
> - 插件说明：
> - 插件分类：['文件管理', '备份与恢复', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/qyy542/qyy-folder-notes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?qyy-folder-notes)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/qyy542/qyy-folder-notes/master/README.md)



## 概述

QYY Folder Notes 旨在解决 Obsidian 中文件夹无法直接作为笔记入口的问题。它允许用户将文件夹转化为可打开的笔记，在创建新文件夹时自动生成空白父页，并支持自定义点击行为。此外，插件提供了一套可同步的库内废纸篓机制，帮助整理同步冲突，确保数据在设备间流转时的完整性与可恢复性。

典型场景包括：当你新建一个“项目”文件夹时，插件会自动生成对应的空白笔记，方便你直接记录概览或链接子文件；若你在两台设备上同时修改了同一文件夹笔记，插件会在同步时识别冲突，将较新版本设为主笔记，旧版本保留为子笔记，避免内容丢失。

与同类插件相比，其特色在于内置了可同步的废纸篓和冲突版本保留机制。它不依赖外部服务器，所有操作均在本地完成，且支持通过“保存并同步”命令配合百度同步插件进行数据备份。值得注意的是，它要求手动停用原有的 Folder notes 插件以避免冲突，且界面目前主要为中文。

使用前请确保已备份知识库，并在测试库中验证功能。该插件不适合需要完全离线且无同步需求的用户，因为废纸篓和冲突处理主要服务于多设备同步场景。此外，若你依赖自动清理功能，需开启全量核对同步轮次，且自动清理默认关闭。插件不拦截手机应用退出，后台挂起可能中断传输，因此切换设备前建议手动确认同步状态。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


