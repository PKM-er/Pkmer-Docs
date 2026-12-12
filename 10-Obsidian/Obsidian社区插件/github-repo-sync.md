---
uid: 1796981853477000
title: "Obsidian 插件：GitHub Repo Sync"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "移动端优化", "obsidian插件"]
description: "通过你自选的私有 GitHub 仓库，在桌面端和移动端之间同步你的仓库。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：GitHub Repo Sync

> [!Note] 插件名片
> - 插件名称：GitHub Repo Sync
> - 插件作者：Giljae Joo
> - 插件说明：通过你自选的私有 GitHub 仓库，在桌面端和移动端之间同步你的仓库。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', '移动端优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/giljae/obsidian-github-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?github-repo-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/giljae/obsidian-github-sync/master/README.md)



## 概述

GitHub Repo Sync 旨在解决 Obsidian 笔记在多设备间同步的难题，其核心功能是通过用户指定的私有 GitHub 仓库实现全平台数据互通。该插件无需用户掌握 Git 命令行知识，只需在浏览器中一次性授权并选择或创建仓库，即可自动完成笔记的上传与下载。它支持 Windows、macOS、Linux、Android 及 iOS 系统，确保所有连接同一仓库的设备保持内容一致，且整个过程不依赖第三方服务器，完全由用户自主掌控。

典型的使用场景包括跨设备无缝办公与多库隔离管理。例如，你可以在办公室的 Windows 电脑上编辑笔记，回家后在 iOS 手机上继续查看，所有更改会通过 GitHub 实时同步。另一个场景是区分不同用途的笔记库，比如将工作笔记和个人生活笔记分别存储在两个不同的私有仓库中，避免内容混淆，同时利用同一 GitHub 账号管理多个独立的知识体系。

相比其他同步插件，GitHub Repo Sync 的最大特色在于极高的隐私自主性与灵活性。它不强制生成随机仓库名，允许用户复用现有仓库或为不同 Vault 指定特定仓库，甚至支持在同一 GitHub 账号下同步多个 Vault。此外，插件仅与 GitHub API 通信，无遥测数据收集，仅本地存储访问令牌，确保笔记内容不经过任何中间服务器，适合对数据隐私有极高要求的用户。

使用前的注意事项是，该插件需要稳定的网络连接，离线编辑会在联网后自动排队同步。若仓库中已存在非笔记类文件或冲突内容，插件会停止同步并提示用户处理，因此建议专门使用仅包含笔记的仓库。它不适合需要实时毫秒级同步的场景，也不适合那些希望完全离线、不依赖任何云端服务（包括 GitHub）的用户，因为同步机制本质上依赖于 GitHub 的基础设施。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


