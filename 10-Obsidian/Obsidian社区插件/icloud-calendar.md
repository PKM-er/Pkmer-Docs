---
uid: 1796981856700000
title: "Obsidian 插件：iCloud Calendar"
tags: ["日历与时间", "第三方工具集成", "效率工具", "obsidian插件"]
description: "通过 CalDAV 以只读的月视图或日程视图展示你的 iCloud 日历。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：iCloud Calendar

> [!Note] 插件名片
> - 插件名称：iCloud Calendar
> - 插件作者：oldsagemonkey
> - 插件说明：通过 CalDAV 以只读的月视图或日程视图展示你的 iCloud 日历。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['日历与时间', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/oldsagemonkey/icloud-calendar)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?icloud-calendar)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/oldsagemonkey/icloud-calendar/master/README.md)



## 概述

iCloud Calendar 插件旨在解决 Obsidian 用户无法直接查看苹果日历的痛点，它通过 CalDAV 协议直接从 Obsidian 连接至 Apple 服务器，提供私密的 iCloud 日历只读视图。核心功能包括月视图和日程视图，支持展开重复事件，并能显示事件的详细信息、地点及链接。由于采用直连方式，数据不经过任何第三方中转服务，确保了隐私安全。

典型使用场景包括个人时间管理与工作日程同步。例如，你可以在 Obsidian 中快速浏览本周的会议安排，无需切换至手机或 Mac 的日历应用；或者在撰写笔记时，通过日程视图回顾过去某月的活动记录，方便在笔记中引用相关的时间节点。这种集成让知识管理与时间规划在同一工作区内无缝衔接。

相比其他需要复杂配置或依赖第三方服务的日历插件，该插件的最大特色在于其原生直连 Apple 服务的能力，配置简单且安全性高。它支持多日历管理，允许用户独立控制每个日历的可见性，并可根据个人习惯自定义每周起始日。此外，插件具备自动刷新功能，确保日历数据的实时性，同时利用 Obsidian 的 SecretStorage 机制安全存储凭据，仅保存密钥名称而非明文密码。

需要注意的是，该插件严格限定为只读模式，用户无法在 Obsidian 内创建、修改或删除任何日历事件，所有变更仍需通过苹果原生应用完成。因此，如果你依赖在笔记软件中直接录入新日程或调整会议时间，此插件并不适合你的需求。此外，使用前必须确保你的 Apple 账户已开启双重认证，并生成应用专用密码，否则无法建立连接。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


