---
uid: 1796981850027007
title: "Obsidian 插件：Dendron Importer"
tags: ["文件管理", "第三方工具集成", "数据处理", "obsidian插件"]
description: "导入 Dendron 仓库笔记，自动将点号命名转换为文件夹层级结构 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Dendron Importer

> [!Note] 插件名片
> - 插件名称：Dendron Importer
> - 插件作者：Luis Abellan
> - 插件说明：导入 Dendron 仓库笔记，自动将点号命名转换为文件夹层级结构 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/luisabellan/dendron-obsidian-importer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?dendron-importer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/luisabellan/dendron-obsidian-importer/master/README.md)



## 概述

Dendron Importer 专为从 Dendron 迁移笔记至 Obsidian 的用户设计，核心功能是将 Dendron 特有的点号命名层级自动转换为 Obsidian 兼容的文件夹结构。它不仅能批量读取 Dendron 库中的所有 Markdown 文件，还会同步复制 `assets` 文件夹中的图片等资源，并自动修正资源链接路径，确保迁移后笔记内的图片引用依然有效。

假设你有一篇名为 `projects.alpha.plan.md` 的笔记，插件会将其写入 `projects/alpha/plan.md` 路径下。若笔记中包含 `[[Plan page|projects.alpha.plan]]` 这样的别名链接，插件会自动调整为 Obsidian 支持的 `[[projects/alpha/plan|Plan page]]` 格式。同时，Dendron 的层级标签 `#a.b` 会被转换为 Obsidian 的嵌套标签 `#a/b`，确保标签功能在迁移后正常运作。

相比简单的文件复制工具，该插件具备智能冲突处理与自定义映射能力。它遵循“绝不覆盖”原则，遇到同名文件时自动跳过并计数，避免数据丢失。此外，用户可通过设置自定义映射规则，例如将 `daily.journal` 分支直接映射到 `Journal` 文件夹，从而灵活重组目录结构。插件还在桌面、手机及 Android 端进行了端到端测试，确保不同设备布局下的链接重写准确无误。

需要注意的是，Android 系统由于文件选择器限制，无法直接导入 `assets` 文件夹，建议在桌面端完成完整迁移。该插件仅支持从 Dendron 导入，若需反向将 Obsidian 笔记导入 Dendron，则需使用对应的 VS Code 扩展。此外，iOS 端尚未进行测试，且插件不会处理 Dendron 特有的 schema 文件或隐藏文件夹，这些内容在导入时会被自动忽略。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


