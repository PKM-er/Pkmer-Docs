---
uid: 1796981853796000
title: "Obsidian 插件：Google Drive+"
tags: ["文件管理", "第三方工具集成", "安全与隐私", "备份与恢复", "obsidian插件"]
description: "通过你自己的 Google Drive 在多台设备间同步仓库，支持端到端加密，并兼容 rclone crypt。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Google Drive+

> [!Note] 插件名片
> - 插件名称：Google Drive+
> - 插件作者：strangeteapot
> - 插件说明：通过你自己的 Google Drive 在多台设备间同步仓库，支持端到端加密，并兼容 rclone crypt。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '安全与隐私', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/strangeteapot/gdrive-crypt)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?gdrive-crypt-red)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/strangeteapot/gdrive-crypt/master/README.md)



## 概述

Google Drive+ 是一款专为 Obsidian 设计的端到端加密同步插件，旨在解决多设备间笔记同步时的隐私安全痛点。它利用 Rclone crypt 标准，在数据上传至 Google Drive 之前于本地完成加密，确保云端仅存储无法被第三方解读的乱码数据。无论是文件名、文件夹结构还是笔记内容，均经过高强度加密处理，实现了真正的零知识存储，让你无需担心云端数据泄露风险。

典型使用场景包括跨平台日常笔记同步与紧急备份恢复。例如，你可以在电脑端编辑笔记后，通过移动端自动获取最新内容，且全程无需担心隐私暴露；当误删重要文件时，插件提供的快照功能允许你从 Google Drive 中快速恢复特定时间点的完整库状态。此外，它支持多库映射，方便用户在同一账号下隔离管理不同主题的工作库与个人库，互不干扰。

相比同类同步插件，Google Drive+ 的核心优势在于其严格的 Rclone 兼容性，避免了厂商锁定，你可以随时使用标准 rclone 命令在其他系统上访问或验证数据。插件还具备灵活的备份轮转机制，支持自动清理旧快照以节省空间，并允许通过 glob 或正则表达式自定义同步过滤规则。其设置导出功能支持生成二维码，便于在新设备或新库中快速迁移配置，且所有密钥生成与传输均限于本地设备，无中间服务器介入。

使用前需注意，该插件基于大小写不敏感系统设计，无法在同一文件夹下同时保存 `Test.md` 和 `test.md` 这类仅大小写不同的文件。此外，作者声明插件由 AI 辅助构建且未经官方人工审查，建议首次使用前务必手动备份数据。如果你需要高度依赖大小写区分文件名的工作流，或希望完全避免自行配置 Google Cloud OAuth 客户端 ID 的繁琐过程，此插件可能不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


