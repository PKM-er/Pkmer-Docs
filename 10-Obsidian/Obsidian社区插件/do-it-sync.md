---
uid: 1796981850663000
title: "Obsidian 插件：do-it"
tags: ["第三方工具集成", "任务管理", "效率工具", "obsidian插件"]
description: "你的仓库和你的 do-it 笔记之间实现双向同步。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：do-it

> [!Note] 插件名片
> - 插件名称：do-it
> - 插件作者：Reinaldo Moreira da Silva
> - 插件说明：你的仓库和你的 do-it 笔记之间实现双向同步。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '任务管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/reinaldomoreira/do-it-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?do-it-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/reinaldomoreira/do-it-obsidian/master/README.md)



## 概述

do-it 插件实现了 Obsidian 库与 do-it 笔记应用之间的双向同步。在 do-it 中创建或编辑的笔记会即时显示为 Obsidian 库中的 Markdown 文件，反之亦然。这种机制允许你在两个平台间无缝切换，无需手动复制粘贴。需要注意的是，同步仅限于笔记内容，do-it 中的任务列表不会被同步到 Obsidian 中。

典型的使用场景包括跨设备工作流管理。例如，你可以在通勤路上使用手机端的 do-it 快速记录灵感，回家后通过 Obsidian 桌面端进行深度整理和链接构建。另一个场景是团队协作，当部分成员习惯使用 do-it 的移动端体验，而另一部分成员偏好 Obsidian 的本地化知识库结构时，该插件能确保双方看到的内容保持一致，减少沟通成本。

相比其他同步工具，该插件的核心特色在于其精细的同步控制与隐私保护。它不会自动同步整个库，而是要求用户明确勾选需要同步的笔记本和文件夹，并在首次同步前提供预览，避免误操作。此外，它严格限制网络请求，仅与 do-it 后端通信以处理登录和选定笔记的同步，不收集任何遥测数据，也不包含广告或支付功能，确保了数据交互的透明性。

使用前需确保拥有 do-it 账户，并通过其官方页面完成 OAuth 登录，插件本身不存储密码。对于使用较旧版本 Obsidian 的用户，登录令牌可能会存储在库内的配置文件中，若该库被共享，存在令牌泄露风险，建议升级 Obsidian 版本以利用安全的秘密存储。该插件不适合需要同步 do-it 任务列表、复杂数据库属性或希望完全离线同步的用户，因为它依赖网络连接且仅处理笔记文本。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


