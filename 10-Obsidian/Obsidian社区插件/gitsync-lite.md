---
uid: 1796981853536000
title: "Obsidian 插件：GitSync Lite"
tags: ["第三方工具集成", "备份与恢复", "移动端优化", "obsidian插件"]
description: "用一个访问令牌，就能在桌面端和移动端同步你的仓库到 GitHub。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：GitSync Lite

> [!Note] 插件名片
> - 插件名称：GitSync Lite
> - 插件作者：Yusuke Okada
> - 插件说明：用一个访问令牌，就能在桌面端和移动端同步你的仓库到 GitHub。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '备份与恢复', '移动端优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/yu2500k/gitsync-lite)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?gitsync-lite)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/yu2500k/gitsync-lite/master/README.md)



## 概述

GitSync Lite 旨在解决多设备间笔记同步的痛点，核心功能是通过 GitHub 实现桌面端与移动端的 Vault 同步。用户只需配置一个访问令牌，无需掌握 Git 命令或操作终端，即可在 Obsidian 内部完成所有同步操作。它通过自动拉取最新版本和一键推送更改，让笔记在不同设备间保持即时一致，彻底摆脱对复杂命令行工具的依赖。

典型场景包括在办公室使用 PC 编辑长篇文档，回家后用 iPhone 快速查阅或补充灵感。例如，你在电脑上修改了项目计划，打开 Obsidian 时插件会自动从 GitHub 获取最新内容；在手机上记录完新想法后，点击右下角按钮即可将更改上传，确保下次在电脑打开时数据已同步。这种无缝切换体验特别适合需要在不同场景下频繁切换设备、且希望避免使用付费同步服务的用户。

相比同类插件，GitSync Lite 的最大特色是极低的入门门槛和智能冲突处理机制。它仅针对变更文件进行差分同步，即使笔记数量庞大也能保持轻量高效。当发生内容冲突时，插件不会覆盖任何数据，而是生成带有时间戳的冲突文件保留双方版本，确保重要笔记永不丢失。此外，它支持同步主题和代码片段，让 PC 和手机拥有统一的视觉体验，且通信仅连接 GitHub API，隐私安全性较高。

使用前需注意，该插件固定使用 main 分支，且单文件大小限制为 100MB，不适合同步大型视频或音频文件。界面目前仅支持日语，且默认不同步 `.obsidian` 文件夹中的工作区布局和部分插件数据，以避免设备间配置冲突。如果你依赖复杂的 Git 分支管理，或需要同步超大体积媒体文件，此插件可能无法满足需求，建议寻找更专业的版本控制工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


