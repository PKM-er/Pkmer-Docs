---
uid: 1796981878895000
title: "Obsidian 插件：PostWire Social Share"
tags: ["社交与社区", "发布工具", "第三方工具集成", "obsidian插件"]
description: "通过 PostWire 将当前笔记或选中的文本发布到你已连接的社会媒体账号上。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：PostWire Social Share

> [!Note] 插件名片
> - 插件名称：PostWire Social Share
> - 插件作者：Renzo Madueno
> - 插件说明：通过 PostWire 将当前笔记或选中的文本发布到你已连接的社会媒体账号上。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['社交与社区', '发布工具', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/perufitlife/postwire-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?postwire-social-share)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/perufitlife/postwire-obsidian/master/README.md)



## 概述

PostWire Social Share 允许你在 Obsidian 中直接发布当前笔记或选中的文本到社交媒体，无需切换应用。通过命令面板或右键菜单触发后，插件会自动生成待发布内容，自动去除 Frontmatter、嵌入块和链接括号，只保留纯文本。你可以直接在弹出的窗口中编辑内容，勾选目标社交平台，点击“立即发布”即可。发布完成后，界面会显示每个平台的发送状态及帖子链接，让你即时确认结果。

典型场景包括：当你写完一篇技术博客或学习笔记，想快速分享到 Twitter 或 LinkedIn 时，只需选中正文部分，调用分享功能，稍作调整后即可一键分发。另一个场景是整理日常碎片化想法，选中几段文字，直接推送到个人博客或社交动态，保持创作与分享的连贯性，避免复制粘贴带来的格式混乱或中断心流。

与同类插件相比，该工具的核心特色在于其内容清洗机制，能智能剥离 Obsidian 特有的语法标记，确保发布到外部平台的内容整洁可读。此外，它提供了清晰的发布反馈，逐条显示各平台的状态，解决了传统分享方式中“不知道是否成功”的痛点。需要注意的是，该插件仅支持文本发布，不支持图片或视频，因此不适合需要富媒体内容的场景。

使用前必须注册 PostWire 账户并配置 API Key，否则插件无法工作。免费计划限制单次发布至两个网络，若需同步更多平台，需升级 PostWire 付费方案。插件不进行定时发布，内容仅在点击按钮时发出。隐私方面，插件仅与 postwire.io 通信，不收集遥测数据，但 API Key 会存储在 Vault 的 data.json 中，若同步或共享 Vault，该文件也会随之传输，需注意密钥安全。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


