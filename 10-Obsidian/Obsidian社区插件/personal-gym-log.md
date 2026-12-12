---
uid: 1796981877281000
title: "Obsidian 插件：Personal Gym Log"
tags: ["效率工具", "移动端优化", "界面优化", "obsidian插件"]
description: "交互式健身笔记，支持选择目标肌群、折叠动作列表以及记录训练组数。在桌面端和移动端均可离线使用。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Personal Gym Log

> [!Note] 插件名片
> - 插件名称：Personal Gym Log
> - 插件作者：Andras Szucs
> - 插件说明：交互式健身笔记，支持选择目标肌群、折叠动作列表以及记录训练组数。在桌面端和移动端均可离线使用。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['效率工具', '移动端优化', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/asszucs/personal-gym-log)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?personal-gym-log)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/asszucs/personal-gym-log/master/README.md)



## 概述

Personal Gym Log 旨在解决传统 Markdown 笔记记录健身数据时交互性不足的问题，它允许用户在笔记中直接选择肌肉群、折叠训练动作，并通过按钮快速记录重量、次数和 RPE。该插件将训练数据以可读的 JSON 格式存储在笔记内部，无需外部数据库或网络请求，实现了完全离线的本地化工作流，让每一次训练记录都清晰且易于同步。

想象一下，你在健身房打开 Obsidian 的只读视图，直接点击预设的肌肉群标签开始训练。完成一组深蹲后，点击“+ Add set”添加新行，输入重量和 RPE，然后切换动作继续记录。这种即时交互避免了手动编辑代码块的繁琐，使得记录过程流畅自然，适合那些习惯在移动端或桌面端快速打卡的用户。

相比其他仅支持文本记录的插件，Personal Gym Log 提供了更丰富的结构化交互，支持公斤或磅单位切换，以及半级增量的 RPE 输入。其数据直接嵌入 Markdown 文件，意味着你可以轻松使用任何同步服务（如 iCloud或 Syncthing）在不同设备间共享记录，且数据完全由你掌控，没有隐私泄露风险。

需要注意的是，该插件目前处于 Beta 阶段，尚不支持删除或重新排序动作，也没有训练历史图表功能。此外，输入字段在失焦时才保存，关闭笔记前请确保看到“Saved”提示；避免同时在两台设备上编辑同一份训练笔记以防冲突。如果你需要复杂的统计分析或自动化的历史回顾，这款插件可能暂时无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


