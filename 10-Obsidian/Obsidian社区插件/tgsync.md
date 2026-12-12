---
uid: 1796981888102000
title: "Obsidian 插件：tgsync"
tags: ["备份与恢复", "安全与隐私", "第三方工具集成", "obsidian插件"]
description: "通过私密的 Telegram 群组同步你的仓库，全程端到端加密。存储免费；在两台设备上编辑的笔记会自动合并。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：tgsync

> [!Note] 插件名片
> - 插件名称：tgsync
> - 插件作者：Arash Soltani Nejad
> - 插件说明：通过私密的 Telegram 群组同步你的仓库，全程端到端加密。存储免费；在两台设备上编辑的笔记会自动合并。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['备份与恢复', '安全与隐私', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/f0x1en/tgsync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?tgsync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/f0x1en/tgsync/master/README.md)



## 概述

tgsync 是一款基于 Telegram 私有群组实现的端到端加密笔记同步插件。它利用 Telegram 作为免费的存储介质，将笔记数据加密后以密文形式传输，确保 Telegram 服务器无法读取内容。核心功能在于实现多设备间的实时同步与协作，当你在手机、浏览器或 Obsidian 中编辑笔记时，变更会在几秒内同步到其他设备，且无需自建服务器。

典型场景包括跨平台写作与团队共享。例如，你可以在通勤路上用手机快速记录灵感，回家后在电脑端的 Obsidian 中继续完善，两者自动合并；或者与朋友共同维护一个知识库，通过邀请链接加入群组，各自编辑不同章节，系统会自动处理并发修改，保留双方的改动，避免内容丢失。

相比传统的网盘同步或 Git 方案，tgsync 的最大特色是“无服务器”架构与 CRDT 冲突解决机制。它不依赖第三方云存储，数据完全由 Telegram 承载但经过高强度加密；同时，基于 Loro CRDT 技术，它能智能合并文本笔记的并发编辑，而非简单覆盖。此外，它支持细粒度的权限管理（所有者、管理员、编辑者、查看者），移除成员时会自动轮换密钥，保障安全性。

需要注意的是，该插件目前处于 Alpha 阶段，建议重要数据保留本地备份。它不适合对同步速度有极高要求或网络环境极不稳定的用户，因为同步速度受限于 Telegram 的 API 限制和网络状况。此外，Telegram 用户账号的自动化操作处于服务条款的灰色地带，请保持适度的流量使用，避免频繁触发限流机制。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


