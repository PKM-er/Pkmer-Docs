---
uid: 1796981892134000
title: "Obsidian 插件：Typora Keymap"
tags: ["快捷键", "编辑工具", "文字处理", "obsidian插件"]
description: "Typora 风格编辑快捷键：支持标题级别切换、标题上移/下移、任务列表、下划线、注释、数学公式和图片块，并支持一键绑定 Typora 的核心命令快捷键。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Typora Keymap

> [!Note] 插件名片
> - 插件名称：Typora Keymap
> - 插件作者：YuanMouRenYe
> - 插件说明：Typora 风格编辑快捷键：支持标题级别切换、标题上移/下移、任务列表、下划线、注释、数学公式和图片块，并支持一键绑定 Typora 的核心命令快捷键。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['快捷键', '编辑工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/yuanmourenye/obsidian-typora-keymap)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?typora-keymap)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/yuanmourenye/obsidian-typora-keymap/master/README.md)



## 概述

Typora Keymap 旨在将 Typora 的编辑快捷键完整移植到 Obsidian，重点解决原生功能缺失的痛点。其核心能力在于实现标题层级的“切换”逻辑：在已应用特定标题级别时再次按下对应快捷键，可自动还原为普通段落，而非无响应。此外，插件还补充了标题层级升降、下划线、行内代码、注释块、数学公式及图片插入等 Typora 标志性功能，让 Obsidian 的编辑体验更接近 Typora 的流畅感。

对于习惯 Typora 工作流的写作场景，该插件能显著降低操作摩擦。例如，在撰写长文时，频繁调整标题层级或插入公式，无需记忆复杂的组合键，只需沿用熟悉的 `Ctrl+1` 至 `Ctrl+6` 即可快速切换结构；在整理笔记时，使用 `Ctrl+Shift+X` 快速创建任务列表，或利用 `Ctrl+Shift+C` 添加注释，都能保持思维连贯，减少在菜单中查找命令的时间成本。

相比其他仅做简单映射的快捷键插件，Typora Keymap 提供了“一键套用”核心命令的功能。用户只需在插件设置中点击一次，即可批量绑定加粗、表格、源码模式、大纲视图等高频操作的快捷键，且支持一键恢复默认设置。这种设计既避免了手动逐个修改快捷键的繁琐，又保留了完全自定义的灵活性，特别适合希望快速迁移工作流的用户。

需要注意的是，快捷键配置是按仓库（Vault）独立生效的，若使用多个 Obsidian 仓库，需在每个仓库中分别执行“一键套用”或手动设置。此外，该插件主要面向 Windows 平台测试，且部分 Typora 特有功能（如专注模式、表格行列操作）在 Obsidian 中无对应实现，因此无法完全复刻 Typora 的所有行为。如果你主要依赖这些缺失功能，或偏好纯 Obsidian 原生操作逻辑，此插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


