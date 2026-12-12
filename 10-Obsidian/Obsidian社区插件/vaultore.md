---
uid: 1796981894919000
title: "Obsidian 插件：VaultOre"
tags: ["编程与脚本", "自动化与AI", "第三方工具集成", "obsidian插件"]
description: "在 Markdown 笔记里直接运行 AI、TypeScript 和 Shell 工作流单元格，支持按笔记设置权限、在容器中执行代码单元格，以及定时任务（cron）调度。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：VaultOre

> [!Note] 插件名片
> - 插件名称：VaultOre
> - 插件作者：CronAI
> - 插件说明：在 Markdown 笔记里直接运行 AI、TypeScript 和 Shell 工作流单元格，支持按笔记设置权限、在容器中执行代码单元格，以及定时任务（cron）调度。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编程与脚本', '自动化与AI', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/cronai-labs/vaultore)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vaultore)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/cronai-labs/vaultore/master/README.md)



## 概述

VaultOre 允许将 TypeScript、Shell 和 AI 代码单元格直接嵌入 Markdown 笔记中，实现工作流的自动化执行。它通过容器隔离运行每个代码单元格，并将结果写回笔记下方。该插件支持基于 Cron 的定时调度，让笔记不仅是静态记录，更成为可执行的工作流载体，适用于需要重复处理数据或调用外部 API 的场景。

典型场景包括自动化数据处理与 AI 辅助写作。例如，你可以编写一个工作流，先通过 Shell 单元格清理日志文件，再调用 AI 单元格总结内容，最后将结果写入新笔记。另一个例子是利用定时调度，每天自动抓取特定网页数据并更新知识库中的统计图表，无需手动干预。

相比同类插件，VaultOre 的核心特色在于其严格的权限控制与容器化隔离。每个单元格都在独立容器中运行，默认仅允许读取笔记，写入和网络访问需显式授权。这种设计确保了即使工作流包含不可信代码，也能限制其对 Vault 的破坏范围。此外，它采用开放的 Ore 格式规范，便于与其他工具集成，且支持 OpenAI 和 Anthropic 等多种 AI 服务。

使用前需确保桌面端 Obsidian 已安装 Docker 等容器引擎，并理解代码执行的风险。仅运行你完全信任的工作流，因为拥有 `allow` 权限的单元格可直接修改文件。该插件不适合移动端用户，也不适合对安全性要求极高、无法接受任何代码执行风险的环境。若仅需简单的文本替换或无代码逻辑的笔记管理，此插件可能过于复杂。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


