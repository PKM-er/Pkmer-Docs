---
uid: 1796981852451001
title: "Obsidian 插件：Fleeting Notes Relay"
tags: ["第三方工具集成", "效率工具", "自动化与AI", "obsidian插件"]
description: "接收来自 Fleeting Notes 应用的笔记：推送笔记只到达一次，同步笔记则保持双向同步。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Fleeting Notes Relay

> [!Note] 插件名片
> - 插件名称：Fleeting Notes Relay
> - 插件作者：wasbeer
> - 插件说明：接收来自 Fleeting Notes 应用的笔记：推送笔记只到达一次，同步笔记则保持双向同步。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '效率工具', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/dewasbeer/fleeting-notes-relay)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?fleeting-notes-relay)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/dewasbeer/fleeting-notes-relay/master/README.md)



## 概述

Fleeting Notes Relay 是 Fleeting Notes 手机应用的 Obsidian 配套插件，旨在解决灵感稍纵即逝的捕捉难题。它允许用户将手机上快速记录的文本、清单、照片或语音笔记，以 Markdown 格式同步至 Obsidian 库中。所有数据在离开手机前均经过端到端加密，服务器仅作为密文中转站，确保隐私安全，同时支持桌面端与移动端的双向同步。

典型场景包括：在通勤路上听到一个想法，打开应用记录语音，回家后 Obsidian 中已自动生成包含音频附件的笔记；或者在会议中拍摄白板照片，通过插件同步到库中，方便后续整理归档。对于需要长期维护的知识库，双向同步模式尤为实用，你在 Obsidian 中修改笔记内容或重命名文件，这些变更会实时反映回手机端，反之亦然，确保两端数据始终一致。

相比其他同步工具，该插件的核心优势在于严格的隐私保护机制与灵活的文件模板配置。服务器无法读取任何笔记内容，且支持自定义 Frontmatter 模板，允许用户注入特定标签或元数据以适配现有的工作流。此外，它区分“推送”与“同步”两种模式：推送笔记仅单向传输一次，适合一次性记录；同步笔记则保持双向连接，适合需要持续编辑的长期项目。

使用前需注意，该插件必须配合 Fleeting Notes 应用使用，且需注册免费账户。免费版每周仅限从手机端发起两次同步，高频用户可能需要升级付费计划。若你的需求是纯本地离线笔记管理，或不希望依赖任何云端中转服务，此插件并不适合。此外，旧版未加密的连接密钥已失效，需重新生成，且插件不会删除已同步到 Obsidian 的笔记文件，需自行管理库内文件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


