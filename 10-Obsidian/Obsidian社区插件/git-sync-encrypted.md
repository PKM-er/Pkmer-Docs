---
uid: 1796981853412000
title: "Obsidian 插件：Git Sync Encrypted"
tags: ["安全与隐私", "备份与恢复", "第三方工具集成", "文件管理", "obsidian插件"]
description: "Git Sync 的分支（livan116/github-valut-sync，MIT 协议），支持端到端加密：AES-256-GCM、每设备独立密钥、智能增量同步。使用你自己的 GitHub 账号，在多台设备间同步你的仓库。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Git Sync Encrypted

> [!Note] 插件名片
> - 插件名称：Git Sync Encrypted
> - 插件作者：Kara
> - 插件说明：Git Sync 的分支（livan116/github-valut-sync，MIT 协议），支持端到端加密：AES-256-GCM、每设备独立密钥、智能增量同步。使用你自己的 GitHub 账号，在多台设备间同步你的仓库。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['安全与隐私', '备份与恢复', '第三方工具集成', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hinatara/Git-Sync-Encrypted)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?git-sync-encrypted)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hinatara/Git-Sync-Encrypted/master/README.md)



## 概述

Git Sync Encrypted 旨在解决 Obsidian 笔记通过 GitHub 同步时的隐私泄露风险。它在原有 Git Sync 插件的基础上增加了端到端加密层，使用 AES-256-GCM 算法对每个文件的内容进行加密。这意味着即使你的 GitHub 仓库被泄露或有人拥有仓库访问权限，他们看到的也只是一堆无法解读的加密数据，只有经过授权的设备才能解密并阅读你的笔记内容。

典型的使用场景包括在多设备间同步敏感工作笔记或私人日记。例如，你在笔记本电脑上修改了项目方案，插件会在停止输入几秒后自动将加密后的内容推送到 GitHub；当你回家打开 iPad 上的 Obsidian 时，插件会自动拉取并解密最新内容。如果你新增了一台手机设备，只需在旧设备上批准该新设备，即可安全地解锁并同步数据，无需担心明文笔记在网络传输或云端存储过程中被窥探。

相比原版 Git Sync，该插件的核心特色在于引入了基于设备密钥的访问控制机制。每台设备拥有独立的私钥，新设备必须经过现有设备批准才能解密数据。此外，它具备智能增量同步能力，仅当远程文件哈希值改变时才进行下载和解密，提升了同步效率。在冲突处理方面，由于加密文件无法逐行合并，当两台设备修改同一文件时，插件会弹出窗口让你选择保留哪一侧的内容，另一侧将被永久丢弃，这一点需要用户格外留意。

使用前需注意，文件名称和文件夹结构并未加密，仅文件内容被保护，因此仓库所有者仍能看到你有哪些文件。首次启用加密时，务必先备份明文笔记，并记录好仅显示一次的恢复密钥，一旦丢失且忘记密码，数据将永久无法恢复。该插件不适合对元数据（如文件名）保密性有极高要求的场景，也不适合希望自动合并冲突而非手动选择的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


