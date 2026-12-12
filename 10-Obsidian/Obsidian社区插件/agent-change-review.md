---
uid: 1796981843840000
title: "Obsidian 插件：Agent Change Review"
tags: ["编辑工具", "自动化与AI", "效率工具", "obsidian插件"]
description: "直接在笔记里就能审查智能体和其他工具对你笔记所做的修改。改动会显示为蓝色，新增内容为绿色，删除内容为红色；将鼠标悬停在某处即可查看具体变更，并选择接受或拒绝。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Agent Change Review

> [!Note] 插件名片
> - 插件名称：Agent Change Review
> - 插件作者：nkampel
> - 插件说明：直接在笔记里就能审查智能体和其他工具对你笔记所做的修改。改动会显示为蓝色，新增内容为绿色，删除内容为红色；将鼠标悬停在某处即可查看具体变更，并选择接受或拒绝。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编辑工具', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nkampel/agent-change-review)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?agent-change-review)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nkampel/agent-change-review/master/README.md)



## 概述

Agent Change Review 旨在解决外部工具修改笔记后难以追踪和审核的问题。当 AI 代理、脚本或 Git 操作在 Obsidian 外部编辑笔记时，该插件会在笔记内直接高亮显示所有变更：蓝色代表修改，绿色代表新增，红色代表删除。用户无需离开当前编辑界面，即可直观地看到每一处改动，并通过悬停查看具体差异，随后选择接受或撤销。

典型场景包括使用 Claude Code 或 Cursor 等 AI 工具批量优化 Markdown 格式，或执行 `git pull` 同步团队文档。例如，当 AI 重写了某段文字或修改了内部链接时，插件会将这些变化标记在原文中。你可以逐条审查，若对某处改写不满意，点击撤销即可恢复原状，而无需在复杂的 Git 差异对比中反复切换，从而保持写作和阅读的连贯性。

相比传统的 Git 客户端或分屏 Diff 工具，该插件的核心特色在于“就地审查”。它将变更嵌入笔记上下文，支持按句子或段落粒度进行精细控制，并特别标注链接和嵌入内容的变化。此外，它完全离线运行，不依赖任何 AI 服务或网络请求，仅通过本地快照记录基线状态，确保数据隐私与安全。

需要注意的是，该插件仅支持 Windows、macOS 和 Linux 桌面端，且高亮仅在 Live Preview 和源码模式下生效，阅读视图不支持。它不适合需要实时协同编辑或依赖云端同步的场景。若你的工作流主要依赖移动端，或笔记中大量使用复杂表格和嵌入内容（这些区域仅显示侧边色条而非内联高亮），其体验可能受限。此外，快照会占用与笔记大小相当的本地存储空间，需通过设置排除路径或限制文件大小来管理。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


