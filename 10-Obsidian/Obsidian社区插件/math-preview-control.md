---
uid: 1796981864958000
title: "Obsidian 插件：Math Preview Control"
tags: ["编辑工具", "界面优化", "学术与科研", "obsidian插件"]
description: "在实时预览中，通过 4 种模式、智能数学守卫（Smart Math Guard）以及针对笔记/文件夹/标签的规则，轻松控制美元符号分隔的 LaTeX/MathJax 预览——全程无需修改笔记内容。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Math Preview Control

> [!Note] 插件名片
> - 插件名称：Math Preview Control
> - 插件作者：meowbutlerdev
> - 插件说明：在实时预览中，通过 4 种模式、智能数学守卫（Smart Math Guard）以及针对笔记/文件夹/标签的规则，轻松控制美元符号分隔的 LaTeX/MathJax 预览——全程无需修改笔记内容。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编辑工具', '界面优化', '学术与科研', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/meowbutlerdev/math-preview-control)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?math-preview-control)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/meowbutlerdev/math-preview-control/master/README.md)



## 概述

Math Preview Control 专为解决 Obsidian 实时预览模式下，未转义的美元符号（如 `$HOME`、`$19`）被误判为 LaTeX 公式，导致表格断裂或列表合并的问题。该插件允许你在不修改笔记内容的前提下，通过四种模式（全开、全关、仅表格、仅行内）灵活控制公式渲染。其核心的“智能数学守卫”功能能自动识别并跳过非数学的美元符号模式，确保正常文本布局稳定，同时保留有效 LaTeX 公式的渲染能力。

典型使用场景包括处理包含大量代码变量或价格信息的笔记。例如，在编写 Shell 脚本文档时，`$HOME` 等变量不再触发公式解析，避免了行高异常；在整理财务记录时，`$19/mo` 等价格显示保持原样，无需手动添加反斜杠转义。此外，即使关闭了数学预览，你仍可通过鼠标悬停或光标定位，在浮动弹窗中临时查看特定 LaTeX 表达式的渲染效果，兼顾了阅读体验与公式检查需求。

相比其他同类插件，Math Preview Control 的特色在于其精细的规则继承链与零修改原则。它支持基于文件夹、Glob 路径模式及标签的多层级规则配置，并允许通过状态栏快速切换或进行会话级临时覆盖，所有设置均独立存储，绝不自动改动笔记源码或 Frontmatter。此外，它还提供了“安全复制”功能，可将选区中的非数学美元符号自动转义后复制到 GitHub或 Notion 等平台，确保外部分享时的格式正确性。

使用前需注意，该插件仅影响实时预览模式，阅读视图和源码模式不受控制，且需要用户理解其规则优先级逻辑。它不适合那些希望完全自动化处理所有美元符号、或需要在阅读视图中也禁用公式渲染的用户。如果你主要依赖阅读视图进行最终审阅，或笔记中极少出现非数学用途的美元符号，该插件带来的复杂度可能大于其收益。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


