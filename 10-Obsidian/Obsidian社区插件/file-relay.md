---
uid: 1796981852264000
title: "Obsidian 插件：File Relay"
tags: ["文件管理", "图片与PDF", "第三方工具集成", "obsidian插件"]
description: "通过设备本地文件夹和只读 HTTPS WebDAV 解析逻辑图片链接。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：File Relay

> [!Note] 插件名片
> - 插件名称：File Relay
> - 插件作者：exchen
> - 插件说明：通过设备本地文件夹和只读 HTTPS WebDAV 解析逻辑图片链接。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '图片与PDF', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/excechen-create/file-relay)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?file-relay)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/excechen-create/file-relay/master/README.md)



## 概述

File Relay 旨在解决多设备间外部图片链接失效的痛点，核心功能是通过逻辑路径映射，让笔记中的图片引用能够自动指向本地文件夹或只读 HTTPS WebDAV 服务器。它允许你将图片保留在原始存储位置，无需复制进 Vault，同时确保在不同设备上打开笔记时，图片链接依然稳定可用。

典型场景如科研或档案管理：你在 NAS 上存有大量 Raman 光谱图，在台式机上通过 `nas://` 协议直接引用本地挂载目录，而在笔记本上则自动切换至 WebDAV 读取。当你粘贴或拖入一张未映射的外部图片时，插件会提示确认文件夹和名称，保存映射后插入逻辑链接，取消操作则保持笔记原样，避免误改。

相比同类插件，File Relay 的特色在于其“本地优先、远程兜底”的读取策略，支持 PNG、JPEG 和 WebP 格式，并通过会话缓存减少重复网络请求。它严格遵循安全规范，WebDAV 连接强制使用 HTTPS 并验证证书，拒绝重定向，且仅读取配置目录内的文件，不发送任何遥测数据，适合对隐私敏感的用户。

需要注意的是，该插件仅支持桌面端，且 WebDAV 为可选功能，若你的需求是纯本地 Vault 内图片管理或移动端同步，则无需安装。此外，批量转换和恢复笔记中的图片链接需手动确认，插件会保留最近一批的转换记录以便回滚，但不会自动处理非图片附件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


