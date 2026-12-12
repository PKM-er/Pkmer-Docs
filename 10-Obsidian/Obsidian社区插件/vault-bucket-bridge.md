---
uid: 1796981894405000
title: "Obsidian 插件：Vault S3 Bridge"
tags: ["文件管理", "第三方工具集成", "安全与隐私", "obsidian插件"]
description: "在 AWS S3 上管理附件，支持 IAM Identity Center 身份验证和私有预览。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault S3 Bridge

> [!Note] 插件名片
> - 插件名称：Vault S3 Bridge
> - 插件作者：akikinyan
> - 插件说明：在 AWS S3 上管理附件，支持 IAM Identity Center 身份验证和私有预览。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '安全与隐私', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/akikinyan/vault-s3-bridge)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vault-bucket-bridge)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/akikinyan/vault-s3-bridge/master/README.md)



## 概述

Vault S3 Bridge 旨在解决 Obsidian 本地附件与 AWS S3 存储之间的管理难题。它允许你直接通过笔记操作，将图片、PDF 及 Office 文档等附件上传至 S3，并自动替换笔记中的链接或生成 Markdown 引用。核心功能在于通过 IAM Identity Center 进行安全认证，支持私有预览与公共链接两种模式，让你无需离开 Obsidian 即可管理云端附件。

典型场景包括整理大型知识库或发布内容时，将本地大文件迁移至云端以释放磁盘空间。例如，你可以批量上传笔记中引用的图表，将其替换为 S3 链接，既保持了笔记的轻量级，又确保了资源在团队间的共享与同步。对于需要对外分享文档的用户，插件还能生成通过 CDN 访问的公共链接，方便直接嵌入网页或发送给外部读者。

相比其他仅支持基础上传的插件，Vault S3 Bridge 的特色在于对私有内容的严格保护与预览能力。它区分私有存储与公共分发，私有引用使用专用协议并在 Obsidian 内直接预览，无需额外配置即可看到图片效果。此外，它支持上传前的审查、中断恢复以及原文件归档功能，有效防止误操作，并提供了针对私有桶的安全防护机制，避免敏感内容意外公开。

使用前需注意，该插件目前处于预览阶段，设置可能变动，建议定期备份库。它仅支持 AWS S3 通用桶及 IAM Identity Center 认证，不支持 MinIO 等 S3 兼容服务或静态密钥认证。如果你不需要将附件同步到 AWS 云存储，或者希望使用其他云服务商，此插件并不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


