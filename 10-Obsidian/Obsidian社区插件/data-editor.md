---
uid: 1796981849007000
title: "Obsidian 插件：Data Editor"
tags: ["数据处理", "编辑工具", "编程与脚本", "obsidian插件"]
description: "以树状结构浏览和编辑 JSON 与 YAML，对照源码查看，并依据本地模式验证文件。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Data Editor

> [!Note] 插件名片
> - 插件名称：Data Editor
> - 插件作者：Brian Sunter
> - 插件说明：以树状结构浏览和编辑 JSON 与 YAML，对照源码查看，并依据本地模式验证文件。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['数据处理', '编辑工具', '编程与脚本', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/briansunter/obsidian-data-editor)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?data-editor)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/briansunter/obsidian-data-editor/master/README.md)



## 概述

Data Editor 将 JSON 和 YAML 文件转换为可交互的树状视图，让你能直观地浏览和编辑复杂数据结构。它支持在树形界面中直接修改标量值、重命名键、添加或删除节点，并提供类型转换功能。对于 YAML 文件，插件能保留注释、锚点和别名等元数据，避免在编辑过程中丢失重要信息。此外，它还集成了本地 JSON Schema 验证功能，可实时检查数据是否符合预定义的结构规范，所有操作均离线完成，确保数据隐私安全。

想象一下，当你需要修改一个包含数百行配置的 YAML 文件时，无需在代码编辑器中逐行查找，只需在树状视图中展开对应层级，直接点击修改即可。或者，当你怀疑某个 JSON 配置项格式错误时，启用 Schema 验证后，错误字段会在树状节点旁显示诊断信息，并在状态栏汇总问题，帮助你快速定位并修复。这种可视化编辑方式特别适合处理嵌套层级深、结构复杂的数据文件。

相比传统的文本编辑器或简单的 JSON 查看器，Data Editor 的核心优势在于其“Split”分屏模式，允许用户同时查看树状结构和原始源代码，实时对比编辑效果。它特别擅长处理 YAML 的复杂特性，如多文档标签页切换和锚点保留，确保编辑操作不会破坏文件原有的语义结构。此外，插件支持通过通配符将本地 Schema 映射到特定文件，实现自动化的结构校验，而无需依赖网络服务。

需要注意的是，该插件主要面向结构化数据文件的编辑，不适合用于编辑纯文本笔记或 Markdown 内容。如果你的 Vault 中大量使用非标准 YAML 构造（如非字符串键或特殊集合标签），这些部分在树状视图中可能无法完全呈现，需切换回源码模式处理。另外，虽然插件支持自动保存，但在文档存在解析错误时，保存操作会被阻止，除非在高级设置中允许保存无效源文件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


