---
uid: 1796981895364000
title: "Obsidian 插件：Wayback Themes"
tags: ["样式与美化", "界面优化", "第三方工具集成", "obsidian插件"]
description: "浏览并安装任意社区主题的任意历史版本，包括那些已下架的主题。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Wayback Themes

> [!Note] 插件名片
> - 插件名称：Wayback Themes
> - 插件作者：Emile Bangma
> - 插件说明：浏览并安装任意社区主题的任意历史版本，包括那些已下架的主题。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['样式与美化', '界面优化', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/saberzero1/wayback-themes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?wayback-themes)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/saberzero1/wayback-themes/master/README.md)



## 概述

Wayback Themes 是一款 Obsidian 主题浏览器，核心功能是让你访问并安装社区主题的所有历史存档版本。它解决了官方主题商店无法回溯旧版或获取已下架主题的痛点，通过连接每日更新的公共主题档案库，你可以浏览任何曾经发布过的主题版本，包括那些作者已删除仓库或从未在官方目录中列出的“隐藏”主题。

典型的使用场景包括：当你喜欢的主题更新后出现了不兼容或审美不佳的变化，你可以一键回退到之前的稳定版本；或者你想尝试一些已经停止维护、甚至被官方移除的经典主题，只要它们曾存在于社区目录中，Wayback Themes 都能帮你找到并安装。此外，如果你发现某个主题的 `minAppVersion` 限制过高，该插件也允许你安装这些声称需要更高 Obsidian 版本的旧版主题。

相比内置的主题浏览器，Wayback Themes 的最大特色在于其完整的版本历史覆盖和灵活的筛选机制。你可以根据主题状态（如已下架、从未上架）、明暗模式或是否已安装进行过滤，并查看每个版本的详细日期和来源。插件在安装时会进行严格的 SHA-256 校验，确保文件完整性，且仅写入 `.obsidian/themes/` 目录，不发送任何用户数据，隐私安全性较高。

使用前需注意，如果你安装的是仍在上架的主题旧版本，Obsidian 可能会在设置中提示你更新到最新版，若希望保留旧版需忽略该提示。此外，插件依赖网络加载主题预览图和文件，若 GitHub 不可达会自动切换至 jsDelivr 备用源。它不适合那些只需要最新官方主题、不关心历史版本或离线使用需求的用户，因为所有操作均需实时联网获取档案数据。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


