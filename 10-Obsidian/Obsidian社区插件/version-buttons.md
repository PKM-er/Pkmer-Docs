---
uid: 1796981895009000
title: "Obsidian 插件：Version Buttons"
tags: ["编辑工具", "效率工具", "自定义命令", "obsidian插件"]
description: "通过按钮或命令，轻松递增笔记专属的主版本、次版本和补丁版本属性。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Version Buttons

> [!Note] 插件名片
> - 插件名称：Version Buttons
> - 插件作者：Meet Vekaria
> - 插件说明：通过按钮或命令，轻松递增笔记专属的主版本、次版本和补丁版本属性。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编辑工具', '效率工具', '自定义命令', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/meet-v/obsidian-version-buttons)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?version-buttons)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/meet-v/obsidian-version-buttons/master/README.md)



## 概述

Version Buttons 是一款轻量级 Obsidian 插件，旨在解决笔记版本管理的繁琐问题。它通过可视化的按钮或命令，允许用户直接递增笔记属性中的主版本、次版本和补丁号。该插件支持一位、两位或三位数字的版本格式，配置完全独立于每个笔记，无需依赖 Dataview 或其他外部插件，通过在前置元数据后添加特定的代码块即可实现原子性的版本更新。

典型使用场景包括软件项目文档或 API 规范的维护。例如，当你完成一个功能模块时，点击“Major”按钮即可将版本从 1.2.3 更新为 2.0.0，并自动将后续数字重置为零；或者在修复小 bug 后，使用“Patch”按钮将2.0.0 更新为 2.0.1。这种操作比手动编辑 YAML 字段更直观且不易出错，特别适合需要严格遵循语义化版本控制规范的文档。

相比同类插件，Version Buttons 的特色在于其高度的灵活性和独立性。每个组件（Major/Minor/Patch）的按钮显示和命令启用状态均可独立配置，用户还能自定义按钮标签。它采用严格的配置验证机制，拒绝非数字或格式错误的输入，确保数据完整性。此外，插件支持主题感知，在阅读视图下提供响应式的原生控件，并允许用户通过 Obsidian 的热键设置绑定自定义快捷键，提升了操作效率。

需要注意的是，按钮栏仅在“阅读视图”中渲染，在“实时预览”或“源码模式”下不可见，但命令在源码模式下依然可用。如果你需要复杂的版本历史追踪、自动备份或与其他插件深度联动，此插件可能无法满足需求，它仅专注于简单的版本号递增操作。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


