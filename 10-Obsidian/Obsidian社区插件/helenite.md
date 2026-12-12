---
uid: 1796981854334000
title: "Obsidian 插件：Helenite"
tags: ["文件管理", "安全与隐私", "备份与恢复", "obsidian插件"]
description: "通过端到端加密，在多台设备间同步你的笔记和附件。你可以使用自己的电脑或服务器作为主机。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Helenite

> [!Note] 插件名片
> - 插件名称：Helenite
> - 插件作者：Jinho Jeong
> - 插件说明：通过端到端加密，在多台设备间同步你的笔记和附件。你可以使用自己的电脑或服务器作为主机。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '安全与隐私', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jinhojeong/helenite-plugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?helenite)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jinhojeong/helenite-plugin/master/README.md)



## 概述

Helenite 是一款为 Obsidian 提供端到端加密同步的插件，核心功能是让你使用自己的电脑或服务器作为主机，将笔记和附件安全地同步到手机等其他设备。它不依赖第三方云存储，而是通过你控制的节点进行数据交换，确保只有你拥有加密密钥，从而在跨设备协作时保护隐私。

典型场景包括在办公室电脑上编辑长文，回家后用手机查看最新进度，或者在外出时快速记录灵感并同步回主力设备。例如，你可以将电脑端 Obsidian 库与手机上的同名空库配对，扫描二维码完成身份验证后，即可实现双向实时同步，无需手动导出或上传文件。

相比 LiveSync 等同类插件，Helenite 强调独立实现且不与 LiveSync 代码库依赖，支持使用自有服务器作为中继，提供更高的数据控制权。它具备自动合并非重叠 Markdown 编辑的能力，并在发生冲突时保留双版本供用户手动选择，同时提供本地恢复副本功能，帮助在同步中断或误操作时找回数据，但需注意这些副本不能替代独立备份。

使用前需注意，Helenite 的同步服务需订阅付费计划，免费安装仅用于本地测试或试用。单个同步文件最大支持 10 MiB（需设备支持），且移动端同步仅在 Obsidian 活跃时运行，无法保证后台持续同步。此外，本地笔记在静态存储时并非由插件加密，因此需妥善保管设备本身及备份，避免密钥泄露导致数据无法恢复。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


