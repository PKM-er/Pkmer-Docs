---
uid: 1796981885105000
title: "Obsidian 插件：Send to Things"
tags: ["任务管理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "把当前笔记（或选中的内容）里未完成的待办事项发送到 Things 3，每条都会附带一个返回该笔记的链接。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Send to Things

> [!Note] 插件名片
> - 插件名称：Send to Things
> - 插件作者：Afnizar Nur Ghifari
> - 插件说明：把当前笔记（或选中的内容）里未完成的待办事项发送到 Things 3，每条都会附带一个返回该笔记的链接。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['任务管理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/afnizarnur/obsidian-send-to-things)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?send-to-things)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/afnizarnur/obsidian-send-to-things/master/README.md)



## 概述

Send to Things 是一款专为 Obsidian 用户打造的效率工具，旨在解决笔记中待办事项与专业任务管理应用之间割裂的问题。它的核心功能是将当前笔记中未完成的待办事项一键同步至 Things 3 收件箱。你只需像平时一样在 Markdown 中编写任务，点击发送图标，插件便会自动识别并传输这些内容，同时为每个任务保留指向原笔记的链接，确保任务与上下文紧密关联。

典型的使用场景包括项目规划与日常任务梳理。例如，当你在一篇会议记录笔记中列出了“分享原型给内容团队”并标注了截止日期，以及“准备工作坊”及其子任务时，发送后 Things 3 会自动生成带有对应截止日期的主任务，并将子任务转化为 Things 中的检查清单。这种工作流允许你在 Obsidian 中自由记录想法，同时在 Things 3 中享受其强大的任务管理体验，无需手动复制粘贴。

相比其他同类插件，Send to Things 的最大特色在于其极简与零配置。它不依赖网络请求、无需任何设置项，完全通过 Things 的本地 URL Scheme 工作，因此没有隐私泄露风险或服务器依赖。此外，它智能处理 Markdown 结构：自动识别 `YYYY-MM-DD` 格式作为截止日期，将缩进的子任务转换为 Things 的检查清单，并将 Wiki 链接转换为纯文本，确保传输到 Things 的内容整洁且符合其数据规范。

使用前请注意，该插件要求你的设备（macOS、iOS 或 iPadOS）上已安装 Things 3，因为它依赖本地应用进行交互。它仅发送未勾选的待办事项，已完成的项会被忽略。此外，插件不会修改你的笔记内容，但重复发送会创建重复任务，因此不适合需要频繁批量更新或双向同步状态的场景。如果你主要使用其他任务管理工具，或者不需要从 Things 跳回 Obsidian 笔记，这款插件可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


