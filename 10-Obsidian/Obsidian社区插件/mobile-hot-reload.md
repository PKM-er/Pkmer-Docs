---
uid: 1796981867921000
title: "Obsidian 插件：Mobile Hot Reload"
tags: ["移动端优化", "效率工具", "编程与脚本", "obsidian插件"]
description: "在移动端和桌面端，通过监听文件变化实现插件热重载。内置服务器和客户端，支持桌面与移动端之间的通信。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Mobile Hot Reload

> [!Note] 插件名片
> - 插件名称：Mobile Hot Reload
> - 插件作者：Justice Vellacott
> - 插件说明：在移动端和桌面端，通过监听文件变化实现插件热重载。内置服务器和客户端，支持桌面与移动端之间的通信。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['移动端优化', '效率工具', '编程与脚本', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/thejusticeman/mobile-hot-reload)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?mobile-hot-reload)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/thejusticeman/mobile-hot-reload/master/README.md)



## 概述

Mobile Hot Reload 专为解决 Obsidian 插件在移动端无法实时预览修改而设计。它通过监控本地文件变化，实现插件代码的即时热重载，并内置了服务器与客户端机制，打通了桌面开发环境与移动测试设备之间的数据通道。无论是修改了核心逻辑、界面样式还是配置数据，只要文件发生变动，插件便会自动更新，无需手动重启应用或重新加载，极大提升了调试效率。

典型场景是开发者在电脑上编写插件代码，同时连接手机进行真机测试。例如，当你调整了插件的 CSS 样式或修复了一个逻辑 Bug，保存文件后，手机端的 Obsidian 会立刻同步最新状态。另一种场景是仅使用桌面端开发时，启用独立模式即可自动检测本地插件变动，确保每次保存后的代码立即生效，无需反复切换窗口或重启程序。

相比仅支持桌面端的同类工具，Mobile Hot Reload 的核心优势在于其跨设备同步能力。它提供了三种工作模式：独立模式适合纯桌面开发，服务器模式允许电脑作为中转站，客户端模式则让手机直接拉取更新。此外，它具备智能识别功能，能自动发现包含 `.git` 目录或 `.hotreload` 标记文件的插件，并支持可选的 `data.json` 同步，确保插件设置在不同设备间保持一致，减少了手动配置插件列表的繁琐步骤。

需要注意的是，该插件主要服务于插件开发者或深度定制用户，普通用户若无自定义插件开发需求，安装此插件意义不大。使用时需确保电脑与手机处于同一局域网，且手机端需正确配置电脑的 IP 地址和端口。对于不依赖实时调试、仅使用现成插件的用户，此功能可能显得冗余，且额外的文件监控可能会轻微增加系统资源占用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


