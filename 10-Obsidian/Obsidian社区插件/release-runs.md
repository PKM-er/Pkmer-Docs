---
uid: 1796981881321000
title: "Obsidian 插件：Release Runs"
tags: ["任务管理", "数据处理", "效率工具", "obsidian插件"]
description: "把 Markdown 清单变成带证据、状态汇总和对比的测试运行。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Release Runs

> [!Note] 插件名片
> - 插件名称：Release Runs
> - 插件作者：Atlas Creative
> - 插件说明：把 Markdown 清单变成带证据、状态汇总和对比的测试运行。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['任务管理', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bzucker4/release-runs)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?release-runs)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bzucker4/release-runs/master/README.md)



## 概述

Release Runs 将 Markdown 清单转化为结构化的测试运行记录，核心功能是为每次检查生成独立的证据留档、状态摘要及历史对比。它把原本散落在笔记中的待办事项，变成可追踪、可回溯的测试流程，所有运行记录均以易读的 Markdown 笔记形式保存在库中，确保数据本地化且格式统一。

典型场景适用于软件发布前的验收测试。例如，在部署新版本前，你可以基于同一份“核心功能检查清单”启动一次运行，记录各项功能的状态并附上截图或日志链接作为证据。若后续版本出现回归问题，只需对比当前运行与上一次运行的差异，即可快速定位哪些检查项的状态或证据发生了变化，无需手动翻阅旧笔记。

相比通用的待办插件，Release Runs 的特色在于其“运行”概念与对比机制。它支持通过 Obsidian 块 ID 追踪清单项，即使文字微调也能准确匹配历史数据。此外，它允许在结果编辑器中保留非结果部分的自定义笔记，且完全离线运行，不依赖服务器，仅记录用户输入的内容和链接，适合对数据隐私敏感的用户。

需要注意的是，该插件主要服务于需要留痕和对比的测试流程，不适合仅需简单勾选完成的日常待办管理。它要求用户习惯使用 Markdown 清单格式，且对比功能依赖于清单文本或块 ID 的稳定性。如果你只需要一个轻量级的任务管理器，或者不需要记录测试证据和历史版本对比，此插件可能显得过于复杂。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


