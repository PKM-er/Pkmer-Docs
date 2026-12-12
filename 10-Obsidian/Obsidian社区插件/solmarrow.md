---
uid: 1796981886152011
title: "Obsidian 插件：SolMarrow"
tags: ["社交与社区", "发布工具", "文字处理", "obsidian插件"]
description: "将笔记或选中的文本发送到 SolMarrow，作为社交媒体草稿。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：SolMarrow

> [!Note] 插件名片
> - 插件名称：SolMarrow
> - 插件作者：SolMarrow
> - 插件说明：将笔记或选中的文本发送到 SolMarrow，作为社交媒体草稿。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['社交与社区', '发布工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/solmarrow/obsidian-solmarrow)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?solmarrow)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/solmarrow/obsidian-solmarrow/master/README.md)



## 概述

SolMarrow 旨在简化从 Obsidian 笔记到社交媒体内容的发布流程。它的核心功能是将当前笔记或选中的文本片段，直接作为草稿发送到 SolMarrow 平台。这一过程仅涉及数据传输至 SolMarrow 的工作区，插件本身不具备任何自动发布功能，所有后续操作如选择账号、编辑文案及设定发布时间，均需用户在 SolMarrow 界面中手动完成，从而确保内容发布的控制权始终掌握在用户手中。

典型的使用场景包括整理博客文章或长笔记时，希望将其转化为社交媒体帖子。例如，你正在撰写一篇关于技术架构的深度文章，只需选中其中的核心观点段落，执行命令即可将其作为草稿同步到 SolMarrow，随后在平台上将其分发至 Twitter 或 LinkedIn。另一种情况是，当你完成一篇完整的日记或随笔后，可以直接将整篇笔记发送，省去手动复制粘贴的繁琐步骤，实现内容的高效复用。

相比其他单纯的文本同步工具，SolMarrow 的最大特色在于其“仅草稿”的安全机制和极简的网络交互。它只与 SolMarrow 官方 API 通信，不包含任何遥测数据、广告追踪或自动更新功能，隐私保护较为彻底。此外，插件支持灵活的内容选择机制，既允许发送整篇笔记（自动过滤掉 Front Matter 属性），也支持仅发送高亮的选中文本，这种细粒度的控制方式使其比只能整篇同步的工具更具灵活性。

在使用前需注意，API 密钥会以明文形式存储在本地 Obsidian 的插件配置文件中，因此建议为专门的工作区创建密钥，并在停止使用时及时在 SolMarrow 后台删除该密钥。此插件不适合那些期望一键自动发布、无需人工二次编辑，或者对本地文件明文存储敏感信息有极高安全顾虑的用户。如果你需要的是完全离线的内容管理，或者希望避免任何云端 API 交互，那么 SolMarrow 可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


