---
uid: 1796981853534000
title: "Obsidian 插件：GitSync Companion"
tags: ["备份与恢复", "第三方工具集成", "效率工具", "obsidian插件"]
description: "轻点一下即可在本地提交仓库更改，长按则执行完整的 Obsidian Git 同步。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：GitSync Companion

> [!Note] 插件名片
> - 插件名称：GitSync Companion
> - 插件作者：shivam rathwa
> - 插件说明：轻点一下即可在本地提交仓库更改，长按则执行完整的 Obsidian Git 同步。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['备份与恢复', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/anonymous5-coder/git-sync-companion)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?git-sync-companion)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/anonymous5-coder/git-sync-companion/master/README.md)



## 概述

GitSync Companion 旨在解决移动端 Obsidian 笔记同步不及时的问题，核心功能是一个悬浮操作按钮。通过短按该按钮，你可以立即执行本地提交，无需网络连接；长按则触发完整的远程同步操作。它作为 Obsidian Git 插件的辅助工具，将复杂的 Git 操作简化为直观的触控动作，确保你的笔记变更能被快速记录。

典型场景如你在手机上快速记录灵感后准备切换应用，只需短按悬浮按钮即可保存当前进度，避免依赖定时同步导致的遗漏。若需将最新笔记同步至远程仓库，长按按钮即可启动完整同步流程。这种设计特别适合移动办公场景，让你无需打开命令面板或寻找菜单，通过简单的触控就能完成版本控制。

相比同类插件，其特色在于双模交互与状态可视化。按钮颜色会实时反映同步状态：橙色表示有待提交变更，蓝色表示已本地提交待推送，绿色对勾代表同步完成。此外，它提供启动时同步功能，可在应用启动后自动处理未提交的变更，并支持在应用进入后台时尝试自动保存，最大程度减少数据丢失风险。

使用前请注意，该插件必须配合 Obsidian Git 插件使用，且建议关闭 Obsidian Git 中的自动拉取和定时同步选项，以避免操作冲突。它不适合需要完全离线独立运行 Git 引擎的用户，因为所有操作均委托给 Obsidian Git 处理。另外，由于移动端系统限制，应用被强制杀死时可能无法保证同步完成，需依赖启动时同步进行补救。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


