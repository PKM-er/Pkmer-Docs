---
uid: 1796981851408004
title: "Obsidian 插件：Email Viewer"
tags: ["文件管理", "多媒体", "安全与隐私", "obsidian插件"]
description: "直接在仓库里查看 .eml、.emlx、.mbox 以及 Outlook 的 .msg 邮件文件，支持附件、内嵌图片，并具备远程内容拦截功能。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Email Viewer

> [!Note] 插件名片
> - 插件名称：Email Viewer
> - 插件作者：magical-obama
> - 插件说明：直接在仓库里查看 .eml、.emlx、.mbox 以及 Outlook 的 .msg 邮件文件，支持附件、内嵌图片，并具备远程内容拦截功能。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '多媒体', '安全与隐私', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/maximilian-schwaerzler/obsidian-email-viewer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?email-viewer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/maximilian-schwaerzler/obsidian-email-viewer/master/README.md)



## 概述

Email Viewer 让 Obsidian 用户像阅读 Markdown 笔记一样直接打开邮件文件，支持 .eml、.emlx、.mbox 和 Outlook .msg 四种格式。它不仅能完整展示发件人、收件人、日期等头部信息，还能在沙盒环境中安全渲染 HTML 邮件，自动剥离脚本、事件处理器及潜在的安全风险，确保阅读过程既直观又安全。

典型场景包括整理 Gmail 导出的 .mbox 归档或处理 Apple Mail 的 .emlx 备份。例如，当你需要查阅多年前保存的复杂 HTML 邮件时，插件会清晰呈现正文与内嵌图片，同时默认屏蔽远程追踪像素和外部 CSS，防止隐私泄露。对于包含附件的邮件，你可以直接预览、保存至库或下载，甚至将转发链中的 .eml 附件再次在查看器中打开，实现无缝追溯。

相比其他仅能显示纯文本的工具，该插件的特色在于强大的隐私保护与笔记集成能力。它默认阻断远程内容加载，仅在用户明确允许时才显示，彻底杜绝了追踪风险。此外，你可以一键将邮件转换为带有元数据属性的 Markdown 笔记，或通过嵌入卡片在笔记中直接预览邮件摘要，点击即可跳转原文，极大提升了知识管理的效率。

需要注意的是，该插件主要面向静态邮件文件的阅读与归档，不具备收发邮件或连接邮箱服务器的功能，因此不适合替代日常邮件客户端。若你频繁处理大量实时邮件，或需要复杂的邮件规则管理，此插件可能无法满足需求。但对于希望将历史邮件纳入个人知识库、注重隐私安全且偏好本地化操作的用户而言，它是一个轻量且高效的补充工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


