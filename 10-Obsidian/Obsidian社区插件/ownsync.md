---
uid: 1796981876410004
title: "Obsidian 插件：Ownsync"
tags: ["安全与隐私", "备份与恢复", "第三方工具集成", "文件管理", "obsidian插件"]
description: "端到端加密，通过你自己的 Cloudflare Worker 在你自己的设备之间实现实时同步。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Ownsync

> [!Note] 插件名片
> - 插件名称：Ownsync
> - 插件作者：Mrithyunjay K
> - 插件说明：端到端加密，通过你自己的 Cloudflare Worker 在你自己的设备之间实现实时同步。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['安全与隐私', '备份与恢复', '第三方工具集成', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/humanglitch191/ownsync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ownsync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/humanglitch191/ownsync/master/README.md)



## 概述

Ownsync 旨在解决用户希望在不依赖第三方云服务的前提下，实现多设备间笔记实时同步的需求。它通过部署在你自己 Cloudflare 账户下的 Worker 作为中继，所有编辑内容在离开设备前即完成端到端加密。这意味着中继服务器仅处理乱码数据，无法读取笔记内容，密钥仅由你的设备持有，彻底消除了数据被第三方收集或泄露的风险。

典型场景如通勤途中在手机上记录灵感，回到办公室打开电脑时，这些修改已实时同步至本地笔记中。若你在地铁上离线编辑了文档，待网络恢复后，插件会自动合并更改，无需手动上传下载。这种“离线优先”的设计确保了无论网络状态如何，笔记编辑体验始终保持连贯。

相比依赖商业云服务的同步方案，Ownsync 的核心优势在于数据主权完全归属用户，且运行在 Cloudflare 免费套餐内，个人使用无需额外付费。此外，它提供了版本历史、最近删除恢复以及可选的全库加密快照功能，进一步增强了数据安全性。插件经过严格的压力测试，能够处理文件移动、离线冲突及多设备配对等复杂情况，确保同步过程的稳定性。

需要注意的是，Ownsync 目前仍处于早期阶段，开发者独自维护，可能存在未发现的边缘问题，建议使用者在尝试前务必备份现有库。该插件不适合需要多人实时协作编辑同一文档的场景，因为其他用户加入后视为同库设备，拥有完全查看和编辑权限。同时，它要求用户具备基本的 Cloudflare 账户操作能力，若你希望完全无技术门槛的“开箱即用”体验，可能需要考虑其他托管服务。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


