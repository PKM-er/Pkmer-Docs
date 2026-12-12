---
uid: 1796981856812000
title: "Obsidian 插件：ideamap sync"
tags: ["思维导图", "第三方工具集成", "图谱", "obsidian插件"]
description: "把你仓库里的笔记名、标签和链接导入到 ideamap 账号里。笔记内容会留在你的设备上。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ideamap sync

> [!Note] 插件名片
> - 插件名称：ideamap sync
> - 插件作者：Timothy
> - 插件说明：把你仓库里的笔记名、标签和链接导入到 ideamap 账号里。笔记内容会留在你的设备上。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['思维导图', '第三方工具集成', '图谱', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tooonnnnyyy/ideamap-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ideamap-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tooonnnnyyy/ideamap-obsidian/master/README.md)



## 概述

ideamap sync 将 Obsidian 库中的笔记名称、标签及链接结构同步至 ideamap 平台，核心功能是在本地保留笔记内容的同时，把库的元数据上传以构建远程知识图谱。它不传输正文，仅同步路径、标签、嵌入数量及笔记间的连接关系，帮助你在云端直观查看整个库的结构脉络，而无需担心敏感正文泄露。

典型场景包括：当你需要向团队成员展示项目知识体系时，同步后可在 ideamap 上直接分享库的结构视图，对方无需安装 Obsidian 即可浏览笔记间的关联；或者当你想从 Web 端快速回顾某个主题下的笔记分布时，通过 ideamap 的图谱界面点击节点，可直接唤起本地 Obsidian 打开对应文件，实现跨端无缝衔接。

相比同类插件，其最大特色是严格的隐私边界：仅发送结构数据，绝不上传笔记正文或附件，且无广告、无遥测、无付费功能。此外，它支持双向触发，既可在 Obsidian 内主动同步，也可在 ideamap 网页端点击“Sync now”反向触发本地同步，这种灵活性在同类工具中较为少见。

使用前需注意，同步会覆盖上一次数据，且笔记名、文件夹名和标签本身可能包含敏感信息，上传前请自行审查。该插件不适合需要云端协作编辑正文、或希望完全离线使用且不愿注册任何外部账号的用户。另外，API 令牌存储在本地插件数据文件中，若备份库请确保该文件不被公开，以防令牌泄露。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


