---
uid: 1796981884965000
title: "Obsidian 插件：Sediment"
tags: ["自动化与AI", "文件管理", "效率工具", "obsidian插件"]
description: "Approve Agent 以差异对比（diffs）的形式向你的仓库写入内容，支持基于哈希绑定的审查、快照以及变更时间线。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Sediment

> [!Note] 插件名片
> - 插件名称：Sediment
> - 插件作者：miyavis
> - 插件说明：Approve Agent 以差异对比（diffs）的形式向你的仓库写入内容，支持基于哈希绑定的审查、快照以及变更时间线。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['自动化与AI', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/miyavis/Sediment)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?sediment)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/miyavis/Sediment/master/README.md)



## 概述

Sediment 是一款专为 Obsidian 设计的本地 AI 写入审计插件，核心功能是解决 AI 代理直接修改笔记带来的不可控风险。它并非聊天客户端或搜索引擎，而是作为底层审计层，将代理的每次写入转化为持久的本地记录。通过哈希绑定审批、冻结预览、快照及时间戳决策，它确保每一次变更都可被审查、回滚和追溯，彻底告别了传统聊天界面中“重启即丢失差异”的困境。

典型场景如：当你让 AI 代理批量整理笔记后，担心其误删关键内容，Sediment 会在写入前冻结请求并展示前后对比，你确认无误后才允许落地，且每个已接受的变更都自动保存快照，随时可一键回滚。另一个场景是数周后回顾工作，你可以通过可搜索的变更时间线，快速筛选特定代理或路径，清晰还原“谁在何时基于什么决策修改了哪些文件”，实现完整的操作溯源。

相比 Copilot 或 MCP 桥接工具，Sediment 的特色在于其严谨的“审计闭环”。它通过 SHA-256 哈希校验防止“批准 A 却写入 B”的竞态条件，并支持 JSON/CSV 格式的审计导出。此外，它提供 15 个 MCP 工具供代理调用，涵盖上下文获取、笔记管理及变更查询，且完全本地运行，无遥测、无云端依赖，不执行任何 Shell 命令，数据安全性极高。

需要注意的是，Sediment 仅适用于依赖 AI 代理写入笔记的用户，若你主要使用手动编辑或仅进行语义搜索，该插件价值有限。它不是沙箱，无法阻止拥有直接文件系统权限的代理绕过插件直接修改文件，因此需配合安全配置使用。此外，插件默认开启专注时间追踪以支持知识分层数据，若不需要此功能需在设置中手动关闭。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


