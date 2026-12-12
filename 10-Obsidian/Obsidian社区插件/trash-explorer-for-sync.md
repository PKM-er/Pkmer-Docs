---
uid: 1796981891419003
title: "Obsidian 插件：Trash Explorer for Sync"
tags: ["文件管理", "备份与恢复", "搜索与排序", "obsidian插件"]
description: "搜索、筛选、预览，并批量恢复或取消删除通过 Obsidian Sync 删除的文件。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Trash Explorer for Sync

> [!Note] 插件名片
> - 插件名称：Trash Explorer for Sync
> - 插件作者：Gabriel Bacha
> - 插件说明：搜索、筛选、预览，并批量恢复或取消删除通过 Obsidian Sync 删除的文件。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '备份与恢复', '搜索与排序', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/gabrielbacha/Obsidian-Trash-Explorer-for-Sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?trash-explorer-for-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/gabrielbacha/Obsidian-Trash-Explorer-for-Sync/master/README.md)



## 概述

Trash Explorer for Sync 解决了 Obsidian Sync 核心回收站界面缺乏搜索和筛选功能的痛点。它在一个独立的工作区标签页中展示已删除文件，支持即时搜索文件名或文件夹，并提供多种过滤条件。用户不仅可以查看文件列表，还能预览删除前的最后版本，包括 Markdown、图片、PDF 及音视频等内容，从而快速定位误删的重要笔记。

典型场景包括在拥有数千条删除记录的大型库中，通过输入关键词快速找到某篇特定笔记，或按“最近 24 小时”和“特定文件夹”筛选出近期误删的文件进行批量恢复。例如，当你不确定某篇会议记录是否被删时，只需在搜索框输入标题片段，即可在列表中直接预览其内容并一键还原，无需在冗长的原始列表中盲目滚动。

相比核心功能，该插件的特色在于提供了可视化的“内容”状态列，明确区分哪些文件仍可恢复、哪些仅存记录，避免无效操作。它支持列表和文件夹树两种视图，并允许将文件恢复到原路径或指定新文件夹。此外，插件具备智能冲突处理机制，当恢复的文件名已存在时，会自动提示重命名或跳过，确保现有数据不被覆盖，且支持桌面端和移动端同步使用。

使用前需确保已订阅 Obsidian Sync 并开启核心同步功能。需要注意的是，该插件依赖 Sync 服务器保留的数据，若文件在删除前未同步、类型被排除或版本已过期，则无法恢复内容。它不适合用于本地未开启 Sync 的仓库，也无法恢复那些 Sync 服务器已彻底清除内容的文件。对于仅需简单查看最近删除项、不依赖复杂筛选的用户，核心自带功能可能已足够。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


