---
uid: 1796981875937000
title: "Obsidian 插件：Oopie"
tags: ["文件管理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "将 IMAP 邮件同步到你的仓库，支持保存为 EML 文件、Markdown 侧车文件以及附件。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Oopie

> [!Note] 插件名片
> - 插件名称：Oopie
> - 插件作者：mtsz
> - 插件说明：将 IMAP 邮件同步到你的仓库，支持保存为 EML 文件、Markdown 侧车文件以及附件。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mtsz-pl/obsidian-oopie)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?oopie)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mtsz-pl/obsidian-oopie/master/README.md)



## 概述

Oopie 将 IMAP 邮箱同步至 Obsidian 库，把每封邮件保存为 EML 文件、带元数据的 Markdown 笔记及独立附件。它通过 TLS 连接服务器，仅拉取库中尚不存在的邮件，并自动移除服务器上已删除的邮件，确保本地库与邮箱状态一致。

典型场景如：将工作邮件归档为可搜索的 Markdown 笔记，方便日后检索与链接；或把带附件的邮件完整存入库中，附件与正文、原始 EML 文件按主题命名组织在同一文件夹内，便于离线查阅与版本管理。

相比同类插件，Oopie 采用「EML + Markdown + 附件」三件套结构，既保留原始邮件格式，又提供可直接编辑的笔记视图；密码存储于系统钥匙串而非明文配置，安全性较高；且仅连接用户配置的 IMAP 服务器，不向第三方传输数据。

注意：该插件仅支持桌面端，移动端无法使用；若需实时推送或双向同步（如发送、修改邮件），则不适用；此外，邮件主题作为文件名，若主题重复或含特殊字符，可能需手动调整以避免冲突。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


