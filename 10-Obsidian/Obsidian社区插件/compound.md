---
uid: 1796981847905007
title: "Obsidian 插件：Compound"
tags: ["第三方工具集成", "文件管理", "社交与社区", "效率工具", "obsidian插件"]
description: "将你的 Compound 工作区以文件夹和笔记的形式保存在仓库中，支持实时页面、查看他人的光标位置以及内容共享。在 Mac 上，它可以与 Compound Mac 应用配合使用。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Compound

> [!Note] 插件名片
> - 插件名称：Compound
> - 插件作者：Doubling
> - 插件说明：将你的 Compound 工作区以文件夹和笔记的形式保存在仓库中，支持实时页面、查看他人的光标位置以及内容共享。在 Mac 上，它可以与 Compound Mac 应用配合使用。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '社交与社区', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/doubling-open-source/compound-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?compound)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/doubling-open-source/compound-obsidian/master/README.md)



## 概述

Compound 插件将 Compound 工作区映射为 Obsidian 库中的文件夹和笔记，核心在于提供“实时笔记”体验。当打开笔记时，其他协作者的修改会即时显示，包括他们的光标位置，实现多人同步编辑。此外，它提供了分享、复制链接、在浏览器中打开及查看版本历史等功能，并通过侧边栏面板展示待处理问题和实时打开的笔记状态，底部状态栏则直观显示同步或离线状态。

典型场景适用于需要高频协作的团队。例如，在撰写项目文档时，团队成员可以同时在同一篇笔记中输入，实时看到彼此的进度和光标位置，避免版本冲突；或者在移动端查看团队共享的实时页面，无需切换应用即可获取最新信息。这种无缝衔接让工作流在桌面与移动设备间保持连贯。

相比普通同步插件，Compound 的特色在于深度集成实时协作能力，而非单纯的文件同步。在 Mac 上，它通过本地套接字与 Compound Mac 应用通信，不直接发起网络请求，确保了数据交互的私密性与稳定性。而在移动端，它直接连接 Compound 服务器及 Firebase 服务，实现了跨平台的实时文本同步与在线状态感知，这种混合架构是其区别于单一云端同步工具的关键。

使用前需注意，该插件强依赖 Compound 账号，且 Mac 端必须安装并登录 Compound Mac 应用。移动端要求使用全新的、空的本地库，不能与 iCloud 或 Obsidian Sync 混用，且需由 Compound 官方开启手机权限。如果你的需求仅是个人笔记的离线备份或简单的文件同步，而不涉及多人实时共同编辑，那么此插件可能过于复杂且非必要。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


