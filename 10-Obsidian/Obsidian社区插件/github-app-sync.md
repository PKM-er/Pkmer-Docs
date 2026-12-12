---
uid: 1796981853428000
title: "Obsidian 插件：GitHub App Sync"
tags: ["第三方工具集成", "备份与恢复", "文件管理", "obsidian插件"]
description: "通过 GitHub App 和 REST API，将你的仓库与私有的 GitHub 仓库同步。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：GitHub App Sync

> [!Note] 插件名片
> - 插件名称：GitHub App Sync
> - 插件作者：sangreprimitiva
> - 插件说明：通过 GitHub App 和 REST API，将你的仓库与私有的 GitHub 仓库同步。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '备份与恢复', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/sangreprimitiva/obsidian-github-app-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?github-app-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/sangreprimitiva/obsidian-github-app-sync/master/README.md)



## 概述

GitHub App Sync 让 Obsidian 笔记库直接对接私有 GitHub 仓库，实现跨设备同步与版本管理。它无需安装 Git 或命令行工具，通过 GitHub App 和 REST API 在后台自动完成同步。笔记保持为本地普通文件，离线时可正常读写，联网时自动上传变更，GitHub 则负责保存完整的版本历史，让数据管理更加透明且安全。

典型场景包括多设备间的笔记流转与团队协作备份。例如，你在电脑上编辑完工作笔记，插件会在编辑停止15 秒后自动同步至 GitHub，随后手机打开 Obsidian 即可获取最新内容。若某台设备误删了重要文档，你可以从 GitHub 的历史提交或插件生成的本地备份中轻松恢复，避免了数据永久丢失的风险。

相比依赖第三方同步服务或手动 Git 操作的插件，该方案强调“本地优先”与显式冲突处理。它支持桌面与移动端原生 API，无需额外服务器。当文件出现竞争修改时，插件会暂停该文件的同步并提示用户选择保留版本，而其他文件不受影响。此外，它在覆盖或删除文件前会先保存本地备份，结合 GitHub 提交历史，提供了双重恢复保障。

使用前需注册 GitHub App 并配置私有仓库，每台设备需独立授权，且仅支持 GitHub.com 的私有仓库。插件对同步范围有严格限制，排除工作区状态、缓存、敏感凭证及大型依赖文件，单文件限制 50 MiB，总量 100 MiB。它不适合需要实时高频同步或处理超大媒体库的用户，且若需切换仓库必须重新初始化，无法直接迁移现有同步状态。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


