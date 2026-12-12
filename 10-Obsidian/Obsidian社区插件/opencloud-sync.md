---
uid: 1796981876102004
title: "Obsidian 插件：OpenCloud Sync"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "效率工具", "obsidian插件"]
description: "利用文件夹 ETag、文件规则以及仅上传图片，通过 OpenCloud 高效同步笔记。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：OpenCloud Sync

> [!Note] 插件名片
> - 插件名称：OpenCloud Sync
> - 插件作者：ismola
> - 插件说明：利用文件夹 ETag、文件规则以及仅上传图片，通过 OpenCloud 高效同步笔记。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ismola/obsidian-opencloud-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?opencloud-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ismola/obsidian-opencloud-sync/master/README.md)



## 概述

OpenCloud Sync 专为拥有自建 OpenCloud 服务器的用户设计，旨在实现 Obsidian 笔记的高效双向同步。它利用文件夹 ETag 技术，仅需一次元数据请求即可确认远程目录状态，大幅减少网络开销。插件支持桌面与移动端，无需额外部署伴随服务器，即可自动检测本地编辑并上传，同时检查远程变更，确保数据在两端保持最新。

典型场景包括日常笔记的自动备份与多设备访问。例如，你在手机上修改了某篇笔记，插件会在短暂延迟后自动上传；当你回到电脑端打开 Obsidian 时，它会立即拉取最新内容。对于图片文件，插件默认仅上传本地嵌入的图片，而不会下载 NAS 上已有的大量图片，从而节省带宽和存储空间，适合图片资源主要存放在服务器端的用户。

相比其他同步插件，其特色在于精细的文件规则控制。你可以按扩展名或正则表达式设置“双向”、“仅上传”、“仅下载”或“排除”策略，且规则按顺序匹配，首个匹配项生效。此外，插件在文件资源管理器中提供状态图标，直观显示同步进度或冲突状态。它还将凭据存储在 Obsidian 钥匙串中，而非明文配置，提升了安全性。

使用前需注意，服务器必须支持文件夹 ETag 传播、条件更新及带覆盖选项的 MOVE 操作。建议首次连接时使用专用远程文件夹和副本库进行测试。此插件不适合需要同步非笔记类二进制文件（如大型视频）或依赖第三方云服务的用户。若遇到冲突，需手动选择保留本地或远程版本，插件不会静默覆盖数据。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


