---
uid: 1796981854396000
title: "Obsidian 插件：Hidamari"
tags: ["任务管理", "编辑工具", "第三方工具集成", "备份与恢复", "obsidian插件"]
description: "边打字边创建 Markdown 复选框，还可以选择通过你自己的私有 GitHub 仓库在不同设备间同步笔记。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Hidamari

> [!Note] 插件名片
> - 插件名称：Hidamari
> - 插件作者：Yukino
> - 插件说明：边打字边创建 Markdown 复选框，还可以选择通过你自己的私有 GitHub 仓库在不同设备间同步笔记。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['任务管理', '编辑工具', '第三方工具集成', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/yukinoshita52/Hidamari)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?yuki-workbench)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/yukinoshita52/Hidamari/master/README.md)



## 概述

Hidamari 旨在简化 Obsidian 中的任务创建流程，让你无需离开键盘即可将普通文本行快速转换为 Markdown 复选框。只需在新行输入 `[]` 或 `【】` 并按下空格，插件便会自动将其扩展为标准的 `- [ ] ` 格式，并将光标定位至任务文本处，极大提升了待办事项记录的效率。此外，它还支持通过你自有的私有 GitHub 仓库，在不同设备间同步 Markdown 笔记，实现数据的私有化备份与多端互通。

想象一下，在会议或灵感迸发时，你正在快速记录想法，只需敲击几个字符就能生成结构化的待办项，无需手动输入繁琐的符号。对于需要跨设备工作的用户，比如在公司电脑和家中笔记本之间切换，你可以将当天的日记或笔记同步到私有仓库，回家后打开另一台设备，只需稍作等待或手动触发同步，即可无缝继续编辑，确保工作流的连续性。

与依赖第三方云服务的同步插件不同，Hidamari 强调数据主权，所有笔记快照均存储在你个人控制的私有 GitHub 仓库中，避免了数据泄露风险。其冲突处理机制较为人性化：若两台设备同时编辑同一笔记，远程版本保留原名，本地编辑则另存为副本，防止数据覆盖丢失。此外，同步功能支持全库或特定文件夹模式，并自动跳过隐藏目录和附件，确保同步内容的精准性。

需要注意的是，同步功能依赖 GitHub 的 Device Flow 授权，每次会话需重新登录，且单次同步快照大小限制在 950KB 以内，不适合同步包含大量图片的仓库。如果你主要使用非 Markdown 格式笔记，或希望完全离线且无需多设备同步，仅使用其任务创建功能即可，无需配置复杂的 GitHub 同步流程。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


