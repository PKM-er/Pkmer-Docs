---
uid: 1796981854054000
title: "Obsidian 插件：GSync Teams"
tags: ["文件管理", "第三方工具集成", "安全与隐私", "obsidian插件"]
description: "GSync 的附加组件：同步 Google 共享云盘中的文件夹，并管理每个同步文件夹的查看或编辑权限。需要安装 GSync 并持有付费许可证。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：GSync Teams

> [!Note] 插件名片
> - 插件名称：GSync Teams
> - 插件作者：Dmitry Goncharenko
> - 插件说明：GSync 的附加组件：同步 Google 共享云盘中的文件夹，并管理每个同步文件夹的查看或编辑权限。需要安装 GSync 并持有付费许可证。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '安全与隐私', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/dg0988/ObsidianGSyncTeams)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?gsync-teams)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/dg0988/ObsidianGSyncTeams/master/README.md)



## 概述

GSync Teams 是 GSync 的付费扩展插件，专为将文档存储在 Google 共享云盘的企业设计。它不直接处理文件同步，而是依托 GSync 实现双向同步，核心功能在于支持同步共享云盘中的特定文件夹，并允许用户在 Obsidian 内部直接管理这些文件夹的访问权限。通过该插件，团队可以查看谁拥有查看或编辑权限，并通过邮箱添加成员、调整角色（如查看者、评论者、编辑者或管理者），无需离开 Obsidian 界面即可在 Google Drive 层面强制执行这些权限设置。

典型的使用场景包括企业文档的集中管理与权限控制。例如，一家公司的市场团队可以将 Obsidian 中的“客户案例”文件夹同步到 Google 共享云盘的对应目录，确保文档归属于公司而非个人账号。同时，项目经理可以在此插件中直接查看该文件夹的访问列表，将新入职的实习生设为“查看者”，将核心成员设为“编辑者”，甚至移除离职员工的访问权限，所有操作均在 Obsidian 内完成，且权限变更会立即在 Google Drive 及其他关联应用中生效。

相比普通的同步插件，GSync Teams 的独特之处在于将“同步”与“权限管理”深度结合。它不仅解决了文档存储在个人账号下的归属权问题，还填补了 Obsidian 原生缺乏细粒度权限控制的空白。此外，该插件采用一次性买断制，无订阅费用，且激活后支持离线工作，设备最长可离线 120 天无需联网。它明确区分了不同角色在 Obsidian 中的表现：查看者仅接收更新，本地编辑不会上传；而编辑者则享受完整的双向同步体验。

使用前需注意，该插件必须搭配 GSync 1.1.0 及以上版本使用，且需要有效的付费许可证才能激活功能。它仅适用于拥有 Google Workspace 计划并使用了共享云盘的组织，个人用户若仅使用普通 Google Drive 个人文件夹则无法使用此功能。此外，每个许可证限制使用设备数量（如 3 人对应 6 台设备），若设备丢失或更换需手动释放名额。对于不需要管理多人协作权限、仅追求个人笔记同步的用户，此插件并非必要选择，基础版 GSync 已能满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


