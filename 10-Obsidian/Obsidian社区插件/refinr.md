---
uid: 1796981881181000
title: "Obsidian 插件：Refinr"
tags: ["任务管理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "通过 Refinr，将当前笔记一键转化为 Jira 或 OpenProject 中可供 Agent 处理的待办事项（包括史诗、故事和子任务）。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Refinr

> [!Note] 插件名片
> - 插件名称：Refinr
> - 插件作者：chams-bensalem
> - 插件说明：通过 Refinr，将当前笔记一键转化为 Jira 或 OpenProject 中可供 Agent 处理的待办事项（包括史诗、故事和子任务）。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['任务管理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/chams-bensalem/refinr-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?refinr)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/chams-bensalem/refinr-obsidian/master/README.md)



## 概述

Refinr 将当前 Obsidian 笔记转化为 Jira 或 OpenProject 中可供 AI 代理直接执行的待办事项列表。它通过自托管的 Refinr 服务器分析笔记内容，生成包含史诗、故事和子任务的层级结构，并在每个故事上标记“AI 就绪”或“需人工验证”的状态。最终，插件会在追踪器中创建对应问题，并将结果记录回笔记的 frontmatter 中，实现从文档到任务流的自动化衔接。

典型场景适用于将产品需求文档或技术设计笔记直接转化为开发任务。例如，当你写好一份功能规格说明后，运行分析命令，插件会将其拆解为具体的用户故事和子任务，并直接同步到 Jira。若某个故事描述模糊，系统会标记为需验证，你补充细节后可重新评估，或直接手动确认其就绪状态，无需手动在两个系统间复制粘贴。

相比单纯的任务同步工具，Refinr 的核心特色在于其“AI 就绪”判定机制。它不仅搬运文本，还通过 AI 评估任务描述的清晰度，区分哪些可以直接交给编码代理执行，哪些需要人类决策。此外，插件支持配置输出语言，并允许在笔记中直接对特定故事进行重新评估或验证，保持了工作流的闭环。所有分析逻辑均在服务器端完成，插件本身不存储敏感数据。

使用前需自行部署 Refinr 服务器（1.3.0 及以上版本），并配置好 Jira/OpenProject 及 AI 提供商账号。注意，笔记内容（含展开的嵌入）会发送至服务器并进一步传给 AI 提供商，因此涉及敏感信息的笔记需谨慎处理。该插件目前仅支持桌面端（Windows, macOS, Linux），移动端未测试。若你不需要 AI 辅助的任务拆解，或无法自托管服务器，此插件可能不适用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


