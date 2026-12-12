---
uid: 1796981865941000
title: "Obsidian 插件：Memos Hub"
tags: ["第三方工具集成", "文件管理", "自动化与AI", "效率工具", "obsidian插件"]
description: "Memos 和你的仓库之间支持双向同步：支持多账号，每条笔记可对应一个独立文件或日记，提供三种同步操作，支持将笔记回传，AI 自动清理，标签过滤以及附件下载。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Memos Hub

> [!Note] 插件名片
> - 插件名称：Memos Hub
> - 插件作者：Jacko
> - 插件说明：Memos 和你的仓库之间支持双向同步：支持多账号，每条笔记可对应一个独立文件或日记，提供三种同步操作，支持将笔记回传，AI 自动清理，标签过滤以及附件下载。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/aijacko/memos-hub)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?memos-hub)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/aijacko/memos-hub/master/README.md)



## 概述

Memos Hub 实现了 Memos 与 Obsidian 笔记库之间的双向同步，核心功能包括将 Memos 中的笔记导入本地，或将 Obsidian 中的内容发送回 Memos。它支持多账号管理，提供“每条笔记一个文件”和“每日笔记”两种存储模式，并具备智能、增量和强制三种同步方式，方便用户灵活选择数据更新策略。

典型使用场景包括：当你使用 Memos 记录碎片化想法时，可将其同步至 Obsidian 进行系统化整理；或者在 Obsidian 中撰写完长文后，通过右键菜单一键发送选区或当前笔记至 Memos，实现多端快速分享。此外，它支持自动下载附件并嵌入本地，确保离线阅读时资源完整。

相比同类插件，Memos Hub 具备更完善的数据安全机制。它会自动备份被本地修改的文件至“冲突”文件夹，防止误覆盖；同时记录已删除笔记，避免同步时意外复活。此外，它支持可选的 AI 清理功能，可对接多种大模型接口，在同步时自动提炼摘要或添加标签，提升笔记管理效率。

使用前需注意，该插件仅支持桌面端，且需要配置 Memos 服务器的访问令牌。它不适合那些完全不需要双向同步、仅希望单向备份 Memos 数据的用户，或者对 AI 隐私有极高顾虑且无法配置本地模型的用户。若你主要依赖移动端且无固定桌面环境，此插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


