---
uid: 1796981846707000
title: "Obsidian 插件：Chat panel toggle for Claudian"
tags: ["界面优化", "自定义命令", "效率工具", "第三方工具集成", "obsidian插件"]
description: "一条命令即可显示或隐藏 Claudian 的聊天面板，另一条命令控制浮动聊天框；浮动框不会自己冒出来。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Chat panel toggle for Claudian

> [!Note] 插件名片
> - 插件名称：Chat panel toggle for Claudian
> - 插件作者：Tristan Hoellinger
> - 插件说明：一条命令即可显示或隐藏 Claudian 的聊天面板，另一条命令控制浮动聊天框；浮动框不会自己冒出来。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['界面优化', '自定义命令', '效率工具', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hoellin/chat-panel-toggle)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?chat-panel-toggle)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hoellin/chat-panel-toggle/master/README.md)



## 概述

Chat panel toggle for Claudian 专为 Claudian 用户设计，提供两个独立命令，分别用于一键切换 Claudian 的侧边栏聊天面板或悬浮聊天框。它解决了在 Obsidian 中频繁手动折叠侧边栏或寻找悬浮窗开关的繁琐操作，让你能迅速在专注写作与查阅 AI 对话之间切换，无需在复杂的界面元素中来回寻找。

典型场景如：当你正在撰写长文，希望暂时隐藏聊天面板以扩大编辑区域，执行“Show or hide the chat panel”命令即可折叠侧边栏并将光标自动移回笔记；反之，若你希望在不占用侧边栏空间的情况下快速提问，可使用“Show or hide the floating chat box”命令，悬浮框会立即出现在主区域上方，光标自动定位至输入框，回答完毕后再次执行命令即可关闭并回到笔记。

该插件的核心特色在于对悬浮框的严格管控：悬浮框绝不会在启动、更新或手动折叠侧边栏时自动弹出，仅响应你的显式命令。此外，它具备智能的光标管理功能，能在切换视图时自动将光标移至笔记或聊天输入框，并支持跨窗口操作。插件还会自动管理 Claudian 的“Zen mode”设置，确保悬浮框只在需要时出现，避免干扰正常浏览。

需要注意的是，此插件完全依赖 Claudian 插件，若未安装或 Claudian 处于关闭状态，命令将无法执行。它不适合那些希望悬浮框随侧边栏折叠自动出现，或希望插件具备独立配置项的用户。此外，若你的聊天窗口位于侧边栏之外，悬浮框命令将无法生效，因为 Claudian 仅支持侧边栏内的聊天显示悬浮框。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


