---
uid: 1796981874991000
title: "Obsidian 插件：Notification History"
tags: ["导航与状态栏", "效率工具", "界面优化", "obsidian插件"]
description: "保留 Obsidian 及插件的所有弹窗通知，让你也能读到那些一闪而过的消息。状态栏、侧边栏和命令面板中均有铃铛图标。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Notification History

> [!Note] 插件名片
> - 插件名称：Notification History
> - 插件作者：prometheus-maker
> - 插件说明：保留 Obsidian 及插件的所有弹窗通知，让你也能读到那些一闪而过的消息。状态栏、侧边栏和命令面板中均有铃铛图标。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['导航与状态栏', '效率工具', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/prometheus-maker/notice-history)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?notice-history)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/prometheus-maker/notice-history/master/README.md)



## 概述

Notification History 旨在解决 Obsidian 弹窗通知转瞬即逝、无处可查的痛点。它自动捕获并保存来自 Obsidian 核心及所有插件的每一次弹窗提示，包括错误报告、同步完成或索引耗时等关键信息。无论当时是否正在注视屏幕，这些记录都会被完整留存，确保你不会因稍作离开而遗漏重要的系统反馈或插件状态更新。

想象一下，当你正在专注写作，后台的文件同步或插件报错弹出了提示，但几秒后便消失不见。此时，你只需点击状态栏或侧边栏的铃铛图标，即可打开历史列表，按时间倒序查看所有过往通知。列表中不仅显示具体内容，还标注了发生时间，若相同消息在十秒内重复出现，会自动合并计数（如 ×2），帮助你快速识别高频事件。

相比其他仅记录日志的工具，该插件提供了直观的可视化界面，支持通过搜索框过滤特定通知，并具备单条复制、一键复制全部及清空历史功能。状态栏的铃铛还会实时显示自上次查看以来新增的通知数量，让你对系统动态一目了然。此外，所有数据仅存储在本地 Vault 的 `.obsidian` 文件夹中，完全离线运行，不涉及任何云端传输，隐私安全有保障。

需要注意的是，该插件从加载时刻开始记录，因此 Obsidian 启动初期、社区插件加载前产生的最早几条通知无法被捕获。它仅记录通知中的文本内容，无法保存通知内的按钮交互状态。目前主要适配桌面端（Linux 已测试），移动端功能尚未完善。如果你主要依赖移动端查看通知，或需要记录启动前的系统级日志，此插件可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


