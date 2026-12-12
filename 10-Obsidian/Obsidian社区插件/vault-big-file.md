---
uid: 1796981892720000
title: "Obsidian 插件：Vault big file"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "obsidian插件"]
description: "通过你自己的 Cloudflare R2 或兼容 S3 的存储桶，同步超过 5 MB 同步限制的文件。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault big file

> [!Note] 插件名片
> - 插件名称：Vault big file
> - 插件作者：jiaqian
> - 插件说明：通过你自己的 Cloudflare R2 或兼容 S3 的存储桶，同步超过 5 MB 同步限制的文件。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bogghi/vault-big-file)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vault-big-file)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bogghi/vault-big-file/master/README.md)



## 概述

Vault big file 专为解决 Obsidian Sync 标准版无法同步超过 5 MB 大文件的问题而设计。它通过将大文件存储在你自己的 Cloudflare R2 或兼容 S3 的存储桶中，实现跨设备的大文件同步。插件会自动识别超过阈值（默认 5 MB）的文件，将其上传至云端，并在其他设备上下载缺失的文件，确保所有设备上的大文件保持一致。

典型场景包括同步大型 PDF 文献、高清图片或视频素材。例如，当你在笔记本上添加一份 10 MB 的扫描版论文时，插件会在启动后约 10 秒或文件变动后自动将其上传；当你在手机上打开 Obsidian 时，插件会检测到该文件在本地缺失，从而从云端下载，让你能随时查阅。这种机制特别适合需要频繁在多设备间流转重型媒体内容的用户。

相比仅依赖官方同步服务的方案，该插件利用条件 PUT 机制防止未见过版本的覆盖，并在冲突时保留较新版本，将旧版本另存为带时间戳的副本。它仅连接你配置的端点，无遥测数据，且凭证存储在 Obsidian 的秘密存储中，不写入配置文件，隐私性较好。此外，它支持通过命令面板手动触发同步，灵活性更高。

使用前需注意，R2 存储不保留版本历史，覆盖或删除的对象在云端不可恢复（但本地删除会进入回收站）。超过 50 MB 的文件将被跳过，且文件在传输期间需完全载入内存，超大文件可能占用较多内存。此外，Windows 和 macOS 对文件名大小写不敏感，可能导致 `A.pdf` 和 `a.pdf` 在云端被视为不同文件但在本地冲突。如果你主要同步小文本笔记，或不需要跨设备同步大媒体文件，此插件并非必需。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


