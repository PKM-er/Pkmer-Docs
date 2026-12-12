---
uid: 1796981847249003
title: "Obsidian 插件：Cloud Vault Sync"
tags: ["备份与恢复", "第三方工具集成", "安全与隐私", "文件管理", "obsidian插件"]
description: "通过 Google Drive 和百度网盘 API，在桌面端和移动端之间同步你的仓库，支持端到端加密、三路智能合并、选择性同步以及版本历史。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Cloud Vault Sync

> [!Note] 插件名片
> - 插件名称：Cloud Vault Sync
> - 插件作者：fancykaras
> - 插件说明：通过 Google Drive 和百度网盘 API，在桌面端和移动端之间同步你的仓库，支持端到端加密、三路智能合并、选择性同步以及版本历史。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['备份与恢复', '第三方工具集成', '安全与隐私', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/fancykaras/cloud-vault-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?cloud-vault-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/fancykaras/cloud-vault-sync/master/README.md)



## 概述

Cloud Vault Sync 专为解决 Obsidian 桌面与移动端数据隔离痛点而设计，通过原生调用 Google Drive 和百度网盘官方 API，实现跨平台的双向增量同步。它支持端到端加密，确保笔记在云端仅以密文形式存储，同时具备三路智能合并能力，能精准处理多端并发编辑时的文件新增、修改与删除，保障数据一致性。

典型使用场景包括日常移动办公与多设备协作。例如，你在电脑端撰写长篇笔记，随后在地铁上用手机 Obsidian 补充不同段落的想法，同步后插件会自动融合双方修改，无需手动合并。若你主要依赖国内网络，该插件对百度网盘开放平台接口的深度适配，能确保大文件分片上传与秒传检测的稳定运行，避免传统同步方案常见的连接中断或数据丢失。

相比仅依赖 WebDAV 或单一云盘的同类插件，其核心优势在于对国内网盘原生 API 的完整实现及严格的隐私保护机制。它支持选择性同步，允许用户通过正则表达式或文件类型过滤特定文件夹，并自动隔离各端的本地工作区配置。此外，内置的云端版本历史功能会在文件被覆盖前自动归档快照，提供在线预览与一键恢复能力，有效防止误操作导致的数据永久丢失。

使用前需注意，该插件要求用户自行申请云盘开放平台密钥，初始配置门槛较高，不适合追求“零配置”开箱即用的用户。若你的笔记包含大量非文本附件且对同步实时性要求极高，或仅使用单一设备，则无需此插件。另外，使用百度网盘时强烈建议开启端到端加密，以规避内容审查风险并保护隐私。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


