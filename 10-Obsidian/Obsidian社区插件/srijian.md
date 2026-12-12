---
uid: 1796981886355006
title: "Obsidian 插件：Srijian"
tags: ["第三方工具集成", "日历与时间", "效率工具", "obsidian插件"]
description: "在侧边栏查看 Srijian Mac 应用中的今日时间线和回顾。将回顾内容确认并写入每日笔记，搜索并向 Srijian 提问，或保存选中的内容。需要同一台 Mac 上安装 Srijian。仅限本地使用。- 此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Srijian

> [!Note] 插件名片
> - 插件名称：Srijian
> - 插件作者：ShuuiNIU
> - 插件说明：在侧边栏查看 Srijian Mac 应用中的今日时间线和回顾。将回顾内容确认并写入每日笔记，搜索并向 Srijian 提问，或保存选中的内容。需要同一台 Mac 上安装 Srijian。仅限本地使用。- 此插件未经 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '日历与时间', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/niusshui-blip/obsidian-srijian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?srijian)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/niusshui-blip/obsidian-srijian/master/README.md)



## 概述

日鉴 Srijian 插件将 Mac 端的屏幕日记应用接入 Obsidian，在侧栏提供今日时间线缩略与待确认的复盘稿。核心功能包括一键将复盘内容写入每日笔记、在 Obsidian 内搜索或询问日鉴记录，以及将当前选中的文本保存至日鉴。所有操作均基于本机运行，无需联网，也不包含任何数据统计，确保隐私安全。

典型场景如：当你结束一天的工作，在 Obsidian 侧栏看到日鉴生成的当日时间线，点击“确认，写进日记”即可将 AI 生成的复盘摘要直接存入当天的 Obsidian 笔记中；或者在撰写文档时，选中某段关键信息使用“存一下”命令，将其归档到日鉴当天的记录中，方便后续通过“搜日鉴”快速检索并回溯上下文。

相比单纯的文件同步插件，该插件深度整合了日鉴的交互逻辑，支持在 Obsidian 内直接触发日鉴的搜索与问答功能，结果可点击跳转回源记录。它严格遵循本地优先原则，通过读取本地配置文件和调用日鉴自身的只读命令实现数据交互，不经过任何第三方服务器，且插件本身开源免费，仅依赖日鉴应用的基础功能。

使用前必须确保同一台 Mac 上已安装并运行日鉴应用，且需在日鉴设置中手动开启“让 Obsidian 插件连接”权限。该插件仅限 macOS 桌面端使用，不支持 Windows 或移动端。若你不需要屏幕日记功能，或希望完全脱离第三方应用独立管理笔记，则不适合安装此插件。此外，日鉴的高级功能（如 AI 复盘、历史数据查询）需订阅付费计划，插件本身不额外收费。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


