---
uid: 1796981886152009
title: "Obsidian 插件：Solid Voice Memos Sync"
tags: ["第三方工具集成", "文件管理", "效率工具", "obsidian插件"]
description: "把你的 Solid Voice Memos 录音和文字稿导入仓库，变成笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Solid Voice Memos Sync

> [!Note] 插件名片
> - 插件名称：Solid Voice Memos Sync
> - 插件作者：Joel Gaff, Jr.
> - 插件说明：把你的 Solid Voice Memos 录音和文字稿导入仓库，变成笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/joelgaff/solid-voice-memos-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?solid-voice-memos-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/joelgaff/solid-voice-memos-sync/master/README.md)



## 概述

Solid Voice Memos Sync 将你在 Solid Voice Memos 中录制的语音备忘录自动同步到 Obsidian 库中，每条录音生成一篇包含标题、日期、文字转录及收听链接的笔记。插件会在 Obsidian 打开期间每隔几分钟自动检查并拉取新内容，无需手动操作，让语音记录无缝融入你的笔记体系。

典型场景包括日常灵感捕捉与会议记录。例如，你在通勤路上用手机录制了一段突发想法，打开电脑上的 Obsidian 后，该条录音的笔记已自动出现在指定文件夹中，你可以直接阅读转录文本或点击链接回听。另一种情况是记录家庭对话，将非个人思考的内容标记为“Set aside”，插件会自动为对应笔记添加标签，便于后续区分和检索。

相比其他同步工具，该插件的核心特色在于严格的“单设备同步”机制，有效防止多设备同步导致的笔记重复。它允许用户灵活选择音频下载策略：仅保留在线链接、仅下载新录音或全量下载，且关闭下载不会删除已有音频。此外，插件只更新笔记中特定的标记区块和元数据，你在笔记其他位置添加的标签、属性或手动修改的标题均会被完整保留，不会覆盖你的个性化编辑。

使用前需注意，Solid Voice Memos 本身需要订阅服务，且插件必须仅在单一设备上启用同步功能。如果你的库通过 iCloud、Syncthing 等工具在多设备间同步，请务必确保只有一台设备运行此插件的同步功能，否则会产生大量重复笔记。该插件不适合需要离线完全隔离音频文件且不想依赖云端服务的用户，也不适用于希望直接在 Obsidian 内编辑录音内容的场景，因为它主要作为单向的数据导入工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


