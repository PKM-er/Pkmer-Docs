---
uid: 1796981890283000
title: "Obsidian 插件：Today I Learnt"
tags: ["学习与教育", "日历与时间", "效率工具", "obsidian插件"]
description: "追踪你的学习会话，将学习路径记录到每日笔记中，还可以选择添加回忆问题。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Today I Learnt

> [!Note] 插件名片
> - 插件名称：Today I Learnt
> - 插件作者：Sukrita Panigrahi
> - 插件说明：追踪你的学习会话，将学习路径记录到每日笔记中，还可以选择添加回忆问题。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['学习与教育', '日历与时间', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/sukritaz/today-i-learnt-extension)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?today-i-learnt)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/sukritaz/today-i-learnt-extension/master/README.md)



## 概述

Today I Learnt 是一款专注于记录学习过程的插件，它通过显式的开始与停止指令，自动捕获你在 Obsidian 库内的活动轨迹。核心功能是将你打开、修改或创建的笔记，以及在各笔记间停留的时间，整理成可视化的路径图，并写入当天的日记中。这一过程无需手动整理，插件会自动追踪你的学习足迹，让“今天学了什么”变得清晰可查。

典型使用场景包括备考或系统学习某个技术栈。例如，当你花一小时研究 Kafka 时，插件会记录你从《Kafka》跳转到《Partitioning》再到《Consumer Groups》的路径，并生成 Mermaid 流程图展示这一过程。如果你开启了“Grill me”功能，插件还会基于你刚读过的笔记内容，自动生成几道回忆测试题，帮助你即时检验记忆效果，而不仅仅是被动阅读。

相比其他时间追踪工具，Today I Learnt 的特色在于其“路径可视化”与“离线优先”的设计。它不仅能记录时长，还能通过实线或虚线区分你是通过链接跳转还是通过搜索到达某笔记，还原真实思维流。此外，若未配置 API 密钥，插件完全在本地运行，不产生任何网络请求；即使配置了密钥，若网络失败也能降级为本地生成的简单问题，确保数据隐私与可用性。

使用前需注意，该插件仅记录 Obsidian 库内的活动，浏览器搜索或其他应用的使用情况不在追踪范围内。若使用“Grill me”功能，需自备 Anthropic API 密钥，且密钥以明文形式存储在本地配置文件中，若同步库需警惕泄露风险。此外，它不适合需要跨应用全时段监控或追求极致自动化、不希望手动点击“开始/停止”的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


