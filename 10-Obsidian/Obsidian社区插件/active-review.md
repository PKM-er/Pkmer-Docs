---
uid: 1796981843493000
title: "Obsidian 插件：Active Review"
tags: ["学习与教育", "效率工具", "数据处理", "obsidian插件"]
description: "把 Markdown 笔记变成互动测验，支持选择题或手动输入答案，还能根据题目数量智能评分，提供预设模板，且会话历史仅保存在本地。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Active Review

> [!Note] 插件名片
> - 插件名称：Active Review
> - 插件作者：quilldedcodez
> - 插件说明：把 Markdown 笔记变成互动测验，支持选择题或手动输入答案，还能根据题目数量智能评分，提供预设模板，且会话历史仅保存在本地。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['学习与教育', '效率工具', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/quilldedcodez/obsidian-active-review)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?active-review)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/quilldedcodez/obsidian-active-review/master/README.md)



## 概述

Active Review 将 Obsidian 库中指定文件夹下的 Markdown 笔记转化为交互式测验会话。它支持选择题和手动输入两种答题模式，并在你作答时即时进行评分。每次会话结束后，插件会自动在会话子文件夹中生成一份记录笔记，方便后续回顾。其核心机制是通过在笔记中定义随机变量和表达式，动态生成题目内容，确保每次复习时题目数据的不同，从而提升记忆效果。

典型场景包括备考复习和知识巩固。例如，你可以将物理公式笔记放入复习文件夹，插件会自动随机生成数值，让你计算动能或距离，并即时判断答案是否符合有效数字和单位要求。另一个例子是语言学习，你可以在笔记中嵌入词汇测验，通过 `active-review` 代码块在任意笔记中直接启动特定章节的测试，无需切换视图即可进行碎片化学习。

相比同类插件，Active Review 最显著的特色是“量感知”评分系统。它不仅能检查文本匹配，还能严格校验数值答案的单位、前缀和有效数字精度，甚至支持货币格式和逗号分组。此外，它允许在笔记中通过代码块嵌入测验，并支持复杂的干扰项生成逻辑，使得题目设计更加灵活和专业。所有数据均本地存储，不依赖云端，保护隐私的同时保证了离线可用性。

使用前需注意，该插件要求笔记严格遵循特定的 Markdown 格式和 HTML 注释标记，编写规则较为复杂，不适合初学者随意尝试。它主要面向需要深度记忆和精确计算的学习者，若你只需要简单的闪卡功能或偏好极简操作，可能觉得其配置门槛过高。此外，由于会话状态存储在内存中，关闭标签页或重启 Obsidian 会重置未完成的会话，需留意这一行为。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


