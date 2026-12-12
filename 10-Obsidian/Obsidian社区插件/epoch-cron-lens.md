---
uid: 1796981851601002
title: "Obsidian 插件：Epoch and Cron Lens"
tags: ["日历与时间", "数据处理", "效率工具", "obsidian插件"]
description: "把 Unix 时间戳转换成人类能看懂的日期，也能反向转换；还能用大白话解释 cron 表达式，并告诉你它下次会在什么时候运行。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Epoch and Cron Lens

> [!Note] 插件名片
> - 插件名称：Epoch and Cron Lens
> - 插件作者：Wood Between Studio
> - 插件说明：把 Unix 时间戳转换成人类能看懂的日期，也能反向转换；还能用大白话解释 cron 表达式，并告诉你它下次会在什么时候运行。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['日历与时间', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/woodbetweenstudio/epoch-cron-lens)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?epoch-cron-lens)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/woodbetweenstudio/epoch-cron-lens/master/README.md)



## 概述

Epoch and Cron Lens 旨在解决在笔记中阅读 Unix 时间戳和 Cron 表达式时的认知负担。它通过自定义代码块，将枯燥的数字转化为直观的日期卡片，展示 UTC、本地时区、相对时间等多种格式；同时能将复杂的 Cron 表达式解析为通俗的英文解释，并列出接下来的具体运行时刻。核心功能完全免费且离线运行，无需注册账号，即可在笔记中直接查看转换结果。

该插件特别适合编写运维手册、事故记录或服务器文档的场景。例如，在排查线上故障时，你可以直接粘贴日志中的时间戳，插件会立即显示对应的可读日期及相对时间，帮助快速定位事件发生顺序。又如，在记录定时任务配置时，输入 Cron 表达式即可看到其执行逻辑的自然语言描述及未来几次触发时间，避免了手动计算时区差异和闰秒带来的误差。

相比同类工具，其特色在于对时区处理的严谨性。Cron 表达式的下次运行时间基于选定墙钟时间计算，能自动处理夏令时切换带来的变化；Epoch 块支持通过 `tz:` 指令指定特定显示时区。此外，它支持从秒、毫秒到纳秒的自动单位检测，并兼容 ISO 8601、RFC 2822 等多种日期格式，解析能力细致且全面。

使用前需注意，该插件主要面向技术文档场景，若仅需简单的日期转换，可能显得功能过剩。它不提供批量替换笔记中所有时间戳的免费功能，此高级特性属于可选的 Pro 付费部分。插件完全离线工作，仅在验证 Pro 许可证时向 Gumroad 发送请求，不上传任何笔记内容，适合对隐私敏感的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


