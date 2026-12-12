---
uid: 1796981890543002
title: "Obsidian 插件：TotalSync"
tags: ["文件管理", "备份与恢复", "第三方工具集成", "obsidian插件"]
description: "用你自己的 WebDAV 服务器，把笔记、文件和设置同步到各个设备上。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：TotalSync

> [!Note] 插件名片
> - 插件名称：TotalSync
> - 插件作者：Timur Belov
> - 插件说明：用你自己的 WebDAV 服务器，把笔记、文件和设置同步到各个设备上。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '备份与恢复', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jesterspot1-svg/total-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?total-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jesterspot1-svg/total-sync/master/README.md)



## 概述

TotalSync 是一款基于自有 WebDAV 服务器实现 Obsidian 笔记、附件及设置跨设备同步的免费插件。它允许用户在笔记本电脑编辑后，通过同步在手机上继续工作，核心功能在于将本地 Vault 数据直接映射到用户指定的 WebDAV 存储中，支持自动合并独立的 Markdown 编辑，并在冲突时提供保留副本供手动选择，确保数据完整性。

典型场景包括多设备无缝协作与特定环境下的设置迁移。例如，你可以在办公室电脑上完成长篇文档，下班回家后通过手机查看或补充笔记；对于 Windows 用户，它还支持同步插件及其便携设置，这意味着你可以将一套完整的插件配置从旧电脑迁移到新电脑，无需重新安装和配置每个插件，极大简化了环境重建过程。

相比依赖第三方云服务的同步方案，TotalSync 的最大特色是数据主权完全掌握在用户手中，支持 Mail Cloud 等兼容 WebDAV 的存储服务。它具备自动重试网络错误、状态栏实时显示同步进度及时间等日常控制功能，且在 Windows 平台上独有的插件同步能力，使其成为需要高度自定义工作流用户的强力工具，而不仅仅是简单的文件备份。

使用前需确保拥有可用的 WebDAV HTTPS 地址及账号密码，且该插件不提供客户端内容加密，存储服务商理论上可读取上传数据，因此不适合对隐私极度敏感或依赖端到端加密的场景。此外，同步插件代码时需确保来源可信，且 iPhone 用户需在同步期间保持 Obsidian 应用处于打开状态，否则可能影响同步进度。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


