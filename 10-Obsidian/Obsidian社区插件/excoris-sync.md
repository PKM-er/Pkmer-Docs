---
uid: 1796981851783000
title: "Obsidian 插件：Excoris Sync"
tags: ["第三方工具集成", "安全与隐私", "自动化与AI", "备份与恢复", "obsidian插件"]
description: "将此仓库与 excor.is 上端到端加密的 Exodus Vault 同步，让你的 AI 能够读取并添加内容。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Excoris Sync

> [!Note] 插件名片
> - 插件名称：Excoris Sync
> - 插件作者：excoris
> - 插件说明：将此仓库与 excor.is 上端到端加密的 Exodus Vault 同步，让你的 AI 能够读取并添加内容。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '安全与隐私', '自动化与AI', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/confidentialn/excoris-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?excoris-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/confidentialn/excoris-sync/master/README.md)



## 概述

Excoris Sync 将本地 Obsidian 库与 excor.is 上的端到端加密 Exodus Vault 保持同步，核心目标是让 Claude、ChatGPT 等 AI 助手能直接读取并更新你的笔记。它不仅同步 Markdown 文本，还支持图片、PDF 等附件，甚至可选同步主题和插件设置，确保多设备体验一致。所有数据在发送前于本地加密，服务器仅存储密文，兼顾了 AI 协作的便利性与隐私安全。

典型场景包括：在手机上编辑笔记后，AI 自动获取最新内容辅助写作；或让 Cursor 等编码 AI 直接访问项目文档库，实时查阅技术细节并补充新记录。此外，若误删笔记，可通过“恢复已删除笔记”命令找回一年内数据，或查看版本历史恢复特定旧版，大幅降低了数据丢失风险。

相比传统云同步，其特色在于专为 AI 协作设计，AI 通过连接器直接操作加密库，无需手动导出文件。冲突处理机制严谨，双向修改时保留两份副本而非静默覆盖，删除操作也设有保护，防止误删大量文件。此外，支持设置“私密文件夹”，指定某些目录永不离开设备，满足对敏感数据隔离的高要求。

使用前需注意，此插件依赖 excor.is 账户，且连接器链接包含密钥，务必保密。它不适合完全离线或拒绝云端服务的用户，因为同步必须联网。若需 AI 访问笔记，需确保信任该服务的安全模型，特别是 AI 调用期间密钥在内存中短暂存在的机制。对于仅需本地备份、无需 AI 介入的场景，此插件功能过剩，可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


