---
uid: 1796981851514000
title: "Obsidian 插件：Encrypted Backup"
tags: ["备份与恢复", "安全与隐私", "第三方工具集成", "obsidian插件"]
description: "通过端到端加密、速率限制和可恢复上传，将你的仓库备份到自托管的 Go 服务器。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Encrypted Backup

> [!Note] 插件名片
> - 插件名称：Encrypted Backup
> - 插件作者：ggcat
> - 插件说明：通过端到端加密、速率限制和可恢复上传，将你的仓库备份到自托管的 Go 服务器。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['备份与恢复', '安全与隐私', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/raysry/obsidian-encrypted-backup)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?encrypted-backup)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/raysry/obsidian-encrypted-backup/master/README.md)



## 概述

Encrypted Backup 专为解决本地 Vault 数据的安全存储问题，核心功能是通过端到端加密将笔记备份至自托管的 Go 服务器。它采用强密码推导密钥，确保传输过程中的数据机密性与完整性，并在服务端自动解压为带时间戳的明文快照目录，实现了无厂商锁定的数据自主管理。

典型场景适用于对隐私极度敏感或网络环境受限的用户。例如，当你使用不稳定的移动网络时，插件默认50 KB/s 的限速功能可避免占用过多带宽；若上传中途断开，其断点续传机制允许在重启 Obsidian 或服务器后无缝恢复进度，无需重新打包整个 Vault。

相比依赖第三方云服务的同类插件，其最大特色在于完全自托管与透明性。数据仅流向用户指定的服务器，无任何遥测或外部连接。此外，它支持 POSIX PAX 格式，完美兼容中文文件名及长路径，且默认排除插件自身的配置文件，防止密码泄露进备份包，兼顾了安全性与易用性。

使用前需注意，该插件仅限桌面端使用，且必须自行部署并维护 Go 服务器，不适合希望“开箱即用”或完全不懂服务器运维的用户。若你依赖移动端同步，或期望由厂商负责数据恢复与存储管理，此插件可能无法满足需求，因为所有备份数据最终仅存在于你控制的磁盘上。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


