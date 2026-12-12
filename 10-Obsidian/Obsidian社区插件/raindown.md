---
uid: 1796981880279002
title: "Obsidian 插件：Raindown"
tags: ["表格", "图表与可视化", "编辑工具", "自动化与AI", "效率工具", "obsidian插件"]
description: "自动在笔记中生成行内表格、目录、列表和图表，还能创建自定义组件——该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Raindown

> [!Note] 插件名片
> - 插件名称：Raindown
> - 插件作者：Raindown
> - 插件说明：自动在笔记中生成行内表格、目录、列表和图表，还能创建自定义组件——该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['表格', '图表与可视化', '编辑工具', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/rainpour/raindown-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?raindown)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/rainpour/raindown-obsidian/master/README.md)



## 概述

Raindown 是一款将 Markdown 扩展为“超集”的插件，旨在让笔记中的数据保持实时同步且在任何环境下都易于阅读。它核心支持自动生成内联表格、目录、列表和图表，并允许用户通过 Ruby、JavaScript 或 Markdown 创建自定义组件。无论是用于个人知识管理、编写文档还是对接 API，Raindown 都能确保数据在笔记中呈现时是最新且准确的，避免了手动更新数据的繁琐。

典型场景包括动态数据展示与结构化管理。例如，你可以引用一个 CSV 文件生成表格，当源数据修改时，笔记中的表格会自动同步更新，无需手动复制粘贴。另一个例子是利用 `list:` 指令，自动列出某个文件夹或标签下的所有笔记链接；当你新增或重命名笔记时，这些列表会自动刷新，确保索引始终有效，特别适合需要频繁整理文献或项目结构的用户。

相比同类插件，Raindown 的最大特色在于其“可移植性”和“多模态”能力。它生成的内容在移动端、桌面端甚至 Web 端都能保持一致的视觉效果，无需依赖特定插件即可阅读。此外，它支持在终端、VS Code 和静态站点生成中复用相同的组件，打破了工具间的壁垒。其底层运行在 WebAssembly 中，支持 Ruby 和 JavaScript 组件，提供了比纯 Markdown 插件更强大的逻辑处理能力。

使用前需注意，开启“裸语法”（Bare syntax）后，单独一行的指令如 `list:` 会触发写入，若未开启版本控制或备份，原有内容可能被覆盖，建议谨慎使用。该插件不适合需要离线复杂计算或依赖 Node.js 原生 API（如文件系统直接操作）的场景，因为其运行环境受限。此外，iPhone和 iPad 需 iOS 27 及以上版本才能支持，低版本 iOS 用户无法使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


