---
uid: 1796981886496009
title: "Obsidian 插件：Storage Cleanup"
tags: ["文件管理", "效率工具", "数据处理", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Storage Cleanup

> [!Note] 插件名片
> - 插件名称：Storage Cleanup
> - 插件作者：Jiao Yingxing
> - 插件说明：
> - 插件分类：['文件管理', '效率工具', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jiaoyingxing/storage-cleanup)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?storage-cleanup)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jiaoyingxing/storage-cleanup/master/README.md)



## 概述

Storage Cleanup 让你像查看手机存储空间一样，直观掌握 Obsidian 仓库的空间分布。它将文件划分为内容、插件数据、配置主题、.trash 回收站及隐藏文件五大类目，清晰展示各类占用比例。除了查看，它还能安全清理大文件、0 字节文件及空文件夹，并支持从 .trash 中恢复误删文件，桌面端与移动端均能流畅使用。

典型场景包括：当仓库体积膨胀时，快速定位是哪个插件或附件类型占用了大量空间；或者在发现某些笔记附件过大时，通过“清理”功能将其移入 .trash 以释放空间。例如，你可以一键找出所有超过 10 MB 的文件，确认后批量移入回收站，若后悔还能从 .trash 列表中指定文件夹进行恢复。

相比同类工具，该插件特色在于将“查看”与“安全清理”结合，且严格区分了可清理与只读区域。它不读取笔记正文，仅统计文件大小，确保隐私安全。值得注意的是，插件数据、配置与隐藏文件仅显示占用，不提供删除入口，防止误删关键配置；所有清理操作均需手动确认，无自动定时清理功能，确保操作可控。

使用前需注意，列表基于上次扫描结果，文件变动后需手动点击“重新扫描”更新。它不适合需要搜索特定文件名、实时同步文件系统变化或自动后台清理的用户。此外，恢复文件时不保留原文件夹层级，需手动指定目标位置，且清空 .trash 后数据将永久丢失，操作前请仔细确认。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


