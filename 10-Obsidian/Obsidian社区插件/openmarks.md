---
uid: 1796981876129003
title: "Obsidian 插件：OpenMarks"
tags: ["文件管理", "导航与状态栏", "效率工具", "obsidian插件"]
description: "本地优先的书签管理器，支持可移植的 Markdown 存储。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：OpenMarks

> [!Note] 插件名片
> - 插件名称：OpenMarks
> - 插件作者：LanternSquid
> - 插件说明：本地优先的书签管理器，支持可移植的 Markdown 存储。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '导航与状态栏', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/exploitedblackduck/OpenMarks)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?openmarks)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/exploitedblackduck/OpenMarks/master/README.md)



## 概述

OpenMarks 是一款本地优先的书签管理器，核心功能是将浏览器书签以普通 Markdown 笔记的形式存储在 Obsidian 库中。它不依赖账号、遥测或远程数据库，所有数据完全保留在本地。插件内置 HTML 解析器，支持从浏览器导出文件、CSV、JSON 或纯文本列表导入书签，并允许用户通过编辑笔记直接管理收藏内容，实现了数据格式与存储介质的彻底解耦。

典型使用场景包括日常网页阅读与知识管理。例如，你可以使用插件提供的浏览器书签小工具，在浏览网页时选中关键段落并一键捕获到 Obsidian，系统会自动生成包含标题、URL 和摘录的笔记。此外，通过“打开书签”命令，你可以在任意笔记中快速搜索并跳转至已收藏的网页，所有搜索操作均在本地完成，无需网络请求即可即时响应。

相比同类插件，OpenMarks 的特色在于其便携性与隐私控制。书签本质上是 Markdown 文件，方便同步与备份，且支持嵌套集合、标签及多种视图模式。插件对 favicon 获取有严格的安全策略，默认询问用户后才发起网络请求，并支持限制并发与重试机制。虽然因 Obsidian API 限制暂不支持自动下载网页预览图，但本地缓存的图标可在画廊模式下显示，且缺失图标会使用本地回退方案，避免了不可控的网络风险。

使用前需注意，自动获取 favicon 会向目标网站发送请求，可能暴露 IP 地址，建议在安全敏感环境中禁用此功能。浏览器捕获功能目前仅支持桌面端文件系统库，移动端未经验证。此外，该插件不适合需要自动抓取网页全文预览或依赖云端同步书签状态的用户。对于追求完全离线、数据主权清晰且习惯 Markdown 工作流的笔记用户而言，这是一个轻量且透明的选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


