---
uid: 1796981846624000
title: "Obsidian 插件：Cedar"
tags: ["编程与脚本", "样式与美化", "编辑工具", "obsidian插件"]
description: "Cedar 策略语言和 Cedar 模式代码块的语法高亮 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Cedar

> [!Note] 插件名片
> - 插件名称：Cedar
> - 插件作者：thefellow
> - 插件说明：Cedar 策略语言和 Cedar 模式代码块的语法高亮 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编程与脚本', '样式与美化', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/thefellow/obsidian-cedar)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?cedar)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/thefellow/obsidian-cedar/master/README.md)



## 概述

Cedar 插件专为在 Obsidian 笔记中编写 Cedar 策略语言的用户提供语法高亮支持。它允许你在笔记中使用 ```cedar 和 ```cedarschema 代码块，分别用于编写访问控制策略和定义实体模式。无论是处于实时预览、源码模式还是阅读视图，插件都能确保代码结构清晰可读，并自动适配你当前主题的代码配色方案，让复杂的策略逻辑一目了然。

典型的使用场景包括记录云服务的访问控制规则或设计应用的数据模型。例如，当你需要记录一个允许特定用户查看照片的策略时，可以使用 `cedar` 代码块清晰展示 `principal`、`action` 和 `resource` 的关系；或者在定义应用实体结构时，使用 `cedarschema` 代码块来规范 `namespace` 和 `entity` 的定义。这种视觉上的区分有助于快速审查策略逻辑，避免在纯文本中迷失方向。

该插件的核心特色在于其高亮规则完全源自官方 Visual Studio Code 扩展的 TextMate 语法，且未经修改。这意味着你在 Obsidian 中看到的代码高亮效果与在 VS Code 或 JetBrains IDE 中完全一致，保证了跨工具的一致性。此外，插件采用纯 JavaScript 引擎运行，无需 WebAssembly 或网络访问，因此在桌面端和移动端都能流畅工作，且每个高亮 token 都带有特定 CSS 类，方便用户通过 CSS 片段进行个性化样式调整。

需要注意的是，该插件仅负责语法高亮，不提供代码执行、自动补全或策略验证功能。如果你需要动态测试策略或进行复杂的逻辑调试，仍需在专业的 IDE 或 Cedar 官方工具中进行。此外，虽然阅读视图支持引用块和提示框内的高亮，但在编辑器中这些嵌套代码块可能不会像普通代码块那样即时高亮。对于不需要编写 Cedar 代码，或主要依赖其他语言高亮的用户，此插件并非必需。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


