---
uid: 1796981852373002
title: "Obsidian 插件：Firebase Sync"
tags: ["第三方工具集成", "备份与恢复", "安全与隐私", "obsidian插件"]
description: "使用你自己的 Firebase 项目，配合严格的按用户划分的 Firestore 安全规则，在多台设备间私密同步你的仓库。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Firebase Sync

> [!Note] 插件名片
> - 插件名称：Firebase Sync
> - 插件作者：Husain Mahmood
> - 插件说明：使用你自己的 Firebase 项目，配合严格的按用户划分的 Firestore 安全规则，在多台设备间私密同步你的仓库。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '备份与恢复', '安全与隐私', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/husainlive/firebase-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?firebase-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/husainlive/firebase-sync/master/README.md)



## 概述

Firebase Sync 允许用户利用自己的 Firebase 项目，在桌面端和移动端之间私有化同步 Obsidian 库。其核心机制是通过邮箱密码认证结合严格的 Firestore 安全规则，确保每个用户只能访问自己账号下的数据。插件内置了配置加密功能，使用 PBKDF2和 AES-256-GCM 算法对 Firebase 配置信息进行本地加密存储，保护 API 密钥等敏感信息不被明文泄露，实现了数据在传输和静态存储层面的双重安全保障。

典型使用场景包括多设备间的笔记实时同步。例如，你可以在电脑上撰写长篇文档，随后在手机端通过 Firebase Sync 插件立即查看并继续编辑，无需依赖第三方同步服务。另一个场景是当你在两台设备上同时修改同一篇笔记时，插件的三路同步机制会自动检测冲突，并生成带有时间戳的冲突副本，从而确保两个版本的编辑内容都不会丢失，方便用户后续手动合并。

相比依赖第三方同步服务的插件，Firebase Sync 的最大特色是“自带项目”模式，数据完全托管在用户自己的 Firebase 项目中，避免了数据经过第三方服务器。它仅使用 Firestore 存储 Markdown 文本，无需配置 Firebase Storage 或 Cloud Functions，简化了架构。此外，插件提供了内置的设置指南和可复制的安全规则，降低了配置门槛，同时支持对小于 700KB 的小附件进行 Base64 编码同步，兼顾了灵活性与便利性。

需要注意的是，该插件目前处于实验阶段，官方未进行人工审核，且明确提示需自行备份数据。它不适合需要大规模二进制文件同步或复杂协作功能的用户，因为主要优化针对文本笔记。此外，用户必须自行创建并维护 Firebase 项目，具备基本的云服务配置能力。如果你追求零配置、开箱即用的同步体验，或者对数据主权没有特别要求，这款插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


