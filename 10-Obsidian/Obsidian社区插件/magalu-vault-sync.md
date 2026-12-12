---
uid: 1796981886903002
title: "Obsidian 插件：Sync with Magalu Cloud"
tags: ["备份与恢复", "文件管理", "安全与隐私", "第三方工具集成", "obsidian插件"]
description: "使用设备端加密和版本历史，通过 Magalu Cloud S3 同步笔记和附件。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Sync with Magalu Cloud

> [!Note] 插件名片
> - 插件名称：Sync with Magalu Cloud
> - 插件作者：SergioRicJr
> - 插件说明：使用设备端加密和版本历史，通过 Magalu Cloud S3 同步笔记和附件。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['备份与恢复', '文件管理', '安全与隐私', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/sergioricjr/magalu-vault-sync-releases)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?magalu-vault-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/sergioricjr/magalu-vault-sync-releases/master/README.md)



## 概述

Sync with Magalu Cloud 将 Obsidian 笔记与 Magalu Cloud S3 对象存储同步，核心在于端到端加密与版本历史管理。它直接在设备上对内容、路径和元数据进行 AES 加密，确保云端仅存储密文，同时保留完整的修订记录，让你能追溯笔记的每一次变更，而无需依赖第三方服务器中转。

典型场景如跨设备工作流：你在电脑上修改项目文档，插件自动将加密后的新修订上传；随后在 Android 手机上打开 Obsidian，插件拉取并解密最新内容，实现无缝衔接。另一场景是误删恢复，若本地误删重要笔记，可通过插件的历史记录功能从云端检索并还原特定版本，避免数据永久丢失。

相比通用 S3 同步插件，其特色在于内置的可视化冲突解决器与片段级对比能力。0.3.0 版本引入了明确的选择机制，允许用户针对附件和删除操作进行精细控制，而非盲目覆盖。此外，它采用持久化队列记录同步意图，即使网络中断也能保证状态一致性，且支持离线查看本地笔记，仅在网络可用时进行数据交换。

使用前需注意，必须自备 Magalu Cloud 私有 Bucket 及 S3 凭证，插件不代管账号。最关键的是妥善保管43 位字符的恢复密钥，一旦丢失，云端密文将无法解密，且无官方找回机制。该插件仅支持 Magalu 官方区域端点，不适用于其他 S3 兼容服务，也不适合需要频繁手动管理存储桶权限的高级用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


