---
uid: 1796981846719005
title: "Obsidian 插件：ChatGPT to Canvas"
tags: ["自动化与AI", "思维导图", "第三方工具集成", "效率工具", "obsidian插件"]
description: "将 ChatGPT 对话导入 Canvas，呈现为分支对话树，完整保留提示词编辑、重新生成的回复以及聊天分支。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ChatGPT to Canvas

> [!Note] 插件名片
> - 插件名称：ChatGPT to Canvas
> - 插件作者：Siyuan Chen
> - 插件说明：将 ChatGPT 对话导入 Canvas，呈现为分支对话树，完整保留提示词编辑、重新生成的回复以及聊天分支。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['自动化与AI', '思维导图', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/chansey97/obsidian-chatgpt-to-canvas)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?chatgpt-to-canvas)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/chansey97/obsidian-chatgpt-to-canvas/master/README.md)



## 概述

ChatGPT to Canvas 将 ChatGPT 导出的对话记录转化为 Obsidian Canvas 中的分支对话树。它不仅能展示对话内容，还能完整保留提示词的编辑历史、重新生成的回复以及从不同节点分叉出的聊天分支。通过从“对话根节点”卡片开始，沿连接向下追踪，用户可以直观地看到针对同一提示词的不同回复及其后续发展，将线性的聊天记录重构为可视化的逻辑结构。

典型场景包括整理复杂的角色扮演对话或追踪多轮迭代的研究过程。例如，在探索小说剧情时，你可以看到主角在不同分支下的命运走向；在技术调试中，可以清晰对比修改提示词前后的代码生成差异。这种树状结构让原本杂乱无章的对话历史变得脉络清晰，便于回顾和复盘。

相比其他仅支持线性导入的插件，该工具的核心特色在于对“共享节点”的处理：相同的提示词和回复在原始聊天及其分支中仅显示一次，避免冗余。连接线上的标签明确区分了“编辑”、“重试”和“分支”操作，且布局遵循时间顺序，旧对话位于左侧。此外，它支持展开工具调用记录以查看隐藏的图像生成提示词，并允许将每张卡片保存为独立的 Markdown 文件，方便后续引用。

使用前需注意，该插件依赖浏览器端的 ChatGPT Exporter 脚本导出 JSON 格式的 ZIP 文件，且导入过程完全在本地运行，不收集任何遥测数据。它不适合需要实时同步 ChatGPT 动态或处理非 JSON 格式导出的需求。若需批量处理多个导出文件，需借助命令行工具，而非直接在插件界面操作。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


