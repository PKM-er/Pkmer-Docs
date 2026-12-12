---
uid: 1796981850386005
title: "Obsidian 插件：Dice+"
tags: ["效率工具", "图表与可视化", "社交与社区", "obsidian插件"]
description: "在笔记里玩3D物理骰子：点一下符号就能掷骰子，支持骰子网格、你的Dice+骰袋，以及共享房间。- 该插件尚未经过Obsidian官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Dice+

> [!Note] 插件名片
> - 插件名称：Dice+
> - 插件作者：MissingLinkDev
> - 插件说明：在笔记里玩3D物理骰子：点一下符号就能掷骰子，支持骰子网格、你的Dice+骰袋，以及共享房间。- 该插件尚未经过Obsidian官方人工审核。
> - 插件分类：['效率工具', '图表与可视化', '社交与社区', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/missinglinkdev/obsidian-dice-plus)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?dice-plus)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/missinglinkdev/obsidian-dice-plus/master/README.md)



## 概述

Dice+ 将你的 Obsidian 笔记变身为一个 3D 物理骰子工作台。它自动识别笔记中的骰子公式（如 `1d20+5` 或 `Stealth +7`），将其转化为可点击的“芯片”。点击后，骰子会在工作区上方以真实的 3D 物理效果滚动并落下，直观展示结果。除了基础掷骰，它还支持在侧边栏管理骰子包、调整修正值，以及通过内联代码块创建带有自定义标签的骰子按钮，让笔记中的规则描述直接变为可交互的组件。

想象一下，你在整理《龙与地下城》角色卡时，将“长sword攻击”写成 `dice: [Attack] 1d8+3`，点击即可快速测试伤害范围；或者在记录战役日志时，启用“掷骰日志”功能，所有玩家（包括你自己）的掷骰记录会自动按日期归档到指定笔记中，形成一份带时间戳、角色名和详细结果的完整战斗档案，无需手动复制粘贴。

相比其他插件，Dice+ 的核心优势在于其强大的联机能力与生态兼容性。它允许你创建或加入“房间”，与使用 Owlbear Rodeo 或 Dice+ 网页版的玩家实时共享掷骰结果，实现跨平台协作。此外，它深度兼容 Atlas VTT 和 Fantasy Statblocks 插件，能自动识别怪物属性块中的骰子，并以怪物名称进行掷骰，避免混淆。其支持的骰子公式极为丰富，涵盖保留/丢弃、爆炸骰、重掷等复杂规则，满足硬核桌游需求。

需要注意的是，Dice+ 的核心界面（骰盘和骰子包）依赖 `dice-plus.missinglinkdev.com` 的在线资源，因此必须保持网络连接才能正常使用，离线环境下功能受限。虽然笔记内容本身不会上传，但掷骰行为会连接至 Dice+ 中继服务器。如果你主要需求是离线使用、完全本地化的简单数字计算，或者不需要3D 视觉反馈和联机功能，那么更轻量级的本地脚本或简单插件可能更适合你。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


