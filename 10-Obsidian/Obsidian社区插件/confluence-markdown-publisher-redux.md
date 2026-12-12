---
uid: 1796981847982000
title: "Obsidian 插件：Confluence Markdown Publisher Redux"
tags: ["第三方工具集成", "发布工具", "效率工具", "obsidian插件"]
description: "将 Obsidian 的 Markdown 笔记发布到 Confluence Data Center 和 Server。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Confluence Markdown Publisher Redux

> [!Note] 插件名片
> - 插件名称：Confluence Markdown Publisher Redux
> - 插件作者：kotborealis
> - 插件说明：将 Obsidian 的 Markdown 笔记发布到 Confluence Data Center 和 Server。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '发布工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kotborealis/confluence-markdown-publisher-redux)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?confluence-markdown-publisher-redux)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kotborealis/confluence-markdown-publisher-redux/master/README.md)



## 概述

Confluence Markdown Publisher Redux 旨在解决 Obsidian 笔记与 Confluence Data Center 或 Server 之间的同步难题。它允许用户将当前打开的 Markdown 笔记直接发布到 Confluence空间，支持创建新页面或更新通过 `confluence_url` 关联的现有页面。插件能自动处理 Obsidian 特有的 Markdown 语法，包括本地图片上传、Canvas 嵌入、复选框任务列表、代码块以及 PlantUML 图表，确保内容在 Confluence 中呈现为标准的宏和附件，而非简单的文本或链接。

典型场景包括团队文档协作与个人知识管理。例如，你可以将本地编写的技术文档发布到公司 Confluence 供团队查阅，并通过 frontmatter 中的 `notify_watchers` 字段控制是否通知关注者；或者将包含 PlantUML 架构图的设计笔记同步到 Confluence，图表会自动渲染为 Confluence 宏，保持视觉一致性。此外，更新页面时，Confluence 中已有的行内评论会被保留，避免协作过程中的信息丢失。

相比其他同步工具，该插件的特色在于对 Obsidian 本地生态的深度适配，特别是能够正确转换 Canvas 嵌入和 PlantUML 代码块，并支持多种认证方式，包括 Kerberos（自动、SSPI、缓存）、用户名密码及个人访问令牌。它通过 Obsidian SecretStorage 安全存储凭证，且仅在明确批准后下载对应版本的发布器二进制文件，校验 SHA-256 以确保完整性，适合对安全性有要求的企业环境。

使用前需注意，该插件仅支持 Obsidian 桌面版，不支持移动端，且仅适用于 Confluence Data Center 或 Server，不支持 Cloud 版本。安装发布器需联网访问 GitHub，macOS 用户可能需手动处理 Gatekeeper 对未签名二进制的拦截。如果你需要双向同步、实时协作或支持 Confluence Cloud，此插件并不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


