---
uid: 1796981856198001
title: "Obsidian 插件：Homebound WebDAV"
tags: ["备份与恢复", "安全与隐私", "文件管理", "obsidian插件"]
description: "将加密的笔记和附件同步到你家里的一个 WebDAV 仓库，或者通过你自己的远程访问网关进行同步。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Homebound WebDAV

> [!Note] 插件名片
> - 插件名称：Homebound WebDAV
> - 插件作者：aurastywear3-netizen
> - 插件说明：将加密的笔记和附件同步到你家里的一个 WebDAV 仓库，或者通过你自己的远程访问网关进行同步。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['备份与恢复', '安全与隐私', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/aurastywear3-netizen/homebound-webdav)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?homebound-webdav)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/aurastywear3-netizen/homebound-webdav/master/README.md)



## 概述

Homebound WebDAV 是一款基于自托管 WebDAV 服务的加密同步插件，核心功能是将 Obsidian 笔记及附件以 AES-256-GCM 加密后，同步至你控制的 HTTPS WebDAV 服务器。它支持多设备间的双向同步，每个 Vault 拥有独立的加密密钥和远端目录，确保数据在传输和存储过程中的机密性，同时允许不同库共用同一个 WebDAV 账号。

典型场景适用于拥有个人 NAS 或远程网关的用户，希望摆脱对第三方云服务的依赖。例如，你可以在家中 NAS 上部署 WebDAV 服务，将工作笔记同步到办公室电脑和家里的平板；或者在外出时，通过自己的远程访问网关连接同一地址，实现跨地域的笔记访问，且无需担心服务商的数据隐私政策。

相比其他同步方案，该插件的特色在于细粒度的版本管理与自动合并能力。它支持 30 天至永久的历史版本保留，文本笔记能自动合并不同位置的修改，仅在内容冲突时提示人工选择。此外，插件具备智能并发控制，在网络受限或服务器繁忙时自动降低请求频率，并支持设备遗失后的密钥轮换机制，能有效隔离旧设备权限。

使用前需注意，该插件要求用户自行维护 WebDAV 服务器，且所有设备必须能访问该 HTTPS 地址，不适合依赖公共云存储或网络环境复杂的用户。若从 0.2.2 或更早版本升级，务必先完成旧版同步并备份，因为 0.3.0 采用了新的远端格式，迁移时需指定新的空目录。丢失最后一份恢复密钥将导致数据无法解密，请务必妥善保存密钥及 WebDAV 凭据。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


