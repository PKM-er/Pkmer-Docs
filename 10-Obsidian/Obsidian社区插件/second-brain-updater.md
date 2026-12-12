---
uid: 1796981884919000
title: "Obsidian 插件：Second Brain Updater"
tags: ["自动化与AI", "文件管理", "备份与恢复", "效率工具", "obsidian插件"]
description: "将 ChatGPT 连接到已批准的仓库文件夹，支持范围限定读取、更新预览、备份及冲突保护。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Second Brain Updater

> [!Note] 插件名片
> - 插件名称：Second Brain Updater
> - 插件作者：Alexandre Charbit
> - 插件说明：将 ChatGPT 连接到已批准的仓库文件夹，支持范围限定读取、更新预览、备份及冲突保护。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '文件管理', '备份与恢复', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/alex3l3t33/second-brain-updater-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?second-brain-updater)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/alex3l3t33/second-brain-updater-obsidian/master/README.md)



## 概述

Second Brain Updater 让 ChatGPT 能够安全地访问你本地 Obsidian 库中的指定文件夹，实现笔记的智能检索、关系分析及内容更新。它通过严格的权限控制，仅允许 AI 读取你明确批准的目录，并在执行任何修改前提供预览。核心功能在于建立一种受控的“第二大脑”连接，使 AI 助手能在保护隐私的前提下，协助你整理和分析分散在多个笔记中的知识，确保所有操作都在你设定的安全边界内完成。

想象一下，当你需要梳理某个复杂项目的进展时，可以让 ChatGPT 扫描你指定的“项目笔记”文件夹，自动提取关键决策和待办事项，并生成一份汇总报告。或者，当你发现多篇笔记中存在观点冲突时，插件可以分析这些笔记间的关联，预览出建议的修改方案，供你确认后应用。这种工作流特别适合那些希望利用 AI 进行知识整合，但又不想将全部笔记暴露给外部服务的用户。

与直接通过 API 连接不同，该插件采用本地回环桥接技术，确保数据不经过公共互联网（除非启用中继），且不支持删除笔记，从根本上降低了误删风险。其安全模型包含源哈希检查以防止覆盖较新的编辑，并在修改前自动备份原有文件。此外，它不要求用户提供 OpenAI API 密钥，也不包含任何广告、遥测或分析功能，专注于提供一个干净、安全的本地 AI 交互环境。

需要注意的是，该插件仅支持 Obsidian 桌面版，且需要保持 Obsidian 运行并连接状态。使用前需注册免费的 MyPlusApps 账户并完成配对。由于默认策略为“仅预览”，若需自动更新，需手动调整自动化策略，但建议保持谨慎。如果你希望 AI 能直接删除笔记，或需要移动端支持，此插件并不适合你的需求。此外，所有访问权限严格限制在你手动添加的文件夹根目录内，未授权的文件夹完全不可见。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


