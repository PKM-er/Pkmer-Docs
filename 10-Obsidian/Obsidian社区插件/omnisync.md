---
uid: 1796981875838001
title: "Obsidian 插件：OmniSync"
tags: ["安全与隐私", "文件管理", "效率工具", "obsidian插件"]
description: "跨设备实时同步你的 Obsidian 仓库，全程私密，并采用端到端加密（256位 AES-GCM）保护数据安全。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：OmniSync

> [!Note] 插件名片
> - 插件名称：OmniSync
> - 插件作者：abismalmx
> - 插件说明：跨设备实时同步你的 Obsidian 仓库，全程私密，并采用端到端加密（256位 AES-GCM）保护数据安全。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['安全与隐私', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/abismalmx/OmniSync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?omnisync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/abismalmx/OmniSync/master/README.md)



## 概述

OmniSync 是一款完全免费的 Obsidian 实时同步插件，旨在解决传统同步方案中高昂订阅费、依赖第三方云存储或复杂自建服务器的痛点。它采用点对点架构，笔记在离开设备前即通过 AES-256-GCM 进行端到端加密，实现跨设备的即时同步。该插件无需注册账号，不依赖中央服务器，确保你的笔记内容、标题及目录结构对网络观察者完全不可见，真正实现了零日志、零知识隐私保护。

典型使用场景包括多设备间的无缝协作与内容同步。例如，你可以在手机上输入文字，桌面端会实时显示远程光标和正在输入的内容，体验类似在线文档的即时反馈；或者当你在离线状态下编辑笔记，重新连接后，插件会通过智能三路合并引擎自动在字符级别调和差异，避免段落被覆盖或产生冲突文件副本，确保数据完整且无冗余。

相比 Obsidian Sync 或 Remotely Save 等同类插件，OmniSync 的核心优势在于其原生支持实时协作与极低的配置门槛。它深度集成 CodeMirror 6 编辑器，支持实时光标共享，而多数竞品仅支持文件轮询或防抖保存。此外，配对过程仅需扫描二维码，无需手动输入复杂的密钥或 API 令牌，且内置了针对大文件（如图片、PDF）的优化协议，能有效处理媒体附件同步，同时通过 HMAC 混淆文件路径，进一步提升了隐私安全性。

需要注意的是，OmniSync 定位为实时传输层而非永久备份方案。其异步同步机制依赖临时信箱，数据在公共中继或云函数上仅保留数天，因此不能替代 iCloud、Dropbox 或手动备份等长期存储策略。如果你需要的是“单一真实来源”的云端归档，或者希望完全离线且无网络依赖的本地同步，该插件可能不是最佳选择，建议将其作为实时协作工具，并搭配独立的备份方案使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


