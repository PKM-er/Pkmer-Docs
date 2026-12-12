---
uid: 1796981847374000
title: "Obsidian 插件：Code Notes"
tags: ["编程与脚本", "模板与链接处理", "效率工具", "obsidian插件"]
description: "将笔记与代码关联起来：提供悬停卡片、显示每个文件对应笔记的代码面板，以及断链检查功能。支持读取 Contexture 代码地图。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Code Notes

> [!Note] 插件名片
> - 插件名称：Code Notes
> - 插件作者：Ali Can Keskin
> - 插件说明：将笔记与代码关联起来：提供悬停卡片、显示每个文件对应笔记的代码面板，以及断链检查功能。支持读取 Contexture 代码地图。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编程与脚本', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ackeskin/code-notes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?code-notes)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ackeskin/code-notes/master/README.md)



## 概述

Code Notes 旨在解决 Obsidian 笔记与外部代码库割裂的问题，核心功能是通过读取 contexture 生成的 codemap，将笔记与代码文件、类或函数建立双向链接。它不直接解析代码，而是依赖外部工具生成的映射数据，让你在笔记中通过内联代码形式引用特定代码位置，实现文档与源码的实时同步。

典型场景包括在技术文档中引用具体实现细节，例如在笔记中写入 `code:src/main.ts#42`，鼠标悬停即可查看该函数的用途、依赖关系及测试覆盖情况，点击可直接在编辑器中打开对应行。另一个场景是维护模块文档，插件可自动生成包含入口点、依赖关系的模块笔记，并在代码结构变化时自动更新这些笔记，确保文档始终反映最新代码状态。

相比同类插件，Code Notes 的独特之处在于其“代码地图”可视化功能，能以图形化方式展示文件夹内的导入关系、变更频率及健康度，帮助快速定位热点模块和潜在循环依赖。此外，它提供 UML 类图视图和 codemap 快照对比功能，能直观呈现代码结构演变，这是普通笔记插件难以具备的深度分析能力。

使用前需注意，该插件仅限桌面端使用，且必须预先在代码仓库中运行 contexture 生成 `.claude/codemap.json` 文件，否则链接将失效。它不适合需要实时解析任意语言代码或移动端使用的场景，且代码地图单次仅展示40 个节点，更适合中小型模块的结构分析，而非大型单体应用的全局概览。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


