---
uid: 1796981853766000
title: "Obsidian 插件：Google Calendar Sidebar"
tags: ["日历与时间", "第三方工具集成", "效率工具", "obsidian插件"]
description: "使用你自己的 Google Cloud OAuth 2.0 凭据直接连接 Google 日历，查看即将发生的事件，创建和删除事件，并在休眠后自动重新连接。 - 此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Google Calendar Sidebar

> [!Note] 插件名片
> - 插件名称：Google Calendar Sidebar
> - 插件作者：Roland Matuz
> - 插件说明：使用你自己的 Google Cloud OAuth 2.0 凭据直接连接 Google 日历，查看即将发生的事件，创建和删除事件，并在休眠后自动重新连接。 - 此插件未经 Obsidian 官方人工审核。
> - 插件分类：['日历与时间', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/duck28/obsidian-google-calendar)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?google-calendar-sidebar)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/duck28/obsidian-google-calendar/master/README.md)



## 概述

Google Calendar Sidebar 让 Obsidian 直接对接 Google 日历，无需第三方服务器中转。它利用你自建的 Google Cloud OAuth 凭据，在侧边栏展示今日及未来的日程安排，并支持直接创建、删除事件。该插件通过本地回环服务器完成身份验证，所有令牌均存储在本地，确保数据隐私与安全，同时具备断线重连机制，保证连接稳定性。

适合需要高效管理日程的知识工作者。例如，你可以在撰写笔记时，通过侧边栏快速查看接下来的会议时间，避免冲突；或者在发现日程变动时，直接在 Obsidian 内新建或修改事件，无需切换浏览器标签页。此外，对于正在进行中的会议，侧边栏会显示醒目的“NOW”徽章，帮助你快速定位当前任务。

相比其他依赖云端中转的日历插件，本插件的最大特色是完全去中心化的直连模式，所有网络请求仅发生在 Obsidian 与 Google 官方接口之间，不经过任何第三方服务器，也不收集任何遥测数据。它支持多日历筛选、自动刷新以及将事件复制为 Markdown 等快捷操作，既保护隐私又提升了操作效率。

使用前需注意，你需要自行在 Google Cloud Console 创建项目并配置 OAuth 凭据，这涉及一定的技术设置步骤，不适合完全不懂代码配置的用户。此外，由于依赖本地回环服务器进行授权回调，该插件仅支持桌面端使用，移动端无法运行。如果你只需要简单的日历查看功能，且不愿处理复杂的 OAuth 配置，可能不适合安装此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


