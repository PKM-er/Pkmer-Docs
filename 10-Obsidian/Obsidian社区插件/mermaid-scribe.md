---
uid: 1796981866186005
title: "Obsidian 插件：Mermaid Scribe"
tags: ["编辑工具", "图表与可视化", "编程与脚本", "obsidian插件"]
description: "支持实时预览、自动补全、语法高亮和诊断功能，让你直接在 Markdown 中编辑 .mmd 文件和 Mermaid 代码块。 - 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Mermaid Scribe

> [!Note] 插件名片
> - 插件名称：Mermaid Scribe
> - 插件作者：junlei
> - 插件说明：支持实时预览、自动补全、语法高亮和诊断功能，让你直接在 Markdown 中编辑 .mmd 文件和 Mermaid 代码块。 - 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编辑工具', '图表与可视化', '编程与脚本', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kulei007/obsidian-mermaid-scribe)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?mermaid-scribe)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kulei007/obsidian-mermaid-scribe/master/README.md)



## 概述

Mermaid Scribe 旨在提升在 Obsidian 中编辑 Mermaid 图表的体验，将 `.mmd` 文件转化为带实时预览的分屏编辑器，并增强 Markdown 笔记中 Mermaid 代码块的编辑能力。它提供语法高亮、智能补全及内联诊断功能，帮助你在编写流程图、时序图等复杂图表时减少语法错误，让图表创作过程更加流畅直观。

典型场景包括在笔记中快速绘制系统架构或业务流程。例如，当你需要修改一个包含多个节点的流程图时，插件会自动识别当前图表中的节点名称，在你输入箭头或新节点时提供精准补全，避免拼写错误导致渲染失败。此外，如果你习惯独立管理图表文件，可以直接在 `.mmd` 文件中编辑，左侧代码、右侧预览的布局能让你实时确认修改效果，无需频繁切换视图。

相比其他插件，Mermaid Scribe 的特色在于其深度的编辑辅助与配置支持。它不仅支持通过工具栏一键切换图表类型，还允许在文件头部通过 YAML 配置块自定义主题、布局等参数，并提供针对配置项的层级补全。此外，它内置了颜色选择器，输入 `#` 即可调出调色板，方便快速设置图表元素颜色。渲染完全依赖 Obsidian 内置引擎，确保预览效果与库中其他图表风格统一。

使用前需注意，该插件目前仅支持桌面端，移动端用户无法使用。同时，若库中已安装其他接管 `.mmd` 文件的插件（如 Mermaid View），需关闭本插件的文件接管功能以避免冲突。它专注于编辑体验，若你仅需查看图表或进行极简编辑，可能无需安装此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


