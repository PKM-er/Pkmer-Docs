---
uid: 1796981850630000
title: "Obsidian 插件：Distributed Sync"
tags: ["备份与恢复", "第三方工具集成", "文件管理", "obsidian插件"]
description: "通过你自己的 Cloudflare Worker 在多台设备间同步 Obsidian 仓库，支持三路合并和冲突文件。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Distributed Sync

> [!Note] 插件名片
> - 插件名称：Distributed Sync
> - 插件作者：developits
> - 插件说明：通过你自己的 Cloudflare Worker 在多台设备间同步 Obsidian 仓库，支持三路合并和冲突文件。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['备份与恢复', '第三方工具集成', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/developits/Obsync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?distributed-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/developits/Obsync/master/README.md)



## 概述

Distributed Sync 旨在解决笔记隐私与同步冲突的痛点，允许用户通过自建 Cloudflare Worker 在多台设备间同步 Obsidian 库。它不依赖第三方云服务，而是将元数据存储在 D1、文件内容以 SHA-256 寻址存入 R2，所有客户端通过 HTTPS 与你的服务器通信。核心机制采用三方合并算法，确保非重叠的 Markdown 编辑能自动融合，同时通过原子化修订检查防止数据覆盖。

典型场景适用于需要在笔记本、手机和平板间无缝切换笔记的用户。例如，你在通勤路上用手机修改了笔记的开头，回家后在电脑上修改了结尾，插件会自动合并这两处改动，无需手动处理冲突。若遇到重叠编辑或二进制文件变更，它会生成带有来源设备标识的冲突副本，确保没有任何数据被静默删除或覆盖，让你能清晰追溯每一次变更。

相比依赖 Syncthing 等 P2P 方案或商业云同步服务，该插件的最大特色是“冲突保留”而非“猜测覆盖”，且运行在 Cloudflare 免费层上，成本极低。它支持增量同步，仅传输差异数据，并允许已授权设备直接为新设备生成令牌，无需反复使用初始密钥。这种架构既保证了数据主权，又避免了传统同步中常见的“最后写入胜出”导致的数据丢失风险。

使用前需注意，该插件需要用户自行部署 Cloudflare Worker 并配置 D1 和 R2 资源，具备一定的技术门槛。官方强烈建议先在一次性测试库中验证双向同步、重命名及附件传输等功能，并保留独立备份后再用于主库。此外，从 v1.0.x 升级至新版时，插件 ID 已变更，需重新配置服务器 URL 和设备令牌。如果你追求零配置开箱即用，或希望完全避免服务器管理，此插件可能不适合你。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


