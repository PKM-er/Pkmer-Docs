---
uid: 1796981853793000
title: "Obsidian 插件：Google Drive Sync Plus"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "移动端优化", "obsidian插件"]
description: "将仓库同步到 Google Drive，实现跨平台使用（支持 iOS）。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Google Drive Sync Plus

> [!Note] 插件名片
> - 插件名称：Google Drive Sync Plus
> - 插件作者：Ulrich Tanguy
> - 插件说明：将仓库同步到 Google Drive，实现跨平台使用（支持 iOS）。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', '移动端优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tanguykonan/Obsidian-Google-Drive-Sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?google-drive-sync-plus)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tanguykonan/Obsidian-Google-Drive-Sync/master/README.md)



## 概述

Google Drive Sync Plus 旨在解决 Obsidian 笔记在桌面与移动设备间同步的难题，核心功能是将本地库直接同步至 Google Drive。它采用本地优先架构，建立设备与 Google Drive 之间的直连通道，不经过任何第三方服务器或代理，确保数据流仅存在于你的客户端与个人 Google 账户之间。这种设计不仅实现了跨平台无缝访问，还通过自动后台同步或手动触发机制，让笔记在多设备间保持一致，同时保留了完全的控制权。

想象你正在办公室用电脑撰写深度文章，随后在通勤路上需要用手机快速查阅或补充想法。启用该插件后，你只需在设置中连接 Google 账号，即可在启动时自动拉取最新更改，或在需要时通过命令面板手动推送。若你在移动端编辑了同一篇日记，插件会智能检测冲突，保留本地副本并将远程版本保存为带时间戳的冲突文件，通过可视化差异对比让你轻松合并内容，避免数据丢失。

相比其他同步方案，其最大特色在于可选的零知识端到端加密。启用后，笔记在上传前会通过 AES-256-GCM 算法在本地加密，这意味着即使 Google 也无法读取你的内容，只有持有主密码的你才能解密。此外，它具备精细的排除规则，可双向忽略特定文件或文件夹，且默认不同步其他插件的敏感数据文件，进一步保障了隐私安全。

使用前需注意，该插件未通过 Obsidian 官方人工审核，需自行评估风险。它不适合那些对同步速度有极致要求、或依赖复杂离线协作功能的用户，因为直连 Google Drive 在弱网环境下虽具备重试机制，但可能不如专用同步服务稳定。若你主要使用 iCloud 或 OneDrive 作为主力存储，且对 Google 生态无依赖，此插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


