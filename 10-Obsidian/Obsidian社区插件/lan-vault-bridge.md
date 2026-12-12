---
uid: 1796981860342000
title: "Obsidian 插件：LAN Vault Bridge"
tags: ["文件管理", "备份与恢复", "效率工具", "obsidian插件"]
description: "在局域网内双向同步你的仓库，支持墓碑保护与冲突解决。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：LAN Vault Bridge

> [!Note] 插件名片
> - 插件名称：LAN Vault Bridge
> - 插件作者：hardkor88
> - 插件说明：在局域网内双向同步你的仓库，支持墓碑保护与冲突解决。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '备份与恢复', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hardkor88/lan-vault-bridge)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?lan-vault-bridge)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hardkor88/lan-vault-bridge/master/README.md)



## 概述

LAN Vault Bridge 是一款基于局域网的双向同步插件，旨在解决无云环境下 Obsidian 库在桌面端与移动端之间的数据同步难题。它通过本地网络直接传输文件，不依赖任何第三方云服务或中继服务器，确保数据隐私与安全。核心功能包括文件的新增、修改和删除的双向同步，并采用墓碑机制保护删除操作，防止误删导致的数据丢失或版本混乱。

典型使用场景包括日常通勤或外出时，手机与电脑处于同一 Wi-Fi 环境下，需要快速同步最新笔记。例如，你在电脑上修改了文档，出门前点击“发送到两台设备”，手机即可并行下载更新并上传本地改动。若某文件在一端被删除而在另一端仍存在，插件会弹出预览窗口，让你选择删除、恢复或跳过，确保操作透明可控。

相比其他同步方案，该插件的特色在于零云端依赖与显式冲突审查。它利用 SHA-256 哈希精确比对内容，并在发生冲突时提供逐字差异对比和交互式处理界面，而非自动覆盖。此外，2.0 版本引入了中心设备注册表，允许桌面端主动发起同步，并实时监控已连接设备的状态，提升了多设备管理的便捷性。

使用前需注意，桌面端必须保持运行 HTTP 服务，且两端需处于同一局域网或通过 Tailscale 等 VPN 连接。该插件不适合需要跨网络远程同步、自动静默同步或依赖云备份的用户。由于所有同步操作均需手动确认或半自动处理，它更适合作为本地协作工具，而非全自动化的云端镜像方案。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


