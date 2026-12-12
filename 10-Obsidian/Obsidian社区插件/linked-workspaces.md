---
uid: 1796981861950004
title: "Obsidian 插件：Linked Workspaces"
tags: ["文件管理", "第三方工具集成", "自动化与AI", "obsidian插件"]
description: "为工作区命名，将外部文件夹（如 OneDrive）链接到你的仓库中，并为你和你的 AI 智能体保持内容最新。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Linked Workspaces

> [!Note] 插件名片
> - 插件名称：Linked Workspaces
> - 插件作者：notenerd
> - 插件说明：为工作区命名，将外部文件夹（如 OneDrive）链接到你的仓库中，并为你和你的 AI 智能体保持内容最新。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/notenerdofficial/linked-workspaces)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?linked-workspaces)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/notenerdofficial/linked-workspaces/master/README.md)



## 概述

Linked Workspaces 允许你将 Mac 上任意位置的文件夹（如 OneDrive、iCloud 或项目目录）直接链接到 Obsidian 库中，无需移动原始文件。它通过创建真实的符号链接，让 Obsidian 和终端中的 AI 代理都能像访问本地文件一样访问这些外部目录。插件支持命名工作区，你可以预设不同的链接组合，并随时切换，系统会自动清理旧链接并建立新链接，确保库内始终只保留当前激活的一组外部资源。

想象一下，你正在处理一个包含大量参考资料的长期项目，这些资料存放在 OneDrive 中。你可以创建一个名为“项目A”的工作区，将 OneDrive 中的特定文件夹链接进来。当你在 Obsidian 中写作时，AI 代理能直接读取这些最新资料，无需你手动同步。如果你切换到另一个工作区，旧链接会被移除，新链接立即生效，整个过程对原始文件零干扰，适合在多项目间频繁切换的场景。

与仅做路径映射的简单插件不同，Linked Workspaces 具备实时同步能力。它会监控链接文件夹的变化，当 OneDrive 新增或修改文件时，Obsidian 界面会即时更新，无需手动刷新。此外，它会自动维护 `CLAUDE.md` 和 `AGENTS.md` 中的路径列表，并配置 Claude Code 的权限，确保 AI 代理能直接搜索和读取这些外部目录。这种深度集成使得 AI 辅助写作或检索时，外部资料库就像库内笔记一样透明可用。

请注意，该插件仅支持 macOS 桌面版。由于链接指向真实文件，在 Obsidian 中删除链接文件夹内的文件会直接删除原始文件，因此插件默认禁止此类操作以防误删。若需只读访问，可开启“Obsidian 中只读”选项，但这不影响终端代理的写入权限。对于需要频繁编辑外部文件夹内容，或希望完全隔离外部文件与库内笔记的用户，此插件可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


