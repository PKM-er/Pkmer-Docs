---
uid: 1796981848412000
title: "Obsidian 插件：Credential Manager"
tags: ["效率工具", "obsidian插件"]
description: "一款轻量级本地凭证管理器，支持加密、备份、回收站以及导入/导出功能。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Credential Manager

> [!Note] 插件名片
> - 插件名称：Credential Manager
> - 插件作者：Pinei
> - 插件说明：一款轻量级本地凭证管理器，支持加密、备份、回收站以及导入/导出功能。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/pinei/obsidian-credential-manager)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?credential-manager)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/pinei/obsidian-credential-manager/master/README.md)



## 概述

Credential Manager 是一款轻量级的本地凭据管理插件，旨在解决日常账号、密钥等敏感信息分散难管的问题。它采用 JSON 数据结构和三栏式界面，让你直接在 Obsidian 库中存储和组织网站账号、软件登录、API 令牌、SSH 密钥等多种类型的凭据。通过自定义分组和实时搜索功能，你可以快速定位所需信息，实现凭据与笔记的高效共存。

典型使用场景包括集中管理各类网站登录信息，或记录开发用的 API 密钥与数据库连接串。例如，你可以创建一个“工作”分组，将公司邮箱、内部系统账号和测试环境密钥归类其中；或者将个人常用的云服务凭证单独存放，配合快速搜索功能，在需要时一键复制密码或 Token，无需在多个笔记间翻找。

相比同类插件，其特色在于与 Obsidian 工作流的深度融合。除了支持本地加密存储和回收站功能外，它还能自动将凭据库同步导出为 Markdown 文件，方便只读访问或整合进笔记流程。同时，插件支持 JSON 和 Markdown 格式的导入导出，便于数据迁移或与其他工具协作。所有数据均保存在本地，不经过网络传输，确保隐私安全。

使用前需注意，自动导出的 Markdown 文件包含明文密码和密钥，未加密，请务必妥善存储，避免同步到不安全的地方。此外，该插件定位为轻量级记录工具，适合个人日常使用，若你需要企业级的专业凭据管理功能，它可能无法满足需求。如果你依赖 Git 同步库，请确保忽略加密密钥文件，以免泄露敏感信息。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


