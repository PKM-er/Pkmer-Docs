---
uid: 1796981885652007
title: "Obsidian 插件：Simple Git Sync"
tags: ["备份与恢复", "第三方工具集成", "移动端优化", "自动化与AI", "obsidian插件"]
description: "自动将你的仓库拉取并推送到单个 Git 仓库，支持桌面端和移动端。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Simple Git Sync

> [!Note] 插件名片
> - 插件名称：Simple Git Sync
> - 插件作者：Keven B.
> - 插件说明：自动将你的仓库拉取并推送到单个 Git 仓库，支持桌面端和移动端。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['备份与恢复', '第三方工具集成', '移动端优化', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mkauto/obsidian-simple-git-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?simple-git-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mkauto/obsidian-simple-git-sync/master/README.md)



## 概述

Simple Git Sync 旨在解决多设备间 Obsidian 库同步的痛点，核心功能是实现桌面端与移动端的自动拉取与推送。它通过监听应用启动、返回前台或编辑停止后的空闲时间，自动执行 Git 操作，确保你极少在过期的数据副本上进行编辑。该插件将你的笔记库绑定到单一的 Git 仓库，无需手动干预即可保持各端数据一致，极大地简化了跨平台笔记管理的流程。

典型使用场景包括通勤途中用手机快速记录灵感，回家后打开电脑时自动同步最新内容；或者在办公室电脑上修改文档，下班后手机上的版本自动更新。例如，当你在一台设备上删除了某个文件，而在另一台设备上修改了该文件的其他部分，插件会智能处理这种差异，确保最新修改被保留，同时提供通知让你查看被覆盖的版本，避免数据意外丢失。

相比许多复杂的同步方案，Simple Git Sync 的特色在于其冲突处理机制：当两台设备修改同一行时，以最近修改时间为准，旧版本会自动备份至 `.trash/simple-git-sync/` 目录，并提供一键恢复选项。此外，它支持“仅读设备”模式，适合那些只用于查看而非编辑的设备（如平板），可定时重置为远程状态，防止本地修改干扰主库。插件对隐私友好，不收集任何遥测数据，且仅与你配置的 Git 远程仓库通信。

需要注意的是，该插件主要基于 GitHub 进行测试，其他支持 Token 认证的 HTTPS Git 主机虽理论可用但未经验证。它不适合需要频繁合并复杂分支或依赖 SSH 协议的高级 Git 工作流，尤其是移动端仅支持 HTTPS。如果你追求极致的同步速度或需要处理超大仓库，移动端内置引擎可能会因内存限制而表现缓慢。此外，插件会修改 `.gitignore` 文件以忽略本地配置，若你手动管理 Git 忽略规则，需留意这一变动。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


