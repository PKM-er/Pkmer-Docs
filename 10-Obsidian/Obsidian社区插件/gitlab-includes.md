---
uid: 1796981853518000
title: "Obsidian 插件：GitLab Includes"
tags: ["第三方工具集成", "文件管理", "模板与链接处理", "obsidian插件"]
description: "将 GitLab Markdown 包含内容渲染为嵌入笔记，同时保留原始文件语法。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：GitLab Includes

> [!Note] 插件名片
> - 插件名称：GitLab Includes
> - 插件作者：Material Plugins
> - 插件说明：将 GitLab Markdown 包含内容渲染为嵌入笔记，同时保留原始文件语法。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '模板与链接处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/obsidian-material-plugins/obsidian-gitlab-includes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?gitlab-includes)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/obsidian-material-plugins/obsidian-gitlab-includes/master/README.md)



## 概述

GitLab Includes 插件旨在解决 Markdown 文档在 GitLab 仓库与 Obsidian 库之间同步时的格式兼容性问题。它核心功能是将 GitLab 特有的 `::include{file=...}` 指令渲染为 Obsidian 原生的嵌入笔记，同时严格保留源文件的 GitLab 语法。这意味着你无需修改笔记内容，即可让同一份文档在 GitLab 网页端正常显示包含关系，在 Obsidian 中则以熟悉的嵌入卡片形式呈现，实现了“一次编写，两端通用”的工作流。

典型使用场景包括维护技术文档或知识库时，希望将分散的子文档通过引用方式整合到主文件中。例如，你可以在 `README.md` 中使用 `::include{file=guide/install.md}` 引用安装指南，在 GitLab 上查看时它会无缝展开，而在 Obsidian 中则显示为带边框和标题的嵌入块。另一个场景是团队协作，成员在 GitLab 上审阅文档结构，而你在本地 Obsidian 中通过图形视图管理笔记关联，无需在两种语法间手动切换。

相比同类插件，该插件的最大特色在于对 GitLab 语法的原生支持，而非简单的格式转换。它深度整合了 Obsidian 的底层机制，使得嵌入内容能直接参与反向链接、全局及局部图谱视图，且样式完全继承当前主题。此外，插件提供了智能辅助功能，如输入 `::` 触发文件选择器、一键将原生嵌入转换为 GitLab 指令，以及自动跟随文件重命名更新路径，极大地降低了维护成本。

使用前需注意，该插件仅支持 Markdown 文件引用，不支持图片、附件或远程 URL。GitLab 本身不递归展开包含，因此嵌套引用不会自动展开。此外，如果 Obsidian 内部 API 变动，部分高级交互（如标题折叠）可能受限，但核心渲染功能稳定。如果你不需要 GitLab 兼容性，或主要依赖非 Markdown 附件的复杂嵌入，此插件可能并非必需。它完全本地运行，无网络请求，适合注重隐私和文档一致性的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


