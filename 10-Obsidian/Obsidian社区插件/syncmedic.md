---
uid: 1796981886934009
title: "Obsidian 插件：SyncMedic"
tags: ["效率工具", "数据处理", "obsidian插件"]
description: "在本地诊断同步失败。它会扫描你机器上的日志，与上游真实的问题特征进行匹配，并告诉你具体该如何修复。所有数据都不会离开你的设备。 - 此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：SyncMedic

> [!Note] 插件名片
> - 插件名称：SyncMedic
> - 插件作者：Meghan
> - 插件说明：在本地诊断同步失败。它会扫描你机器上的日志，与上游真实的问题特征进行匹配，并告诉你具体该如何修复。所有数据都不会离开你的设备。 - 此插件未经 Obsidian 官方人工审核。
> - 插件分类：['效率工具', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/meghan008288/obsidian-syncmedic)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?syncmedic)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/meghan008288/obsidian-syncmedic/master/README.md)



## 概述

SyncMedic 是一款专为 Obsidian 用户设计的本地同步故障诊断工具。它通过扫描你电脑上的同步日志，将其与 22 个源自真实上游问题的故障特征进行匹配，从而精准定位错误原因。该插件的核心价值在于将晦涩难懂的代码报错转化为具体的修复步骤，让你无需在数百个 GitHub Issue 中盲目猜测，即可快速解决 Remotely Save 或 Self-hosted LiveSync 插件的同步中断问题。

典型的使用场景是当你的笔记同步突然停止，控制台出现类似 `403 Forbidden` 或 `Failed to fetch` 的错误时。例如，若 Remotely Save 因 OneDrive 令牌过期导致连接失败，SyncMedic 会识别出这一特定签名，并直接告诉你需要重新授权；或者当 LiveSync 因服务器 CORS 配置错误无法连接时，插件会指出这是服务端问题而非本地配置错误，并链接到相关的上游 Issue 供参考。

与同类插件相比，SyncMedic 最大的特色是极致的隐私保护与报告可用性。它在本地解析日志，全程无网络请求和遥测数据，确保你的笔记内容绝不离开设备。更值得注意的是其“脱敏”机制：在生成报告前，插件会自动将 Token、密码、邮箱和本地路径替换为 `[REDACTED:xxx]`。这意味着你可以毫无顾虑地将生成的报告直接粘贴到公开的 GitHub Issue 中求助，而无需担心泄露敏感信息。

需要注意的是，SyncMedic 仅支持 Remotely Save 和 Self-hosted LiveSync 这两个插件，如果你使用的是其他同步方案（如 iCloud 或手动备份），它无法提供帮助。此外，它需要日志文件存在于 Vault 特定位置或手动粘贴控制台输出，若日志未正确生成，诊断功能将受限。它是一款“事后诊断”工具，不能实时预防同步失败，适合在故障发生后快速定位问题，而非作为日常监控使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


