---
uid: 1796981879202001
title: "Obsidian 插件：Prompt Block Copy"
tags: ["效率工具", "编辑工具", "编程与脚本", "obsidian插件"]
description: "一键复制提示词代码块。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Prompt Block Copy

> [!Note] 插件名片
> - 插件名称：Prompt Block Copy
> - 插件作者：Marian Klemm
> - 插件说明：一键复制提示词代码块。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['效率工具', '编辑工具', '编程与脚本', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/marianklemm/obsidian-prompt-block-copy)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?prompt-block-copy)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/marianklemm/obsidian-prompt-block-copy/master/README.md)



## 概述

Prompt Block Copy 旨在解决在 Obsidian 中复制提示词代码块时的繁琐操作问题。它为核心功能是为支持特定语言标识的围栏代码块添加一个专用的“Copy prompt”按钮。用户只需单击该按钮，即可将代码块内的完整内容直接复制到剪贴板，无需手动选中文字或激活编辑器。复制成功后，界面会显示“Copied ✓”的短暂确认提示，确保操作反馈清晰直观。

典型使用场景包括日常记录 AI 提示词或整理工作流模板。例如，当你编写了一个复杂的系统提示词并保存在笔记中，需要将其发送给同事或粘贴到聊天窗口时，点击新增的按钮即可瞬间完成复制。另一个场景是当你频繁在不同笔记间复用相同的 Prompt 片段时，这种一键复制方式避免了反复拖拽选区的麻烦，显著提升了知识管理的效率。

相比 Obsidian 原生的代码块复制功能，该插件的最大特色在于它不会将代码块切换至编辑模式，保持了阅读状态的连贯性。此外，它针对 `text`、`txt` 和 `prompt` 这三种语言标识进行了专门优化，用专用的“Copy prompt”按钮替换了原有的通用复制按钮，使提示词块在视觉上更具辨识度。插件还利用 Obsidian 的主题变量，确保按钮样式在深色和浅色模式下均能完美适配，融入整体界面风格。

在使用前需注意，该插件仅识别标记为 `text`、`txt` 或 `prompt` 的围栏代码块，其他语言标识的代码块不会显示此专用按钮。它完全在本地运行，不收集遥测数据、不发送数据至外部服务，也不存储复制的内容，隐私安全性高。然而，如果你主要使用其他编程语言标识（如 `python` 或 `bash`）的代码块，或者需要更复杂的代码高亮与编辑功能，此插件可能无法满足需求，因为它专注于简化纯文本提示词的复制流程。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


