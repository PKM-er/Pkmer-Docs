---
uid: 1796981850496000
title: "Obsidian 插件：Dirty Tree Warning"
tags: ["备份与恢复", "obsidian插件"]
description: "如果仓库的 Git 工作区有未提交的更改，退出时会发出警告。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Dirty Tree Warning

> [!Note] 插件名片
> - 插件名称：Dirty Tree Warning
> - 插件作者：Top Tier Content
> - 插件说明：如果仓库的 Git 工作区有未提交的更改，退出时会发出警告。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/top-tier-content/dirty-tree-warning)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?dirty-tree-warning)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/top-tier-content/dirty-tree-warning/master/README.md)



## 概述

Dirty Tree Warning 旨在解决 Obsidian 用户在使用 Git 管理笔记时，因疏忽未提交更改而直接关闭软件的问题。它的核心功能是在你退出 Obsidian 时自动检查 Git 工作区状态。如果检测到有未提交的修改，插件会弹出一个醒目且难以忽视的大字警告“DIRTY TREE! CLEAN YOUR REPO”，提醒你在关闭前处理这些变更。若工作区干净或当前库未纳入 Git 管理，则不会有任何提示，Obsidian 正常关闭。

想象一下，你刚刚整理完大量笔记，正准备关闭电脑去休息，却忘记执行 `git commit`。此时插件会立即拦截你的退出动作并展示警告，给你几秒钟的时间意识到需要去终端提交代码。另一个场景是你不确定当前笔记是否已保存并纳入版本控制，可以通过命令面板执行“Check working tree now”，快速获知当前状态，避免意外丢失工作成果。

与那些静默记录或仅在小角落提示的插件不同，Dirty Tree Warning 选择了一种极具冲击力的视觉反馈，确保你不会错过提醒。它完全遵循你当前的 Obsidian 主题风格，且绝不强制阻止关闭，仅作为温和但强烈的提醒。此外，它提供“Preview warning”命令，让你在不关闭软件的情况下预览警告效果，方便你确认样式是否符合预期。

使用前请注意，该插件仅支持 Windows、macOS 和 Linux 桌面端，移动端不可用，且系统必须已安装 Git。它不会自动提交或修改任何文件，所有操作需你手动完成。如果你希望插件能自动处理提交，或者需要移动端支持，那么它不适合你。另外，作者明确表示不提供任何支持、更新或修复，也不接受 Issue提交，因此请将其视为一个“按原样使用”的轻量级工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


