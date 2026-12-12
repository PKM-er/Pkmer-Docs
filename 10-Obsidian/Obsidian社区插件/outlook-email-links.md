---
uid: 1796981876349009
title: "Obsidian 插件：Outlook Email Links"
tags: ["第三方工具集成", "模板与链接处理", "效率工具", "obsidian插件"]
description: "从网页版 Outlook 或 Outlook 应用里，把邮件直接拖进笔记，就能插入一个链接，点击即可在 Outlook 中打开。无需登录。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Outlook Email Links

> [!Note] 插件名片
> - 插件名称：Outlook Email Links
> - 插件作者：A B
> - 插件说明：从网页版 Outlook 或 Outlook 应用里，把邮件直接拖进笔记，就能插入一个链接，点击即可在 Outlook 中打开。无需登录。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/au2mater/obsidian-outlook-email-links)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?outlook-email-links)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/au2mater/obsidian-outlook-email-links/master/README.md)



## 概述

Outlook Email Links 允许用户直接从 Outlook 网页版或应用中将邮件拖拽到 Obsidian 笔记中，自动生成可点击的 Markdown 链接。该插件的核心价值在于实现邮件与笔记间的无缝连接，无需登录账户或进行任何网络请求，仅通过解析拖拽数据中的邮件主题和 ID 即可生成链接，点击后直接在 Outlook 中打开对应邮件或文件夹。

典型场景如记录会议决议时，可将 Outlook 中的“Q3 预算讨论”邮件直接拖入笔记，生成带有邮件标题的链接，方便日后快速回溯原始沟通内容。若需引用整个项目文件夹，也可拖拽文件夹图标生成目录链接。这种操作比手动复制 URL 更高效，且支持一次拖入多封邮件，每封邮件会自动分行显示，保持笔记整洁。

相比同类插件，其最大特色是“零网络、零登录”机制，插件本身不接触微软服务器，也不复制邮件正文，仅处理链接元数据，极大提升了隐私安全性。此外，它利用 Exchange 不可变 ID 特性，确保即使邮件在邮箱内移动文件夹，链接依然有效。在 Windows 系统上，若安装了 Edge 的 Outlook PWA，插件还能将链接直接唤起独立应用窗口，而非仅停留在浏览器标签页。

使用前需注意，该插件仅支持通过 Edge 安装的 Outlook 应用，Chrome 安装版无法被识别；且链接仅对登录了特定邮箱的用户有效，多账户环境下可能无法正确打开。它不适合需要分享邮件内容给未登录 Outlook 协作者的场景，也不支持经典版 Outlook 桌面应用，后者拖拽的是文件而非链接。若你依赖共享邮箱文件夹链接或跨邮箱归档，该插件可能存在兼容性限制。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


