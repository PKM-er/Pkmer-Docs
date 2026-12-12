---
uid: 1796981865941000
title: "Obsidian 插件：Memos Notes Sync"
tags: ["第三方工具集成", "文件管理", "备份与恢复", "obsidian插件"]
description: "将自托管的 Memos 与 Obsidian 同步：支持推送本地附件、非破坏性的标记块更新、按文件或选区同步，以及带 URL 回退机制的 API 自动适配。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Memos Notes Sync

> [!Note] 插件名片
> - 插件名称：Memos Notes Sync
> - 插件作者：stack-brain
> - 插件说明：将自托管的 Memos 与 Obsidian 同步：支持推送本地附件、非破坏性的标记块更新、按文件或选区同步，以及带 URL 回退机制的 API 自动适配。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/stack-brain/obsidian-memos-notes-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?memos-notes-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/stack-brain/obsidian-memos-notes-sync/master/README.md)



## 概述

Memos Notes Sync 专为自托管 Memos 用户设计，核心功能是将远程笔记同步为 Obsidian 中的每日笔记，并支持将本地笔记推回 Memos。插件采用非破坏性同步机制，仅更新由特定标记包裹的内容块，确保你在笔记中手动添加的注释或修改永远不会被覆盖。它支持双向同步，既能拉取远程数据，也能推送本地内容，且能自动处理附件的下载与上传，保持本地与远程文件映射的稳定，避免重复上传。

典型使用场景包括个人知识管理与工作记录分离。例如，你可以配置两个独立账户，分别对应个人和工作 Memos 服务器，插件会根据笔记所在的文件夹自动路由到正确的账户，无需手动切换。另一个场景是离线编辑后同步，你在本地修改了某天的笔记，选中特定段落执行“推送选区”命令，插件会将这部分内容作为新条目或更新现有条目发送回服务器，同时自动处理图片附件的上传，确保云端数据完整。

相比同类插件，其最大特色在于对多账户和不同 API 版本的精细控制。它支持在同一安装中管理多个 Memos 实例，并允许为每个账户单独选择适配 Memos 26.x 或旧版 0.x 的 API 接口，解决了版本兼容性问题。此外，插件具备主备 URL 自动切换功能，当公网地址不可达时自动回退到局域网地址，提升了连接稳定性。同步过程具备智能去重能力，已存在的条目会被原地更新而非重复创建，且对代码块和空行格式保持友好，确保 Markdown 结构不被破坏。

使用前需注意，该插件仅适用于自托管的 Memos 服务，不支持 Memos 官方云服务。若你的笔记结构复杂，包含大量非同步标记内的内容，需确保标记配置正确，否则可能影响同步范围。它不适合需要实时双向协作或复杂版本控制的用户，因为同步是基于文件粒度的批量操作，而非行级合并。对于仅使用 Memos 官方托管服务或需要与其他笔记软件进行细粒度双向同步的场景，此插件并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


