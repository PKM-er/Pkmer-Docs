---
uid: 1796981882223002
title: "Obsidian 插件：Roll for Initiative"
tags: ["效率工具", "数据处理", "第三方工具集成", "obsidian插件"]
description: "一个行动追踪器，让你直接在笔记里用纯文本记录战斗过程。它能读取状态块，并与角色卡实时同步生命值和状态效果，支持《龙与地下城》5版（2024版）和《赛博朋克 RED》。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Roll for Initiative

> [!Note] 插件名片
> - 插件名称：Roll for Initiative
> - 插件作者：Marek Meissner
> - 插件说明：一个行动追踪器，让你直接在笔记里用纯文本记录战斗过程。它能读取状态块，并与角色卡实时同步生命值和状态效果，支持《龙与地下城》5版（2024版）和《赛博朋克 RED》。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['效率工具', '数据处理', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/majsnic/Roll-for-Initiative)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?roll-initiative)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/majsnic/Roll-for-Initiative/master/README.md)



## 概述

Roll for Initiative 是一款专为 Obsidian 设计的先攻追踪器，其核心优势在于将战斗过程完全保留为笔记中的纯文本。它支持 D&D 5e (2024) 和 Cyberpunk RED 规则，能够自动读取怪物状态块中的生命值、护甲等级和先攻值。更关键的是，它能与角色卡实时同步，将伤害、治疗、状态效果和死亡豁免直接写回玩家的角色卡，确保战斗数据与角色属性始终保持一致，无需手动记录。

在典型的跑团场景中，你可以直接在笔记里编辑战斗块，或者从侧边栏运行同一场遭遇战。例如，当面对大量哥布林时，你可以将它们合并为一行共享生命值池的“军队”，一次性对群体造成区域伤害，并直观看到存活数量的变化。此外，插件支持从 Atlas VTT 地图直接选中令牌发起战斗，当前回合的角色会在地图上获得发光标记，实现桌面地图与文字追踪器的无缝联动。

相比其他同类插件，该工具在“纯文本”与“实时同步”之间取得了极佳平衡。战斗记录既是可读的文本，便于同步和移动端查看，又具备完整的交互功能。它引入了直观的阵营颜色边框（如蓝色代表玩家，红色代表敌人），并允许玩家角色临时转为敌对阵营。对于专注法术，它提供了醒目的徽章和自动计算的法术豁免检定卡片，让 GM 能一目了然地掌握场上状态，极大降低了管理复杂战斗的认知负担。

需要注意的是，该插件高度依赖特定的生态组件。它需要配合 Fantasy Statblocks 格式的状态块以及 One DnD Character Sheet 插件使用，若你的角色卡或怪物数据格式不兼容，可能无法实现自动读取和写回。此外，虽然支持其他规则系统的预设，但其核心逻辑紧密围绕 D&D 5e 和 Cyberpunk RED 设计，对于使用其他小众规则或完全独立角色卡系统的用户，可能需要额外的配置或无法完全发挥其实时同步的优势。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


