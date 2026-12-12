---
uid: 1796981850276001
title: "Obsidian 插件：Device File Lock"
tags: ["文件管理", "安全与隐私", "移动端优化", "obsidian插件"]
description: "用锁图标锁定此设备上的特定文件，并阻止其被打开。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Device File Lock

> [!Note] 插件名片
> - 插件名称：Device File Lock
> - 插件作者：jpconsuegra
> - 插件说明：用锁图标锁定此设备上的特定文件，并阻止其被打开。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '安全与隐私', '移动端优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jpconsuegra/obsidian-device-file-lock)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?device-file-lock)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jpconsuegra/obsidian-device-file-lock/master/README.md)



## 概述

Device File Lock 允许你在特定设备上锁定文件，防止其被意外打开。它通过本地存储锁定状态，在文件资源管理器中显示锁形图标并淡化文件，同时从快速切换器中隐藏这些文件。当尝试通过点击或内部链接打开被锁定的文件时，插件会立即拦截加载过程，确保文件在当前设备上保持不可访问状态，而其他设备不受影响。

典型场景适用于跨设备同步笔记库的情况。例如，你在平板上用触控笔绘制复杂的 Excalidraw 画布，若同步到桌面电脑后误点打开，可能导致画布渲染错误或损坏。使用此插件，你可以在电脑上锁定该文件，防止误操作，同时在平板上保持正常编辑。另一个例子是保护某些敏感或正在调试中的笔记，仅在特定工作设备上允许查看。

该插件的核心特色是“按设备隔离”的锁定机制。锁定状态仅保存在当前设备的本地存储中，即使同步了 `.obsidian` 文件夹，其他设备上的文件状态也不会改变。这意味着你可以灵活地在不同设备间设置不同的访问权限，无需密码管理。此外，它支持自动跟踪文件重命名或移动，确保锁定状态始终跟随文件路径更新，避免了传统锁定插件可能出现的失效问题。

使用前需注意，该锁定仅对当前设备生效，无法阻止其他设备访问文件。它不适合需要全局密码保护或防止文件被删除的需求，因为插件仅拦截打开操作，不提供加密或权限控制。如果你希望所有设备统一锁定或需要更强的安全防护，此插件可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


