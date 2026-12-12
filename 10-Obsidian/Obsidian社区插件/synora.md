---
uid: 1796981886972002
title: "Obsidian 插件：Synora"
tags: ["文件管理", "移动端优化", "安全与隐私", "备份与恢复", "obsidian插件"]
description: "支持自托管的仓库同步，覆盖桌面端和移动端，提供二维码配对、离线队列、冲突保留以及可选的端到端加密功能。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Synora

> [!Note] 插件名片
> - 插件名称：Synora
> - 插件作者：Altaf Pasha
> - 插件说明：支持自托管的仓库同步，覆盖桌面端和移动端，提供二维码配对、离线队列、冲突保留以及可选的端到端加密功能。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '移动端优化', '安全与隐私', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/altafpasha/synora)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?synora)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/altafpasha/synora/master/README.md)



## 概述

Synora 是一款自托管的 Obsidian 同步插件，旨在解决多设备间笔记同步的隐私与复杂性痛点。它允许用户在自有服务器上部署同步环境，支持 Windows、macOS、Linux、Android 及 iOS 全平台。核心功能包括通过 QR 码快速配对设备、离线队列机制、非破坏性冲突保留，以及可选的端到端加密，确保数据在传输和存储过程中的安全性。

典型场景如：在办公室使用台式机撰写长篇文档，回家后通过手机快速查看或补充笔记。Synora 支持双向增量同步，无论是 Markdown 笔记还是 PDF、图片等二进制附件，都能实时同步。若在网络不稳定时编辑，内容会进入离线队列，待网络恢复后自动上传，避免数据丢失。

相比传统自托管方案，Synora 隐藏了数据库配置、反向代理等底层复杂性，提供一键安装脚本和自适应架构选择。其特色在于引入了“量子安全”端到端加密选项，采用 ML-KEM-768 与 X25519 混合密钥交换及 AES-256-GCM 加密，确保即使服务器被入侵，笔记内容依然保密。同时，它采用非破坏性冲突处理，生成 .conflict 副本而非静默覆盖，保护用户数据完整性。

需注意，移动端受系统后台限制，Synora 侧重于前台快速同步与可靠重连，而非持续后台同步。此外，启用量子安全加密会增加计算开销，且该插件未经过 Obsidian 官方人工审查。若你依赖完全自动化的后台静默同步，或希望使用第三方托管服务而非自建服务器，则可能不适合此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


