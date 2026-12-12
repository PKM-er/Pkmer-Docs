---
uid: 1796981871912000
title: "Obsidian 插件：Note to Mail"
tags: ["第三方工具集成", "效率工具", "模板与链接处理", "obsidian插件"]
description: "一键将任意 Obsidian 笔记发送到任意邮箱，支持原生编辑、Wiki 链接以及本地发送历史记录。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Note to Mail

> [!Note] 插件名片
> - 插件名称：Note to Mail
> - 插件作者：Jiahao Li
> - 插件说明：一键将任意 Obsidian 笔记发送到任意邮箱，支持原生编辑、Wiki 链接以及本地发送历史记录。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '效率工具', '模板与链接处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/johnli0713/note-to-mail)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?note-to-mail)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/johnli0713/note-to-mail/master/README.md)



## 概述

Note to Mail 解决了在 Obsidian 中撰写内容后难以直接通过邮件分发的问题。它允许你在原生标签页中像编辑普通笔记一样使用 Markdown、双链和块引用功能，写完后只需一键即可通过你配置的 SMTP 账号，将内容发送至任意指定的收件人地址，并自动在本地保留发送记录。

典型场景包括将阅读笔记整理后发送给同事协作，或把灵感快速投递到 AI 邮箱进行处理。例如，你可以打开草稿笔记，利用 Obsidian 强大的编辑体验完善内容，设置好主题后直接发送；或者在任意已打开的笔记中直接触发发送命令，无需切换窗口或复制粘贴，极大地简化了从知识管理到外部沟通的流程。

相比其他邮件插件，其核心特色在于完全基于原生编辑体验，没有弹窗干扰，且支持对 Wiki 链接的灵活处理。你可以选择将 `[[双链]]` 转换为可点击的 Obsidian 链接、纯文本标题或保留原始语法，以适应不同收件人的阅读环境。此外，它不依赖任何第三方中转服务，直接连接你的邮箱服务器，确保了数据传输的私密性与可控性。

使用前需注意，该插件仅支持桌面端，且需要你拥有支持 SSL或 STARTTLS 的 SMTP 账号及授权码。如果你希望避免明文存储密码，可以将设置中的密码字段留空，插件会在每次发送时询问。它不适合需要移动端同步发送或依赖云端自动归档的用户，因为所有历史数据仅存储在本地 `data.json` 文件中，且发送行为完全由用户手动触发。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


