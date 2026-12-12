---
uid: 1796981892751000
title: "Obsidian 插件：Vault Cloud Sync"
tags: ["备份与恢复", "第三方工具集成", "文件管理", "obsidian插件"]
description: "用你自己的 Cloudflare 后端在不同设备间同步笔记和附件，支持冲突副本和版本恢复。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault Cloud Sync

> [!Note] 插件名片
> - 插件名称：Vault Cloud Sync
> - 插件作者：Kai zhou
> - 插件说明：用你自己的 Cloudflare 后端在不同设备间同步笔记和附件，支持冲突副本和版本恢复。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['备份与恢复', '第三方工具集成', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/javakenn/vault-cloud-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ob-collector)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/javakenn/vault-cloud-sync/master/README.md)



## 概述

Vault Cloud Sync 是一款基于自托管 Cloudflare 后端的 Obsidian 双向同步插件。它允许你将笔记和附件存储在个人 Cloudflare 账户中，通过 Worker、D1 数据库和 R2 存储桶实现跨设备同步。核心功能包括双向数据同步、并发编辑冲突副本生成以及文件版本历史恢复，让你在不依赖第三方托管服务的前提下，完全掌控数据归属与存储位置。

典型场景适用于需要在电脑、iPhone/iPad 和 Android 之间无缝切换笔记的用户。例如，你在电脑上整理工作文档，随后在手机上通过插件连接同一云库进行快速查阅或补充记录；或者当你更换设备时，只需导入新的设备配置即可快速迁移整个库。此外，它支持为个人和工作笔记建立独立的云库 ID，实现数据隔离，同时允许通过独立令牌管理多台设备，方便随时撤销丢失设备的访问权限。

相比 Obsidian 官方同步服务，该插件的最大特色是“数据自持”，所有数据均存储在你自己的 Cloudflare 资源中，无需向开发者支付订阅费，且代码开源可审计。它还能同步由其他插件或收集工具保存的文件，兼容性较好。但需注意，它并非基于 Git 的同步，而是针对 Obsidian 库文件设计的专用方案，且界面目前主要为中文，适合有一定技术背景的用户。

使用前需明确：你需要具备 Node.js 环境并执行初始部署命令，且需自行维护 Cloudflare 资源，可能产生流量费用。该插件不提供端到端加密、移动端后台自动同步或独立备份功能。如果你追求零配置、开箱即用的体验，或希望由官方提供数据备份保障，此插件可能不适合你；它更适合愿意投入时间进行一次性部署，以换取更高数据隐私和控制权的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


