---
uid: 1796981893051000
title: "Obsidian 插件：Vault Locker"
tags: ["安全与隐私", "文件管理", "obsidian插件"]
description: "用密码对磁盘上的文件夹、笔记和附件进行加密，这样在锁定状态下，私密文件就无法被读取。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault Locker

> [!Note] 插件名片
> - 插件名称：Vault Locker
> - 插件作者：nightsailor46
> - 插件说明：用密码对磁盘上的文件夹、笔记和附件进行加密，这样在锁定状态下，私密文件就无法被读取。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['安全与隐私', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nightsailor46/vault-locker)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vault-locker)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nightsailor46/vault-locker/master/README.md)



## 概述

Vault Locker 允许用户通过密码加密 Obsidian 库中的特定文件夹，涵盖笔记与附件。一旦锁定，磁盘上的文件即变为不可读的密文，确保隐私安全。该插件采用 AES-256-GCM 标准进行本地加密，不依赖云端服务。免费版支持加密单个文件夹，而 Pro 版则解锁无限文件夹、全库加密、自动锁定及隐藏文件名等高级功能，两者加密强度完全一致。

典型场景包括保护包含敏感信息的个人笔记，或在共享设备上使用 Obsidian 时防止他人窥视。例如，你可以将存放财务记录或医疗信息的文件夹设为受保护状态，日常使用时输入密码解锁，离开时锁定以恢复加密状态。Pro 用户还可以设置闲置自动锁定或退出时自动锁定，进一步减少手动操作的风险，适合对数据安全性有较高要求的用户。

与同类插件相比，Vault Locker 的核心优势在于其完全本地化的加密机制，所有密钥和密码均不离开设备，且无遥测数据收集。它利用 Web Crypto API，确保在桌面、iOS 及 Android 平台上的兼容性。此外，插件提供了恢复密钥机制，若忘记密码，只要保存好初始生成的恢复密钥，即可重新访问数据，避免了因误删导致的数据永久丢失风险。

使用前需注意，文件夹在解锁状态下文件在磁盘上仍是明文，因此务必及时锁定。若同时丢失密码和恢复密钥，数据将无法恢复。免费版中文件名依然可见，仅内容加密；且根目录下的笔记无法直接保护，需移入文件夹。此外，大文件加密需占用较多内存，手机端限制为 200MB，电脑端为 1GB。若依赖 iCloud或 Obsidian Sync，需确保同步完成后再锁定，以避免产生重复文件或同步冲突，不适合对实时同步一致性要求极高且无法控制同步时机的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


